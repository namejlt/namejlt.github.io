---
title: "WebSocket长连接系统如何设计"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["WebSocket", "长连接", "golang"]
---

## 问题

即时通讯、实时推送等场景需要WebSocket长连接。如何管理百万级长连接？连接心跳、重连、消息推送、集群广播如何设计？

## 回答

> 截至 2026-12 核对。WebSocket 握手与帧格式依据 RFC 6455；Go 示例按 `gorilla/websocket` v1.5.x 的公开文档说明。文中规模数字仅用于容量估算，不能替代目标机器的压测结果。

WebSocket 在一条 TCP/TLS 连接上提供全双工消息，适合即时通讯、实时推送和协同编辑。它解决了“浏览器无法被服务器主动连接”的问题，但没有自动解决消息可靠、顺序、离线、鉴权、背压和跨节点路由。一个可用的长连接系统至少分为：**握手与鉴权、每连接读写调度、心跳与断线检测、会话/路由目录、可靠消息与恢复、容量与发布运维**。

### 一、整体架构

```
客户端（浏览器/移动端）
   │ WSS（握手时鉴权，之后再订阅/发送业务消息）
   ▼
负载均衡/反向代理（支持 Upgrade、TLS、合理的空闲超时）
   ▼
WebSocket 网关集群（每个节点维护本地连接、每连接有界发送队列）
   ├── 会话/路由目录：userID/deviceID → nodeID、connection epoch、TTL
   ├── 可靠消息存储：Seq/消息 ID、离线队列、ACK/重试、幂等
   └── 业务服务/消息总线：持久化后才确认，跨节点按目标路由或广播
```

**不要把连接状态只放在某一台机器的 map 里而不处理路由**：用户第一次连到节点 A，第二条发给“用户”的消息可能被业务服务发到节点 B，B 本地没有连接。跨节点投递必须先查路由目录，或把消息发送到按用户/会话分区的持久队列，由持有连接的节点消费后下发。Redis Pub/Sub 是无持久化、无确认的至多一次广播：节点断线期间发布的消息会丢，不能单独承担离线消息、消费 ACK 或重放；需要 durable 的 Streams/Kafka/NATS JetStream 或业务数据库邮件箱。Pub/Sub 可以用于在线通知/失效广播，但客户端重连后仍需按游标从可靠存储补消息。

### 二、握手：先鉴权，再升级

浏览器发起 WebSocket 时发送 HTTP Upgrade 请求（`Upgrade: websocket`、`Connection: Upgrade`、`Sec-WebSocket-Key`、`Sec-WebSocket-Version: 13` 等），服务器以 101 Switching Protocols 响应后进入数据帧阶段。握手期间可读取 Cookie、Origin、Host 与路由参数，但**浏览器 WebSocket API 不能让 JavaScript 任意设置 `Authorization` 等请求头**；原生客户端可以发送自定义头，浏览器常用安全 Cookie 或短时效一次性票据，不要长期把 token 放在 URL 查询参数里（会进访问日志、代理日志、监控与浏览器历史）。

1. **认证发生在 Upgrade 之前**：从受保护的会话 Cookie、Bearer 头（原生客户端）或一次性短票据解析用户；校验租户、账号状态、连接配额与 token 过期时间。绝不能从 `?uid=` 读取用户 ID 并当作已认证身份。握手失败返回 401/403，不创建连接。
2. **校验 Origin**：`gorilla/websocket` 的默认 `CheckOrigin` 对同源较友好，但自定义时不能 `return true` 全放行。浏览器会发送 `Origin`，服务端应按精确协议+主机+端口白名单校验，拒绝缺失/非法/不相关来源，防止跨站 WebSocket 劫持（CSWSH）借用户 Cookie 建立连接。Origin 不是身份认证，非浏览器客户端可以伪造，因此还必须做会话鉴权；Cookie 场景的 SameSite/CSRF 策略一起评估。
3. **限制握手面**：设置 `ReadHeaderTimeout`、`MaxHeaderBytes`、TLS 终止、代理的 Upgrade 转发与最大请求头，按 IP/用户/租户限速握手，防止握手洪泛与慢速连接耗尽。域名允许列表、压缩（permessage-deflate）默认关闭或评估 CPU/内存，压缩上下文会占用每连接内存。
4. **连接建立后再授权订阅/发送**：认证只证明“你是谁”；用户能否加入房间、订阅订单、发送到某个会话，需要按对象逐次校验，权限回收要能主动撤销订阅或断开连接。协议要有版本和错误码，消息体 JSON/二进制格式要明确；对入站消息限制字节数与解析复杂度。

### 三、连接管理与并发模型

`gorilla/websocket` 的连接支持**一个并发 reader 和一个并发 writer**；多个 goroutine 同时写（包括同时发业务消息、Ping、Close 帧）会破坏连接状态，必须用单一写协程或严格写锁串行化并设置写截止时间。`Close`/`WriteControl` 可以与读写并发调用，但 Close 帧发送仍应遵循库文档。读循环设置读截止时间、Pong handler 与读取大小上限；任何读错误都必须结束并清理连接。

连接管理器用指针身份、唯一连接 ID 和用户索引，容量检查与插入在同一把锁下：

```go
package ws

import (
	"errors"
	"net"
	"sync"
)

var ErrTooManyConnections = errors.New("max connections reached")
var ErrBackpressure = errors.New("send queue is full")

type Hub struct {
	mu     sync.RWMutex
	byID   map[string]*Client
	byUser map[string]map[string]*Client
	max    int
}

func NewHub(max int) *Hub {
	return &Hub{
		byID:   make(map[string]*Client),
		byUser: make(map[string]map[string]*Client),
		max:    max,
	}
}

func (h *Hub) Add(c *Client) error {
	h.mu.Lock()
	defer h.mu.Unlock()
	if h.max > 0 && len(h.byID) >= h.max {
		return ErrTooManyConnections
	}
	if _, exists := h.byID[c.id]; exists {
		return errors.New("duplicate connection id")
	}
	h.byID[c.id] = c
	if h.byUser[c.userID] == nil {
		h.byUser[c.userID] = make(map[string]*Client)
	}
	h.byUser[c.userID][c.id] = c
	return nil
}

// Remove 必须在指针仍匹配时删除，避免旧连接的清理误删同 ID 的新连接。
func (h *Hub) Remove(c *Client) {
	h.mu.Lock()
	defer h.mu.Unlock()
	if h.byID[c.id] != c {
		return
	}
	delete(h.byID, c.id)
	if set := h.byUser[c.userID]; set != nil {
		delete(set, c.id)
		if len(set) == 0 {
			delete(h.byUser, c.userID)
		}
	}
}

func (h *Hub) UserConnections(userID string) []*Client {
	h.mu.RLock()
	defer h.mu.RUnlock()
	set := h.byUser[userID]
	result := make([]*Client, 0, len(set))
	for _, c := range set {
		result = append(result, c)
	}
	return result
}

func (h *Hub) Count() int {
	h.mu.RLock()
	defer h.mu.RUnlock()
	return len(h.byID)
}

type Client struct {
	id, userID string
	conn       *websocket.Conn
	send       chan []byte // 有界队列；元素必须是不可变字节切片
	done       chan struct{}
	closeOnce  sync.Once
}

func (c *Client) stop() {
	c.closeOnce.Do(func() { close(c.done) })
}

// trySend 永不阻塞调用者；满了由上层选择断开慢客户端/写可靠存储/丢弃低价值消息。
func (c *Client) trySend(p []byte) error {
	select {
	case <-c.done:
		return net.ErrClosed
	default:
	}
	select {
	case <-c.done:
		return net.ErrClosed
	case c.send <- p:
		return nil
	default:
		return ErrBackpressure
	}
}
```

`Client` 的连接 ID 应由密码学随机数生成（如 128 位随机数十六进制），不能从用户 ID 或递增序列让外部可预测；推送给同一用户的多个设备要分别记录独立 `Client`，删除用户时只清理对应指针。原稿 `Add` 在重复 ID 时直接覆盖 map、`Remove` 按 ID 删除，可能让旧连接的清理删除新连接；上面的指针校验避免了这一点。容量计数应在锁内用 `len(byID)` 或一致的原子状态，不要出现“检查时未满、插入后超额”的 TOCTOU。

### 四、服务端读写：单写者、心跳和有界队列

```go
// 以下为服务端核心协程示意，省略认证/消息格式/日志。
func (s *Server) readPump(c *Client) {
	defer func() {
		s.hub.Remove(c)
		c.stop()
		_ = c.conn.Close()
	}()
	c.conn.SetReadLimit(s.maxInboundBytes)
	_ = c.conn.SetReadDeadline(time.Now().Add(s.pongWait))
	c.conn.SetPongHandler(func(string) error {
		return c.conn.SetReadDeadline(time.Now().Add(s.pongWait))
	})

	for {
		typ, data, err := c.conn.ReadMessage()
		if err != nil {
			return
		}
		if typ != websocket.TextMessage { // 二进制协议另设类型与校验
			_ = c.conn.WriteControl(websocket.CloseMessage,
				websocket.FormatCloseMessage(websocket.CloseUnsupportedData, "text only"),
				time.Now().Add(time.Second))
			return
		}
		if err := s.handleMessage(c, data); err != nil {
			// 业务校验错误可回错误消息；协议违规/慢消费者策略由 handleMessage 决定。
			if errors.Is(err, ErrBackpressure) {
				return
			}
			// 示例：不因单条业务错误轻易断线；生产按协议区分错误等级。
		}
	}
}

func (s *Server) writePump(c *Client) {
	ticker := time.NewTicker(s.pingInterval)
	defer func() {
		ticker.Stop()
		c.stop()
		_ = c.conn.Close()
	}()

	for {
		select {
		case <-c.done:
			_ = c.conn.SetWriteDeadline(time.Now().Add(time.Second))
			_ = c.conn.WriteMessage(websocket.CloseMessage,
				websocket.FormatCloseMessage(websocket.CloseGoingAway, "bye"))
			return
		default:
		}

		select {
		case p := <-c.send:
			_ = c.conn.SetWriteDeadline(time.Now().Add(s.writeWait))
			if err := c.conn.WriteMessage(websocket.TextMessage, p); err != nil {
				return
			}
		case <-ticker.C:
			_ = c.conn.SetWriteDeadline(time.Now().Add(s.writeWait))
			if err := c.conn.WriteMessage(websocket.PingMessage, nil); err != nil {
				return
			}
		case <-c.done:
			_ = c.conn.SetWriteDeadline(time.Now().Add(time.Second))
			_ = c.conn.WriteMessage(websocket.CloseMessage,
				websocket.FormatCloseMessage(websocket.CloseGoingAway, "bye"))
			return
		}
	}
}
```

使用 `Server` 字段表示间隔/超时，例如 `pingInterval=25s`、`pongWait=60s`、`writeWait=5s`、`maxInboundBytes=64<<10`；**这些数字不是固定最佳值**，要满足 `pingInterval < pongWait`，负载均衡/代理的空闲超时应长于心跳间隔并覆盖 pong 的最坏延迟。服务端发 Ping 后，客户端协议栈自动回复 Pong；读循环收到 Pong 时延长读截止时间，超过 `pongWait` 没有收到就关闭连接并清理。Ping/Pong 是 RFC 6455 控制帧，浏览器 JavaScript 没有直接发 Ping 帧的 API，服务端 Ping 仍可触发浏览器自动 Pong；某些代理环境可增加应用层 ping/pong 作为补充，但要防止客户端伪造心跳续命而不处理消息。TCP keepalive 与 WebSocket 心跳检测的不是同一层问题。

**原稿代码中的关键缺陷**：

- `upgrader.CheckOrigin` 恒定返回 true，且用 URL `uid` 作为身份，是跨站劫持与身份伪造入口。
- `readPump` 在 handler 中同步做慢业务；更糟时 handler 阻塞会让 Pong 处理延迟、读截止时间到期，误杀正常连接。读循环应只做轻量校验、入队或短时本地处理；重任务交给按会话顺序的有界 worker，并明确背压。
- `writePump` 没有监听关闭信号，读协程退出后写协程可能等到下一次 ticker 或一直占用；业务写入和 Ping 若不在同一个写者内会造成并发写。上面的实现由 `done` 统一唤醒，所有帧由 `writePump` 发送（读协程仅用允许并发的 `WriteControl` 发 Close 控制帧）。
- `SendToUser` 在队列满时静默 `default` 丢弃且仍返回 `nil`，调用方无法知道消息没发。发送是否算成功必须显式：要实时低价值消息可以丢弃旧状态但需计数；要可靠消息必须持久化并允许重连补发，不能把“放进本地队列”当“已送达”。

**背压策略要按消息价值分开**：

1. **状态快照/在线状态/行情最新价**：同 key 只需最新值，可按 `(user, stream)` 合并覆盖旧值，避免队列堆积过期快照；
2. **聊天/通知/订单事件**：需要可靠时，先写业务持久存储（带 `conversation_id`、`seq`、`message_id`），再唤醒在线投递；离线或慢客户端从游标重放，客户端处理后 ACK。投递至少一次，客户端按消息 ID 去重，按会话 seq 排序/检测缺口；
3. **纯实时提示**：允许有界丢弃，但必须记录 drop 比例并对客户端可感知（提示重同步/发游标），不要悄悄丢；

慢客户端不能无限阻塞广播者。`trySend` 返回 `ErrBackpressure` 时，在线推送可以断开该连接（让客户端重连并 replay），或将该用户的后续消息停止内联推送、标记需要补拉；绝不能在一个 Redis/消息总线订阅回调里同步等待某个慢 socket。写队列应按“消息条数**和**字节预算”限制：256 条 × 64 KiB 最坏就是每连接 16 MiB，百万连接不可承受；序列化一次并共享不可变字节流，防止每条连接复制大对象。

### 五、重连、恢复与幂等

可靠推送不是“重连后重新订阅”这么简单。客户端每个会话保存最后已确认的 `seq`/cursor，重连先用短期凭证认证、订阅目标会话，再携带 cursor 请求补发；服务端从持久邮箱/消息表读取缺失消息，超过保留窗口则返回“需重新同步/全量快照”。每个消息有稳定 `message_id`，客户端 ACK 必须幂等；发送端重试、服务端重推、客户端重连可能制造重复，按 ID 去重并保持会话内顺序。离线消息保留期、每用户配额、已读/删除的语义要明确。

客户端重连必须使用**指数退避 + 随机抖动**，并支持上下文取消、连接/握手超时、最大退避与稳定连接后重置计数。原稿 `backoff()` 实际固定 3 秒、`connect()` 阻塞读且无取消/心跳/游标、`done` 未真正打断连接，还声称“指数退避”，不能作为生产模板。下面展示退避与重连骨架：

```go
// fullJitter 返回 [0, min(cap, base*2^attempt)] 内的随机等待。
func fullJitter(attempt int, base, capDelay time.Duration) time.Duration {
	if base <= 0 {
		base = 200 * time.Millisecond
	}
	if capDelay < base {
		capDelay = base
	}
	d := base
	for i := 0; i < attempt && d < capDelay; i++ {
		if d > capDelay/2 {
			d = capDelay
			break
		}
		d *= 2
	}
	if d > capDelay {
		d = capDelay
	}
	return time.Duration(rand.Int63n(int64(d) + 1))
}

// reconnectLoop 是骨架：dial 负责设置握手超时/凭证，serve 负责读写循环并返回连接错误。
// shouldReconnect 按 Close 码/错误分类：认证失败等不可重试错误直接返回，1000 是否重连由业务决定。
func reconnectLoop(ctx context.Context, dial func(context.Context) (*websocket.Conn, error),
	serve func(context.Context, *websocket.Conn) error, stable time.Duration,
	shouldReconnect func(error) bool) error {
	attempt := 0
	for {
		conn, err := dial(ctx)
		if err == nil {
			started := time.Now()
			err = serve(ctx, conn)
			_ = conn.Close()
			if ctx.Err() != nil {
				return ctx.Err()
			}
			if err == nil || !shouldReconnect(err) {
				return err
			}
			// 只有连接稳定存活一段时间才重置退避，避免“连上即断”形成重连风暴。
			if time.Since(started) >= stable {
				attempt = 0
			}
		} else {
			if ctx.Err() != nil {
				return ctx.Err()
			}
			if !shouldReconnect(err) { // 认证失败、版本不兼容等错误不应持续重连
				return err
			}
		}

		timer := time.NewTimer(fullJitter(attempt, 200*time.Millisecond, 30*time.Second))
		attempt++
		select {
		case <-ctx.Done():
			if !timer.Stop() {
				select {
				case <-timer.C:
				default:
				}
			}
			return ctx.Err()
		case <-timer.C:
		}
	}
}
```

`dial` 应为认证失败、握手 4xx、额度限制等不可重试错误设置专门类型或 Close 码；服务端若主动重启发送 1001 Going Away，应让客户端退避重连；1008 策略违规、4xxx 应用级致命错误通常要先刷新登录/修正版本而不是无脑重连。客户端写操作也应由单写协程或有界发送队列处理，读循环负责响应 Ping/close 并驱动退避；连接建立后先恢复认证/游标/订阅，再处理业务发送。移动端还要遵循前后台暂停、网络切换和电量策略，不能后台无限重连耗电。

### 六、百万级连接：路由、广播与容量

“单机多少万连接”没有脱离环境的固定答案。连接会消耗文件描述符、内核 socket 缓冲、TLS 状态、goroutine 栈、读写缓冲、应用层订阅与待发队列内存，心跳消耗每秒 `N / interval` 次 Ping 与 Pong（100 万连接、25 秒间隔约 4 万次 Ping/秒，另加 Pong）。按每连接几 KB 到几十 KB 估算，百万连接通常是数十 GB 级总内存和大量 goroutine/文件描述符，必须按真实协议、TLS、消息率和内核参数压测，并观察尾延迟、GC、CPU、内存与 FD。

- **水平分片**：每个网关节点维护本地连接表；全局会话目录记录每个用户/设备到节点与连接唯一 epoch 的路由。目录条目要有 TTL 与心跳续约，注册/下线用带 epoch 的 CAS，防止网络抖动时旧节点下线请求删除新连接。目录更新与本地连接建立有延迟窗口，投递失败时回退查目录重试，而不是仅依赖一次旧路由。
- **点对点推送**：业务先写邮箱/持久流，再按目录找到目标节点，通过内部 RPC/NATS/Kafka 定向主题发到该节点；节点只向本地连接发送。约定“在线投递可能失败→客户端重连按 cursor 补发”，离线则保留在持久邮箱。消息只序列化一次，避免 N 个连接重复深拷贝大 payload。
- **房间广播**：优先按房间/频道分区，由成员关系服务计算目标集合，再由各节点扇出；大 V/热点房间需要单独限流、合并和背压，不能把“广播”实现成每个连接一条同步写入。全局公告可以按节点广播再本地扇出，但要统计失败节点与重试；大规模 fan-out 的成员列表与连接数不能长期持有全局锁。
- **路由目录与可靠消息分开**：Redis Pub/Sub 适合在线信号/失效通知，不能保证节点断线期间消息还在；离线/需 ACK 的消息用 Streams/Kafka/NATS JetStream 或数据库表，按用户或会话分区保证局部顺序。全局严格顺序需要单一顺序器，代价高；通常只需同一会话/同一发送者的顺序。
- **负载均衡与发布**：WebSocket 在握手后变成长的 TCP/TLS 连接，代理要支持 Upgrade、转发、合理 idle timeout、连接数与带宽限制；可以开启 HTTP/2/3 网关能力但不是必需。发布时先停止接收新连接，给客户端发送 1001 关闭，在宽限期内停止本地读写并让客户端重连到其他节点；`net/http.Server.Shutdown` **不等待也不关闭被劫持的 WebSocket**，必须在网关注册优雅关闭逻辑。sticky session 只帮助复用，不应成为消息正确性的前提。
- **观测**：当前连接数、握手成功/失败（按原因）、Origin/Auth 拒绝、入站/出站速率、每连接队列长度与字节、慢客户端断开、Ping/Pong RTT 与超时、重连次数、消息 ACK 延迟、游标落后、离线/重放量、重复消息、目录 TTL 命中与路由失败。告警关注“连接还在但无法收发”的静默失败和积压最老年龄，而不只是在线用户数。

### 七、验证与生产清单

**投放前**：

- [ ] 握手先认证并严格校验 Origin；不接受 `?uid` 或未验证 token；权限变更能撤销订阅/连接；握手、入站消息、队列和入站速率均有上限。
- [ ] 每连接严格一个 writer（控制帧按库文档），读循环低延迟处理 Pong/Close；心跳间隔小于检测超时与代理空闲超时，写操作有截止时间。
- [ ] 发送队列有界（条数与字节），满时策略明确并计数；慢客户端不阻塞广播/订阅回调；可靠消息先持久化后投递，具备游标、ACK、去重、离线保留和重放。
- [ ] 路由目录有 TTL/epoch 与陈旧路由回退；跨节点离线/广播不依赖 Pub/Sub 的至多一次语义；集群重启、网络分区与优雅下线已演练。
- [ ] 压测覆盖 TLS 握手、心跳洪峰、慢消费者、大消息、大量房间、重连风暴与内存/FD/GC；实际容量有数据支撑。

**验证方法**：

1. 用 httptest/浏览器分别测试合法 Origin、伪造 Origin、缺失 Origin、过期 Cookie、错误用户 ID、未授权房间；验证跨站页面不能借用户会话连接。用 `go test -race` 并在并发 Push、Ping、断开、重连下检查数据竞争和 goroutine 泄漏。
2. 人为让客户端不读（填满 socket 缓冲），验证广播者不阻塞、慢客户端按策略被断开/降级、指标记录丢弃/断开，且可靠消息可通过重连+cursor 补发；验证重复 ACK/重复消息不会产生重复业务效果。
3. 模拟网络分区、节点 kill、滚动发布、Redis/消息总线重启：客户端按指数退避+抖动重连，恢复后补齐未确认消息，消息顺序在会话内正确；检查重连率不出现同步尖峰。
4. 用目标协议与真实 TLS 压测连接数、消息吞吐、P99 与内存；对百万目标做分级压测和容量余量，拒绝只在本地循环回显 JSON 的“空跑压测”当生产结论。

相关阅读：[Go WebSocket 与优雅关闭](/posts/reading/note/quesiton/graceful-shutdown-rolling-update/)、[消息队列可靠性](/posts/reading/note/quesiton/message-queue-reliability/)。

### 参考

- [RFC 6455：The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455.html)
- [gorilla/websocket 文档：并发与 Origin 考虑](https://pkg.go.dev/github.com/gorilla/websocket#Conn)
- [MDN：WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)
- [Go `net/http.Server.Shutdown`（不处理 hijacked connections）](https://pkg.go.dev/net/http#Server.Shutdown)
- [Redis：Pub/Sub delivery semantics](https://redis.io/docs/latest/develop/pubsub/)
- [RFC 6455 §10.2 Origin Considerations](https://www.rfc-editor.org/rfc/rfc6455.html#section-10.2)
