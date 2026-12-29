---
title: "分布式链路追踪如何设计与实现"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["链路追踪", "可观测性", "golang"]
---

## 问题

微服务调用链路复杂，一个请求可能经过数十个服务。如何追踪请求的完整调用链？OpenTelemetry的Trace/Span模型如何设计？如何实现跨服务传播和采样策略？

## 回答

> 截至 2026-12 核对。生产实现应优先使用 OpenTelemetry API/SDK 与标准传播器；下面同时解释模型和常见自研错误，示例代码只负责说明调用方式，是否编译通过取决于你的依赖版本。

分布式链路追踪是可观测性的重要支柱。它通过传播 TraceID、SpanID 和采样状态，把分散在各进程中的操作组织成一条有向无环调用图，用于定位慢调用、错误传播和跨服务依赖。它不是“给每行日志塞一个 ID”那么简单：**上下文要正确传播，父子关系、开始/结束时间和采样决定必须自洽，导出不能拖慢请求路径**。自建一套模型前先确认现有系统是否真的缺少 OpenTelemetry 兼容能力。

### 一、核心模型：Trace、Span 与 Context

```
Trace（一次请求的完整因果图，TraceID）
├── Span A：HTTP 网关接收请求（SpanID=1，parent=none，server）
│   ├── Span B：网关调用订单服务（SpanID=2，parent=1，client）
│   │   └── Span C：订单服务处理（SpanID=3，parent=2，server）
│   │       ├── Span D：查询数据库（SpanID=4，parent=3，client）
│   │       └── Span E：发送 MQ 消息（SpanID=5，parent=3，producer）
│   └── Span F：网关调用库存服务（SpanID=6，parent=1，client）
└── Span G：库存消费者处理消息（SpanID=7，parent=5，consumer）
```

- **TraceID**：整条链路共享。W3C Trace Context 的 `trace-id` 是 16 字节（32 个十六进制字符），全零无效。零售系统可采用随机生成并在活动期间保持唯一；不能把用户名、订单号直接当 TraceID。
- **SpanID**：每个操作独立，8 字节（16 个十六进制字符），全零无效。本地创建一个新 Span 时应生成新 SpanID，其父 SpanID 指向远程调用者或被调用操作的终结点 ID，不能直接复用父 ID。
- **Parent、SpanKind 和 Links**：一次 RPC 的“客户端 Span”与“服务端 Span”是两个 Span，通常通过父子关系连接。`server`/`client` 表示 RPC 两端，`producer`/`consumer` 表示消息两端，`internal` 表示进程内操作。批处理消费多个上游消息时，用 Span Links 记录多个来源比强行挑一个父节点更忠实，也能表达扇入关系。
- **时间、事件、属性、状态**：Span 有开始时间、结束时间、名称、属性（Attributes）、事件（Events）、状态（Status）。事件没有独立持续时间；属性用于低基数的结构化语义字段；不要把整个请求体放入属性。状态区分未设置、OK、Error，错误应有类型/描述；是否把 4xx 标成 Error 要按 HTTP 语义约定和业务定义处理，不能把所有非 200 都当服务端故障。
- **上下文传播与 Baggage**：`context.Context` 在进程内携带当前 SpanContext；跨进程需要传播器。Baggage 用于少量、非敏感的跨服务应用数据，和 Trace Context 是两套概念，不应放密码、令牌、支付金额等敏感或高基数内容。

**自研格式常见的坑**：只传 `trace-id`、`span-id` 而不传采样位，导致下游重新采样；把 `x-parent-span-id` 再放进请求，产生互相矛盾的父节点；把收到的远端 SpanID 当成新 Span 的 ID；只接受任意字符串而不校验长度/字符/全零；随意改写 `tracestate`。正确做法是使用 W3C Trace Context 或经官方实现验证的 B3 等传播器，只选一条主协议并明确兼容策略，不混用多个写入同名字段的中间件。

W3C `traceparent` 的 version 00 格式是 `00-<trace-id>-<parent-id>-<trace-flags>`：trace ID 32 位十六进制、parent ID 16 位十六进制、flags 两位十六进制，最低位是 sampled 标志。`tracestate` 是不透明键值列表，必须限制大小并避免 PII；若需要跨供应商传递，遵循 W3C 的修改规则。服务端提取后重新创建 Span，由 SDK 生成新的 SpanID 并继承 TraceID、父 SpanID 与采样决定，而不是手写 `Inject`/`Extract` 的字符串拼接。

### 二、用 OpenTelemetry API 做最小集成

OpenTelemetry 是 API、SDK、语义约定和 OTLP 协议组成的生态，不等于某个后端；Jaeger、Tempo、Prometheus、日志平台等可接收或关联其数据。实际使用时让应用依赖 API，在进程入口配置 SDK 和 exporter，避免业务代码到处依赖具体后端。

HTTP 中间件示例（路由模板由框架提供，避免把 `/orders/123456` 这类原始路径当低基数名称）：

```go
package tracinghttp

import (
	"context"
	"net/http"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/codes"
	"go.opentelemetry.io/otel/propagation"
	"go.opentelemetry.io/otel/trace"
)

func Middleware(next http.Handler, tracer trace.Tracer, route string) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// 1. 先从 HTTP Header 提取父上下文，再创建本地 Span。
		prop := otel.GetTextMapPropagator()
		ctx := prop.Extract(r.Context(), propagation.HeaderCarrier(r.Header))

		name := r.Method + " " + route
		ctx, span := tracer.Start(ctx, name,
			trace.WithSpanKind(trace.SpanKindServer),
			trace.WithAttributes(
				attribute.String("http.request.method", r.Method),
				attribute.String("url.path", r.URL.Path),
			),
		)
		defer span.End()

		rw := &statusWriter{ResponseWriter: w, status: http.StatusOK}
		defer func() {
			if rec := recover(); rec != nil {
				span.RecordError(panicError(rec))
				span.SetStatus(codes.Error, "panic in handler")
				panic(rec)
			}
			span.SetAttributes(attribute.Int("http.response.status_code", rw.status))
		}()

		next.ServeHTTP(rw, r.WithContext(ctx))
	})
}

type statusWriter struct {
	http.ResponseWriter
	status  int
	wrote   bool
}

func (w *statusWriter) WriteHeader(code int) {
	if code >= 100 && code < 200 && code != http.StatusSwitchingProtocols {
		w.ResponseWriter.WriteHeader(code) // 1xx 信息响应后可继续写最终状态码
		return
	}
	if w.wrote {
		return // 与 net/http 一致：第一次之后的 WriteHeader 不改变线上状态码
	}
	w.wrote = true
	w.status = code
	w.ResponseWriter.WriteHeader(code)
}

func (w *statusWriter) Write(p []byte) (int, error) {
	w.wrote = true // 直接 Write 会隐式发送 200，不要再次调用底层 WriteHeader
	return w.ResponseWriter.Write(p)
}

// Unwrap 让 http.ResponseController 继续访问底层 Flusher/Hijacker 等能力。
func (w *statusWriter) Unwrap() http.ResponseWriter { return w.ResponseWriter }

func panicError(v any) error {
	if err, ok := v.(error); ok {
		return err
	}
	return errorString("panic")
}

type errorString string

func (e errorString) Error() string { return string(e) }
```

示意代码省略了部分初始化：应用入口需设置全局传播器，例如 `propagation.TraceContext{}` 与按需的 `propagation.Baggage{}` 组合，并创建一个已配置 exporter 与采样器的 `TracerProvider`；退出时调用 `Shutdown(ctx)` 或 `ForceFlush(ctx)`。向出站请求注入时同样调用 `prop.Inject(ctx, propagation.HeaderCarrier(req.Header))`。如果 `statusWriter` 包装后未实现 `Unwrap`，HTTP 流式响应、WebSocket 升级或 `http.Flusher` 等行为可能被破坏；`WriteHeader` 被多次调用、先 Write 后 WriteHeader 的最终状态也要按 HTTP 语义处理，抓包/框架测试不能只看包装器记录。

一个常见错误是只在入口从 Header 创建 Span，却在调用下游时忘了把 `ctx` 传给请求或消息。创建出站请求要用 `r.Context()`/当前 `ctx` 构造，例如 `http.NewRequestWithContext(ctx, ...)`；gRPC 使用 `metadata` 传播，消息队列在 producer 注入消息属性、consumer 在创建消费 Span 前提取。异步任务不要把创建 Span 在发送后立即结束，导致消费者成为孤立的根；可以在发送端记录 producer Span，消费端使用独立的 consumer Span 并通过消息上下文关联，批处理时用 Links 表达多个来源。

**日志与指标关联**：日志记录当前 `SpanContext` 的 TraceID、SpanID 与 trace flags；指标 exemplar 也在支持的栈中关联 TraceID。用同一 `service.name`、`deployment.environment.name` 和资源属性把三种信号放在同一服务视图中。OpenTelemetry 的语义约定会演进，例如旧版 `http.method` 已被新名称替代，落地时锁定 SDK 与语义约定版本，并通过查询/仪表盘回归字段改名；不要把原始 URL query、用户输入和密钥写入属性。

### 三、采样：在正确位置做决定

采样控制的是“记录/导出多少链路数据”。对高频正常请求可以采样，但**错误、慢请求、关键租户未必能在入口预知**，因此要区分头采样和尾采样：

| 策略 | 决策时间 | 优点 | 局限 |
|---|---|---|---|
| AlwaysOn / AlwaysOff | 根 Span 开始时 | 简单，便于小流量调试 | 高流量成本高或完全无数据 |
| TraceID ratio（概率） | 根 Span 开始时 | 用 TraceID 哈希可复现、开销低 | 不能保证覆盖所有错误/慢请求；比例是统计期望不是精确配额 |
| 限速/令牌桶 | 根 Span 开始时 | 控制吞吐上限 | 跨实例/跨入口的一致性要设计，可能漏掉重要 Trace |
| ParentBased | 子 Span 开始时 | 继承上游 sampled 决定，避免链路断裂 | 若上游没采到，下游单独开启会形成不完整 Trace |
| 尾采样 | Trace 结束后 | 可按错误、延迟、属性保留特定链路 | 需要缓存与等待窗口，资源/延迟成本高，超时后的 Span 可能缺失 |

**推荐默认**：根 Span 用 `ParentBased(TraceIDRatioBased(p))` 或按入口配额，下游继承父决定；具体环境先小比例采样并测量成本与可观测目标，再调整。不要在根 Span 已因采样位为 0 未记录时，在子服务重新以概率采样，否则会得到“只有下游半条链路”的假象。对于用户明确要求的全量审计、计费或事故取证，使用独立且可验证的日志/事件链路，不能依赖 1% 追踪采样。

尾采样通常在 OpenTelemetry Collector 的 tail sampling processor 中按策略组合完成，需要先缓存整条 Trace、等待迟到 Span 并设置决策等待时间。它适合“保留错误/慢请求、再随机保留一部分正常链路”，但要评估 Collector 内存、热点租户、路由一致性（同一 TraceID 始终到同一实例）和数据延迟；不要把尾采样当成日志落盘的替代品。无论使用哪种采样，都要监控采样后的 Trace 数、Span 丢弃数、collector dropped、exporter 队列溢出，而不是只看采样率配置。

### 四、导出、失败处理与性能边界

原稿的手写 `BatchExporter` 在持锁时同步调用下游 exporter，且没有队列上限、关闭流程和超时重试；生产实现应使用 SDK 的批处理处理器和 OTLP exporter，并明确以下边界：

1. **不阻塞业务**：`span.End()` 只做结束记录和入队；HTTP/gRPC 导出在后台批处理。队列满时通常丢弃遥测并计数，而不是让业务请求等待遥测后端。
2. **批量与超时**：批量大小、队列长度、调度延迟、单次导出超时和重试要有上限；批量太大可能拖高内存，太小增加网络与后端压力。导出失败可重试，但重试必须受截止时间和队列容量约束，不能让进程退出时无限等待。
3. **进程退出与强制 flush**：收到终止信号后停止接收新工作、完成请求处理，再用带超时的 `Shutdown` 导出最后一批；如果遥测后端不可用，记录丢弃而不是卡死整个发布。日志管道也要在 checkpoint 之后才认为已交付。
4. **多实例与时钟**：Span 的墙钟时间受 NTP/时钟漂移影响，排障时核心是父子和事件顺序、耗时及调用方记录；高精度延迟要结合指标直方图，而不是只比较跨主机时间戳。所有时间应以 UTC 传出，后端展示时再转换时区。
5. **属性基数与结果**：不要把原始 URL、完整 SQL、错误堆栈每帧、用户 ID 全塞进 Span 属性；用路由模板、状态码、依赖名等低基数维度。记录错误时 `RecordError` 并设置合适状态，但避免重复把同一个错误在每层包装成 N 个巨大属性。

### 五、验证方法与常见故障

- **传播单元测试**：用 `httptest` 构造带合法 `traceparent` 的请求，断言服务端 Span 继承 TraceID/父 SpanID、拥有新的 SpanID；root 无头部时生成新 TraceID。测试非法十六进制、全零 ID、过长 `tracestate`、版本不兼容时的降级行为，确保不会 panic 或信任任意客户端 ID 作为安全身份。
- **跨服务集成测试**：两个服务经 HTTP/gRPC/MQ 连通，断言同一 Trace 在同一后端可查询，客户端/服务端 Span 的父子关系和 SpanKind 正确；强制父采样位为 0 时下游不应自行把该链路重新标记为 sampled。测试复制/批量消息的 Links 和迟到 Span。
- **故障注入**：断开 Collector/后端，确认业务延迟不显著上升、导出队列有上限、丢弃和重试有指标；进程退出时验证最后一批数据的 flush 超时与退出时间；让时钟偏移，确认排障能使用耗时与事件顺序而不是只依赖墙钟。
- **成本与容量**：压测 Span 创建/结束、属性序列化和 OTLP 导出 CPU/内存；统计 Span 数与数据量，按服务/路由检查采样效果。对同样请求开/关 tracing 比较 P99 与分配，避免“为了可观测性把系统拖慢”却没有基线。

### 六、生产清单

- [ ] Trace/Span ID、父子关系、SpanKind、Links 与状态语义正确；根和子 Span 的采样决定一致。
- [ ] HTTP/gRPC/消息队列全部有 `ctx` 传播和出站注入；没有只覆盖入口、遗漏异步消费者的“半链路”。
- [ ] 使用官方 propagator、SDK 批处理/exporter 与带超时的 shutdown；导出失败有丢弃指标而非阻塞请求。
- [ ] 采样策略有业务目标（错误、慢请求、审计），尾采样有容量与迟到数据方案；没有把采样数据当完整审计。
- [ ] 属性低基数、PII 脱敏、时钟同步、日志/指标关联已验证；有可执行的传播/故障/性能测试。

相关阅读：[分布式日志系统设计](/posts/reading/note/quesiton/distributed-logging-system/)、[可观测性中的消息队列可靠性](/posts/reading/note/quesiton/message-queue-reliability/)。

### 参考

- [W3C Trace Context Recommendation](https://www.w3.org/TR/trace-context/)
- [OpenTelemetry：Traces 概念](https://opentelemetry.io/docs/concepts/signals/traces/)
- [OpenTelemetry Go：Instrumentation / Propagators](https://opentelemetry.io/docs/languages/go/instrumentation/)
- [OpenTelemetry：Sampling 概念](https://opentelemetry.io/docs/concepts/sampling/)
- [OpenTelemetry Collector：Tail Sampling Processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor)
- [OpenTelemetry：语义约定](https://opentelemetry.io/docs/concepts/semantic-conventions/)
- [Go `net/http` ResponseController](https://pkg.go.dev/net/http#ResponseController)
