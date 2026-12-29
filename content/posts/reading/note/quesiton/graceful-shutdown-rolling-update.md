---
title: "优雅上下线与平滑发布如何设计"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["平滑发布", "优雅关闭", "golang"]
---

## 问题

微服务发布新版本时，如何保证正在处理的请求不被中断？优雅关闭和平滑上线如何实现？K8s环境下如何配置探针和生命周期钩子？

## 回答

> 截至 2026-12 核对，以 Go 标准库 `net/http` 与 Kubernetes 官方文档的终止流程为准。优雅上下线能把“可主动避免的失败”降下来，但在网络断开、实例崩溃、超时预算不足时仍会失败；因此客户端超时、有限重试和幂等同样是发布可靠性的一部分。

服务上下线看似简单，但在生产环境中，一次不当的发布可能导致请求失败、数据丢失。核心顺序是：**先让入口不再把新流量发给旧实例，再等待已进入的请求和后台任务完成，最后退出进程**；新实例则要先完成初始化，确认依赖可用并通过就绪检查，再接收流量。

### 一、优雅关闭

优雅关闭的核心是“停止接收新工作，处理完已有工作再退出”。在 Go 中由 `http.Server.Shutdown` 完成监听器关闭、空闲连接关闭和在途 HTTP 请求等待；它不会等待被劫持的连接（WebSocket、`Hijack`），也不会替应用等待后台 goroutine。

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"log"
	"net/http"
	"os"
	"os/signal"
	"sync/atomic"
	"syscall"
	"time"
)

type App struct {
	srv    *http.Server
	ready  atomic.Bool
	drain  time.Duration // 本地无常驻负载均衡时可设为 0
	stopCh chan struct{}
}

func NewApp(addr string) *App {
	a := &App{
		srv:    &http.Server{Addr: addr, ReadHeaderTimeout: 5 * time.Second},
		drain:  0,
		stopCh: make(chan struct{}),
	}
	mux := http.NewServeMux()
	mux.HandleFunc("/healthz", func(w http.ResponseWriter, _ *http.Request) {
		w.WriteHeader(http.StatusOK)
		_, _ = w.Write([]byte("alive\n"))
	})
	mux.HandleFunc("/ready", func(w http.ResponseWriter, _ *http.Request) {
		if !a.ready.Load() {
			http.Error(w, "draining", http.StatusServiceUnavailable)
			return
		}
		_, _ = w.Write([]byte("ready\n"))
	})
	mux.HandleFunc("/work", func(w http.ResponseWriter, r *http.Request) {
		work := time.NewTimer(2 * time.Second)
		defer work.Stop()
		select {
		case <-work.C:
			_, _ = w.Write([]byte("done\n"))
		case <-r.Context().Done():
			http.Error(w, "client canceled", http.StatusRequestTimeout)
		case <-a.stopCh:
			http.Error(w, "server draining", http.StatusServiceUnavailable)
		}
	})
	a.srv.Handler = mux
	return a
}

func (a *App) Run() error {
	errCh := make(chan error, 1)
	go func() {
		err := a.srv.ListenAndServe()
		if errors.Is(err, http.ErrServerClosed) {
			err = nil
		}
		errCh <- err
	}()

	a.ready.Store(true)
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()

	select {
	case err := <-errCh:
		return fmt.Errorf("listen and serve: %w", err)
	case <-ctx.Done():
	}

	// 1. 从就绪端点摘除；等待负载均衡/服务发现观察到状态变化。
	a.ready.Store(false)
	if a.drain > 0 {
		t := time.NewTimer(a.drain)
		<-t.C
		t.Stop()
	}

	// 2. 关闭入口并等待在途请求；超时后强制关闭，保证进程有退出上限。
	shutdownCtx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
	defer cancel()
	err := a.srv.Shutdown(shutdownCtx)
	close(a.stopCh) // HTTP 排空后再通知后台任务停止；真实业务应传入应用级 context
	if err != nil {
		_ = a.srv.Close()
	}

	// 3. 等待 ListenAndServe goroutine 返回，再返回错误。
	serveErr := <-errCh
	if err != nil {
		return fmt.Errorf("graceful shutdown timed out: %w", err)
	}
	return serveErr
}

func main() {
	a := NewApp(":8080")
	if err := a.Run(); err != nil {
		log.Print(err)
		os.Exit(1)
	}
}
```

这段示例省略了数据库、消息队列和后台 worker，但它们遵循同一顺序：**先停新任务，再等在途任务，最后释放资源**。消费端必须在业务处理完成后才 ACK；后台任务需要自己的 `WaitGroup`/有上限的 worker 池，并在关闭超时后停止取新任务、取消可取消操作。业务处理必须尊重 `r.Context()`，数据库和 RPC 也要设置单次调用超时，否则 `Shutdown` 只能等到外层超时。

几个常见误区：

- 旧式的 `if draining { ... } else { active++ }` 中间存在检查与计数的竞态，关闭线程可能在计数增加前看到 0 并退出。优先使用标准库 `Shutdown`；若还要跟踪后台任务或连接，状态转移要放在同一把锁下，不能靠轮询一个近似计数。
- `Server.Shutdown` 不会关闭被劫持的连接，也不会等待它们；WebSocket 需要在 `RegisterOnShutdown` 或连接注册表中主动发送关闭帧并设置截止时间，见本站 [WebSocket 长连接设计](/posts/reading/note/quesiton/websocket-long-connection/)。
- `sync.WaitGroup.Wait` 不能与“可能在计数为 0 后发生的 `Add`”并发使用。必须先关闭接收新任务的入口，再等待；不要用 `WaitGroup` 直接做可重复放行的在线请求计数器。
- 不要用 `log.Fatal`/`os.Exit` 处理收到信号的正常关闭路径，它们不会执行 `defer`，也不会等待排空。

### 二、连接排空与负载均衡

“标记 draining 并返回 503”只适合作为应用侧保护，并不能替代负载均衡摘流。流量仍可能在三个地方停留：DNS/客户端缓存、反向代理的长连接、服务网格或 kube-proxy 的异步规则更新。常见组合是：

1. Pod 进入 `Terminating`，控制面从 EndpointSlice 中把该 Pod 标为不再承接新流量；这不是瞬时同步。
2. `preStop` 让容器先等待一小段时间，给 kube-proxy、Ingress、服务网格和客户端连接池观察变化的机会。
3. 进程收到 `SIGTERM` 后 readiness 返回 503、停止新工作，并在超时内排空在途请求。
4. 超过 `terminationGracePeriodSeconds` 后 kubelet 发出 `SIGKILL`；预停止时间和应用排空时间都包含在宽限预算内。

`preStop.sleep` 是**缓解竞态的经验手段**，不是“K8s 保证流量已摘除”的协议信号。更好的做法是让 Entrypoint/Service Mesh 做连接耗尽（connection draining），并在压测中按实际集群的传播延迟调参。不要在 `preStop` 中执行没有超时的长任务；宽限期从 Pod 开始终止时就计时，`preStop` 超时可能导致容器还没运行到 `SIGTERM` 就被强杀。若 `preStop` 到宽限期仍未完成，kubelet 会请求一个很短的额外宽限（截至核对文档为 2 秒），不能把它当作常规预算。

### 三、平滑上线

新实例启动后不能立即接收全量流量：它可能还在建连接池、加载缓存、预热 JIT/配置或等待数据库迁移完成。上线策略是**先启动并自检，后进入就绪集合，最后逐步放量**。

```go
func (a *App) Warmup(ctx context.Context) error {
	// 示意：真实依赖连接、缓存与鉴权配置在启动阶段完成。
	if err := waitDatabase(ctx); err != nil {
		return fmt.Errorf("database not ready: %w", err)
	}
	// 预热成功前 ready 保持 false；启动失败让进程退出，由编排器决定重启。
	a.ready.Store(true)
	return nil
}

func waitDatabase(ctx context.Context) error {
	select {
	case <-time.After(100 * time.Millisecond):
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}
```

预热期间的拒绝可以按请求类型分桶或按比例放量，但不要用随机拒绝掩盖“根本还没初始化完成”。更可控的是由就绪探针控制路由：所有实例通过探针才进入服务；灰度/金丝雀由网关按权重、Header 或用户分群导入。容器不要在一启动就对外监听一个“能连接但业务尚未初始化”的端口并让探针永远返回 200。

### 四、Kubernetes 探针与终止配置

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 3
  minReadySeconds: 10
  progressDeadlineSeconds: 600
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels: {app: app}
  template:
    metadata:
      labels: {app: app}
    spec:
      terminationGracePeriodSeconds: 30
      containers:
      - name: app
        image: APP_IMAGE
        ports:
        - name: http
          containerPort: 8080
        startupProbe:
          httpGet: {path: /healthz, port: http}
          periodSeconds: 1
          failureThreshold: 30
        readinessProbe:
          httpGet: {path: /ready, port: http}
          periodSeconds: 2
          timeoutSeconds: 1
          failureThreshold: 1
        livenessProbe:
          httpGet: {path: /healthz, port: http}
          periodSeconds: 10
          timeoutSeconds: 1
          failureThreshold: 3
        lifecycle:
          preStop:
            exec:
              command: ["/bin/sh", "-c", "sleep 5"]
```

**关键配置说明（截至 2026-12）：**

- `startupProbe`：给慢启动一个最长约 30 秒的窗口；成功后 liveness/readiness 才会继续按周期执行。它让 `initialDelaySeconds` 不再承担“猜启动时间”的职责。
- `readinessProbe`：只表示“现在可以接流量”。返回非 2xx/超时会从 Service 可用端点中移除，不应因临时依赖抖动轻易把整个 Pod 反复重启。容器终止时 `ready` 应尽快置为 false，并配合摘流延迟。
- `livenessProbe`：只判断进程是否需要被重启，应使用轻量、无外部依赖的 `/healthz`。把数据库故障写成 liveness 失败会制造级联重启，通常不能修复下游故障。
- `preStop` 的 `sleep 5`：延迟 5 秒再让运行时发送 `SIGTERM`，用于等待摘流传播，不是保证摘流完成的契约。示例中的应用 `Shutdown` 超时为 20 秒，5 + 20 + 约 5 秒缓冲不超过 30 秒宽限；实际应按压测结果设置，不能盲抄数字。
- `terminationGracePeriodSeconds` 包含 `preStop` 和进程排空时间；设置过短会在 Go 还在等待时发送 `SIGKILL`。应用退出码、OOM 与探针失败要能在事件/日志/指标中区分。
- 终止通知与端点更新是并发流程：kubelet 收到删除请求后开始终止，EndpointSlice/Service 路由更新由控制面异步推进。`preStop` 只是给这些异步过程时间，不是同步屏障。

### 五、发布策略

| 策略 | 原理 | 优点 | 主要代价与边界 |
|------|------|------|----------------|
| 滚动发布 | 用新模板逐步替换旧 Pod | 资源利用率高，K8s 原生 | 新旧版本在一段时间共存；要求协议/数据库向后兼容 |
| 蓝绿发布 | 同时准备两套环境，切换入口 | 切换与回滚快 | 约双倍资源；数据库迁移和长连接仍需额外兼容 |
| 金丝雀发布 | 少量实例或少量流量先验证 | 影响面小，可观察真实指标 | 需要流量控制、指标与自动判定；小流量可能发现不了低频故障 |
| 重建（Recreate） | 先停旧实例再建新实例 | 简单，避免版本混跑 | 有可用性空窗，不适合在线核心服务 |

Deployment 的滚动更新由 `maxSurge`/`maxUnavailable`、`minReadySeconds`、就绪探针和 `progressDeadlineSeconds` 共同控制：新 Pod 只有 Ready 并且持续 `minReadySeconds` 才计入可用副本，新版本迟迟不 Ready 会在超过进度期限后报告失败。`maxUnavailable: 0` 保证更新过程中可用副本数不下降，但会增加 surge 资源占用；副本数只有 1 时请重新评估可用性目标。PodDisruptionBudget（PDB）约束的是节点维护、驱逐等自愿中断，不替代 Deployment 的发布策略。

### 六、数据库、消息与发布兼容性

- **数据库迁移先扩展、后收缩**：先加可空列/新表/新索引，双写或回填，再上线读取新字段的版本，待旧版本全部下线后才删除旧字段。大表索引与回填要分批限速，避免把主库打满；迁移脚本需要有锁超时与可回滚方案。
- **消息协议向后兼容**：先让消费者兼容新旧字段，再让生产者写入新格式；避免同一个队列混入不兼容事件。消费端按业务键幂等，ACK 在业务完成后发送；否则滚动替换消费者会放大重复投递。
- **配置与特性开关独立于镜像**：配置回滚应比镜像回滚更快，但不能把不兼容的配置一次性推给所有实例。开关操作要有权限、审计、默认值与 kill switch，并设计“半开启”状态的兼容行为。
- **会话、缓存与长连接**：需要共享会话或粘性路由的方案要明确失效转移策略；WebSocket/SSE 发布时需要主动关闭或迁移，不能只依赖 HTTP 的优雅关闭。

### 七、验证清单

1. 本地启动服务，发送一个耗时数秒的 `/work` 请求，在请求尚未结束时向进程发送 `SIGTERM`；请求应正常完成，进程随后退出。若处理超过 shutdown 超时，应能观察到强制关闭且进程在规定时间内退出。
2. 用 `go test -race`、高并发慢请求和持续健康检查验证无数据竞争；向 WebSocket/长流式连接发送关闭信号，确认关闭帧、重连与幂等恢复。
3. 在 K8s 中执行 `kubectl rollout status deployment/app`，同时 `kubectl get pods -w` 与观察 EndpointSlice；持续压测时统计 5xx、超时、连接重置和 P99，不只看 Pod 是否 Ready。
4. 人为配置错误的探针路径、坏镜像和超时迁移，确认 rollout 会因 `progressDeadlineSeconds` 失败并可回滚到上一版本。注意部署失败不会自动回滚，需要明确的回滚步骤。
5. 终止时观察日志时间线：就绪置 false → 摘流等待 → 关闭监听 → 在途请求完成 → 资源释放/退出。应用若关闭后台 worker、停止消费或刷日志失败，要明确报错并纳入告警。

相关阅读：[Go 应用是否要放进 Docker 容器](/posts/reading/note/quesiton/go-docker/)、[消息队列可靠性](/posts/reading/note/quesiton/message-queue-reliability/)。

### 参考

- [Go `net/http.Server.Shutdown`](https://pkg.go.dev/net/http#Server.Shutdown)
- [Go `net/http.Server.RegisterOnShutdown`](https://pkg.go.dev/net/http#Server.RegisterOnShutdown)
- [Kubernetes：Termination of Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)
- [Kubernetes：Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Kubernetes：Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes：Disruptions / PodDisruptionBudget](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
