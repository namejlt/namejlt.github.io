---
title: "分布式配置中心如何设计与实现"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["配置中心", "分布式", "golang"]
---

## 问题

微服务架构中，配置分散在各个服务中，如何集中管理、动态更新、版本回滚？基于 etcd 的配置中心如何实现配置变更监听与可靠推送？（etcd 客户端使用 gRPC 流式 Watch，不是 HTTP 长轮询；Nacos 等产品会按版本采用长轮询或推送通道，不能混为一谈。）

## 回答

配置中心是微服务的基础设施之一，解决了配置集中管理、动态更新和环境隔离等问题。一个生产级配置中心需要支持实时推送、版本管理、灰度发布和权限控制。

### 一、配置中心的核心需求

1. **集中管理**：所有配置集中存储，统一管理
2. **动态更新**：配置变更实时推送到客户端，无需重启
3. **版本管理**：配置变更历史可追溯，支持回滚
4. **环境隔离**：dev/staging/prod环境配置隔离
5. **灰度发布**：配置变更先在小范围验证，再全量发布

### 二、基于etcd的配置中心实现

```go
package configcenter

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"strings"
	"sync"
	"time"

	"go.etcd.io/etcd/api/v3/mvccpb"
	clientv3 "go.etcd.io/etcd/client/v3"
)

type ConfigItem struct {
	Key       string      `json:"key"`
	Value     string      `json:"value"`
	Version   int64       `json:"version"`
	Env       string      `json:"env"`
	App       string      `json:"app"`
	UpdatedAt time.Time   `json:"updated_at"`
	UpdatedBy string      `json:"updated_by"`
	Deleted   bool        `json:"deleted,omitempty"`
}

var ErrConfigConflict = errors.New("config revision conflict")

type ConfigCenter struct {
	client *clientv3.Client
	prefix string
	mu     sync.RWMutex
	cache  map[string]*ConfigItem
}

func NewConfigCenter(endpoints []string, prefix string) (*ConfigCenter, error) {
	cli, err := clientv3.New(clientv3.Config{
		Endpoints:   endpoints,
		DialTimeout: 5 * time.Second,
	})
	if err != nil {
		return nil, err
	}

	cc := &ConfigCenter{
		client: cli,
		prefix: prefix,
		cache:  make(map[string]*ConfigItem),
	}

	return cc, nil
}

func (cc *ConfigCenter) configKey(env, app, key string) string {
	return fmt.Sprintf("%s/%s/%s/%s", cc.prefix, env, app, key)
}

// Save 以 etcd 的 ModRevision 做 CAS。expectedRevision 为 0 表示创建；
// 冲突时返回 ErrConfigConflict，调用方应重新读取并决定，不能静默覆盖。
func (cc *ConfigCenter) Save(ctx context.Context, env, app, key, value, operator string, expectedRevision int64) (int64, error) {
	k := cc.configKey(env, app, key)

	resp, err := cc.client.Get(ctx, k)
	if err != nil {
		return 0, err
	}

	var version int64 = 1
	var currentRevision int64
	if resp.Count > 0 {
		currentRevision = resp.Kvs[0].ModRevision
		if expectedRevision != currentRevision {
			return 0, ErrConfigConflict
		}
		var existing ConfigItem
		if err := json.Unmarshal(resp.Kvs[0].Value, &existing); err != nil {
			return 0, err
		}
		version = existing.Version + 1
	} else if expectedRevision != 0 {
		return 0, ErrConfigConflict
	}

	item := &ConfigItem{
		Key:       key,
		Value:     value,
		Version:   version,
		Env:       env,
		App:       app,
		UpdatedAt: time.Now(),
		UpdatedBy: operator,
	}

	data, err := json.Marshal(item)
	if err != nil {
		return 0, err
	}
	historyKey := fmt.Sprintf("%s/_history/%s/%s/%s/%020d", cc.prefix, env, app, key, version)
	txn, err := cc.client.Txn(ctx).
		If(clientv3.Compare(clientv3.ModRevision(k), "=", currentRevision)).
		Then(clientv3.OpPut(k, string(data)), clientv3.OpPut(historyKey, string(data))).
		Commit()
	if err != nil {
		return 0, err
	}
	if !txn.Succeeded {
		return 0, ErrConfigConflict
	}

	cc.mu.Lock()
	delete(cc.cache, k) // 不把写入者本地副本当作全局真相，等 Watch 按 revision 更新
	cc.mu.Unlock()

	return txn.Header.Revision, nil
}

func (cc *ConfigCenter) Get(ctx context.Context, env, app, key string) (*ConfigItem, error) {
	k := cc.configKey(env, app, key)

	cc.mu.RLock()
	if item, ok := cc.cache[k]; ok {
		itemCopy := *item
		cc.mu.RUnlock()
		return &itemCopy, nil
	}
	cc.mu.RUnlock()

	resp, err := cc.client.Get(ctx, k)
	if err != nil {
		return nil, err
	}

	if resp.Count == 0 {
		return nil, fmt.Errorf("config not found: %s", k)
	}

	var item ConfigItem
	json.Unmarshal(resp.Kvs[0].Value, &item)

	cc.mu.Lock()
	cc.cache[k] = &item
	cc.mu.Unlock()

	itemCopy := item
	return &itemCopy, nil
}

func (cc *ConfigCenter) GetByApp(ctx context.Context, env, app string) ([]*ConfigItem, error) {
	prefix := fmt.Sprintf("%s/%s/%s/", cc.prefix, env, app)
	resp, err := cc.client.Get(ctx, prefix, clientv3.WithPrefix())
	if err != nil {
		return nil, err
	}

	var items []*ConfigItem
	for _, kv := range resp.Kvs {
		var item ConfigItem
		json.Unmarshal(kv.Value, &item)
		items = append(items, &item)
	}

	return items, nil
}

func (cc *ConfigCenter) Watch(ctx context.Context, env, app string, onChange func(item *ConfigItem)) error {
	prefix := fmt.Sprintf("%s/%s/%s/", cc.prefix, env, app)

	// 先取快照和 revision，再从 revision+1 开始 Watch，避免 Get 与 Watch
	// 之间的变更丢失；若 Watch 被压缩取消，调用方需要重新调用本方法做全量同步。
	initial, err := cc.client.Get(ctx, prefix, clientv3.WithPrefix())
	if err != nil {
		return err
	}
	revision := initial.Header.Revision
	cc.replacePrefix(prefix, initial.Kvs, onChange)
	watchCh := cc.client.Watch(ctx, prefix, clientv3.WithPrefix(), clientv3.WithRev(revision+1))

	for {
		select {
		case <-ctx.Done():
			return ctx.Err()
		case resp, ok := <-watchCh:
			if !ok {
				return fmt.Errorf("etcd watch closed for %s", prefix)
			}
			if resp.CompactRevision != 0 {
				return fmt.Errorf("etcd watch compacted at revision %d; re-list required", resp.CompactRevision)
			}
			if err := resp.Err(); err != nil {
				return err
			}
			for _, event := range resp.Events {
				k := string(event.Kv.Key)
				if event.Type == mvccpb.DELETE {
					cc.mu.Lock()
					delete(cc.cache, k)
					cc.mu.Unlock()
					onChange(&ConfigItem{Key: strings.TrimPrefix(k, prefix), Deleted: true})
					continue
				}
				var item ConfigItem
				if err := json.Unmarshal(event.Kv.Value, &item); err != nil {
					return fmt.Errorf("decode config %s: %w", k, err)
				}
				cc.mu.Lock()
				cc.cache[k] = &item
				cc.mu.Unlock()

				onChange(&item)
			}
		}
	}
}

func (cc *ConfigCenter) replacePrefix(prefix string, kvs []*mvccpb.KeyValue, onChange func(*ConfigItem)) {
	next := make(map[string]*ConfigItem, len(kvs))
	for _, kv := range kvs {
		var item ConfigItem
		if json.Unmarshal(kv.Value, &item) != nil {
			continue
		}
		copyItem := item
		next[string(kv.Key)] = &copyItem
		onChange(&copyItem)
	}
	cc.mu.Lock()
	for k := range cc.cache {
		if strings.HasPrefix(k, prefix) {
			if _, ok := next[k]; !ok {
				delete(cc.cache, k)
			}
		}
	}
	for k, v := range next {
		cc.cache[k] = v
	}
	cc.mu.Unlock()
}

func (cc *ConfigCenter) Rollback(ctx context.Context, env, app, key string, targetVersion int64) error {
	k := cc.configKey(env, app, key)
	historyKey := fmt.Sprintf("%s/_history/%s/%s/%s/%020d", cc.prefix, env, app, key, targetVersion)
	historyResp, err := cc.client.Get(ctx, historyKey)
	if err != nil {
		return err
	}
	if historyResp.Count == 0 {
		return fmt.Errorf("config history not found: %s v%d", key, targetVersion)
	}
	var target ConfigItem
	if err := json.Unmarshal(historyResp.Kvs[0].Value, &target); err != nil {
		return err
	}

	currentResp, err := cc.client.Get(ctx, k)
	if err != nil {
		return err
	}
	if currentResp.Count == 0 {
		return fmt.Errorf("config not found")
	}
	// 回滚是“以旧值为内容的一次新版本发布”，而不是删除历史或写占位字符串。
	_, err = cc.Save(ctx, env, app, key, target.Value, "rollback", currentResp.Kvs[0].ModRevision)
	return err
}
```

### 三、客户端SDK

```go
type ConfigClient struct {
	center    *ConfigCenter
	env       string
	app       string
	callbacks map[string][]func(string)
	mu        sync.RWMutex
}

func NewConfigClient(center *ConfigCenter, env, app string) *ConfigClient {
	return &ConfigClient{
		center:    center,
		env:       env,
		app:       app,
		callbacks: make(map[string][]func(string)),
	}
}

func (c *ConfigClient) GetString(ctx context.Context, key string) string {
	item, err := c.center.Get(ctx, c.env, c.app, key)
	if err != nil {
		return ""
	}
	return item.Value
}

func (c *ConfigClient) OnChange(key string, callback func(value string)) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.callbacks[key] = append(c.callbacks[key], callback)
}

func (c *ConfigClient) StartWatch(ctx context.Context) error {
	return c.center.Watch(ctx, c.env, c.app, func(item *ConfigItem) {
		c.mu.RLock()
		callbacks := c.callbacks[item.Key]
		c.mu.RUnlock()

		for _, cb := range callbacks {
			cb(item.Value)
		}
	})
}
```

### 四、截至 2026-12 核对：Watch 只是通知，客户端必须自己保证一致快照

**etcd 的保证与边界。** etcd v3 的 Watch 是服务端按 revision 排序的流：同一 revision 内的多个事件一起返回，删除事件带 `DELETE` 类型；从某一 revision 恢复 Watch 可以补发之后的变更，前提是该 revision 尚未被 compaction。客户端必须保存“快照 revision”，断线重连时用 `WithRev(snapshotRev+1)` 续接；收到 compacted 错误/响应后重新 `Get` 全量快照，再重建 Watch，不能继续拿旧缓存当成完整状态。示例 Watch 在初始快照时逐个回调，但不向订阅者显式发送“快照中已不存在的 key”的删除通知；生产 SDK 应对完整快照做 diff，或在重同步时把旧 key 的 deletion 回调补出来。

**写入必须是 CAS + 新版本，不是 Get 后 Put。** 原示例先 Get 再改 JSON 再 Put，两个并发管理员会读到同一版本并都写出 v2，后写者覆盖前者且没有冲突提示。修正版把 `ModRevision(k)` 作为 etcd 级 CAS 条件，在同一事务里写当前值和唯一历史版本；历史 key 放在独立 `_history` 前缀，避免被应用的配置 Watch 当成配置项。回滚不是把当前值改成 `ROLLBACK_FROM_vN` 占位符，而是读取历史版本的值，再以预期 revision 为条件发布一个新版本。历史键会增长，需要保留策略、外部审计/对象存储归档与定期 compact；etcd 自己的 compaction 只释放旧 revision，不会删除应用自己写入的历史 key。

**Watch 的可扩展性与负载。** etcd 的 Watch 由服务端维护 watcher 与事件队列，每个应用实例都 Watch 全量前缀会放大连接、事件和内存；更合理的部署是“配置中心服务聚合 Watch → 增量通知 SDK”，或让 SDK 只 Watch 自身应用/环境前缀。单个 etcd 集群适合保存配置元数据和版本，不适合存放大型二进制、频繁变动的高 QPS 数据或全站所有租户的巨量 key。配置值要限制大小、数量与更新频率，避免一次批量修改触发无界广播；事务操作数、单个请求大小和存储配额均以所部署 etcd 版本的配置为准。

**“实时生效”的工程含义。** Watch 事件到达只说明控制面知道了变更；数据面还应做：schema/类型校验、依赖检查、灰度范围判定、变更冷却与审批、按租户/实例激活。SDK 在本地缓存新 revision 后通知业务，回调必须幂等且可重复；同一回调处理慢时不能阻塞 Watch goroutine，可用按 key 合并的队列只保留最新版本。不同 key 可能属于同一次事务（同 revision），发布端应按“配置组”原子更新并让订阅者等整组到齐后再切换，否则会短暂读到半更新状态。

**失败与降级。** etcd 需要多数节点可用才对请求提供服务；少数派无法读取线性一致快照或写入，Leader 切换会产生短暂不可用，但已连接的客户端会重连。配置中心不可用时，SDK 应继续使用**最后一次通过校验的本地快照**，并标记其 revision/年龄；对于安全边界类配置（如认证白名单）可设最长可接受陈旧时间，超限后拒绝变更而不是悄悄回退默认值。启动时缓存缺失则 fail-fast 并报警，不应使用硬编码默认 DSN、密钥或权限开关掩盖问题。

**不要把配置中心当秘密保险库。** 配置里的数据库密码、私钥、API token 应放在专门的秘密管理系统，由工作负载身份按需获取并轮换；如果配置中心本身保存加密值，要明确 KMS/密钥轮换、谁可读、谁可解密、审计日志与备份恢复。至少启用 TLS/mTLS 或认证、最小权限 RBAC、命名空间隔离和变更审计；灰度结果、回滚和新版本生效时间都要可追踪。

**可操作检查表。**

1. 并发两个写入者修改同一 key，验证一个成功、一个收到冲突；并发回滚与正常发布验证不会丢更新；创建重复 key 验证冲突。
2. 在 Get 与 Watch 之间以及 Watch 断开期间修改/删除配置，验证快照 revision 连续、删除通知正确、重连后无漏 key；人为 compact 到旧 revision，验证 SDK 重新全量同步。
3. 关闭 etcd 或隔离 Leader，验证数据面继续按最后已知快照工作且无重新启动风暴；对必须强一致的配置写路径验证超时、取消和幂等重试，不把超时当作写入失败后无限重试。
4. 用 3 节点 etcd 压测 Watch 广播与批量写入，监控 Watch 事件/连接数、compaction 失败、租约数、请求延迟与存储配额；压测 10 倍配置数仍在上限内再上线。

来源：[etcd v3 API](https://etcd.io/docs/v3.6/learning/api/)、[etcd API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/)、[etcd Watch keys](https://etcd.io/docs/v3.6/tasks/developer/how-to-watch-keys/)、[etcd transaction](https://etcd.io/docs/v3.6/tasks/developer/how-to-transactional-write/)、[etcd system limits](https://etcd.io/docs/v3.6/dev-guide/limit/)、[Nacos 配置灰度发布](https://nacos.io/docs/latest/manual/user/config/gray-release/)。

### 五、总结

配置中心的核心价值是**配置集中管理 + 动态推送**：

1. **存储**：etcd/Consul/Nacos提供可靠存储和Watch机制
2. **缓存**：客户端本地缓存，避免每次都查询注册中心
3. **推送**：基于Watch的实时推送，配置变更秒级生效
4. **版本**：每次变更记录版本号，支持回滚
5. **隔离**：环境/应用维度的Key前缀实现隔离

**行业实践**：Apollo（携程）、Nacos（阿里）、Spring Cloud Config

## 相关阅读

- [服务注册与发现机制](/posts/reading/note/quesiton/service-registry-discovery/)
- [分布式锁如何设计](/posts/reading/note/quesiton/distributed-lock-design/)
- [分布式 ID 生成方案如何设计](/posts/reading/note/quesiton/distributed-id-generation/)
