---
title: "服务注册与发现机制如何设计"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["服务注册", "服务发现", "golang"]
---

## 问题

微服务架构中，服务实例动态变化，调用方如何知道目标服务的地址？服务注册与发现的核心原理是什么？基于 etcd 和 Consul 的方案各有什么优劣？如何实现健康检查和故障自动摘除？

## 回答

服务发现把“实例集合及其健康/就绪状态”从调用方配置中拆出来，交给控制面维护、数据面消费。它不是只存一张 IP 列表：必须说明谁能注册、实例失效后多久摘除、调用方断线后用什么状态继续转发、如何防止把已停止或未就绪的实例重新放回流量。截至 2026-12 的产品与协议核对见第五节。

### 一、先区分注册、发现、健康与就绪

```
注册：实例向注册中心声明身份、地址、元数据，并持续证明自己仍拥有该注册
发现：调用方/负载均衡器取得某个服务的实例快照，并订阅后续变化
存活：进程/会话是否还能与注册中心保持租约或心跳
就绪：实例此刻是否应该接收新流量（数据库已连接、依赖可用、预热完成）
摘除：不再把新流量发给该实例；数据面仍需排空已有连接/请求
```

“心跳正常”不等于“可以接流量”。一个进程可能还活着，但数据库连接尚未建立或正在优雅下线；一个实例也可能已经失去注册中心租约，却仍在运行并处理旧连接。至少应有独立的 readiness 状态；注册中心负责存活/成员关系，服务/负载均衡器结合就绪状态、主动探测和被动失败统计做摘除。

### 二、客户端发现与服务端发现

| 模式 | 工作原理 | 优点 | 成本与边界 |
|------|----------|------|------------|
| 客户端发现 | 调用方 SDK 查询注册中心，缓存列表并选择实例 | 数据路径没有额外代理跳数，可按调用语义做重试/分区路由 | 每种语言要有正确 SDK；客户端缓存、订阅、退避和连接池都要治理 |
| 服务端发现 | 客户端访问负载均衡器/网关/Service，代理查询注册中心并转发 | 客户端简单，集中治理与可观测性 | 数据路径多一跳或需要内核/IPVS 转发；LB 要集群化，控制面故障仍会传递到路由 |

客户端发现不是“没有网络请求”，初始查询和 Watch 仍需要控制面网络，只是数据请求不经过额外代理。服务端 LB 也不天然是单点：通常部署多实例，但健康检查、配置分发、会话保持和粘性连接需要明确故障转移。

### 三、一致性、可用性与失败模型

服务发现是控制面问题，调用方还需本地缓存才能在下游抖动时保持稳定。注册中心选型实质是在“看到最新成员”和“旧成员仍可用时继续转发”之间取舍：

- etcd 基于 Raft，默认线性一致读写需要 quorum；少数派不可写/不可线性读，Leader 切换短暂不可用。它提供有序 revision 的 Watch，适合做强一致的元数据/协调控制面；但租约过期由 leader 时钟与心跳驱动，不是“进程死亡的即时证明”。
- Consul 的 server 用 Raft 维护目录，数据面健康检查由本地 agent 执行并通过 gossip 汇聚；它适合多数据中心、服务目录和健康检查，代价是组件更多、ACL/网络/端口和 gossip 运维更复杂。健康检查结果和目录更新仍存在传播延迟。
- Nacos 同时提供服务发现与配置管理，支持多种健康检查和服务模型，并按实例类型/部署采用不同的一致性策略；这些细节必须按所选版本和持久化模式核对，不能简单概括为“Nacos 永远 AP”或“永远 CP”。
- 一些注册中心采用 AP/最终一致（如 Eureka 的自我保护），分区期间可能返回陈旧实例。对调用方而言，无效地址应由被动错误检测、熔断和重试处理；强一致注册中心也不能避免数据面实例突然变慢。

服务发现通常应按“**控制面一致性 + 数据面最终收敛 + 客户端有界陈旧**”设计，而不是把注册中心当作实时健康真相。注册中心读失败时，已加载的实例列表继续工作比立刻清空列表更安全；但必须设置最大允许陈旧时间、定期全量对账，并避免把“列表为空”误判成“服务已下线”。

### 四、基于 etcd 的完整最小实现

#### 4.1 注册与租约丢失

注册 key 应稳定编码服务名/实例 ID，值是地址、区域、权重、就绪状态等小元数据。租约只绑定在该实例的一个 key 上；不要把整个服务的所有实例放在一个共享租约里，否则任意一次心跳失败会牵连全部实例。实例失去租约或收到 keepalive 通道关闭时，应用必须进入“停止接收新流量/停止对外提供能力”的状态；仅记一条日志就继续运行会制造僵尸实例注册问题。

```go
package registry

import (
	"context"
	"encoding/json"
	"fmt"
	"sync"
	"time"

	clientv3 "go.etcd.io/etcd/client/v3"
)

type ServiceInstance struct {
	ID       string            `json:"id"`
	Service  string            `json:"service"`
	Address  string            `json:"address"`
	Port     int               `json:"port"`
	Zone     string            `json:"zone,omitempty"`
	Version  string            `json:"version,omitempty"`
	Metadata map[string]string `json:"metadata,omitempty"`
	Ready    bool              `json:"ready"`
}

type EtcdRegistry struct {
	client *clientv3.Client
	prefix string
	ttl    int64
}

func (r *EtcdRegistry) Register(lifecycle context.Context, instance *ServiceInstance) (<-chan struct{}, error) {
	if instance == nil || instance.ID == "" || instance.Service == "" || instance.Address == "" || instance.Port <= 0 || r.ttl <= 0 {
		return nil, fmt.Errorf("invalid registration")
	}
	key := fmt.Sprintf("%s/%s/%s", r.prefix, instance.Service, instance.ID)
	grantCtx, cancelGrant := context.WithTimeout(lifecycle, 5*time.Second)
	lease, err := r.client.Grant(grantCtx, r.ttl)
	cancelGrant()
	if err != nil {
		return nil, fmt.Errorf("create lease: %w", err)
	}
	data, err := json.Marshal(instance)
	if err != nil {
		_, _ = r.client.Revoke(context.Background(), lease.ID)
		return nil, fmt.Errorf("marshal instance: %w", err)
	}
	putCtx, cancelPut := context.WithTimeout(lifecycle, 5*time.Second)
	_, err = r.client.Put(putCtx, key, string(data), clientv3.WithLease(lease.ID))
	cancelPut()
	if err != nil {
		_, _ = r.client.Revoke(context.Background(), lease.ID)
		return nil, fmt.Errorf("register key: %w", err)
	}

	keepCh, err := r.client.KeepAlive(lifecycle, lease.ID) // 必须覆盖整个实例生命周期，不是单次请求 ctx
	if err != nil {
		_, _ = r.client.Revoke(context.Background(), lease.ID)
		return nil, fmt.Errorf("start keepalive: %w", err)
	}
	lost := make(chan struct{})
	var once sync.Once
	closeLost := func() { once.Do(func() { close(lost) }) }
	go func() {
		defer closeLost()
		revoke := func() {
			ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
			defer cancel()
			_, _ = r.client.Revoke(ctx, lease.ID)
		}
		for {
			select {
			case <-lifecycle.Done():
				revoke()
				return
			case resp, ok := <-keepCh:
				if !ok || resp == nil || resp.TTL <= 0 {
					revoke()
					return
				}
			}
		}
	}()
	return lost, nil
}
```

这里 `lost` 关闭后调用方应让 readiness 失败、停止接收新实例流量并尽快退出或重新注册；重新注册必须用新的实例 ID/租约，不能复用可能仍被旧进程使用的身份。etcd 租约失效只会让注册 key 过期，并不会自动停止旧进程的监听端口或业务；上层必须把 `lost` 接到 readiness 与进程生命周期，再配合负载均衡器摘除和连接排空，避免僵尸实例继续处理新请求。

#### 4.2 快照 + Watch：不能漏掉快照与订阅之间的变更

原实现先 `Discover` 再 `Watch`，两者之间发生的 Put/Delete 会丢失。正确顺序是先做一次 Range 取得快照及 `Header.Revision`，再从 `revision+1` 开始 Watch；每次应用事件后更新本地 map，再原子发布完整不可变快照。Watch 被 compaction 取消或连接错误时返回错误，调用方做带退避的全量重列（full resync），而不是继续运行在过期快照上。

```go
import (
	"errors"
	"sort"
	"sync"
)

// ListAndWatch 返回阻塞错误；调用方用退避循环重连，并在错误后重建快照。
// emit 应快速返回；生产 SDK 可在内部按版本合并快照、异步通知订阅者。
func (r *EtcdRegistry) ListAndWatch(ctx context.Context, service string,
	emit func([]*ServiceInstance)) error {

	prefix := fmt.Sprintf("%s/%s/", r.prefix, service)
	getCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
	initial, err := r.client.Get(getCtx, prefix, clientv3.WithPrefix())
	cancel()
	if err != nil {
		return fmt.Errorf("list %s: %w", service, err)
	}

	var mu sync.Mutex
	instances := make(map[string]*ServiceInstance, len(initial.Kvs))
	for _, kv := range initial.Kvs {
		var inst ServiceInstance
		if err := json.Unmarshal(kv.Value, &inst); err != nil {
			return fmt.Errorf("decode key %s: %w", kv.Key, err)
		}
		instances[string(kv.Key)] = &inst
	}
	snapshot := func() []*ServiceInstance {
		mu.Lock()
		defer mu.Unlock()
		out := make([]*ServiceInstance, 0, len(instances))
		for _, inst := range instances {
			copyInst := *inst
			out = append(out, &copyInst)
		}
		sort.Slice(out, func(i, j int) bool { return out[i].ID < out[j].ID })
		return out
	}
	emit(snapshot())

	watchCh := r.client.Watch(ctx, prefix, clientv3.WithPrefix(),
		clientv3.WithRev(initial.Header.Revision+1))
	for {
		select {
		case <-ctx.Done():
			return ctx.Err()
		case resp, ok := <-watchCh:
			if !ok {
				return errors.New("etcd watch channel closed")
			}
			if resp.CompactRevision != 0 {
				return fmt.Errorf("watch compacted at revision %d; full resync required", resp.CompactRevision)
			}
			if err := resp.Err(); err != nil {
				return err
			}
			mu.Lock()
			for _, event := range resp.Events {
				id := string(event.Kv.Key)
				if event.Type == mvccpb.DELETE {
					delete(instances, id)
					continue
				}
				var inst ServiceInstance
				if err := json.Unmarshal(event.Kv.Value, &inst); err != nil {
					mu.Unlock()
					return fmt.Errorf("decode watch key %s: %w", event.Kv.Key, err)
				}
				instances[id] = &inst
			}
			mu.Unlock()
			emit(snapshot())
		}
	}
}
```

需要为 `mvccpb` 引入 `go.etcd.io/etcd/api/v3/mvccpb`。事件和快照必须带 revision/版本号，旧回调晚到不能覆盖新快照；对第一个事件到达前的本地空列表要慎重，应在全量 Get 成功后才发布。频繁事件可把“完整快照”合并成“dirty 标志”，由一个 goroutine 发送最新快照，避免 Watch 循环被慢消费者阻塞；但丢弃的是中间通知，绝不能丢弃最终状态或删除事件。

#### 4.3 健康检查与摘除

租约只能说明注册者还在续租，不能证明业务就绪。建议：

1. 实例在 `Ready=true` 且端口开始监听后才注册；准备下线时先把 Ready 置为 false 并等待足够时间让调用方刷新，再取消租约/关闭监听。若直接把 HTTP 进程停掉，调用方尚未收到删除事件，仍可能短暂把请求发到已关闭的连接；需要 LB 连接排空与客户端重试兜底。
2. 主动 HTTP 健康检查由**少量专用探针**（或注册中心/负载均衡器）执行，不要每个调用方都探测每个实例形成平方级流量；同一检查应复用 `http.Transport`/客户端连接，对每个实例设置独立超时并限制并发。健康检查只读/轻量，避免检查本身打满数据库。
3. 主动检查的 Ready 与被动错误统计配合：连续错误、超时、熔断打开可让负载均衡器临时摘除实例；只因为一次 4xx 或客户端取消就摘除会误杀。恢复要做连续成功/退避，防止抖动；有滞后时宁可短暂少流量，也不要不断把故障实例打回池中。
4. 不得在持有注册/健康锁时发网络请求或修改共享实例指针而不做同步；并发检查顺序错乱可能让旧失败覆盖新成功。为每次检查带代际号/时间戳，只接受较新的结果。

### 五、截至 2026-12 核对的实现与选型

**etcd。** etcd v3 的 Watch 是有序的 revision 流；Range 默认线性一致，可用 revision 续接 Watch，但历史被 compact 后必须全量同步。租约由客户端持续 KeepAlive 续期，过期后绑定 key 自动删除；租约 TTL 由 leader 计时并随 Raft 日志复制，不要假设它在所有网络/时钟条件下按理想秒表精确到期。etcd 不提供业务 HTTP 健康探测，进程存活、租约有效、服务就绪必须由应用和 LB 区分。Kubernetes 把 etcd 当 API 数据的后端，但应用通常消费 Service/EndpointSlice，不直接连接 etcd；把 etcd 直接作为百万级服务实例的在线数据面并不合适。

**Consul。** 官方架构将 server（Raft 共识 + 目录）与 client agent（本地健康检查、gossip）分开，支持 HTTP/DNS 查询、ACL、多数据中心；调用方可通过 DNS/HTTP 获取服务，也可用阻塞查询，服务端发现通常通过 Consul 与网关/Envoy 等集成。多数据中心的一致性/延迟边界、版本与 ACL 才是选型重点，不要只说“Consul 适合多云所以一定更好”。

**Nacos 与其他。** Nacos 的命名服务支持临时/持久实例、多种健康检查与订阅推送，配置中心另行提供版本/灰度；服务发现与配置中心耦合能减少运维组件，但会扩大故障域，权限、容量和升级要隔离评估。Eureka 的自我保护在分区时会保留过期注册，降低“全员摘除”的风险但增加陈旧实例，需调用方容错。Kubernetes Service 的 ClusterIP/DNS 是虚拟地址，kube-proxy/IPVS/Ingress 把流量转到 EndpointSlice/Pod；Pod 的 readinessProbe 控制是否进入 endpoints，terminationGracePeriod 与 preStop 负责排空。不要把 readiness 失败自动等同于进程退出或容器重启（liveness 才影响重启）。

**注册中心自身故障的降级。** 数据面保留最后成功快照，但设置最大允许年龄并监控；在注册中心不可写时，新实例无法加入或旧实例无法刷新租约，流量应优先保持已有健康实例而不是瞬间清空。客户端重试获取快照要有抖动和最大并发，避免重启时“所有实例同时重连注册中心”。如果注册中心读超时但本地快照仍有效，可继续使用；如果快照过期太久、业务要求严格，则按服务等级 fail-open/closed，并写清楚哪些流量会受影响。

### 六、容量、监控与验证清单

#### 容量估算

假设 800 个服务、每服务 50 个实例，共 4 万个注册 key；每个值 1 KB（地址+元数据），原始约 40 MB，需再算 etcd 的 MVCC 历史与 compaction、Watch 缓冲和副本开销。每实例一个 lease，TTL 15 秒、keepalive 间隔约 TTL/3 时，稳态租约续期约 `40,000 / 5 = 8,000 次/秒`（若每个实例只续一个租约）；实际要按心跳实现、批量能力和压测结果评估，不能只算存储大小。若每个调用方直接 Watch 全部服务，Watch 连接/事件扇出比注册 key 更早成为瓶颈，应采用服务级聚合、xDS/配置推送或边缘代理。

注册值只放路由必需的小元数据（地址、端口、区域、版本、权重、ready）；大配置、证书、密钥、海量标签放到专门的配置/秘密系统。缩容、滚动发布时大量删除/新增会触发订阅风暴，应设置实例启动随机退避、注册/注销速率和 Watch 合并。

#### 监控指标

注册成功/失败、租约续期失败/延迟、实例 Age（距离上次心跳）、Ready/NotReady 数、服务实例数、Watch 重连次数、compaction/full resync 次数、事件应用延迟、本地快照 revision 与最大年龄、摘除原因（主动探测/被动错误/优雅下线）、端到端错误率和 p99。不要只监控“注册中心存活”；一个健康但返回空列表的控制面就会让所有调用方失效。

#### 验证清单

1. 用 3/5 节点 etcd 或在测试环境模拟 quorum 丢失、Leader 切换、Watch 断开/compaction：确认全量 ListAndWatch 从 revision+1 续接、快照不丢 key、删除事件生效、错误触发重连。
2. 在注册后、首次 Watch 前修改和删除实例，确认快照到 Watch 的窗口没有漏事件；在并发发布时验证版本单调、旧快照不会覆盖新值。
3. 注入进程冻结超过 TTL、网络分区、优雅下线、健康检查超时/抖动：确认旧实例不会继续收到新流量，已连接请求被排空，租约丢失时应用会 fail readiness；不要只验证注册中心 key 消失。
4. 压测大规模注册/注销、同时重启、所有客户端重连和慢订阅者；观察 etcd 的 Raft/WAL fsync 延迟、Watch 内存、gRPC 连接、CPU、错误率，以及调用方缓存内存与快照发布耗时。

来源：[etcd API](https://etcd.io/docs/v3.6/learning/api/)、[etcd API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/)、[etcd Watch keys](https://etcd.io/docs/v3.6/tasks/developer/how-to-watch-keys/)、[etcd concurrency package](https://pkg.go.dev/go.etcd.io/etcd/client/v3/concurrency)、[Consul architecture](https://developer.hashicorp.com/consul/docs/architecture)、[Nacos overview](https://nacos.io/docs/latest/overview/)、[Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)。

## 相关阅读

- [分布式配置中心如何设计与实现](/posts/reading/note/quesiton/distributed-config-center/)
- [API 网关如何设计](/posts/reading/note/quesiton/api-gateway-design/)
- [高可用架构中的熔断器](/posts/reading/note/quesiton/circuit-breaker-design/)
