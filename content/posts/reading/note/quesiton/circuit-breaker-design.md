---
title: "高可用架构中的熔断器如何设计"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["熔断器", "高可用", "golang"]
---

## 问题

在微服务架构中，下游服务故障可能导致上游服务线程池耗尽、级联失败，最终造成整个系统雪崩。熔断器如何防止故障扩散？三种熔断状态（Closed/Open/Half-Open）如何转换？如何用Go实现一个生产级的熔断器？

## 回答

熔断器是微服务容错的核心组件，灵感来源于电路中的保险丝——当电流过载时自动断开，防止设备烧毁。在软件系统中，当下游服务异常率超过阈值时，熔断器自动"断开"，快速失败而非等待超时，从而保护上游服务不被拖垮。

### 一、为什么需要熔断器

**没有熔断器的级联失败**：

```
服务A → 服务B → 服务C（故障，响应时间从50ms变为30s）
         ↑
    线程池被C的慢请求占满
    新请求排队等待
    A的线程池也被占满
    整个调用链崩溃
```

**有熔断器的保护**：

```
服务A → 服务B → [熔断器] → 服务C（故障）
                      ↓
                   快速失败（5ms）
                   不占用线程资源
                   A和B正常运行
```

### 二、熔断器的三种状态

```
         成功率正常                错误率超阈值
  ┌──────────────────┐      ┌──────────────────┐
  │                  │      │                  │
  │    Closed        │─────→│    Open          │
  │  (正常通过)       │      │  (快速失败)       │
  │                  │      │                  │
  └──────────────────┘      └───────┬──────────┘
         ↑                          │
         │     探测成功              │ 超时后
         │                          ↓
         │              ┌──────────────────┐
         └──────────────│  Half-Open       │
                        │  (放行少量请求)    │
                        └──────────────────┘
                               │ 探测失败
                               ↓
                          回到Open状态
```

- **Closed（关闭）**：正常状态，请求正常通过，统计成功/失败率
- **Open（打开）**：熔断状态，所有请求快速失败，不调用下游服务
- **Half-Open（半开）**：探测状态，放行少量请求测试下游是否恢复

### 三、熔断器核心指标

1. **错误率阈值**：触发熔断的错误百分比（如50%）
2. **最小请求数**：统计窗口内的最小请求数，避免样本不足误判（如20个）
3. **统计窗口**：统计错误率的时间窗口（如10秒）
4. **熔断持续时间**：Open状态持续多久后进入Half-Open（如30秒）
5. **半开探测数**：Half-Open状态放行的请求数（如5个）

### 四、Go语言实现

#### 4.1 基于错误率的熔断器

```go
package circuitbreaker

import (
	"errors"
	"sync"
	"time"
)

var ErrCircuitOpen = errors.New("circuit breaker is open")

type State int

const (
	StateClosed    State = iota
	StateOpen
	StateHalfOpen
)

type Counts struct {
	Requests       int64
	TotalFailures  int64
	TotalSuccesses int64
	ConsecutiveFailures  int64
	ConsecutiveSuccesses int64
}

func (c *Counts) clear() {
	*c = Counts{}
}

func (c *Counts) onFailure() {
	c.TotalFailures++
	c.ConsecutiveFailures++
	c.ConsecutiveSuccesses = 0
}

func (c *Counts) onSuccess() {
	c.TotalSuccesses++
	c.ConsecutiveSuccesses++
	c.ConsecutiveFailures = 0
}

type Settings struct {
	Name          string
	MaxRequests   uint32
	Interval      time.Duration
	Timeout       time.Duration
	FailureRatio  float64
	ReadyToTrip   func(counts Counts) bool
	OnStateChange func(name string, from State, to State)
}

type CircuitBreaker struct {
	name          string
	maxRequests   uint32
	interval      time.Duration
	timeout       time.Duration
	readyToTrip   func(counts Counts) bool
	onStateChange func(name string, from State, to State)

	mu      sync.Mutex
	state   State
	counts  Counts
	expiry  time.Time
	generation uint64
}

func New(st Settings) *CircuitBreaker {
	now := time.Now()
	cb := &CircuitBreaker{
		name:          st.Name,
		maxRequests:   st.MaxRequests,
		interval:      st.Interval,
		timeout:       st.Timeout,
		readyToTrip:   st.ReadyToTrip,
		onStateChange: st.OnStateChange,
		state:         StateClosed,
		generation:    1,
	}

	if cb.maxRequests == 0 {
		cb.maxRequests = 5
	}
	if cb.interval == 0 {
		cb.interval = 10 * time.Second
	}
	if cb.timeout == 0 {
		cb.timeout = 30 * time.Second
	}
	if cb.readyToTrip == nil {
		cb.readyToTrip = defaultReadyToTrip(st.FailureRatio)
	}

	cb.expiry = now.Add(cb.interval)
	return cb
}

func defaultReadyToTrip(ratio float64) func(counts Counts) bool {
	if ratio <= 0 {
		ratio = 0.6
	}
	return func(counts Counts) bool {
		completed := counts.TotalFailures + counts.TotalSuccesses
		if completed < 20 {
			return false
		}
		failureRatio := float64(counts.TotalFailures) / float64(completed)
		return failureRatio >= ratio
	}
}

func (cb *CircuitBreaker) Execute(fn func() error) error {
	generation, err := cb.beforeRequest()
	if err != nil {
		return err
	}

	defer func() {
		if r := recover(); r != nil {
			cb.afterRequest(generation, false)
			panic(r)
		}
	}()

	err = fn()
	cb.afterRequest(generation, err == nil)
	return err
}

func (cb *CircuitBreaker) beforeRequest() (uint64, error) {
	cb.mu.Lock()
	defer cb.mu.Unlock()

	now := time.Now()
	state, generation := cb.currentState(now)

	if state == StateOpen {
		return generation, ErrCircuitOpen
	}

	if state == StateHalfOpen && cb.counts.Requests >= int64(cb.maxRequests) {
		return generation, ErrCircuitOpen
	}

	cb.counts.Requests++
	return generation, nil
}

func (cb *CircuitBreaker) afterRequest(beforeGeneration uint64, success bool) {
	cb.mu.Lock()
	defer cb.mu.Unlock()

	now := time.Now()
	state, generation := cb.currentState(now)

	if generation != beforeGeneration {
		return
	}

	if success {
		cb.onSuccess(state)
	} else {
		cb.onFailure(state)
	}
}

func (cb *CircuitBreaker) onSuccess(state State) {
	cb.counts.onSuccess()

	switch state {
	case StateClosed:
	case StateHalfOpen:
		if cb.counts.ConsecutiveSuccesses >= int64(cb.maxRequests) {
			cb.setState(StateClosed, time.Now())
		}
	}
}

func (cb *CircuitBreaker) onFailure(state State) {
	cb.counts.onFailure()

	switch state {
	case StateClosed:
		if cb.readyToTrip(cb.counts) {
			cb.setState(StateOpen, time.Now())
		}
	case StateHalfOpen:
		cb.setState(StateOpen, time.Now())
	}
}

func (cb *CircuitBreaker) currentState(now time.Time) (State, uint64) {
	switch cb.state {
	case StateClosed:
		if !cb.expiry.IsZero() && cb.expiry.Before(now) {
			cb.counts.clear()
			cb.generation++
			cb.expiry = now.Add(cb.interval)
		}
	case StateOpen:
		if cb.expiry.Before(now) {
			cb.setState(StateHalfOpen, now)
		}
	}
	return cb.state, cb.generation
}

func (cb *CircuitBreaker) setState(state State, now time.Time) {
	if cb.state == state {
		return
	}

	prev := cb.state
	cb.state = state
	cb.generation++
	cb.counts.clear()

	switch state {
	case StateClosed:
		cb.expiry = now.Add(cb.interval)
	case StateOpen:
		cb.expiry = now.Add(cb.timeout)
	case StateHalfOpen:
		cb.expiry = time.Time{}
	}

	if cb.onStateChange != nil {
		cb.onStateChange(cb.name, prev, state)
	}
}

func (cb *CircuitBreaker) State() State {
	cb.mu.Lock()
	defer cb.mu.Unlock()

	now := time.Now()
	state, _ := cb.currentState(now)
	return state
}
```

#### 4.2 使用示例

```go
package main

import (
	"errors"
	"fmt"
	"log"
	"time"

	"your_project/circuitbreaker"
)

func main() {
	cb := circuitbreaker.New(circuitbreaker.Settings{
		Name:         "user-service",
		MaxRequests:  3,
		Interval:     10 * time.Second,
		Timeout:      30 * time.Second,
		FailureRatio: 0.6,
		OnStateChange: func(name string, from circuitbreaker.State, to circuitbreaker.State) {
			log.Printf("CircuitBreaker %s: %v → %v", name, from, to)
		},
	})

	for i := 0; i < 100; i++ {
		err := cb.Execute(func() error {
			return callUserService()
		})

		if err != nil {
			if errors.Is(err, circuitbreaker.ErrCircuitOpen) {
				fmt.Printf("Request %d: Circuit open, fast fail\n", i)
				time.Sleep(1 * time.Second)
				continue
			}
			fmt.Printf("Request %d: Service error: %v\n", i, err)
		} else {
			fmt.Printf("Request %d: Success\n", i)
		}

		time.Sleep(100 * time.Millisecond)
	}
}

func callUserService() error {
	return fmt.Errorf("service unavailable")
}
```

### 五、熔断器与降级策略的配合

熔断器打开后，需要有降级策略来处理被拒绝的请求：

```go
type ResilientService struct {
	cb       *CircuitBreaker
	fallback func() (interface{}, error)
}

func NewResilientService(cb *CircuitBreaker, fallback func() (interface{}, error)) *ResilientService {
	return &ResilientService{
		cb:       cb,
		fallback: fallback,
	}
}

func (s *ResilientService) Call(fn func() (interface{}, error)) (interface{}, error) {
	var result interface{}
	err := s.cb.Execute(func() error {
		var err error
		result, err = fn()
		if err != nil {
			return err
		}
		return nil
	})

	if err != nil {
		if errors.Is(err, ErrCircuitOpen) && s.fallback != nil {
			return s.fallback()
		}
		return nil, err
	}

	return result, nil
}
```

**常见降级策略**：

| 策略 | 实现 | 适用场景 |
|------|------|----------|
| 返回默认值 | 返回静态数据 | 推荐系统、配置服务 |
| 返回缓存 | 从本地缓存读取 | 商品详情、用户信息 |
| 返回精简数据 | 返回核心字段 | 列表页、搜索结果 |
| 排队重试 | 放入延迟队列 | 订单创建、支付 |
| 直接报错 | 返回错误信息 | 核心链路、写操作 |

### 六、熔断器在微服务架构中的位置

```
客户端 → API网关 → [熔断器A] → 服务A → [熔断器B] → 服务B → [熔断器C] → 服务C
                   (网关级)          (服务级)          (服务级)
```

**多级熔断**：
1. **网关级熔断**：基于IP、租户、API的粗粒度熔断
2. **服务级熔断**：基于下游服务实例的细粒度熔断
3. **实例级熔断**：基于单个实例的健康状态熔断

### 七、熔断器与限流器的区别

| 维度 | 熔断器 | 限流器 |
|------|--------|--------|
| 目的 | 防止故障扩散 | 防止过载 |
| 触发条件 | 下游错误率超阈值 | 请求量超阈值 |
| 状态 | 有状态（Closed/Open/HalfOpen） | 有状态（计数器、时间戳、令牌桶或队列） |
| 作用方向 | 保护调用方及共享下游，切断故障链路 | 保护被限流资源及下游容量 |
| 恢复方式 | 超时后 Half-Open 探测，成功再 Closed | 窗口滑动/令牌补充/队列排空后恢复 |

**最佳实践**：熔断器 + 限流器配合使用。限流器在入口处控制流量，熔断器在调用链中防止故障扩散。

### 八、行业实践

- **Netflix Hystrix**：Java生态最著名的熔断器，已停止维护
- **Resilience4j**：Hystrix的替代品，轻量级函数式设计
- **Sentinel**：阿里开源，支持熔断+限流+系统保护
- **GoBreaker**：Sony 开源的 Go 熔断器库，v2 增加了滚动窗口、错误分类、排除项以及可选共享存储
- **Istio**：Service Mesh层面支持熔断，无需修改代码

### 九、截至 2026-12 核对：慢调用、重试与多实例边界

**状态机只是外壳，错误分类决定它是否有效。** 上游超时、连接拒绝、TLS 失败、可重试的 5xx 通常算“依赖不可用”；参数校验失败、资源不存在、调用方主动取消通常不应计入熔断失败率，否则攻击者或用户误操作就能放大成“熔断”。但“调用方取消”也要分清主动取消与网关 Deadline 到期后的被动取消。GoBreaker v2 的 `IsSuccessful` / `IsExcluded` 正是为此存在；没有分类器时，默认非 nil error 都算失败会误伤。超时未返回既算失败又要及时结束探测，避免 Half-Open 被一个悬挂请求卡住。

**慢调用需要单独看。** 只看错误率会漏掉“全部 200 OK 但延迟从 50ms 涨到 5s”的情况；只看平均延迟又会被长尾掩盖。生产设计至少同时记录：请求数、失败数、超时数、延迟分位（p95/p99）、在途数、排队时长。常见策略是“滚动窗口内慢调用比例超阈值”或“并发/排队达到容量上限”触发保护，但慢调用可能只是调用方自己的超时预算设置不当，阈值必须按接口 SLO、窗口和最小样本数标定。示例中的固定窗口/单进程状态适合讲清状态转移；多实例各自统计，天然存在窗口和探测时刻不一致，阈值附近会抖动。

**多实例不要共享一把“全局熔断开关”。** 推荐按“下游集群 × 操作/路由”建本地熔断器，必要时再按实例做异常点摘除。整套服务共享一个错误率会在单个坏实例时过度摘除，单实例粒度又会在客户端之间不一致；最终保护应该由**有限重试 + 每个实例的并发上限 + 熔断/异常点摘除 + 负载均衡避开坏点**共同完成。重试本身会放大流量：一次故障若被每个上游重试 3 次，故障下游看到 4 倍流量，因此重试要限制次数、仅幂等操作、加随机退避和全局重试预算。

**Envoy/Istio 中的同名概念要拆开写。** Envoy 的 circuit breaking 是最大连接、最大挂起请求、最大活动请求、最大活动重试等资源上限，每个 Envoy 进程独立执行、并非全局协调；达到上限返回快速失败。按端点连续失败摘除是 outlier detection；按错误率打开再半开探测则是应用库或本地熔断器常见状态机。GoBreaker v2 的 `Settings.Timeout<=0` 为 60 秒、`MaxRequests==0` 时半开只放行 1 个；它的 `Interval<=0` 不清理 Closed 计数，而 `BucketPeriod` 可启用滚动窗口。不要把不同实现的默认值互相套用。

**半开恢复的边界。** Half-Open 同时放行 `MaxRequests` 个请求并不保证它们会成功：应同时以单次调用超时/取消封顶，并为探测结果用 generation 或等价版本号防止“旧请求晚到，把新状态算错”。上面的示例已在状态切换和 Closed 窗口重置时递增 generation；否则迟到的旧结果会污染新窗口。状态切换回调在持锁区内执行，回调里不能再调用熔断器的 `State()`/`Execute()`，否则会自锁；应把通知、日志和指标更新投递到独立队列。生产代码中建议注入可替换时钟，用伪时钟单测“第 20 个失败打开、超时进入半开、第一个失败立即重开、旧代结果被忽略、并发只放行允许的探测数”。

**容量与基线示例。** 若某接口正常峰值 200 QPS，10 秒窗口约有 2,000 个样本；最小样本 20 只能避免冷启动误判。15% 的错误率阈值在 100 个请求里可能仅因 15 个失败就打开，需与 SLO 和统计置信度一起定。半开放 3 个请求时，如果其中 2 个遇到偶发超时，会再次打开 30 秒；对低 QPS 或延迟抖动大的依赖，可改用“连续失败 + 最小样本”，延长探测间隔，并保留手动复位/灰度放量手段。熔断打开期间应记录被拒绝的请求数，而不是让错误率指标看起来恢复正常。

**验证清单。**

1. 注入真实连接超时和 5xx，核对阈值、半开探测、恢复时刻和上游 QPS 曲线；同时注入 4xx 与主动取消，确认不会误触发。
2. 用 `-race` 并发调用并覆盖 panic、调用超时、状态切换回调、同步 `State()`；确保迟到结果不会回到当前代际。
3. 在目标流量模型下校准确认：故障期间上游并发是否被压住、重试预算是否耗尽、是否还保留足够探测流量。不要只看熔断器单测通过。
4. 监控 `state`、`open_count`、`rejected_total`、`failure_ratio`、`slow_ratio`、`half_open_success/failure`、`in_flight`，并把打开/关闭事件接到告警与变更记录。

来源：[sony/gobreaker v2 文档](https://pkg.go.dev/github.com/sony/gobreaker/v2)、[Envoy circuit breaking](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking)、[Envoy outlier detection](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/outlier)、[Resilience4j CircuitBreaker 文档](https://resilience4j.readme.io/docs/circuitbreaker)。

### 十、总结

熔断器是微服务高可用架构的必备组件，核心价值在于：

1. **快速失败**：避免线程资源被慢请求耗尽
2. **自动恢复**：Half-Open机制自动探测下游恢复
3. **防止雪崩**：故障隔离在单个服务内，不向上传播

**关键设计原则**：
- 熔断阈值要合理，避免误触发（最小请求数 + 错误率双条件）
- 熔断恢复要渐进，Half-Open逐步放行
- 降级策略要业务相关，不同接口不同降级方案
- 监控告警要完善，熔断触发时及时通知

## 相关阅读

- [高并发下的限流算法](/posts/reading/note/quesiton/rate-limiting-algorithms/)
- [API 网关如何设计](/posts/reading/note/quesiton/api-gateway-design/)
- [缓存穿透、击穿与雪崩](/posts/reading/note/quesiton/cache-penetration-breakdown-avalanche/)
