---
title: "API网关如何设计与实现"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["API网关", "微服务", "golang"]
---

## 问题

微服务架构中，API 网关常作为南北向流量入口，也用于内部东西向网关；它并非所有流量的必经点（服务网格中的 sidecar 也承担部分治理职责）。如何设计一个支持路由转发、负载均衡、限流熔断、认证鉴权的 API 网关？各中间件的执行顺序如何设计？

## 回答

API 网关承担路由、安全、流量控制等核心职责。本文代码用于说明数据面与控制面的关键部件，不是可直接上线的网关；截至 2026-12 核对的工程约束见第七节。

### 一、API网关的核心职责

```
客户端 → API网关 → 微服务A
              ↓     → 微服务B
         [路由匹配]  → 微服务C
         [认证鉴权]
         [限流熔断]
         [负载均衡]
         [日志监控]
         [协议转换]
```

### 二、中间件链设计

```go
package gateway

import (
	"net/http"
)

type Context struct {
	Request  *http.Request
	Writer   http.ResponseWriter
	Params   map[string]string
	Abort    bool
	Status   int
	Metadata map[string]interface{}
	next     Handler
}

type Middleware func(*Context) error

type MiddlewareChain struct {
	middlewares []Middleware
}

func NewMiddlewareChain(middlewares ...Middleware) *MiddlewareChain {
	return &MiddlewareChain{middlewares: middlewares}
}

func (c *MiddlewareChain) Then(final Handler) Handler {
	return func(ctx *Context) error {
		return c.execute(ctx, 0, final)
	}
}

func (c *MiddlewareChain) execute(ctx *Context, index int, final Handler) error {
	if ctx.Abort {
		return nil
	}

	if index >= len(c.middlewares) {
		return final(ctx)
	}

	ctx.next = func(nextCtx *Context) error {
		return c.execute(nextCtx, index+1, final)
	}
	return c.middlewares[index](ctx)
}

type Handler func(*Context) error

// Next 执行链中的下一个处理器。每个中间件在完成自身前置逻辑后必须调用它，
// 而不是直接 return nil，否则后续中间件和最终 Handler 都不会执行。
func (ctx *Context) Next() error {
	if ctx.Abort || ctx.next == nil {
		return nil
	}
	return ctx.next(ctx)
}
```

### 三、路由引擎

```go
package gateway

import (
	"strings"
	"sync"
)

type Route struct {
	Method      string
	Path        string
	Handler     Handler
	Middlewares []Middleware
}

type Router struct {
	mu     sync.RWMutex
	routes []*Route
	trees  map[string]*node
}

type node struct {
	path     string
	children map[string]*node
	handler  Handler
	isWild   bool
}

func NewRouter() *Router {
	return &Router{
		trees: make(map[string]*node),
	}
}

func (r *Router) AddRoute(method, path string, handler Handler, middlewares ...Middleware) {
	r.mu.Lock()
	defer r.mu.Unlock()

	route := &Route{
		Method:      method,
		Path:        path,
		Handler:     handler,
		Middlewares: middlewares,
	}
	r.routes = append(r.routes, route)

	if r.trees[method] == nil {
		r.trees[method] = &node{children: make(map[string]*node)}
	}

	segments := splitPath(path)
	current := r.trees[method]

	for _, seg := range segments {
		isWild := strings.HasPrefix(seg, ":")
		child, ok := current.children[seg]
		if !ok {
			if isWild {
				for key := range current.children {
					if strings.HasPrefix(key, ":") && key != seg {
						// 同层存在两个参数名不同的通配路由会产生歧义；/
						// 返回错误更适合生产代码，这里用 panic 暴露配置错误。
						panic("conflicting wildcard routes: " + key + " and " + seg)
					}
				}
			}
			child = &node{
				path:     seg,
				children: make(map[string]*node),
				isWild:   isWild,
			}
			current.children[seg] = child
		}
		current = child
	}

	current.handler = handler
}

func (r *Router) Match(method, path string) (Handler, map[string]string, bool) {
	r.mu.RLock()
	defer r.mu.RUnlock()

	root, ok := r.trees[method]
	if !ok {
		return nil, nil, false
	}

	segments := splitPath(path)
	params := make(map[string]string)
	current := root

	for _, seg := range segments {
		if child, ok := current.children[seg]; ok {
			current = child
		} else {
			found := false
			for key, child := range current.children {
				if child.isWild {
					params[strings.TrimPrefix(key, ":")] = seg
					current = child
					found = true
					break
				}
			}
			if !found {
				return nil, nil, false
			}
		}
	}

	if current.handler != nil {
		return current.handler, params, true
	}
	return nil, nil, false
}

func splitPath(path string) []string {
	path = strings.Trim(path, "/")
	if path == "" {
		return nil
	}
	return strings.Split(path, "/")
}
```

### 四、核心中间件实现

#### 认证鉴权

```go
func AuthMiddleware(secret string) Middleware {
	return func(ctx *Context) error {
		token := ctx.Request.Header.Get("Authorization")
	if token == "" {
			ctx.Abort = true
			ctx.Status = http.StatusUnauthorized
			ctx.Writer.WriteHeader(http.StatusUnauthorized)
			ctx.Writer.Write([]byte(`{"error":"missing authorization token"}`))
			return nil
	}

	scheme, token, ok := strings.Cut(token, " ")
	if !ok || !strings.EqualFold(scheme, "Bearer") || token == "" {
		writeJSONError(ctx.Writer, http.StatusUnauthorized, "invalid authorization header")
		ctx.Abort = true
		return nil
	}
	claims, err := validateJWT(token, secret)
	if err != nil {
		writeJSONError(ctx.Writer, http.StatusUnauthorized, "invalid token")
		ctx.Abort = true
		return nil
	}

	ctx.Metadata["user"] = claims
	return ctx.Next()
}
}
```

#### 限流

```go
func RateLimitMiddleware(limiter RateLimiter) Middleware {
	return func(ctx *Context) error {
		key := getClientIP(ctx.Request)
		if !limiter.Allow(key) {
			ctx.Writer.Header().Set("Retry-After", "1")
			writeJSONError(ctx.Writer, http.StatusTooManyRequests, "rate limit exceeded")
			ctx.Abort = true
			return nil
		}
		return ctx.Next()
	}
}
```

#### 请求日志

```go
func LoggingMiddleware(logger Logger) Middleware {
	return func(ctx *Context) error {
		start := time.Now()

		err := ctx.Next()

		duration := time.Since(start)
		// 示意：这里只能看到中间件自己写入 ctx.Status 的错误。真实网关需用
		// 保持 Flusher/Hijacker 等接口的 ResponseWriter 包装器记录上游实际状态码。
		if ctx.Status == 0 && err == nil {
			ctx.Status = http.StatusOK
		}
		logger.Info("request",
			"method", ctx.Request.Method,
			"path", ctx.Request.URL.Path,
			"status", ctx.Status,
			"duration", duration.String(),
			"ip", getClientIP(ctx.Request),
		)

		return err
	}
}
```

#### 熔断

```go
func CircuitBreakerMiddleware(cb *CircuitBreaker) Middleware {
	return func(ctx *Context) error {
		if cb.State() == StateOpen {
			writeJSONError(ctx.Writer, http.StatusServiceUnavailable, "service unavailable")
			ctx.Abort = true
			return nil
		}
		// 这里只演示“拒绝”；真正记录结果必须放在拿到上游响应之后，
		// 且只把超时、连接失败和约定范围内的 5xx 计入故障。
		return ctx.Next()
	}
}
```

### 五、反向代理与负载均衡

```go
package gateway

import (
	"net/http"
	"net/http/httputil"
	"net/url"
	"sync"
	"sync/atomic"
	"time"
)

type LoadBalancer interface {
	Next() *url.URL
}

type RoundRobinLB struct {
	endpoints []*url.URL
	current   uint64
}

func NewRoundRobinLB(endpoints []string) (*RoundRobinLB, error) {
	urls := make([]*url.URL, len(endpoints))
	for i, ep := range endpoints {
		u, err := url.Parse(ep)
		if err != nil {
			return nil, err
		}
		urls[i] = u
	}
	return &RoundRobinLB{endpoints: urls}, nil
}

func (lb *RoundRobinLB) Next() *url.URL {
	n := atomic.AddUint64(&lb.current, 1)
	return lb.endpoints[(n-1)%uint64(len(lb.endpoints))]
}

type ProxyHandler struct {
	lb        LoadBalancer
	mu        sync.RWMutex
	proxies   map[string]*httputil.ReverseProxy
	transport http.RoundTripper
}

func NewProxyHandler(lb LoadBalancer) *ProxyHandler {
	return &ProxyHandler{
		lb:      lb,
		proxies: make(map[string]*httputil.ReverseProxy),
		transport: &http.Transport{
			Proxy:                 http.ProxyFromEnvironment,
			MaxIdleConns:          1000,
			MaxIdleConnsPerHost:   100,
			IdleConnTimeout:       90 * time.Second,
			TLSHandshakeTimeout:   2 * time.Second,
			ResponseHeaderTimeout: 5 * time.Second,
			ExpectContinueTimeout: time.Second,
		},
	}
}

func (p *ProxyHandler) proxyFor(target *url.URL) *httputil.ReverseProxy {
	key := target.String() // 同一主机可能挂多个 base path，不能只用 scheme+host 做缓存键
	p.mu.RLock()
	proxy := p.proxies[key]
	p.mu.RUnlock()
	if proxy != nil {
		return proxy
	}

	p.mu.Lock()
	defer p.mu.Unlock()
	if proxy = p.proxies[key]; proxy != nil {
		return proxy
	}
	proxy = &httputil.ReverseProxy{
		Transport: p.transport,
		Rewrite: func(pr *httputil.ProxyRequest) {
			pr.SetURL(target)
			pr.Out.Host = pr.In.Host
			// Rewrite 会先删除入站请求里的 X-Forwarded-*，避免客户端伪造；
			// 若前面还有可信代理，应由可信边界继续追加而非覆盖。
			pr.SetXForwarded()
		},
		ErrorHandler: func(w http.ResponseWriter, r *http.Request, err error) {
			writeJSONError(w, http.StatusBadGateway, "upstream unavailable")
		},
	}
	p.proxies[key] = proxy
	return proxy
}

func (p *ProxyHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	p.proxyFor(p.lb.Next()).ServeHTTP(w, r)
}

func writeJSONError(w http.ResponseWriter, status int, message string) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	_, _ = w.Write([]byte(`{"error":"` + message + `"}`))
}
```

### 六、网关架构总结

```
访问日志 → 请求 ID/可信代理恢复真实 IP → 路由匹配 → CORS（预检直接响应）→ 认证 → 授权 → 租户/路由限流 → 并发与可用性保护 → 负载均衡 → 反向代理
```

没有一套顺序适用于所有网关，但约束是确定的：

1. 访问日志、请求 ID、指标和链路追踪放在最外层，才能覆盖被认证、限流拒绝的请求。
2. 路由匹配用来取得认证策略、租户和上游集群，不等于已经向上游转发；不要在路由前无条件限流所有路径。
3. CORS 预检不携带业务凭据，应先于认证返回；普通跨域请求仍需要认证和授权。认证回答“是谁”，授权回答“能否操作此路由/资源”，不能混为一步。
4. 已认证租户的配额应按稳定主体计数；把用户名、租户或 API Key 直接作为指标标签会放大基数。按 IP 限流只适用于登录前等场景，且必须只信任明确配置的代理链。
5. 认证失败返回 401，已认证但无权限返回 403，配额耗尽返回 429 并给出 `Retry-After`，整体过载或熔断时返回 503。错误响应不能泄露令牌或内部拓扑。
6. 上游调用设置连接、TLS 握手、响应头、空闲超时和请求总超时；重试仅用于明确可重试的幂等请求，并有次数和预算上限。重试放大应纳入容量模型。

### 七、截至 2026-12 核对：网关不能只靠中间件堆叠

**协议与代理实现。** Go 的 `NewSingleHostReverseProxy` 为兼容仍使用已弃用的 `Director`，并保留客户端传入的 `X-Forwarded-*`；官方文档建议直接构造 `ReverseProxy`、使用 `Rewrite` 和 `SetXForwarded`，并明确 `SetURL` 的路径拼接和 Host 重写语义。代理对象与 `Transport` 应复用，不能每个请求都新建，否则连接池、TLS 会话和熔断状态无法复用。上游返回 `Upgrade`/流式响应、HTTP/2 和 goaway 时应按流式路径处理，不能靠无限缓冲“凑完整响应”。（Go 的 `net/http/httputil` 文档；HTTP 语义见 RFC 9110、RFC 9112、RFC 9113。）

**“熔断”在网关里的两类机制。** Envoy 的 circuit breaking 是每集群的资源上限：最大连接、挂起请求、活动请求、活动重试和连接池数，超限快速失败；它不是“错误率达到 50% 自动打开”的状态机。按实例摘除异常端点由 outlier detection 完成，错误率触发关断可由应用态熔断器或自适应限流完成。Gateway/Envoy 还会用重试预算限制重试风暴。设计文档不能把三者写成一个开关。

**容量与排队。** 用 Little 定律估算并发：若入口 QPS 为 3,000、上游平均处理 150ms，则约 450 个在途请求；留 30% 余量约需 585 个槽位或连接/流。QPS 限流挡不住慢请求，因为 100 RPS × 30 秒就能占住 3,000 个在途请求。需要同时限制并发数、排队长度和队列等待时间，队列应短且有界；CPU 已饱和时继续加并发只会抬高尾延迟。HTTP/1.1 keep-alive 连接数还受 `MaxIdleConnsPerHost`、上游 `maxConnections` 约束，HTTP/2 则看 `maxConcurrentStreams`。

**认证与边界。** 示例中的 `validateJWT` 必须校验签名算法白名单、`iss`、`aud`、`exp`/`nbf` 和可接受时钟偏差，并从受信任的 JWKS 按 `kid` 选择密钥；拒绝 `alg=none` 和未预期算法。网关于是只做签名验证，还是做令牌交换、mTLS、短期凭证，要以系统边界为准。不要在访问日志中记录 `Authorization`、Cookie 和完整查询串；在代理层限制请求头、请求体大小，并按上游能力设置超时。

**必须覆盖的失败场景。**

- 下游整体变慢：连接池耗尽、队列增长、重试风暴；需要超时、并发舱壁、快速失败和降级。
- 单个实例坏：健康检查和异常点摘除；不能只因一次 5xx 把整个集群打开，也不能把 4xx 业务拒绝计入故障率。
- 控制面/配置下发不可用：已加载配置继续工作，旧版本快照可回滚；数据面不要每次请求都查配置中心。
- 大响应/长连接：流式转发、背压、空闲超时和连接排空；滚动升级时停止新流量但允许在途请求完成。
- 安全边界：外部请求可伪造 `X-Forwarded-For`、`Forwarded`、Host 和 hop-by-hop 头；只有可信代理才能追加，网关重写 Host/SNI 的策略要写清楚。

**最小验证清单。**

1. 用 `httptest` 覆盖无令牌、错误算法、伪造 XFF、过大请求体、跨域预检，以及中间件拒绝后最终 Handler 不被调用。
2. 对 1 个正常实例、1 个超时实例、1 个返回 5xx 的实例注入故障，确认负载均衡、超时、熔断和恢复符合预期；开启过期结果场景的并发测试。
3. 用固定 QPS/冷启动、突刺和慢客户端做压测，记录 p50/p95/p99、在途请求、排队时间、重试率、上游连接数，而不是只看平均 QPS。
4. 关掉配置中心、注册中心和指标后端，确认数据面仍按最后已知配置转发；回滚一次配置和一次灰度发布。

来源：[Go net/http/httputil](https://pkg.go.dev/net/http/httputil#ReverseProxy)、[Envoy circuit breaking](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking)、[Nginx limit_req](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)、[RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)。

### 八、总结

API网关是微服务的统一入口，核心设计要点：

1. **中间件链**：可插拔、可排序的中间件架构
2. **路由引擎**：高性能的路径匹配，支持路径参数
3. **负载均衡**：多种策略（轮询、加权、一致性哈希）
4. **安全防护**：认证、限流、熔断多层保护
5. **可观测性**：请求日志、指标采集、链路追踪

**行业实践**：Kong、Nginx、APISIX、Envoy、Traefik

## 相关阅读

- [缓存穿透、击穿与雪崩](/posts/reading/note/quesiton/cache-penetration-breakdown-avalanche/)
- [高可用架构中的熔断器](/posts/reading/note/quesiton/circuit-breaker-design/)
- [高并发下的限流算法](/posts/reading/note/quesiton/rate-limiting-algorithms/)
- [服务注册与发现机制](/posts/reading/note/quesiton/service-registry-discovery/)
