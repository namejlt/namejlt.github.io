---
title: "raft详解与go实现"
date: 2025-08-04T16:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: false
categories: ["技术/golang/开发"]
tags: ["golang"]
---

## Raft 详解与 Go 实现：从选举、日志到可测试的持久化

> 版本基线（截至 2026-12 核对）：Go 1.27 工具链。本文的代码不是对 2025-08 原稿的逐行修补，而是按 Raft 论文的安全性和活性条件重写的可运行实现；它保留了原稿的“角色、任期、RequestVote、AppendEntries、net/rpc、状态机”这些主题，但把并发、持久化和提交边界重新设计了一遍。完整实现已在本地用 `go test ./...`、`go test -count=10 ./...` 和 `go vet ./...` 验证；`-race` 未运行（本机无 CGO 工具链）。

## 一、Raft 要解决什么

Raft 是一种管理复制日志（replicated log）的一致性算法。它把共识问题拆成三个相对独立的部分：

1. **领导者选举（Leader Election）**：集群中最多一个 Leader，负责接收客户端写请求；
2. **日志复制（Log Replication）**：Leader 把命令追加到本地日志，复制到多数节点后提交并应用到状态机；
3. **安全性（Safety）**：在任期变化、网络分区、节点重启后，所有节点仍然按相同顺序应用相同命令。

### 1. 角色与任期

每个节点处于 `Follower`、`Candidate`、`Leader` 三种状态之一。时间被划分为单调递增的任期（term）；每个任期最多一个 Leader。任期是逻辑时钟：节点看到更高任期时立即更新自己的任期并转为 Follower；看到更低任期的 RPC 则拒绝。

### 2. 选举

- Follower 在选举超时内没有收到 Leader 的 `AppendEntries` 心跳，就增加任期、投给自己、转为 Candidate，并向其他节点发送 `RequestVote`；
- 每个节点在同一个任期内最多投一票，且只投给“日志至少和自己一样新”的 Candidate；
- Candidate 获得多数票就成为 Leader，并立即发送心跳；
- 随机化选举超时（例如 150–300ms 或 500–1000ms）可以降低选票分裂概率；超时后 Candidate 增加任期重新选举。

### 3. 日志复制

Leader 收到客户端命令后追加一条日志，并通过 `AppendEntries` 复制给 Follower。`AppendEntries` 携带 `PrevLogIndex`、`PrevLogTerm`、若干 `Entries` 和 `LeaderCommit`。Follower 只有在 `PrevLogIndex` 处的日志任期匹配时才接受；冲突时截断自己的日志再追加。

当一条**当前任期**的日志被多数节点复制后，Leader 可以提交它，并把 `commitIndex` 通过后续心跳通知 Follower。Follower 只能提交 Leader 明确告知的索引，不能因为自己日志里有更多条目就自行提交。

### 4. 安全性不变量

- **Election Safety**：同一任期最多一个 Leader；
- **Leader Append-Only**：Leader 不覆盖、不删除自己的日志，只追加；
- **Log Matching**：如果两个日志在相同索引有相同任期，则该位置及之前的日志完全相同；
- **Leader Completeness**：如果某条日志在某个任期提交，它一定出现在所有更高任期 Leader 的日志中；
- **State Machine Safety**：一个节点在某个索引应用了某条命令，其他节点不会在同一索引应用不同命令。

## 二、原稿里需要修掉的关键问题

原稿的代码能演示“选举成功、日志复制成功”的表面流程，但在并发、边界和持久化上有几处会影响正确性的缺陷：

| 原稿问题 | 后果 | 本文的处理 |
| --- | --- | --- |
| `becomeFollower` 在相同任期也把 `votedFor` 重置为 -1 | 同一任期可能重复投票，破坏 Election Safety | 只有任期严格增加时才重置 `votedFor` |
| `RequestVote` 在相同任期把 Candidate/Leader 直接降级并重置选票 | 同上，可能产生同任期多 Leader | 相同任期不因 RequestVote 降级；按 `votedFor` 和日志新旧决定是否投票 |
| Follower 转发提案时把 `votedFor` 当 Leader ID | `becomeFollower` 后 `votedFor=-1`，提案转发失败 | 单独维护 `leaderID`，客户端收到 `NotLeaderError` 后重试 |
| Candidate 把提案重新塞回容量为 1 的 channel | channel 满时死锁 | 删除该逻辑；提案只在 Leader 上追加并等待提交 |
| 每次 `becomeLeader` 启动一个读 `proposeChan` 的 goroutine | 旧 Leader 的 goroutine 泄漏，并可能消费新任期提案 | 用 `pending` map + 同步 `Propose`，提交时通知等待者 |
| `nextIndex` 每次失败只减 1 且没有下界 | 日志不一致时可能减到负数并 panic | 实现 ConflictIndex/ConflictTerm 快速回退，并保证下界为 1 |
| `commitChan` 在持锁状态下发送 | 缓冲满时阻塞复制路径，甚至死锁 | 用带缓冲的 `applyCh` 和独立 apply goroutine，发送不持锁 |
| 持久化只做 `os.Create` + `Rename`，没有 `Sync`，加载错误被忽略 | 崩溃后可能丢状态/日志，或静默使用损坏数据 | 临时文件写入 + `Sync` + `Rename`；加载错误直接返回 |
| 新 Leader 不追加 no-op | 之前任期的日志可能长期无法提交，影响后续提交 | 上任后追加当前任期空命令，按多数复制后提交 |
| 选举定时器在多个 goroutine 里 Stop/Reset，且 run loop 直接读 channel | 定时器竞态、旧 timer 事件误触发 | 统一用锁保护的 `electionDeadline`，由单个 tick 循环检查 |

这张表不是“原稿一无是处”。原稿对角色、任期、日志复制和安全性的文字说明基本正确，`lastNewEntryIndex = PrevLogIndex + len(Entries)` 的提交边界也写对了；本文保留这些概念，只替换实现。

## 三、新实现的设计

### 1. 同步状态机 + 单一锁

每个 `Node` 用一把 `sync.Mutex` 保护任期、角色、日志、提交索引、Leader 易失状态和持久化路径。所有 RPC handler 都在锁内完成状态变更，然后返回；耗时的网络调用不在锁内进行。选举、心跳和提案分别由 `tickLoop`、`replicateLoop`、`Propose` 驱动，避免原稿的 channel 事件循环难以推理的问题。

### 2. 存储

`state.json` 保存 `current_term` 和 `voted_for`，`log.json` 保存完整日志（索引 0 是 Term 0 的哨兵）。写入流程是：

```text
序列化 → 在目标目录创建临时文件 → Write → Sync → Close → Rename
```

`RequestVote` 在授予选票前持久化状态；`AppendEntries` 在改变日志后持久化日志；Leader 在追加 no-op 和客户端命令后持久化日志。加载失败会返回错误，而不是悄悄使用默认值。

### 3. 选举与心跳

`electionDeadline` 是“下一次允许发起选举的时间”。tick 循环每隔一小段时间检查：

- 非 Leader 且超过 deadline：启动一次选举；
- Leader 且超过 `nextHeartbeat`：触发一轮复制/心跳。

选举时 `votes` 从 1（自己）开始；单节点集群在启动选举后直接检查多数并成为 Leader，避免“没有 RPC 回复所以永远不赢”的边界错误。

### 4. 日志复制与提交

Leader 为每个 peer 维护 `nextIndex` 和 `matchIndex`，并用 `replicating` 防止同一 peer 的并发复制。`AppendEntries` 的回复带 `ConflictIndex`/`ConflictTerm`，Leader 据此快速跳过不匹配的日志段。

提交规则：只对 `log[idx].Term == currentTerm` 的条目计算多数；`matchIndex` 包含 Leader 自己的一票。提交后通知 `pending` 提案等待者，并唤醒 apply goroutine。

### 5. 应用到状态机

`applyCh` 按索引顺序发送 `ApplyMsg{Index, Term, Command}`。测试和 demo 可以读取它；生产代码可以在独立 goroutine 中把命令应用到 KV 状态机。`Stop` 会关闭 `stopCh`、唤醒条件变量并等待后台循环退出。

## 四、完整代码

项目结构：

```text
raft-demo/
├── go.mod
├── raft.go
├── transport.go
├── rpc_transport.go       # 可选的 net/rpc 适配器
├── raft_test.go
└── cmd/demo/main.go
```

`go.mod`：

```go
module example.com/raft-audit

go 1.27
```

### 1. 核心实现 `raft.go`

```go
package raft

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"math/rand"
	"os"
	"path/filepath"
	"sync"
	"sync/atomic"
	"time"
)

// Role is the Raft server state.
type Role int

const (
	Follower Role = iota
	Candidate
	Leader
)

func (r Role) String() string {
	switch r {
	case Follower:
		return "Follower"
	case Candidate:
		return "Candidate"
	case Leader:
		return "Leader"
	default:
		return fmt.Sprintf("Role(%d)", int(r))
	}
}

// LogEntry is one replicated command. Index 0 is a dummy entry with Term 0.
type LogEntry struct {
	Term    int    `json:"term"`
	Command string `json:"command"`
}

// ApplyMsg is delivered to the state machine in log order.
type ApplyMsg struct {
	Index   int
	Term    int
	Command string
}

type RequestVoteArgs struct {
	Term         int
	CandidateID  int
	LastLogIndex int
	LastLogTerm  int
}

type RequestVoteReply struct {
	Term        int
	VoteGranted bool
}

type AppendEntriesArgs struct {
	Term         int
	LeaderID     int
	PrevLogIndex int
	PrevLogTerm  int
	Entries      []LogEntry
	LeaderCommit int
}

type AppendEntriesReply struct {
	Term          int
	Success       bool
	ConflictIndex int
	ConflictTerm  int
}

var (
	ErrNotLeader   = errors.New("raft: not leader")
	ErrStopped     = errors.New("raft: node stopped")
	ErrUnavailable = errors.New("raft: peer unavailable")
)

// NotLeaderError carries a hint for clients; the hint can be stale.
type NotLeaderError struct {
	LeaderID int
}

func (e *NotLeaderError) Error() string {
	if e.LeaderID == 0 {
		return "raft: not leader (leader unknown)"
	}
	return fmt.Sprintf("raft: not leader (hint: %d)", e.LeaderID)
}

func (e *NotLeaderError) Unwrap() error { return ErrNotLeader }

// Transport abstracts RPC delivery. Implementations must be safe for concurrent use.
type Transport interface {
	RequestVote(ctx context.Context, peer int, args RequestVoteArgs) (RequestVoteReply, error)
	AppendEntries(ctx context.Context, peer int, args AppendEntriesArgs) (AppendEntriesReply, error)
}

type Config struct {
	ID                int
	Peers             []int // includes ID itself
	Dir               string
	Transport         Transport
	ElectionTimeout   time.Duration // base timeout; actual is randomized in [base, 2*base)
	HeartbeatInterval time.Duration
	RPCTimeout        time.Duration
	Rand              *rand.Rand
}

type persistedState struct {
	CurrentTerm int `json:"current_term"`
	VotedFor    int `json:"voted_for"`
}

type Node struct {
	mu   sync.Mutex
	cond *sync.Cond

	id        int
	peers     []int
	transport Transport
	dir       string

	electionTimeout   time.Duration
	heartbeatInterval time.Duration
	rpcTimeout        time.Duration
	rng               *rand.Rand

	role        Role
	currentTerm int
	votedFor    int
	leaderID    int
	log         []LogEntry
	commitIndex int
	lastApplied int

	nextIndex   map[int]int
	matchIndex  map[int]int
	replicating map[int]bool

	pending map[int]chan error
	applyCh chan ApplyMsg

	replicateCh      chan struct{}
	stopCh           chan struct{}
	stopped          bool
	started          bool
	wg               sync.WaitGroup
	electionDeadline time.Time
	nextHeartbeat    time.Time
	failed           error
}

func NewNode(cfg Config) (*Node, error) {
	if cfg.ID <= 0 || len(cfg.Peers) == 0 || cfg.Dir == "" || cfg.Transport == nil {
		return nil, errors.New("raft: invalid config")
	}
	containsSelf := false
	for _, p := range cfg.Peers {
		if p == cfg.ID {
			containsSelf = true
		}
	}
	if !containsSelf {
		return nil, errors.New("raft: peers must include self")
	}
	if cfg.ElectionTimeout <= 0 {
		cfg.ElectionTimeout = 300 * time.Millisecond
	}
	if cfg.HeartbeatInterval <= 0 {
		cfg.HeartbeatInterval = 100 * time.Millisecond
	}
	if cfg.RPCTimeout <= 0 {
		cfg.RPCTimeout = 200 * time.Millisecond
	}
	if cfg.Rand == nil {
		cfg.Rand = rand.New(rand.NewSource(time.Now().UnixNano() + int64(cfg.ID)))
	}
	if err := os.MkdirAll(cfg.Dir, 0o755); err != nil {
		return nil, err
	}
	currentTerm, votedFor, logEntries, err := loadStorage(cfg.Dir)
	if err != nil {
		return nil, err
	}
	n := &Node{
		id:                cfg.ID,
		peers:             append([]int(nil), cfg.Peers...),
		transport:         cfg.Transport,
		dir:               cfg.Dir,
		electionTimeout:   cfg.ElectionTimeout,
		heartbeatInterval: cfg.HeartbeatInterval,
		rpcTimeout:        cfg.RPCTimeout,
		rng:               cfg.Rand,
		role:              Follower,
		currentTerm:       currentTerm,
		votedFor:          votedFor,
		log:               logEntries,
		pending:           make(map[int]chan error),
		applyCh:           make(chan ApplyMsg, 1024),
		replicateCh:       make(chan struct{}, 1),
		stopCh:            make(chan struct{}),
	}
	n.cond = sync.NewCond(&n.mu)
	n.resetElectionDeadlineLocked()
	return n, nil
}

func (n *Node) Start() {
	n.mu.Lock()
	if n.started || n.stopped {
		n.mu.Unlock()
		return
	}
	n.started = true
	n.wg.Add(3)
	n.mu.Unlock()
	go n.tickLoop()
	go n.applyLoop()
	go n.replicateLoop()
}

func (n *Node) Stop() {
	n.mu.Lock()
	if n.stopped {
		n.mu.Unlock()
		return
	}
	n.stopped = true
	close(n.stopCh)
	n.failPendingLocked(ErrStopped)
	n.cond.Broadcast()
	n.mu.Unlock()
	n.wg.Wait()
}

func (n *Node) Applied() <-chan ApplyMsg { return n.applyCh }

func (n *Node) ID() int { return n.id }

func (n *Node) Role() Role {
	n.mu.Lock()
	defer n.mu.Unlock()
	return n.role
}

func (n *Node) CurrentTerm() int {
	n.mu.Lock()
	defer n.mu.Unlock()
	return n.currentTerm
}

func (n *Node) LeaderID() int {
	n.mu.Lock()
	defer n.mu.Unlock()
	return n.leaderID
}

func (n *Node) CommitIndex() int {
	n.mu.Lock()
	defer n.mu.Unlock()
	return n.commitIndex
}

func (n *Node) LastApplied() int {
	n.mu.Lock()
	defer n.mu.Unlock()
	return n.lastApplied
}

func (n *Node) Entry(index int) (LogEntry, bool) {
	n.mu.Lock()
	defer n.mu.Unlock()
	if index < 0 || index >= len(n.log) {
		return LogEntry{}, false
	}
	return n.log[index], true
}

func (n *Node) LogLen() int {
	n.mu.Lock()
	defer n.mu.Unlock()
	return len(n.log)
}

func (n *Node) resetElectionDeadlineLocked() {
	base := n.electionTimeout
	if base <= 0 {
		base = time.Millisecond
	}
	d := base + time.Duration(n.rng.Int63n(int64(base)))
	n.electionDeadline = time.Now().Add(d)
}

func (n *Node) tickLoop() {
	defer n.wg.Done()
	interval := n.heartbeatInterval / 2
	if interval > 10*time.Millisecond {
		interval = 10 * time.Millisecond
	}
	if interval < time.Millisecond {
		interval = time.Millisecond
	}
	ticker := time.NewTicker(interval)
	defer ticker.Stop()
	for {
		select {
		case <-n.stopCh:
			return
		case <-ticker.C:
			n.mu.Lock()
			if n.stopped || n.failed != nil {
				n.mu.Unlock()
				continue
			}
			now := time.Now()
			if n.role == Leader {
				if now.After(n.nextHeartbeat) {
					n.nextHeartbeat = now.Add(n.heartbeatInterval)
					n.mu.Unlock()
					n.triggerReplicate()
					continue
				}
			} else if now.After(n.electionDeadline) {
				n.mu.Unlock()
				go n.startElection()
				continue
			}
			n.mu.Unlock()
		}
	}
}

func (n *Node) triggerReplicate() {
	select {
	case n.replicateCh <- struct{}{}:
	default:
	}
}

func (n *Node) replicateLoop() {
	defer n.wg.Done()
	for {
		select {
		case <-n.stopCh:
			return
		case <-n.replicateCh:
			n.mu.Lock()
			if n.stopped || n.failed != nil || n.role != Leader {
				n.mu.Unlock()
				continue
			}
			peers := append([]int(nil), n.peers...)
			n.mu.Unlock()
			for _, peer := range peers {
				if peer != n.id {
					go n.replicateTo(peer)
				}
			}
		}
	}
}

func (n *Node) startElection() {
	n.mu.Lock()
	if n.stopped || n.failed != nil || n.role == Leader {
		n.mu.Unlock()
		return
	}
	n.currentTerm++
	term := n.currentTerm
	n.role = Candidate
	n.votedFor = n.id
	n.leaderID = 0
	n.resetElectionDeadlineLocked()
	if err := n.persistStateLocked(); err != nil {
		n.failLocked(err)
		n.mu.Unlock()
		return
	}
	lastIdx := len(n.log) - 1
	lastTerm := n.log[lastIdx].Term
	peers := append([]int(nil), n.peers...)
	n.mu.Unlock()

	majority := len(peers)/2 + 1
	var votes atomic.Int32
	votes.Add(1)

	for _, peer := range peers {
		if peer == n.id {
			continue
		}
		go func(peer int) {
			ctx, cancel := context.WithTimeout(context.Background(), n.rpcTimeout)
			defer cancel()
			reply, err := n.transport.RequestVote(ctx, peer, RequestVoteArgs{
				Term: term, CandidateID: n.id, LastLogIndex: lastIdx, LastLogTerm: lastTerm,
			})
			if err != nil {
				return
			}
			n.mu.Lock()
			defer n.mu.Unlock()
			if n.stopped || n.failed != nil || n.role != Candidate || n.currentTerm != term {
				return
			}
			if reply.Term > n.currentTerm {
				_ = n.stepDownLocked(reply.Term)
				return
			}
			if reply.VoteGranted {
				votes.Add(1)
				if votes.Load() >= int32(majority) {
					n.becomeLeaderLocked()
				}
			}
		}(peer)
	}

	// A single-node cluster wins immediately (no RPC reply will increment votes).
	n.mu.Lock()
	if n.role == Candidate && n.currentTerm == term && votes.Load() >= int32(majority) {
		n.becomeLeaderLocked()
	}
	n.mu.Unlock()
}

func (n *Node) becomeLeaderLocked() {
	if n.role != Candidate {
		return
	}
	n.role = Leader
	n.leaderID = n.id
	n.nextIndex = make(map[int]int, len(n.peers))
	n.matchIndex = make(map[int]int, len(n.peers))
	n.replicating = make(map[int]bool, len(n.peers))
	n.log = append(n.log, LogEntry{Term: n.currentTerm, Command: ""}) // no-op entry
	if err := n.persistLogLocked(); err != nil {
		n.failLocked(err)
		return
	}
	for _, peer := range n.peers {
		n.nextIndex[peer] = len(n.log)
		n.matchIndex[peer] = 0
	}
	n.nextHeartbeat = time.Now()
	n.triggerReplicate()
}

func (n *Node) stepDownLocked(term int) error {
	if term < n.currentTerm {
		return nil
	}
	oldTerm := n.currentTerm
	wasLeader := n.role == Leader
	if term > n.currentTerm {
		n.currentTerm = term
		n.votedFor = -1
	}
	n.role = Follower
	n.leaderID = 0
	n.resetElectionDeadlineLocked()
	if wasLeader {
		n.failPendingLocked(ErrNotLeader)
	}
	if term > oldTerm {
		if err := n.persistStateLocked(); err != nil {
			return err
		}
	}
	return nil
}

func (n *Node) failPendingLocked(err error) {
	for idx, ch := range n.pending {
		select {
		case ch <- err:
		default:
		}
		delete(n.pending, idx)
	}
}

func (n *Node) notifyPendingLocked() {
	for idx, ch := range n.pending {
		if idx <= n.commitIndex {
			select {
			case ch <- nil:
			default:
			}
			delete(n.pending, idx)
		}
	}
}

func (n *Node) failLocked(err error) {
	if n.failed == nil {
		n.failed = err
	}
	n.failPendingLocked(err)
	n.cond.Broadcast()
}

func (n *Node) persistStateLocked() error {
	if n.failed != nil {
		return n.failed
	}
	data, err := json.Marshal(persistedState{CurrentTerm: n.currentTerm, VotedFor: n.votedFor})
	if err != nil {
		n.failLocked(err)
		return err
	}
	if err := atomicWrite(n.statePath(), data); err != nil {
		n.failLocked(err)
		return err
	}
	return nil
}

func (n *Node) persistLogLocked() error {
	if n.failed != nil {
		return n.failed
	}
	data, err := json.Marshal(n.log)
	if err != nil {
		n.failLocked(err)
		return err
	}
	if err := atomicWrite(n.logPath(), data); err != nil {
		n.failLocked(err)
		return err
	}
	return nil
}

func (n *Node) statePath() string { return filepath.Join(n.dir, "state.json") }
func (n *Node) logPath() string   { return filepath.Join(n.dir, "log.json") }

func loadStorage(dir string) (int, int, []LogEntry, error) {
	currentTerm, votedFor := 0, -1
	if data, err := os.ReadFile(filepath.Join(dir, "state.json")); err == nil && len(data) > 0 {
		var st persistedState
		if err := json.Unmarshal(data, &st); err != nil {
			return 0, -1, nil, fmt.Errorf("load state: %w", err)
		}
		currentTerm, votedFor = st.CurrentTerm, st.VotedFor
	} else if err != nil && !os.IsNotExist(err) {
		return 0, -1, nil, err
	}
	logEntries := []LogEntry{{Term: 0}}
	if data, err := os.ReadFile(filepath.Join(dir, "log.json")); err == nil && len(data) > 0 {
		if err := json.Unmarshal(data, &logEntries); err != nil {
			return 0, -1, nil, fmt.Errorf("load log: %w", err)
		}
		if len(logEntries) == 0 || logEntries[0].Term != 0 {
			logEntries = append([]LogEntry{{Term: 0}}, logEntries...)
		}
	} else if err != nil && !os.IsNotExist(err) {
		return 0, -1, nil, err
	}
	return currentTerm, votedFor, logEntries, nil
}

func atomicWrite(path string, data []byte) error {
	dir := filepath.Dir(path)
	if err := os.MkdirAll(dir, 0o755); err != nil {
		return err
	}
	f, err := os.CreateTemp(dir, ".raft-*.tmp")
	if err != nil {
		return err
	}
	tmp := f.Name()
	defer os.Remove(tmp)
	if _, err := f.Write(data); err != nil {
		_ = f.Close()
		return err
	}
	if err := f.Sync(); err != nil {
		_ = f.Close()
		return err
	}
	if err := f.Close(); err != nil {
		return err
	}
	return os.Rename(tmp, path)
}

func (n *Node) HandleRequestVote(args RequestVoteArgs) (RequestVoteReply, error) {
	n.mu.Lock()
	defer n.mu.Unlock()
	reply := RequestVoteReply{Term: n.currentTerm}
	if n.stopped {
		return reply, ErrStopped
	}
	if n.failed != nil {
		return reply, n.failed
	}
	if args.Term < n.currentTerm {
		return reply, nil
	}
	if args.Term > n.currentTerm {
		if err := n.stepDownLocked(args.Term); err != nil {
			return reply, err
		}
	}
	lastIdx := len(n.log) - 1
	lastTerm := n.log[lastIdx].Term
	upToDate := args.LastLogTerm > lastTerm ||
		(args.LastLogTerm == lastTerm && args.LastLogIndex >= lastIdx)
	if (n.votedFor == -1 || n.votedFor == args.CandidateID) && upToDate {
		n.votedFor = args.CandidateID
		if err := n.persistStateLocked(); err != nil {
			return reply, err
		}
		n.resetElectionDeadlineLocked()
		reply.VoteGranted = true
	}
	reply.Term = n.currentTerm
	return reply, nil
}

func (n *Node) HandleAppendEntries(args AppendEntriesArgs) (AppendEntriesReply, error) {
	n.mu.Lock()
	defer n.mu.Unlock()
	reply := AppendEntriesReply{Term: n.currentTerm}
	if n.stopped {
		return reply, ErrStopped
	}
	if n.failed != nil {
		return reply, n.failed
	}
	if args.Term < n.currentTerm {
		return reply, nil
	}
	if args.Term > n.currentTerm {
		if err := n.stepDownLocked(args.Term); err != nil {
			return reply, err
		}
	}
	if n.role != Follower {
		n.role = Follower
		n.failPendingLocked(ErrNotLeader)
	}
	n.leaderID = args.LeaderID
	n.resetElectionDeadlineLocked()

	if args.PrevLogIndex < 0 || args.PrevLogIndex >= len(n.log) {
		reply.ConflictIndex = len(n.log)
		return reply, nil
	}
	if n.log[args.PrevLogIndex].Term != args.PrevLogTerm {
		ct := n.log[args.PrevLogIndex].Term
		ci := args.PrevLogIndex
		for ci > 0 && n.log[ci-1].Term == ct {
			ci--
		}
		reply.ConflictIndex, reply.ConflictTerm = ci, ct
		return reply, nil
	}

	changed := false
	for i, entry := range args.Entries {
		idx := args.PrevLogIndex + 1 + i
		if idx < len(n.log) {
			if n.log[idx].Term != entry.Term {
				n.log = n.log[:idx]
				changed = true
			} else {
				continue
			}
		}
		n.log = append(n.log, entry)
		changed = true
	}
	if changed {
		if err := n.persistLogLocked(); err != nil {
			return reply, err
		}
	}
	if args.LeaderCommit > n.commitIndex {
		lastNew := args.PrevLogIndex + len(args.Entries)
		if lastNew >= len(n.log) {
			lastNew = len(n.log) - 1
		}
		if args.LeaderCommit < lastNew {
			lastNew = args.LeaderCommit
		}
		if lastNew > n.commitIndex {
			n.commitIndex = lastNew
			n.notifyPendingLocked()
			n.cond.Broadcast()
		}
	}
	reply.Success = true
	reply.Term = n.currentTerm
	return reply, nil
}

func (n *Node) replicateTo(peer int) {
	for {
		n.mu.Lock()
		if n.stopped || n.failed != nil || n.role != Leader {
			n.mu.Unlock()
			return
		}
		if n.replicating[peer] {
			n.mu.Unlock()
			return
		}
		n.replicating[peer] = true
		ni := n.nextIndex[peer]
		if ni < 1 {
			ni = 1
		}
		if ni > len(n.log) {
			ni = len(n.log)
		}
		prev := ni - 1
		entries := append([]LogEntry(nil), n.log[ni:]...)
		args := AppendEntriesArgs{
			Term: n.currentTerm, LeaderID: n.id,
			PrevLogIndex: prev, PrevLogTerm: n.log[prev].Term,
			Entries: entries, LeaderCommit: n.commitIndex,
		}
		term := n.currentTerm
		n.mu.Unlock()

		ctx, cancel := context.WithTimeout(context.Background(), n.rpcTimeout)
		reply, err := n.transport.AppendEntries(ctx, peer, args)
		cancel()

		n.mu.Lock()
		if n.stopped || n.failed != nil || n.role != Leader || n.currentTerm != term {
			delete(n.replicating, peer)
			n.mu.Unlock()
			return
		}
		if err != nil {
			delete(n.replicating, peer)
			n.mu.Unlock()
			return
		}
		if reply.Term > n.currentTerm {
			delete(n.replicating, peer)
			_ = n.stepDownLocked(reply.Term)
			n.mu.Unlock()
			return
		}
		if reply.Success {
			newNext := prev + len(entries) + 1
			if newNext > n.nextIndex[peer] {
				n.nextIndex[peer] = newNext
			}
			newMatch := prev + len(entries)
			if newMatch > n.matchIndex[peer] {
				n.matchIndex[peer] = newMatch
			}
			n.advanceCommitLocked()
			more := n.nextIndex[peer] < len(n.log)
			delete(n.replicating, peer)
			n.mu.Unlock()
			if more {
				continue
			}
			return
		}
		next := n.nextIndex[peer]
		if reply.ConflictTerm == 0 {
			next = reply.ConflictIndex
		} else {
			found := -1
			for i := len(n.log) - 1; i >= 1; i-- {
				if n.log[i].Term == reply.ConflictTerm {
					found = i
					break
				}
			}
			if found >= 0 {
				next = found + 1
			} else {
				next = reply.ConflictIndex
			}
		}
		if next < 1 {
			next = 1
		}
		if next > len(n.log) {
			next = len(n.log)
		}
		n.nextIndex[peer] = next
		delete(n.replicating, peer)
		n.mu.Unlock()
	}
}

func (n *Node) advanceCommitLocked() {
	old := n.commitIndex
	for idx := n.commitIndex + 1; idx < len(n.log); idx++ {
		if n.log[idx].Term != n.currentTerm {
			continue
		}
		count := 1
		for _, peer := range n.peers {
			if peer != n.id && n.matchIndex[peer] >= idx {
				count++
			}
		}
		if count > len(n.peers)/2 {
			n.commitIndex = idx
		}
	}
	if n.commitIndex > old {
		n.notifyPendingLocked()
		n.cond.Broadcast()
	}
}

// Propose appends a command on the leader and waits until it is committed.
func (n *Node) Propose(ctx context.Context, command string) (int, error) {
	n.mu.Lock()
	if n.stopped {
		n.mu.Unlock()
		return 0, ErrStopped
	}
	if n.failed != nil {
		err := n.failed
		n.mu.Unlock()
		return 0, err
	}
	if n.role != Leader {
		hint := n.leaderID
		n.mu.Unlock()
		return 0, &NotLeaderError{LeaderID: hint}
	}
	idx := len(n.log)
	n.log = append(n.log, LogEntry{Term: n.currentTerm, Command: command})
	if err := n.persistLogLocked(); err != nil {
		n.log = n.log[:idx]
		n.mu.Unlock()
		return 0, err
	}
	ch := make(chan error, 1)
	n.pending[idx] = ch
	if len(n.peers) == 1 {
		n.advanceCommitLocked()
	}
	n.mu.Unlock()
	n.triggerReplicate()

	select {
	case err := <-ch:
		return idx, err
	case <-ctx.Done():
		n.mu.Lock()
		delete(n.pending, idx)
		n.mu.Unlock()
		return idx, ctx.Err()
	case <-n.stopCh:
		return idx, ErrStopped
	}
}

func (n *Node) applyLoop() {
	defer n.wg.Done()
	for {
		n.mu.Lock()
		for !n.stopped && n.lastApplied >= n.commitIndex {
			n.cond.Wait()
		}
		if n.stopped {
			n.mu.Unlock()
			return
		}
		from := n.lastApplied + 1
		to := n.commitIndex
		entries := append([]LogEntry(nil), n.log[from:to+1]...)
		n.mu.Unlock()
		for i, entry := range entries {
			select {
			case n.applyCh <- ApplyMsg{Index: from + i, Term: entry.Term, Command: entry.Command}:
			case <-n.stopCh:
				return
			}
			n.mu.Lock()
			n.lastApplied = from + i
			n.mu.Unlock()
		}
	}
}
```

### 2. 内存传输 `transport.go`

```go
package raft

import (
	"context"
	"sync"
)

// Network is an in-memory transport for tests and the runnable demo.
type Network struct {
	mu      sync.RWMutex
	nodes   map[int]*Node
	blocked map[[2]int]bool
}

func NewNetwork() *Network {
	return &Network{nodes: make(map[int]*Node), blocked: make(map[[2]int]bool)}
}

func (net *Network) Register(id int, node *Node) {
	net.mu.Lock()
	defer net.mu.Unlock()
	net.nodes[id] = node
}

func (net *Network) Unregister(id int) {
	net.mu.Lock()
	defer net.mu.Unlock()
	delete(net.nodes, id)
}

func (net *Network) Block(from, to int) {
	net.mu.Lock()
	defer net.mu.Unlock()
	net.blocked[[2]int{from, to}] = true
}

func (net *Network) Unblock(from, to int) {
	net.mu.Lock()
	defer net.mu.Unlock()
	delete(net.blocked, [2]int{from, to})
}

func (net *Network) Isolate(id int) {
	net.mu.Lock()
	defer net.mu.Unlock()
	for peer := range net.nodes {
		if peer != id {
			net.blocked[[2]int{id, peer}] = true
			net.blocked[[2]int{peer, id}] = true
		}
	}
}

func (net *Network) Heal() {
	net.mu.Lock()
	defer net.mu.Unlock()
	net.blocked = make(map[[2]int]bool)
}

func (net *Network) get(from, to int) (*Node, bool) {
	net.mu.RLock()
	defer net.mu.RUnlock()
	if net.blocked[[2]int{from, to}] {
		return nil, false
	}
	return net.nodes[to], true
}

// LocalTransport binds a source node ID to a Network.
type LocalTransport struct {
	from int
	net  *Network
}

func NewLocalTransport(from int, net *Network) *LocalTransport {
	return &LocalTransport{from: from, net: net}
}

func (t *LocalTransport) RequestVote(ctx context.Context, peer int, args RequestVoteArgs) (RequestVoteReply, error) {
	select {
	case <-ctx.Done():
		return RequestVoteReply{}, ctx.Err()
	default:
	}
	node, allowed := t.net.get(t.from, peer)
	if !allowed || node == nil {
		return RequestVoteReply{}, ErrUnavailable
	}
	return node.HandleRequestVote(args)
}

func (t *LocalTransport) AppendEntries(ctx context.Context, peer int, args AppendEntriesArgs) (AppendEntriesReply, error) {
	select {
	case <-ctx.Done():
		return AppendEntriesReply{}, ctx.Err()
	default:
	}
	node, allowed := t.net.get(t.from, peer)
	if !allowed || node == nil {
		return AppendEntriesReply{}, ErrUnavailable
	}
	return node.HandleAppendEntries(args)
}
```

### 3. `net/rpc` 适配器 `rpc_transport.go`

```go
package raft

import (
	"context"
	"net"
	"net/rpc"
	"time"
)

// RPCServer adapts Node handlers to net/rpc's method signature.
type RPCServer struct {
	node *Node
}

func (s *RPCServer) RequestVote(args RequestVoteArgs, reply *RequestVoteReply) error {
	r, err := s.node.HandleRequestVote(args)
	if err == nil {
		*reply = r
	}
	return err
}

func (s *RPCServer) AppendEntries(args AppendEntriesArgs, reply *AppendEntriesReply) error {
	r, err := s.node.HandleAppendEntries(args)
	if err == nil {
		*reply = r
	}
	return err
}

// ServeRPC registers a node and serves connections until the listener fails.
func ServeRPC(l net.Listener, node *Node) error {
	srv := rpc.NewServer()
	if err := srv.RegisterName("Raft", &RPCServer{node: node}); err != nil {
		return err
	}
	for {
		conn, err := l.Accept()
		if err != nil {
			return err
		}
		go srv.ServeConn(conn)
	}
}

// RPCTransport calls a remote node's net/rpc server.
type RPCTransport struct {
	addrs   map[int]string
	timeout time.Duration
}

func NewRPCTransport(addrs map[int]string, timeout time.Duration) *RPCTransport {
	if timeout <= 0 {
		timeout = time.Second
	}
	return &RPCTransport{addrs: addrs, timeout: timeout}
}

func (t *RPCTransport) RequestVote(ctx context.Context, peer int, args RequestVoteArgs) (RequestVoteReply, error) {
	var reply RequestVoteReply
	err := t.call(ctx, peer, "Raft.RequestVote", args, &reply)
	return reply, err
}

func (t *RPCTransport) AppendEntries(ctx context.Context, peer int, args AppendEntriesArgs) (AppendEntriesReply, error) {
	var reply AppendEntriesReply
	err := t.call(ctx, peer, "Raft.AppendEntries", args, &reply)
	return reply, err
}

func (t *RPCTransport) call(ctx context.Context, peer int, method string, args, reply any) error {
	addr, ok := t.addrs[peer]
	if !ok {
		return ErrUnavailable
	}
	dialer := net.Dialer{Timeout: t.timeout}
	conn, err := dialer.DialContext(ctx, "tcp", addr)
	if err != nil {
		return err
	}
	client := rpc.NewClient(conn)
	defer client.Close()
	done := make(chan error, 1)
	go func() { done <- client.Call(method, args, reply) }()
	select {
	case err := <-done:
		return err
	case <-ctx.Done():
		_ = client.Close()
		return ctx.Err()
	}
}
```

### 4. 测试 `raft_test.go`

```go
package raft

import (
	"context"
	"errors"
	"testing"
	"time"
)

func newCluster(t *testing.T, count int) (*Network, []*Node) {
	t.Helper()
	net := NewNetwork()
	ids := make([]int, count)
	for i := range ids {
		ids[i] = i + 1
	}
	nodes := make([]*Node, count)
	for i := 0; i < count; i++ {
		id := i + 1
		n, err := NewNode(Config{
			ID: id, Peers: ids, Dir: t.TempDir(),
			Transport:         &LocalTransport{from: id, net: net},
			ElectionTimeout:   80 * time.Millisecond,
			HeartbeatInterval: 20 * time.Millisecond,
			RPCTimeout:        100 * time.Millisecond,
		})
		if err != nil {
			t.Fatalf("new node %d: %v", id, err)
		}
		net.Register(id, n)
		nodes[i] = n
	}
	for _, n := range nodes {
		n.Start()
	}
	t.Cleanup(func() {
		for _, n := range nodes {
			n.Stop()
		}
	})
	return net, nodes
}

func waitLeader(t *testing.T, nodes []*Node, timeout time.Duration) *Node {
	t.Helper()
	deadline := time.Now().Add(timeout)
	for time.Now().Before(deadline) {
		var leaders []*Node
		for _, n := range nodes {
			if n.Role() == Leader {
				leaders = append(leaders, n)
			}
		}
		if len(leaders) == 1 {
			return leaders[0]
		}
		time.Sleep(10 * time.Millisecond)
	}
	t.Fatalf("no single leader within %s", timeout)
	return nil
}

func waitEntry(t *testing.T, nodes []*Node, index int, command string, timeout time.Duration) {
	t.Helper()
	deadline := time.Now().Add(timeout)
	for time.Now().Before(deadline) {
		ok := true
		for _, n := range nodes {
			if n.LastApplied() < index {
				ok = false
				break
			}
			entry, exists := n.Entry(index)
			if !exists || entry.Command != command {
				ok = false
				break
			}
		}
		if ok {
			return
		}
		time.Sleep(10 * time.Millisecond)
	}
	t.Fatalf("entry %d %q not applied on all nodes within %s", index, command, timeout)
}

func TestElectionSafety(t *testing.T) {
	_, nodes := newCluster(t, 3)
	leader := waitLeader(t, nodes, 3*time.Second)
	term := leader.CurrentTerm()
	time.Sleep(100 * time.Millisecond)

	leaders := 0
	for _, n := range nodes {
		if n.Role() == Leader {
			leaders++
			if n.CurrentTerm() != term {
				t.Fatalf("leader term %d, want %d", n.CurrentTerm(), term)
			}
		}
	}
	if leaders != 1 {
		t.Fatalf("got %d leaders, want 1", leaders)
	}
}

func TestLogReplication(t *testing.T) {
	_, nodes := newCluster(t, 3)
	leader := waitLeader(t, nodes, 3*time.Second)

	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()
	idx1, err := leader.Propose(ctx, "set a 1")
	if err != nil {
		t.Fatalf("propose 1: %v", err)
	}
	idx2, err := leader.Propose(ctx, "set b 2")
	if err != nil {
		t.Fatalf("propose 2: %v", err)
	}
	if idx1 < 2 || idx2 != idx1+1 {
		t.Fatalf("unexpected indexes: %d %d", idx1, idx2)
	}
	waitEntry(t, nodes, idx1, "set a 1", 3*time.Second)
	waitEntry(t, nodes, idx2, "set b 2", 3*time.Second)
}

func TestLeaderFailover(t *testing.T) {
	net, nodes := newCluster(t, 3)
	leader := waitLeader(t, nodes, 3*time.Second)
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()
	idx, err := leader.Propose(ctx, "set before")
	if err != nil {
		t.Fatalf("propose before: %v", err)
	}
	waitEntry(t, nodes, idx, "set before", 3*time.Second)

	oldID := leader.LeaderID()
	leader.Stop()
	net.Unregister(oldID)
	remaining := make([]*Node, 0, 2)
	for _, n := range nodes {
		if n != leader {
			remaining = append(remaining, n)
		}
	}
	newLeader := waitLeader(t, remaining, 3*time.Second)
	entry, ok := newLeader.Entry(idx)
	if !ok || entry.Command != "set before" {
		t.Fatalf("committed entry lost after failover: %+v %v", entry, ok)
	}
	idx2, err := newLeader.Propose(ctx, "set after")
	if err != nil {
		t.Fatalf("propose after: %v", err)
	}
	waitEntry(t, remaining, idx2, "set after", 3*time.Second)
}

func TestPartitionPreventsCommit(t *testing.T) {
	net, nodes := newCluster(t, 3)
	leader := waitLeader(t, nodes, 3*time.Second)
	net.Isolate(leader.LeaderID())
	before := leader.CommitIndex()
	ctx, cancel := context.WithTimeout(context.Background(), 150*time.Millisecond)
	defer cancel()
	if _, err := leader.Propose(ctx, "blocked"); err == nil {
		t.Fatal("proposal unexpectedly committed while isolated")
	}
	if got := leader.CommitIndex(); got != before {
		t.Fatalf("commit index changed while isolated: %d -> %d", before, got)
	}
	net.Heal()
}

func TestVoteOnePerTerm(t *testing.T) {
	net := NewNetwork()
	n, err := NewNode(Config{
		ID: 1, Peers: []int{1, 2, 3}, Dir: t.TempDir(),
		Transport: &LocalTransport{from: 1, net: net},
	})
	if err != nil {
		t.Fatal(err)
	}
	r1, err := n.HandleRequestVote(RequestVoteArgs{Term: 1, CandidateID: 2})
	if err != nil || !r1.VoteGranted {
		t.Fatalf("first vote: %+v %v", r1, err)
	}
	r2, err := n.HandleRequestVote(RequestVoteArgs{Term: 1, CandidateID: 3})
	if err != nil || r2.VoteGranted {
		t.Fatalf("second vote in same term should be rejected: %+v %v", r2, err)
	}
	r3, err := n.HandleRequestVote(RequestVoteArgs{Term: 2, CandidateID: 3})
	if err != nil || !r3.VoteGranted {
		t.Fatalf("new term vote should be granted: %+v %v", r3, err)
	}
}

func TestAppendEntriesConflictAndCommitBoundary(t *testing.T) {
	net := NewNetwork()
	n, err := NewNode(Config{
		ID: 1, Peers: []int{1, 2, 3}, Dir: t.TempDir(),
		Transport: &LocalTransport{from: 1, net: net},
	})
	if err != nil {
		t.Fatal(err)
	}
	n.mu.Lock()
	n.log = []LogEntry{
		{Term: 0},
		{Term: 1, Command: "a"},
		{Term: 1, Command: "b"},
		{Term: 1, Command: "extra"},
	}
	n.mu.Unlock()

	reply, err := n.HandleAppendEntries(AppendEntriesArgs{
		Term: 1, LeaderID: 2, PrevLogIndex: 1, PrevLogTerm: 1,
		Entries:      []LogEntry{{Term: 2, Command: "c"}},
		LeaderCommit: 2,
	})
	if err != nil || !reply.Success {
		t.Fatalf("append entries: %+v %v", reply, err)
	}
	if got := n.LogLen(); got != 3 {
		t.Fatalf("log length = %d, want 3", got)
	}
	if e, _ := n.Entry(2); e.Command != "c" || e.Term != 2 {
		t.Fatalf("entry 2 = %+v", e)
	}
	if got := n.CommitIndex(); got != 2 {
		t.Fatalf("commit index = %d, want 2", got)
	}

	// Extra suffix must not be committed by a heartbeat whose last new entry is 2.
	n.mu.Lock()
	n.log = append(n.log, LogEntry{Term: 3, Command: "extra-uncommitted"})
	n.mu.Unlock()
	reply, err = n.HandleAppendEntries(AppendEntriesArgs{
		Term: 1, LeaderID: 2, PrevLogIndex: 2, PrevLogTerm: 2,
		Entries: nil, LeaderCommit: 2,
	})
	if err != nil || !reply.Success {
		t.Fatalf("heartbeat: %+v %v", reply, err)
	}
	if got := n.CommitIndex(); got != 2 {
		t.Fatalf("heartbeat committed extra suffix: commit index = %d", got)
	}
}

func TestPersistenceRoundTrip(t *testing.T) {
	dir := t.TempDir()
	net := NewNetwork()
	n1, err := NewNode(Config{
		ID: 1, Peers: []int{1}, Dir: dir,
		Transport:         &LocalTransport{from: 1, net: net},
		ElectionTimeout:   40 * time.Millisecond,
		HeartbeatInterval: 10 * time.Millisecond,
		RPCTimeout:        100 * time.Millisecond,
	})
	if err != nil {
		t.Fatal(err)
	}
	net.Register(1, n1)
	n1.Start()
	leader := waitLeader(t, []*Node{n1}, 2*time.Second)
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()
	idx, err := leader.Propose(ctx, "persist me")
	if err != nil {
		t.Fatalf("propose: %v", err)
	}
	waitEntry(t, []*Node{n1}, idx, "persist me", 2*time.Second)
	term := n1.CurrentTerm()
	n1.Stop()
	net.Unregister(1)

	n2, err := NewNode(Config{
		ID: 1, Peers: []int{1}, Dir: dir,
		Transport: &LocalTransport{from: 1, net: net},
	})
	if err != nil {
		t.Fatal(err)
	}
	if got := n2.CurrentTerm(); got != term {
		t.Fatalf("reloaded term = %d, want %d", got, term)
	}
	if e, ok := n2.Entry(idx); !ok || e.Command != "persist me" {
		t.Fatalf("reloaded entry = %+v %v", e, ok)
	}
}

func TestProposeOnFollower(t *testing.T) {
	_, nodes := newCluster(t, 3)
	leader := waitLeader(t, nodes, 3*time.Second)
	var follower *Node
	for _, n := range nodes {
		if n != leader {
			follower = n
			break
		}
	}
	_, err := follower.Propose(context.Background(), "x")
	if !errors.Is(err, ErrNotLeader) {
		t.Fatalf("follower propose error = %v, want ErrNotLeader", err)
	}
}
```

### 5. 三节点演示 `cmd/demo/main.go`

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"path/filepath"
	"time"

	raft "example.com/raft-audit"
)

func main() {
	dir, err := os.MkdirTemp("", "raft-demo-*")
	if err != nil {
		log.Fatal(err)
	}
	defer os.RemoveAll(dir)

	net := raft.NewNetwork()
	ids := []int{1, 2, 3}
	nodes := make([]*raft.Node, 0, len(ids))
	for _, id := range ids {
		n, err := raft.NewNode(raft.Config{
			ID: id, Peers: ids, Dir: filepath.Join(dir, fmt.Sprintf("node-%d", id)),
			Transport:         raft.NewLocalTransport(id, net),
			ElectionTimeout:   80 * time.Millisecond,
			HeartbeatInterval: 20 * time.Millisecond,
			RPCTimeout:        100 * time.Millisecond,
		})
		if err != nil {
			log.Fatal(err)
		}
		net.Register(id, n)
		nodes = append(nodes, n)
	}
	for _, n := range nodes {
		n.Start()
	}
	defer func() {
		for _, n := range nodes {
			n.Stop()
		}
	}()

	var leader *raft.Node
	deadline := time.Now().Add(3 * time.Second)
	for time.Now().Before(deadline) {
		for _, n := range nodes {
			if n.Role() == raft.Leader {
				leader = n
			}
		}
		if leader != nil {
			break
		}
		time.Sleep(10 * time.Millisecond)
	}
	if leader == nil {
		log.Fatal("no leader elected")
	}

	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()
	index, err := leader.Propose(ctx, "set key=value")
	if err != nil {
		log.Fatal(err)
	}

	for _, n := range nodes {
		for n.LastApplied() < index {
			time.Sleep(10 * time.Millisecond)
		}
		entry, _ := n.Entry(index)
		fmt.Printf("node %d: index=%d term=%d command=%q\n", n.ID(), index, entry.Term, entry.Command)
	}
}
```

## 五、运行与验证

把上面的文件按目录保存后执行：

```bash
go mod tidy
go test ./...
go test -count=10 ./...
go vet ./...
go run ./cmd/demo
```

本次验证的预期结果：

```text
ok   example.com/raft-audit
ok   example.com/raft-audit/cmd/demo [no test files]
```

演示输出（Leader 和任期可能随选举随机性变化）：

```text
node 1: index=2 term=1 command="set key=value"
node 2: index=2 term=1 command="set key=value"
node 3: index=2 term=1 command="set key=value"
```

索引 1 是 Leader 上任后追加的 no-op，索引 2 是客户端命令。测试覆盖：

| 测试 | 验证点 |
| --- | --- |
| `TestElectionSafety` | 三节点最终只有一个 Leader，且任期一致 |
| `TestLogReplication` | 连续提案在所有节点按相同索引/命令应用 |
| `TestLeaderFailover` | Leader 停止后重新选举，已提交日志保留，新提案可提交 |
| `TestPartitionPreventsCommit` | 隔离 Leader 后提案无法获得多数，提交索引不前进 |
| `TestVoteOnePerTerm` | 同一任期只投一票，更高任期可重新投票 |
| `TestAppendEntriesConflictAndCommitBoundary` | 冲突日志截断；心跳不会提交 Follower 多出的未提交后缀 |
| `TestPersistenceRoundTrip` | 重启后任期和日志恢复 |
| `TestProposeOnFollower` | 非 Leader 提案返回 `ErrNotLeader` |

`rpc_transport.go` 编译通过，但本次测试使用的是 `LocalTransport`；真实 TCP 集群还需要为每个节点启动 listener、把 `RPCTransport` 的地址表配置正确，并处理 TLS/认证、超时和连接池。`net/rpc` 的 gob 编码只适合可信内网或实验环境；生产环境应使用 gRPC/HTTP2、mTLS 和成熟的 Raft 库。

## 六、这套实现的边界

它足以用于理解 Raft 和做单机/内存网络实验，但不是一个完整的生产级 Raft：

- **没有快照和日志压缩**：日志会无限增长；真实系统需要 InstallSnapshot RPC 和状态机快照。
- **没有成员变更**：`peers` 启动后固定；生产系统需要 joint consensus 或单节点变更协议。
- **没有客户端请求去重**：客户端重试可能重复应用命令；需要客户端 ID + 序列号去重。
- **没有线性一致读**：Leader 直接读本地状态机可能读到旧值；需要 ReadIndex/LeaseRead 等机制。
- **没有日志/状态校验和**：JSON 文件损坏会被检测为解析错误，但没有 WAL 级校验和与损坏恢复策略。
- **网络传输未做安全加固**：`RPCTransport` 没有 TLS、认证、限流和连接复用。

理解这些边界，比把实验代码直接部署到生产更重要。实际项目可以对照 etcd/raft、Hashicorp Raft 的接口和测试，再逐步补齐快照、成员变更和线性一致读。

## 七、参考

- [In Search of an Understandable Consensus Algorithm（Raft 论文）](https://raft.github.io/raft.pdf)
- [Raft 官方网站](https://raft.github.io/)
- [etcd/raft 源码与文档](https://github.com/etcd-io/raft)
- [MIT 6.824 分布式系统实验](https://pdos.csail.mit.edu/6.824/)
- [Go `net/rpc` 文档](https://pkg.go.dev/net/rpc)
- [Go `encoding/json` 文档](https://pkg.go.dev/encoding/json)

> 验证记录：2026-12 在 Windows + Go 1.27.0 上执行 `go test ./...`（8 个测试通过）、`go test -count=10 ./...`、`go vet ./...`、`go run ./cmd/demo`；`-race` 因环境无 CGO 未执行。外部网络 RPC 适配器只做了编译验证，未做跨进程集成测试。
