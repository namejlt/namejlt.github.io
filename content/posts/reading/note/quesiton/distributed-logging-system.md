---
title: "分布式日志系统如何设计"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["日志", "分布式", "golang"]
---

## 问题

微服务架构中，日志分散在各个服务实例中，如何实现统一的日志采集、存储和查询？ELK/EFK架构的原理是什么？如何设计一个高性能的异步日志库？

## 回答

> 截至 2026-12 核对。本文把“日志”作为可观测性信号讨论；OpenTelemetry 的日志数据模型已经 Stable，具体语言的 Logs API/SDK 成熟度与导出器配置仍要以所用版本为准。

日志是系统可观测性的基础。在分布式系统中，日志的采集、传输、存储和查询都面临规模化挑战。一个设计良好的日志系统需要在性能、可靠性、成本、隐私和可检索性之间取得平衡；**日志写得越多，不代表系统越可观测**，高基数、无结构的“大字符串”经常让查询更慢、账单更高。

### 一、日志系统架构

典型链路可以抽象为：

```
应用进程 ──JSON/OTLP──→ 节点 Agent ──→ 缓冲/消息队列 ──→ 处理与路由 ──→ 存储/查询
(结构化事件)            (Filebeat/       (Kafka 可选)       (脱敏、解析、      (Elasticsearch/
                         Fluent Bit/                          采样、分流)         Loki/S3/…)
                         OTel Collector)
```

- **应用侧**：优先输出一行一个 JSON 事件，或通过 OTLP 直接发送；统一时间戳（UTC、RFC3339Nano/Unix 纳秒）、服务名、实例/Pod、版本、环境、`trace_id`/`span_id`。不要在业务热路径做远程日志写入。
- **采集侧**：节点 Agent 负责轮流拉取日志、处理轮转、检查点、批量发送。Filebeat 是 Elastic Beat，可作为轻量采集器；Fluent Bit 常做节点级转发；OpenTelemetry Collector 用 receiver/processor/exporter 统一接收与导出。EFK 传统上指 Elasticsearch + Fluentd + Kibana，实际部署也常用 Fluent Bit 作为节点采集器。
- **缓冲与处理**：Kafka 等提供削峰与多消费者，但会增加端到端延迟和运维成本。解析、字段裁剪、PII 脱敏、采样与路由应在写入昂贵索引前完成，同时保留原始日志到廉价的追加式对象存储作为回放来源。
- **存储与查询**：Elasticsearch/OpenSearch 适合全文检索与聚合；Loki 以少量标签索引日志块，适合按服务/环境/trace 定位后扫描；对象存储适合归档与合规保留。用索引生命周期/保留策略控制总成本，“热数据可查、冷数据可回放”。

日志链路通常是**至少一次**而不是端到端恰好一次：应用入队后崩溃、Agent 已发送但检查点未落盘、后端确认丢失，都可能造成重复；反过来，进程内队列满时丢弃、Agent 进程退出前未落盘、后端写入失败，也可能造成丢失。要分别测量“应用生成但未入队”“Agent 接收但未提交”“后端收到但未可查询”。

### 二、异步日志库：先定义失败策略

`log/slog`、Zap、zerolog 等成熟库已经解决了编码、级别、上下文与性能的大部分问题，生产优先复用。下面仅用一个小实现说明异步日志的关键边界：

1. 业务协程只做有限工作：级别判断、复制字段、非阻塞入队或带截止时间的阻塞；队列满时必须选择“丢弃并计数”“降级到同步/本地应急文件”等明确策略。
2. 队列只能是缓解突发的**有界缓冲**，不能把背压变成无限内存。若日志对审计或计费不可丢，应使用可靠本地缓冲（追加文件/磁盘队列）再异步发送，而不是依赖内存 channel。
3. 消费者独占批量写入与 flush；`Close` 必须幂等地关闭入口、排空队列并等待消费者退出。不要让 `Fatal` 在日志库中直接 `os.Exit`，否则缓冲区与 `defer` 都不会执行。
4. 字段必须在入队时复制顶层 map，调用方不要在入队后继续修改；嵌套对象应视为不可变，或改用序列化后的字节。不要记录密码、令牌、Cookie、完整身份证/银行卡号；脱敏放在入队前，避免敏感内容在多个缓冲区中扩散。
5. 所有丢弃、写入/编码错误、队列长度和 flush 延迟都要暴露为指标；只记录“日志发送失败”本身可能又写日志，导致递归和风暴。

下面是一个**非阻塞丢弃、丢弃计数可观测**的教学实现；队列满时丢弃的是日志，不是业务请求。它只支持顶层字段复制，业务值需要保持不可变。`Close` 之后再调用日志方法会被静默忽略。

```go
package logger

import (
	"bufio"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"os"
	"sync"
	"sync/atomic"
	"time"
)

type Level int

const (
	DEBUG Level = iota
	INFO
	WARN
	ERROR
)

func (l Level) String() string {
	return [...]string{"DEBUG", "INFO", "WARN", "ERROR"}[l]
}

type Entry struct {
	Level   string         `json:"level"`
	Time    string         `json:"time"`
	Message string         `json:"message"`
	Fields  map[string]any `json:"fields,omitempty"`
}

type AsyncLogger struct {
	level     Level
	out       io.Writer
	entryCh   chan Entry
	done      chan struct{}
	batchSize int
	closeOnce sync.Once
	mu        sync.RWMutex
	closed    bool
	dropped   atomic.Uint64
}

func NewAsyncLogger(level Level, out io.Writer, queueSize, batchSize int) *AsyncLogger {
	if queueSize < 1 {
		queueSize = 1024
	}
	if batchSize < 1 {
		batchSize = 64
	}
	l := &AsyncLogger{
		level: level, out: out, entryCh: make(chan Entry, queueSize),
		done: make(chan struct{}), batchSize: batchSize,
	}
	go l.run()
	return l
}

func (l *AsyncLogger) log(level Level, msg string, fields map[string]any) {
	if level < l.level {
		return
	}
	// 只复制顶层 map；字段值约定为不可变对象。
	copied := make(map[string]any, len(fields))
	for k, v := range fields {
		copied[k] = v
	}
	entry := Entry{Level: level.String(), Time: time.Now().UTC().Format(time.RFC3339Nano),
		Message: msg, Fields: copied}

	l.mu.RLock()
	defer l.mu.RUnlock()
	if l.closed {
		return
	}
	select {
	case l.entryCh <- entry:
	default:
		l.dropped.Add(1) // 必须在监控中暴露并在容量评审时处理
	}
}

func (l *AsyncLogger) Info(msg string, fields map[string]any)  { l.log(INFO, msg, fields) }
func (l *AsyncLogger) Error(msg string, fields map[string]any) { l.log(ERROR, msg, fields) }
func (l *AsyncLogger) Dropped() uint64                         { return l.dropped.Load() }

func (l *AsyncLogger) run() {
	defer close(l.done)
	w := bufio.NewWriterSize(l.out, 64*1024)
	ticker := time.NewTicker(time.Second)
	defer ticker.Stop()

	batch := 0
	flush := func() {
		if err := w.Flush(); err != nil {
			// 输出端错误不能再写回本 logger；交给 stderr 与外部监控。
			fmt.Fprintf(os.Stderr, "log flush failed: %v\n", err)
		}
	}
	for {
		select {
		case entry, ok := <-l.entryCh:
			if !ok {
				flush()
				return
			}
			b, err := json.Marshal(entry)
			if err != nil {
				fmt.Fprintf(os.Stderr, "log encode failed: %v\n", err)
				continue
			}
			if _, err := w.Write(append(b, '\n')); err != nil {
				fmt.Fprintf(os.Stderr, "log write failed: %v\n", err)
			}
			batch++
			if batch >= l.batchSize {
				flush()
				batch = 0
			}
		case <-ticker.C:
			flush()
			batch = 0
		}
	}
}

var ErrLoggerClosed = errors.New("logger closed")

// Close 可以重复调用；返回时消费者已退出，队列已尝试 flush。
func (l *AsyncLogger) Close() error {
	l.closeOnce.Do(func() {
		l.mu.Lock()
		l.closed = true
		close(l.entryCh)
		l.mu.Unlock()
	})
	<-l.done
	return nil
}
```

这段代码仍有生产环境要处理的点：`encoding/json` 的分配与 CPU 开销、输出错误后的重连/轮转、属性脱敏、单条超大消息限制、阻塞的文件系统调用，以及队列满时高优先级审计日志不能被低优先级 DEBUG 挤掉。成熟日志库通常用分级队列、预分配编码缓冲、采样和专用 sink；无论选哪一个，都要验证“压测下不拖垮请求路径”和“故障时知道丢了多少”。

### 三、结构化事件与关联

OpenTelemetry Logs Data Model 定义的 `LogRecord` 包含 `Timestamp`、`ObservedTimestamp`、`TraceId`、`SpanId`、`TraceFlags`、`SeverityText`、`SeverityNumber`、`Body`、`Resource`、`InstrumentationScope`、`Attributes` 与 `EventName`。这给了跨语言映射和关联的统一词汇，但**JSON 不等于结构化**：如果查询依赖的字段名、类型和语义不稳定，它仍是半结构化文本。

建议约定：

- 稳定字段：`timestamp`、`observed_time`、`level`、`service.name`、`deployment.environment.name`、`service.version`、`trace_id`、`span_id`、`event.name`、`error.type`；业务详情放 `attributes`，避免与保留字段冲突。
- 属性语义遵循所用 OpenTelemetry 语义约定版本；属性改名会破坏看板与告警，变更要有双写/迁移期。
- `trace_id` 和 `span_id` 从当前 span context 注入日志。没有 trace 的后台任务至少带 `request_id`/`job_id` 和幂等键；不要凭空把随机字符串写成合法 trace ID。
- 记录错误时写入类型、消息、栈帧摘要（是否需要栈取决于级别与采样）、重试次数、依赖名与耗时；不要把整个请求体/响应体默认打进日志。查询时通过 `trace_id` 连接日志与链路，再用指标确认影响范围。
- 同一事件重试时使用稳定事件 ID，方便去重；日志系统、Agent 和队列通常不替业务去重。

### 四、日志采集 Agent 的轮转、断点与投递

原稿中的内存 `offset` 与文件尾读示例不能直接用于生产，主要问题是没有处理文件轮转、截断、半行、检查点原子性和发送背压。正确的 Agent 需要把“文件里的哪个字节已可靠交付”保存下来：

1. **文件身份**：同时记录设备号/inode（Windows 用文件 ID）、规范化路径、文件头指纹与创建时间。只存文件名会在日志轮转后把新文件误当成旧文件；只存 inode 会被 inode 复用影响。`os.SameFile` 只能比较当前文件，不能单独证明历史身份。
2. **轮转与截断**：每次读取前后 `stat`，路径指向新 inode 时先读完旧文件再切到新文件；文件长度小于已提交 offset 时按截断处理。压缩、rename+recreate、copytruncate 是不同模式，copytruncate 存在窗口期丢行风险，Agent 必须显式记录异常，不能静默从头或从尾跳过。
3. **半行与编码**：只在遇到换行符后提交完整行；读到 EOF 的半行留在内存，下次追加后与后续内容拼成整行。`bufio.Reader.ReadString('\n')` 在 EOF 时可能同时返回半行和 `io.EOF`，必须保留数据且不能推进已提交 offset。多行堆栈需要明确的分隔/合并规则与超时，避免无限缓存。非法 UTF-8、NUL 和超长行要有限制、转义或丢弃策略。
4. **发送与检查点顺序**：先把日志交给有界内存队列，成功进入可靠队列/消息队列后才可以推进“已交付”检查点；若在发送后、落盘前崩溃，会重放（至少一次），因此下游按事件 ID 去重。若先落盘检查点再发送，崩溃时丢日志。磁盘缓冲有容量上限；满时停止读文件并告警，不应静默覆盖未发送数据。
5. **检查点原子性**：写临时文件、`fsync` 数据、`rename` 到目标、再对目录 `fsync`；不要在进程内一边加偏移一边覆盖位置文件。检查点落后会造成重复，超前会造成丢失，恢复时用“至少落后于已确认发送位置”的保守策略更安全。
6. **流量控制**：Agent 队列、批量大小、单批字节、发送并发和超时要有上限，并支持指数退避与抖动；Kafka 生产端确认与重试可能带来重复，必须设置幂等/去重策略并监控 ISR 与错误。Agent 进程被 kill 时，最后一批已读取但未检查点的日志会在下次重放。

可以用一个最小尾读循环验证半行逻辑（`emit` 必须表示已成功进入可靠缓冲；调用方须保存返回的 `partial` 并在下次轮询传回，这里不处理轮转）：

```go
func pump(r *bufio.Reader, partial []byte, emit func([]byte) error) ([]byte, error) {
	for {
		chunk, err := r.ReadString('\n')
		partial = append(partial, chunk...)
		if err == nil {
			line := append([]byte(nil), partial...)
			if err := emit(line); err != nil {
				return partial, err // 不消费下一行；调用方按检查点重放
			}
			partial = partial[:0]
			continue
		}
		if errors.Is(err, io.EOF) {
			return partial, nil // 调用方保留半行；下一次追加后再传入，offset 不推进
		}
		return partial, err
	}
}
```

这里的关键点是 `partial` 必须由调用方在轮询间保留，并且 `offset` 只推进已 emit 的完整行长度；否则 EOF 时返回的半行会被下一次调用遗忘。跨重启的未完成行应回到最后完整行位置重读，或另存半行状态，不能只凭文件尾 offset 猜测；还要在文件轮转/截断时清空或校验该状态。

### 五、采样、分级与成本

采样用于压住重复高频日志，不是丢弃错误证据。推荐按**归一化事件键**（服务、级别、事件名、错误码、路由模板）限速，而不是按完整 message 哈希，否则带订单号的每条日志都会成为新键。与 OpenTelemetry 的常见思路类似，可“每个窗口前 N 条全保留，之后每 M 条保留 1 条并报告被聚合数量”，但要标明策略是每实例还是全局，以及重启后计数如何重置。

```go
type Sampler struct {
	mu       sync.Mutex
	first    int
	every    int
	maxKeys  int
	window   time.Duration
	start    time.Time
	seen     map[string]int
}

func NewSampler(first, every, maxKeys int, window time.Duration) *Sampler {
	if first < 0 { first = 0 }
	if every < 1 { every = 1 }
	if maxKeys < 1 { maxKeys = 10000 }
	if window <= 0 { window = time.Second }
	return &Sampler{first: first, every: every, maxKeys: maxKeys,
		window: window, start: time.Now(), seen: make(map[string]int)}
}

// Allow 返回是否应发出该条，以及本窗口该键的累计次数。
func (s *Sampler) Allow(key string, now time.Time) (bool, int) {
	s.mu.Lock()
	defer s.mu.Unlock()
	if now.Sub(s.start) >= s.window {
		clear(s.seen)
		s.start = now
	}
	n, ok := s.seen[key]
	if !ok && len(s.seen) >= s.maxKeys {
		return false, 0 // 键基数超限时失败关闭；同时应有 key_limit_exceeded 指标
	}
	n++
	s.seen[key] = n
	if n <= s.first {
		return true, n
	}
	return (n-s.first)%s.every == 0, n
}
```

被采样的日志要在同一 key 下带上 `sampled_count`/`dropped_count` 之类的信息（复制字段 map 后写入，别修改共享 map），并且对 ERROR、审计、安全事件、计费变更单独配置，不能与 DEBUG 用同一条限速规则。采样只减少“写出去的条数”，不减少采集前展开大对象的开销；高频路径先判断级别、避免 `fmt.Sprintf` 拼接和昂贵字段序列化。

生产日志级别不必固定为 INFO：DEBUG 默认关闭，关键路径按需动态开启并设置时限；WARN/ERROR 也要避免同一个异常在每个请求重试中重复打印。更重要的告警应使用指标或 span 事件，而不是靠 grep 日志。

### 六、存储、查询与保留

- 明确查询模式：按 `service + time + trace_id` 定位，还是全文搜索错误文本？前者适合 Loki 的标签索引+块扫描，后者适合 Elasticsearch 的倒排索引。Loki 不应把 `user_id`、`trace_id`、路径等高基数值做成标签，应放结构化字段/元数据；Elasticsearch 也要控制 mapping 爆炸与分片数量。
- 日志保留按来源和级别分层：审计/计费日志有明确保留要求，调试日志短期热存后转对象存储或删除；归档要验证可恢复性，而不只是“传到了桶里”。
- PII 与访问控制：日志常包含个人信息和凭据，采集端脱敏、存储端加密、查询端授权、保留期限与删除请求要一起设计。不要把完整 Authorization、Cookie、密码、密钥或身份证件写进日志。
- 时间同步：时间戳以 UTC 存储，保留事件时间与采集时间；主机时钟漂移会影响排序和窗口聚合，应用记录单调时钟的耗时（如请求延迟）而不是依赖墙钟差值。

### 七、生产清单与验证

**投放前**

- [ ] 有界队列、批量大小、flush 间隔、单条/单批大小上限、丢弃与错误指标已定义；日志写入不持有请求关键锁。
- [ ] 采集器支持轮转/截断、半行、UTF-8/超长行、失联重连；检查点原子且磁盘缓冲有上限。
- [ ] trace/request 关联字段能查询；PII 脱敏在入队前完成；采样规则按事件键且保留 ERROR/审计。
- [ ] 磁盘与存储容量有水位告警、保留策略和归档回放演练；日志发送失败不会导致递归打印。

**验证方法**

1. 用唯一 `event_id` 生成日志，人为 kill Agent、断开 Kafka/后端、填满日志盘和本地队列；恢复后统计每个 ID 的“至少一次收到、重复次数、永久丢失数”，不能只看最终磁盘文件。
2. 并发写日志并同时调用 `Close`/轮转日志文件，用 `go test -race` 与模糊测试验证不会 send-on-closed-channel、半行错位或 offset 超前。
3. 压测下比较开/关日志的 P50/P99、分配、GC、CPU、磁盘 IO；队列满时验证业务仍可运行且 `dropped` 指标增长。
4. 从查询端按 `trace_id` 找到对应日志，核对时间、属性与链路，不只在 Kibana/Loki 界面“看见一条文本”。

### 参考

- [OpenTelemetry：Logs Data Model（Stable）](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- [OpenTelemetry：Logs 概念](https://opentelemetry.io/docs/concepts/signals/logs/)
- [OpenTelemetry Collector 文档](https://opentelemetry.io/docs/collector/)
- [Elastic：Filebeat 文档](https://www.elastic.co/docs/reference/beats/filebeat)
- [Fluent Bit 官方文档](https://docs.fluentbit.io/)
- [Grafana Loki：Labels 与高基数](https://grafana.com/docs/loki/latest/get-started/labels/)
- [Go `log/slog`](https://pkg.go.dev/log/slog)
