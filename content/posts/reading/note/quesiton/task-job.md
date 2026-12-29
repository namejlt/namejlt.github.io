---
title: "如何快速设计一个任务调度系统"
date: 2025-06-13T11:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: false
usePageBundles: true
categories: ["阅读/笔记/问题"]
tags: ["调度系统", "golang"]
---

## 问题


现有业务中存在很多指定时间执行和循环时间执行的任务，这些任务需要被调度执行，并且需要被管理，比如查看任务状态，查看任务日志，查看任务执行时间，查看任务执行结果等等。
这里需要一个任务调度系统去实现它，而一个功能完备的任务调度系统如何快速实现？


## 回答

> **审校说明（截至 2026-12 核对）**：本文保留“核心机制 → 最小实现 → XXL-JOB 风格骨架 → 运行”的教学顺序，但需要先纠正三个容易误导的预期：
>
> 1. **“抢到锁”不等于“只执行一次”，也不等于“只触发一次”。** 第 3 节原稿的锁只保护“加载任务条目”，多个调度器仍会各自注册并触发本地 cron；而且原实现没有锁续期、fencing token 和触发幂等键。下面的单机示例已修正能直接复现的 bug，多实例正确性按 [2.7 生产化边界](#27-生产化边界与-2026-12-核对) 改造。
> 2. **这是教学骨架，不是可直接投产的完整平台。** 第 2、3 节仍省略导入、校验、认证、重试队列、持久化触发记录等工程部分；第 3 节只演示 Cron、固定间隔、HTTP/Shell/Go 函数执行，**不实现**一次性任务的完整生命周期、DAG 依赖、真正的分片广播和跨节点 exactly-once。代码块抽样说明了更正后的核心契约，最小验证范围见第 4 节。
> 3. **示例的调度时间统一采用 UTC，并使用 6 字段 cron（第 1 位是秒）。** 做业务日历时必须另存 IANA 时区；不要照抄 `time.Local` 后假设跨时区、夏令时和故障恢复都自动正确。时间和 misfire 语义见 2.7。

### 1. 核心机制是什么

一个功能完备的任务调度系统，其核心机制围绕着**任务**的生命周期管理和**分布式协调**展开。它主要由以下几个核心组件及其相互协作机制构成：

#### 1.1 任务 (Job/Task)

*   **定义**: 任务是调度系统的基本工作单元。它包含了需要被执行的具体逻辑、执行策略和相关配置。
*   **关键属性**:
    *   **任务 ID**: 唯一标识一个任务。
    *   **任务名称/描述**: 用于识别和理解任务的用途。
    *   **任务类型**: 指明任务的具体执行方式，例如 HTTP 回调、Shell 命令、Go 函数调用、RPC 调用等。
    *   **调度策略**: 定义任务的触发方式，常见的有：
        *   **定时任务**: 在指定时间点或按照 Cron 表达式周期性执行。
        *   **循环任务**: 每隔固定时间间隔执行一次。
        *   **一次性任务**: 在某个 UTC 时刻或延迟一段时间后只执行一次，完成（成功、失败终止或取消）后不再排期。
        *   **依赖任务**: 依赖其他任务执行成功后触发。
    *   **执行参数**: 任务执行时所需的输入参数。
    *   **路由策略**: 在有多个执行器时，任务如何被分发到哪个执行器上执行（如随机、轮询、指定机器等）。
    *   **超时时间**: 一次执行允许消耗的时间预算。超时后应主动请求取消，但对已发出 HTTP 请求、已写外部系统的影响，只能在取消确认或对账后判定。
    *   **重试策略**: 任务失败后的重试次数和间隔。
    *   **幂等键与并发策略**: 同一条逻辑触发重复投递时如何合并；同一任务是否允许重叠执行、串行、丢弃或覆盖。
*   **状态**: 必须区分“任务定义状态”（如启用、暂停）和“一次执行的状态”（如排队、运行中、成功、失败、未知）。原稿用同一个 `Status` 同时表达两者，暂停一个周期任务与一次执行失败会互相覆盖；生产模型应拆分，见 2.7。

#### 1.2 调度器 (Scheduler/Dispatcher)

*   **核心功能**: 负责根据任务的调度策略，在预设的时间点触发任务的执行。它是任务调度系统的大脑。
*   **职责**:
    *   **任务加载与解析**: 从持久化存储中加载任务定义，并解析其调度策略。
    *   **时间管理**: 维护一个内部时钟或时间轮，精确地在任务预设时间点触发任务。
    *   **任务分发**: 将达到调度时间的任务发送给合适的执行器进行执行。这通常涉及与执行器的通信机制（如 RPC、HTTP）。
    *   **调度策略支持**: 能够解析并执行 Cron 表达式、固定间隔等多种调度规则。
    *   **任务去重**: 在分布式部署时，确保同一个任务不会被多个调度器重复触发。
*   **分布式挑战**: 先选出一个持有租约的 leader；leader 租约丢失后，旧 leader 可能只是与协调服务失联、进程仍在运行，因此还必须在数据库中以 `(job_id, scheduled_for)` 唯一约束“占用一次触发”，并用单调递增的 fencing token 拒绝旧主写入。分布式锁只保护某段临界区，不能独自证明“整个任务只触发一次”。

#### 1.3 执行器 (Executor/Worker)

*   **核心功能**: 负责接收调度器发送的任务指令，并实际执行任务中定义的业务逻辑。它是任务调度系统的"手脚"。
*   **职责**:
    *   **任务注册**: 启动时向调度中心注册自身，以便调度器知道有哪些可用的执行器。
    *   **任务接收**: 监听并接收调度器发送的任务执行请求。
    *   **任务执行**: 根据任务类型和参数，调用相应的处理逻辑来执行任务。
    *   **结果上报**: 任务完成（或进程崩溃）后，将结果回调/轮询回调度中心。回调可能超时、重复或乱序，因此要带执行尝试 ID，服务端按状态机做幂等更新；不能以“回调没到”推断任务没执行。
    *   **任务隔离**: 确保不同任务之间执行的资源隔离，避免相互影响。
*   **伸缩性**: 执行器通常可以独立部署和横向扩展，以应对不断增长的任务执行量。

#### 1.4 调度中心 (Admin/Coordinator)

*   **核心功能**: 提供统一的任务管理界面和 API，是整个系统的控制面板。它负责任务的配置、管理、监控和日志记录。
*   **职责**:
    *   **任务管理**: 任务的创建、编辑、删除、暂停、恢复等。
    *   **执行器管理**: 注册、注销、监控执行器的健康状态。
    *   **任务实例管理**: 跟踪每次任务执行的详细信息，包括执行时间、执行器、状态、日志等。
    *   **日志管理**: 收集和存储所有任务的执行日志，提供查询和分析功能。
    *   **告警**: 在任务执行失败或出现异常时，触发告警通知。
    *   **权限管理**: 对不同用户提供不同的操作权限。
*   **架构**: 通常是一个独立的 Web 应用或服务，通过 API 与调度器和执行器进行交互。

#### 1.5 数据持久化 (Persistence)

*   **核心功能**: 存储任务的定义、执行历史、日志以及系统配置等关键数据，确保系统重启或故障后数据不丢失。
*   **存储内容**:
    *   任务元数据 (Job Metadata)
    *   任务执行日志 (Job Execution Logs)
    *   执行器注册信息 (Executor Registration)
    *   系统配置 (System Configurations)
*   **常见选择**: 关系型数据库（如 MySQL、PostgreSQL）是主流选择，提供事务支持和复杂查询能力；NoSQL 数据库（如 MongoDB）可用于日志存储；缓存系统（如 Redis）可用于分布式锁、临时任务状态等。

#### 1.6 分布式协调与高可用

*   **调度器高可用**: 通常通过 etcd/ZooKeeper 等强一致协调服务（Redis 方案要明确其一致性边界）选举带 TTL 的 leader，并持续续租；备机会接管，但租约过期不代表旧 leader 已停止执行。网络分区期间可能出现两个 leader，所以触发占用与执行写入必须使用 fencing token 和数据库唯一约束，而不是仅依赖“同一时刻只有一个锁持有者”。
*   **任务分发**: 调度器将任务分发给空闲或负载较低的执行器。
*   **心跳机制**: 调度中心和调度器通过心跳机制监控执行器的存活状态。
*   **故障转移**: 执行器心跳丢失只能说明“调度器暂时联系不上它/它没续租”，不能证明任务已停止。把任务重新派给其他执行器前，要让旧执行尝试的租约过期并提升 fencing token；这实现的是至少一次重试，业务副作用仍需幂等或对账。
*   **幂等性**: 任务执行逻辑应具备可重复执行的业务语义，使多次调用等价于一次生效（例如用业务唯一键去重、唯一索引或条件更新）。审计日志、计费冲正、外部回调等副作用要纳入幂等设计，不能笼统地说“不要有副作用”。
*   **一致性**: 以数据库中的任务定义、触发记录、尝试记录和业务状态为事实来源；Redis/etcd 保存租约和协调状态，Kafka 只负责投递消息。三者之间通过唯一键、幂等消费和对账保证最终可收敛，不能假设跨系统事务。

这些核心机制共同协作，构成了一个稳定、可靠、可扩展的任务调度系统。

### 2. 核心机制用 Golang 如何实现

在 Go 语言中实现任务调度系统的核心机制，可以充分利用 Go 的并发特性（Goroutine 和 Channel）、丰富的标准库以及强大的第三方库。

#### 2.1 任务定义与管理

任务的定义通常使用 Go 的结构体 (struct) 来表示。为了便于在不同组件间传输和持久化，可以利用 `encoding/json` 或 `protobuf` 进行序列化和反序列化。

```go
// task/model.go
package task

import (
	"time"
)

// JobType 定义任务的类型，例如 HTTP_CALLBACK, SHELL_COMMAND, GO_FUNCTION
type JobType string

const (
	JobTypeHTTPCallback JobType = "HTTP_CALLBACK"
	JobTypeShellCommand JobType = "SHELL_COMMAND"
	JobTypeGoFunction   JobType = "GO_FUNCTION" // 表示由执行器内部Go函数直接执行
)

// JobStatus 定义任务的状态
type JobStatus string

const (
	JobStatusPending   JobStatus = "PENDING"   // 待调度
	JobStatusScheduling JobStatus = "SCHEDULING" // 调度中
	JobStatusRunning   JobStatus = "RUNNING"   // 执行中
	JobStatusSuccess   JobStatus = "SUCCESS"   // 执行成功
	JobStatusFailed    JobStatus = "FAILED"    // 执行失败
	JobStatusPaused    JobStatus = "PAUSED"    // 已暂停
)

// Job 定义一个任务的结构体
type Job struct {
	ID          string    `json:"id"`           // 任务唯一ID
	Name        string    `json:"name"`         // 任务名称
	Description string    `json:"description"`  // 任务描述
	JobType     JobType   `json:"job_type"`     // 任务类型
	CronSpec    string    `json:"cron_spec"`    // Cron表达式，用于定时任务
	Interval    int       `json:"interval"`     // 间隔时间（秒），用于循环任务
	Payload     string    `json:"payload"`      // 任务执行参数（JSON字符串或其他格式）
	ExecutorID  string    `json:"executor_id"`  // 指定执行器ID，可选
	Timeout     int       `json:"timeout"`      // 执行超时时间（秒）
	RetryTimes  int       `json:"retry_times"`  // 重试次数
	Status      JobStatus `json:"status"`       // 任务状态
	CreatedAt   time.Time `json:"created_at"`   // 创建时间
	UpdatedAt   time.Time `json:"updated_at"`   // 更新时间
}

// JobExecutionLog 记录任务的每次执行日志
type JobExecutionLog struct {
	ID          string    `json:"id"`
	JobID       string    `json:"job_id"`
	ExecutorID  string    `json:"executor_id"`
	StartTime   time.Time `json:"start_time"`
	EndTime     *time.Time `json:"end_time"` // 运行中为 null，完成时再写入，避免把 Go 零值时间写进 DATETIME
	Status      JobStatus `json:"status"` // 本次执行的状态 (SUCCESS/FAILED)
	Output      string    `json:"output"` // 任务执行的输出/日志
	Error       string    `json:"error"`  // 错误信息
	Duration    int64     `json:"duration"` // 执行耗时（毫秒）
	CreatedAt   time.Time `json:"created_at"`
}

// ExecutorInfo 记录执行器的信息
type ExecutorInfo struct {
	ID        string    `json:"id"`        // 执行器唯一ID
	Address   string    `json:"address"`   // 执行器地址 (e.g., "http://127.0.0.1:8081")
	Heartbeat time.Time `json:"heartbeat"` // 最后一次心跳时间
	Status    string    `json:"status"`    // 执行器状态 (e.g., "UP", "DOWN")
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

```

#### 2.2 调度器 (Scheduler) 实现

调度器的核心是根据时间触发任务。Go 语言的 `time` 包可以用于基本的定时，但对于复杂的 Cron 表达式，推荐使用第三方库。

**a. 时间管理与 Cron 表达式解析**

我们可以使用 `github.com/robfig/cron/v3` 这个优秀的库来解析和管理 Cron 任务。

```go
// scheduler/scheduler.go
package scheduler

import (
	"context"
	"fmt"
	"log"
	"sync"
	"time"

	"github.com/robfig/cron/v3"
	"your_project_name/task" // 假设你的任务定义在 your_project_name/task 包中
)

// Scheduler 结构体
type Scheduler struct {
	cron       *cron.Cron
	jobStore   JobStore // 用于获取和更新任务状态的接口
	executorMgr ExecutorManager // 用于管理和选择执行器的接口
	// 分布式锁，用于多调度器实例环境
	distributedLocker DistributedLocker
	ctx        context.Context
	cancel     context.CancelFunc
	mu         sync.Mutex
}

// NewScheduler 创建一个新的调度器实例
func NewScheduler(jobStore JobStore, executorMgr ExecutorManager, locker DistributedLocker) *Scheduler {
	c := cron.New(
		cron.WithSeconds(),              // 本文 cron 使用 6 字段，第一段是秒
		cron.WithLocation(time.UTC),     // 调度按 UTC 解释；业务时区必须显式建模
		cron.WithChain(cron.Recover(cron.DefaultLogger)),
	)
	ctx, cancel := context.WithCancel(context.Background())
	return &Scheduler{
		cron:       c,
		jobStore:   jobStore,
		executorMgr: executorMgr,
		distributedLocker: locker,
		ctx:        ctx,
		cancel:     cancel,
	}
}

// Start 启动调度器
func (s *Scheduler) Start() {
	log.Println("Scheduler started...")
	s.cron.Start()
	// 启动一个Goroutine定期加载和注册任务
	go s.loadAndRegisterJobs()
	<-s.ctx.Done() // 等待上下文取消
	log.Println("Scheduler stopped.")
}

// Stop 停止调度器
func (s *Scheduler) Stop() {
	s.cancel()
	// robfig/cron 的 Stop 只等待 cron 回调返回，不会取消或等待本示例另行启动的 goroutine。
	<-s.cron.Stop().Done()
	log.Println("Cron scheduler stopped.")
}

// loadAndRegisterJobs 启动后立即加载一次，之后定期刷新。
// 注意：这把锁只保护“读取并注册本地条目”，不能保证多个调度器不重复触发；
// 多实例所需的 leader 租约、触发占用与 fencing 见 2.7。
func (s *Scheduler) loadAndRegisterJobs() {
	ticker := time.NewTicker(30 * time.Second) // 每30秒加载一次任务
	defer ticker.Stop()

	s.loadOnce()
	for {
		select {
		case <-s.ctx.Done():
			return
		case <-ticker.C:
			s.loadOnce()
		}
	}
}

// loadOnce 负责一次加载/注册，用函数作用域保证锁和 s.mu 一定释放。
func (s *Scheduler) loadOnce() {
	if s.distributedLocker != nil {
		lockKey := "scheduler_job_load_lock"
		locked, err := s.distributedLocker.Lock(lockKey, 10*time.Second)
		if err != nil {
			log.Printf("Failed to acquire distributed lock for job loading: %v", err)
			return
		}
		if !locked {
			log.Println("Another scheduler instance is loading jobs, skipping.")
			return
		}
		defer func() {
			if err := s.distributedLocker.Unlock(lockKey); err != nil {
				log.Printf("Failed to release distributed lock: %v", err)
			}
		}()
	}

	s.mu.Lock() // 保护 cron 条目和 JobID 映射
	defer s.mu.Unlock()
	log.Println("Loading and registering jobs...")
	jobs, err := s.jobStore.GetRunnableJobs()
	if err != nil {
		log.Printf("Failed to get runnable jobs: %v", err)
		return
	}
	s.clearInactiveJobs(jobs) // 调用方已持有 s.mu
	for _, job := range jobs {
		s.addOrUpdateJob(job)
	}
	log.Println("Job loading and registration complete.")
}

// addOrUpdateJob 添加或更新任务到cron
func (s *Scheduler) addOrUpdateJob(job task.Job) {
	fingerprint := jobFingerprint(job)
	entryID, exists := s.getEntryID(job.ID) // 检查任务是否已存在
	if exists {
		// 比较决定执行行为的字段，而不是 cron.Schedule.String()。
		// 原写法既不可靠，也会在每 30 秒刷新时重置固定间隔任务。
		if saved, ok := jobFingerprints.Load(job.ID); ok && saved.(string) == fingerprint {
			return
		}
		// 任一执行相关字段变化，移除旧条目并重新注册，闭包才会捕获新值。
		s.cron.Remove(entryID)
		s.removeEntryID(job.ID)
	}

	// 添加新任务或更新任务
	// 任务执行逻辑，这是一个闭包，捕获了job的信息
	jobFunc := func() {
		// 在这里，调度器选择一个合适的执行器来执行任务
		log.Printf("Job %s (%s) triggered.", job.Name, job.ID)
		executor, err := s.executorMgr.SelectExecutor(job.ExecutorID) // 根据ID或路由策略选择执行器
		if err != nil {
			log.Printf("Failed to select executor for job %s: %v", job.ID, err)
			if _, logErr := s.jobStore.LogExecution(job.ID, "", task.JobStatusFailed, "", fmt.Sprintf("Failed to select executor: %v", err), 0); logErr != nil {
				log.Printf("Failed to record dispatch error for job %s: %v", job.ID, logErr)
			}
			return
		}

		// 本示例异步派发；cron 回调会立即返回，因此 Recover 能保护派发逻辑，
		// 但不能保护 executeJobOnExecutor 里的 panic，执行层必须自行 recover。
		go s.executeJobOnExecutor(job, executor)
	}

	var entryIDToAdd cron.EntryID
	var err error
	if job.CronSpec != "" {
		entryIDToAdd, err = s.cron.AddFunc(job.CronSpec, jobFunc)
	} else if job.Interval > 0 {
		entryIDToAdd, err = s.cron.AddJob(cron.Every(time.Duration(job.Interval)*time.Second), cron.FuncJob(jobFunc))
	} else {
		log.Printf("Job %s (%s) has no valid cron spec or interval.", job.Name, job.ID)
		return
	}

	if err != nil {
		log.Printf("Failed to add job %s (%s) to cron: %v", job.Name, job.ID, err)
		return
	}
	s.setEntryID(job.ID, entryIDToAdd)
	jobFingerprints.Store(job.ID, fingerprint)
	log.Printf("Job %s (%s) added/updated with EntryID: %d", job.Name, job.ID, entryIDToAdd)
}

// clearInactiveJobs 移除不再活跃的任务
func (s *Scheduler) clearInactiveJobs(activeJobs []task.Job) {
	activeJobIDs := make(map[string]struct{})
	for _, job := range activeJobs {
		activeJobIDs[job.ID] = struct{}{}
	}

	// 调用方 loadOnce 已持有 s.mu；此处不能再次加锁，否则会自锁死。

	// 遍历当前cron中所有的Entry，如果其JobID不在activeJobIDs中，则移除
	for _, entry := range s.cron.Entries() {
		// 获取EntryID对应的JobID，这需要我们维护一个映射关系
		jobID, exists := s.getJobIDByEntryID(entry.ID)
		if !exists { // 可能是新的Entry，或者EntryID没有对应的JobID，则跳过
			continue
		}
		if _, isActive := activeJobIDs[jobID]; !isActive {
			s.cron.Remove(entry.ID)
			s.removeEntryID(jobID)
			log.Printf("Removed inactive job with JobID: %s, EntryID: %d", jobID, entry.ID)
		}
	}
}


// executeJobOnExecutor 实际调用执行器执行任务
func (s *Scheduler) executeJobOnExecutor(job task.Job, executor task.ExecutorInfo) {
	logID, err := s.jobStore.LogExecution(job.ID, executor.ID, task.JobStatusRunning, "", "", 0)
	if err != nil {
		log.Printf("Failed to log job start for %s: %v", job.ID, err)
		return
	}

	// 模拟RPC/HTTP调用执行器
	// 实际中会使用gRPC client或HTTP client
	// Execute 在本示例中表示“派发/接收”，不表示任务已执行成功：
	// 返回 nil 只代表执行器接受了请求；最终结果由执行器的带鉴权回调写入。
	_, err = s.executorMgr.Execute(executor, job, logID)
	if err != nil {
		log.Printf("Failed to execute job %s on executor %s: %v", job.ID, executor.ID, err)
		if updateErr := s.jobStore.UpdateExecutionLog(logID, task.JobStatusFailed, "", fmt.Sprintf("Dispatch failed: %v", err), 0); updateErr != nil {
			log.Printf("Failed to finalize dispatch failure for %s: %v", logID, updateErr)
		}
	}
	// 不要在这里把异步 ACK 当成最终状态。原代码把空 Status 写成 FAILED，
	// 随后执行器回调又写 SUCCESS，造成状态回退和错误的“先失败后成功”日志。
}

// 辅助函数，维护 JobID 到 EntryID 的映射，用于快速查找和更新
// 在实际项目中，这个映射可能需要持久化或使用更健壮的并发结构
var jobIDToEntryID = make(map[string]cron.EntryID)
var entryIDToJobID = make(map[cron.EntryID]string)
var jobFingerprints sync.Map // jobID -> 上次注册时的执行配置指纹
var entryIDMapMu sync.RWMutex

// jobFingerprint 只包含会改变实际执行/调度行为的字段。
func jobFingerprint(job task.Job) string {
	return fmt.Sprintf("%q|%d|%q|%q|%d|%d|%q",
		job.CronSpec, job.Interval, job.JobType, job.Payload, job.Timeout, job.RetryTimes, job.ExecutorID)
}

func (s *Scheduler) getEntryID(jobID string) (cron.EntryID, bool) {
	entryIDMapMu.RLock()
	defer entryIDMapMu.RUnlock()
	id, ok := jobIDToEntryID[jobID]
	return id, ok
}

func (s *Scheduler) setEntryID(jobID string, entryID cron.EntryID) {
	entryIDMapMu.Lock()
	defer entryIDMapMu.Unlock()
	jobIDToEntryID[jobID] = entryID
	entryIDToJobID[entryID] = jobID
}

func (s *Scheduler) removeEntryID(jobID string) {
	entryIDMapMu.Lock()
	defer entryIDMapMu.Unlock()
	if entryID, ok := jobIDToEntryID[jobID]; ok {
		delete(jobIDToEntryID, jobID)
		delete(entryIDToJobID, entryID)
		jobFingerprints.Delete(jobID)
	}
}

func (s *Scheduler) getJobIDByEntryID(entryID cron.EntryID) (string, bool) {
	entryIDMapMu.RLock()
	defer entryIDMapMu.RUnlock()
	jobID, ok := entryIDToJobID[entryID]
	return jobID, ok
}


// JobStore 接口定义了调度器与任务存储交互的方法
type JobStore interface {
	GetRunnableJobs() ([]task.Job, error)
	GetJobByID(id string) (task.Job, error)
	UpdateJobStatus(id string, status task.JobStatus) error
	LogExecution(jobID, executorID string, status task.JobStatus, output, errMsg string, duration int64) (string, error)
	UpdateExecutionLog(logID string, status task.JobStatus, output, errMsg string, duration int64) error
	// Add other methods for CRUD operations on jobs if needed
}

// ExecutorManager 接口定义了调度器与执行器管理交互的方法
type ExecutorManager interface {
	SelectExecutor(executorID string) (task.ExecutorInfo, error) // 根据策略选择执行器
	Execute(executor task.ExecutorInfo, job task.Job, logID string) (ExecutorResult, error) // 派发任务；nil error 仅表示 ACK
	// Add other methods for executor registration, heartbeat, etc.
}

// ExecutorResult 定义执行器返回的结果
type ExecutorResult struct {
	Status   task.JobStatus `json:"status"`
	Output   string         `json:"output"`
	Error    string         `json:"error"`
	Duration int64          `json:"duration"` // 毫秒
}

// DistributedLocker 定义分布式锁接口
type DistributedLocker interface {
	Lock(key string, expiration time.Duration) (bool, error)
	Unlock(key string) error
}

```

**b. 任务调度与分发**

上述 `Scheduler` 中的 `executeJobOnExecutor` 方法内部就是任务分发的逻辑。当任务触发时，调度器会：

1.  **选择执行器**: 通过 `ExecutorManager` 接口根据预设的路由策略（如指定执行器 ID、轮询、随机、负载均衡等）选择一个健康的执行器。
2.  **构建请求**: 准备好任务执行所需的参数（任务 ID、payload 等）。
3.  **发送请求**: 使用 HTTP 或 gRPC 等方式向选定的执行器发送执行任务的请求。
4.  **处理确认与完成结果**: HTTP 200/202 只表示执行器已接收，不能写成成功；发送失败或明确拒绝可标记为派发失败。真正的完成结果走带 `attempt_id` 的幂等回调，见 2.3、2.4 和 2.7。

#### 2.3 执行器 (Executor) 实现

执行器是实际执行任务逻辑的组件。它通常是一个独立的 Go 服务。

```go
// executor/executor.go
package executor

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"log"
	"net/http"
	"os/exec"
	"strings"
	"sync"
	"time"

	"github.com/gin-gonic/gin"
	"your_project_name/scheduler"
	"your_project_name/task" // 假设你的任务定义在 your_project_name/task 包中
)

// ExecutorConfig 执行器配置
type ExecutorConfig struct {
	ID        string
	Port      string
	AdminAddr string // 调度中心地址
}

// Executor 结构体
type Executor struct {
	cfg        ExecutorConfig
	router     *gin.Engine
	httpClient *http.Client
	reportClient *http.Client // 控制面上报单独超时，避免被长任务拖住
	// goroutine池用于限制并发执行的任务数量
	workerPool chan struct{}
	wg         sync.WaitGroup
	// 注册到调度中心的服务发现客户端
	serviceDiscoveryClient ServiceDiscoveryClient
	ctx        context.Context
	cancel     context.CancelFunc
}

// NewExecutor 创建一个新的执行器实例
func NewExecutor(cfg ExecutorConfig, sdc ServiceDiscoveryClient) *Executor {
	r := gin.Default()
	r.Use(gin.Recovery()) // 崩溃恢复

	e := &Executor{
		cfg:        cfg,
		router:     r,
		httpClient: &http.Client{},                    // 任务超时由每个任务的 ctx 控制
		reportClient: &http.Client{Timeout: 5 * time.Second},
		workerPool: make(chan struct{}, 100), // 限制同时执行的任务数量为100
		serviceDiscoveryClient: sdc,
	}
	e.setupRoutes()
	e.ctx, e.cancel = context.WithCancel(context.Background())
	return e
}

// setupRoutes 设置执行器对外暴露的HTTP接口
func (e *Executor) setupRoutes() {
	e.router.POST("/execute", e.handleExecuteJob)
	e.router.GET("/health", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"status": "UP"})
	})
}

// Start 启动执行器
func (e *Executor) Start() {
	log.Printf("Executor %s starting on :%s", e.cfg.ID, e.cfg.Port)

	// 启动心跳Goroutine
	go e.startHeartbeat()

	// 启动HTTP服务
	server := &http.Server{
		Addr:              ":" + e.cfg.Port,
		Handler:           e.router,
		ReadHeaderTimeout: 5 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	go func() {
		if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatalf("Executor server listen error: %v", err)
		}
	}()

	<-e.ctx.Done() // 等待上下文取消
	log.Println("Shutting down executor server...")

	// 优雅关闭HTTP服务
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := server.Shutdown(ctx); err != nil {
		log.Printf("Executor server forced to shutdown: %v", err)
	}
	e.wg.Wait() // 等待已接收的任务退出并上报（Stop 的 cancel 会取消它们的 ctx）
	log.Println("Executor stopped.")
}

// Stop 停止执行器
func (e *Executor) Stop() {
	e.cancel()
}

// handleExecuteJob 处理任务执行请求
func (e *Executor) handleExecuteJob(c *gin.Context) {
	var req struct {
		JobID      string `json:"job_id"`
		JobType    task.JobType `json:"job_type"`
		Payload    string `json:"payload"`
		Timeout    int    `json:"timeout"` // 任务超时时间
		LogID      string `json:"log_id"`  // 调度器传来的日志ID
	}
	if err := c.BindJSON(&req); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": fmt.Sprintf("Invalid request: %v", err)})
		return
	}
	if req.Timeout <= 0 {
		req.Timeout = 60
	}
	if req.Timeout <= 0 {
		req.Timeout = 60 // 或更严格：缺少有效 timeout 直接返回 400
	}

	log.Printf("Received job %s (%s) for execution.", req.JobID, req.JobType)

	// 使用goroutine池来限制并发
	select {
	case e.workerPool <- struct{}{}: // 尝试获取一个 worker slot
		e.wg.Add(1)
		go func() {
			defer e.wg.Done()
			defer func() { <-e.workerPool }() // 释放 worker slot
			e.executeTask(req.JobID, req.JobType, req.Payload, req.Timeout, req.LogID)
		}()
		// 202 Accepted 是“已接收”；不是 SUCCESS。
		c.JSON(http.StatusAccepted, gin.H{"status": task.JobStatusRunning, "log_id": req.LogID})
	default:
		errMsg := "Executor is busy, too many concurrent tasks."
		log.Printf("Job %s rejected: %s", req.JobID, errMsg)
		// 拒绝时不要回调终态：返回 503 由派发方把该次尝试记为派发失败，避免同一行被回写两次。
		c.JSON(http.StatusServiceUnavailable, gin.H{"error": errMsg})
	}
}

// executeTask 实际执行任务逻辑
func (e *Executor) executeTask(jobID string, jobType task.JobType, payload string, timeout int, logID string) {
	startTime := time.Now()
	var status task.JobStatus
	var output string
	var errMsg string

	// 设置任务执行的上下文和超时
	ctx, cancel := context.WithTimeout(e.ctx, time.Duration(timeout)*time.Second)
	defer cancel()

	defer func() {
		if r := recover(); r != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("executor panic: %v", r)
		}
		if status == "" {
			status = task.JobStatusFailed
			errMsg = "task exited without a terminal status"
		}
		duration := time.Since(startTime).Milliseconds()
		e.reportExecutionResult(jobID, logID, status, output, errMsg, duration)
	}()

	switch jobType {
	case task.JobTypeHTTPCallback:
		// 执行HTTP回调任务
		log.Printf("Executing HTTP_CALLBACK for job %s with payload: %s", jobID, payload)
		// 假设payload是包含URL的JSON
		var httpReqPayload struct {
			URL    string            `json:"url"`
			Method string            `json:"method"`
			Headers map[string]string `json:"headers"`
			Body   string            `json:"body"`
		}
		if err := json.Unmarshal([]byte(payload), &httpReqPayload); err != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("Invalid HTTP payload JSON: %v", err)
			return
		}
		method := httpReqPayload.Method
		if method == "" {
			method = http.MethodPost
		}
		var body io.Reader
		if httpReqPayload.Body != "" {
			body = strings.NewReader(httpReqPayload.Body)
		}
		req, err := http.NewRequestWithContext(ctx, method, httpReqPayload.URL, body)
		if err != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("Failed to create HTTP request: %v", err)
			return
		}
		for k, v := range httpReqPayload.Headers {
			req.Header.Set(k, v)
		}

		resp, err := e.httpClient.Do(req)
		if err != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("HTTP request failed: %v", err)
			if ctx.Err() == context.DeadlineExceeded {
				errMsg = "HTTP request timed out."
			}
			return
		}
		defer resp.Body.Close()

		// 限制写回数据库的输出大小；完整日志应写入带配额的对象存储/日志系统。
		bodyBytes, readErr := io.ReadAll(io.LimitReader(resp.Body, 1<<20))
		if readErr != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("Read HTTP response failed: %v", readErr)
			return
		}
		output = string(bodyBytes)
		if resp.StatusCode >= 200 && resp.StatusCode < 300 {
			status = task.JobStatusSuccess
		} else {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("HTTP status code %d: %s", resp.StatusCode, output)
		}

	case task.JobTypeShellCommand:
		// 执行Shell命令任务
		log.Printf("Executing SHELL_COMMAND for job %s with command: %s", jobID, payload)
		cmd := exec.CommandContext(ctx, "/bin/bash", "-c", payload) // 本地演示：仅接受可信命令；平台依赖见 2.7
		stdout := &bytes.Buffer{}
		stderr := &bytes.Buffer{}
		cmd.Stdout = stdout
		cmd.Stderr = stderr
		cmd.WaitDelay = 2 * time.Second // ctx 取消后，限制等待子进程遗留管道关闭的时间

		err := cmd.Run()
		output = stdout.String()
		if err != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("Shell command failed: %v, Stderr: %s", err, stderr.String())
			if ctx.Err() == context.DeadlineExceeded {
				errMsg = "Shell command timed out."
			}
			return
		}
		status = task.JobStatusSuccess

	case task.JobTypeGoFunction:
		// 执行Go函数任务
		log.Printf("Executing GO_FUNCTION for job %s with payload: %s", jobID, payload)
		// 这里需要根据payload来调用实际的Go函数。
		// 这通常意味着Go函数需要预先注册，并通过payload中的名称来查找调用。
		// 例如：
		// handler, ok := registeredGoFunctions[payload]
		// if !ok {
		//     status = task.JobStatusFailed
		//     errMsg = fmt.Sprintf("Go function '%s' not registered.", payload)
		//     return
		// }
		// funcOutput, funcErr := handler(ctx, payload) // 假设handler接收context和payload
		// output = funcOutput
		// if funcErr != nil {
		//     status = task.JobStatusFailed
		//     errMsg = fmt.Sprintf("Go function execution failed: %v", funcErr)
		//     return
		// }
		// status = task.JobStatusSuccess
		status = task.JobStatusSuccess // 明确这是未接入函数注册表的模拟分支，不是真的执行成功
		output = "Go function executed successfully (simulated)."

	default:
		status = task.JobStatusFailed
		errMsg = fmt.Sprintf("Unsupported job type: %s", jobType)
	}
}

// reportExecutionResult 上报任务执行结果给调度中心
func (e *Executor) reportExecutionResult(jobID, logID string, status task.JobStatus, output, errMsg string, duration int64) {
	reportURL := fmt.Sprintf("%s/api/job/log/update", e.cfg.AdminAddr) // 假设调度中心有这样的接口

	result := scheduler.ExecutorResult{
		Status:   status,
		Output:   output,
		Error:    errMsg,
		Duration: duration,
	}

	jsonData, err := json.Marshal(result)
	if err != nil {
		log.Printf("Failed to marshal execution result for job %s: %v", jobID, err)
		return
	}

	req, err := http.NewRequest("POST", reportURL, bytes.NewBuffer(jsonData))
	if err != nil {
		log.Printf("Failed to create result report request for job %s: %v", jobID, err)
		return
	}
	req.Header.Set("Content-Type", "application/json")
	q := req.URL.Query()
	q.Add("log_id", logID)
	req.URL.RawQuery = q.Encode()

	resp, err := e.reportClient.Do(req)
	if err != nil {
		log.Printf("Failed to report execution result for job %s: %v", jobID, err)
		return
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		bodyBytes, _ := io.ReadAll(resp.Body)
		log.Printf("Failed to report execution result for job %s, status: %d, response: %s", jobID, resp.StatusCode, string(bodyBytes))
	} else {
		log.Printf("Successfully reported execution result for job %s (Status: %s)", jobID, status)
	}
}

// startHeartbeat 启动心跳机制，定期向调度中心注册/报告存活
func (e *Executor) startHeartbeat() {
	ticker := time.NewTicker(5 * time.Second) // 每5秒发送一次心跳
	defer ticker.Stop()

	for {
		select {
		case <-e.ctx.Done():
			return
		case <-ticker.C:
			// 向调度中心注册或更新心跳
			err := e.serviceDiscoveryClient.RegisterExecutor(task.ExecutorInfo{
				ID:        e.cfg.ID,
				Address:   fmt.Sprintf("http://127.0.0.1:%s", e.cfg.Port), // 实际应该是可访问的外部地址
				Heartbeat: time.Now(),
				Status:    "UP",
			})
			if err != nil {
				log.Printf("Failed to send heartbeat to admin: %v", err)
			}
		}
	}
}

// ServiceDiscoveryClient 定义服务发现客户端接口
type ServiceDiscoveryClient interface {
	RegisterExecutor(info task.ExecutorInfo) error
	GetHealthyExecutors() ([]task.ExecutorInfo, error)
	// Add other methods for executor management
}

```

#### 2.4 调度中心 (Admin/Coordinator)

调度中心是整个系统的管理入口，通常是一个 Web 服务，提供 RESTful API 和用户界面。在 Go 语言中，可以使用 `gin` 或 `echo` 等 Web 框架来快速构建。

其核心功能包括：

*   **API 接口**:
    *   `/api/job`: 任务的增删改查。
    *   `/api/executor`: 执行器的注册、管理、健康检查。
    *   `/api/job/log`: 任务执行日志的查询。
    *   `/api/job/trigger`: 手动触发任务。
*   **数据库交互**: 使用 ORM 库（如 `GORM`）与数据库进行交互，进行数据存储和查询。
*   **数据模型**: 维护 `task.Job`、`task.JobExecutionLog`、`task.ExecutorInfo` 等数据模型。
*   **服务发现**: 接收执行器的注册和心跳，维护一个健康执行器列表，供调度器查询。

```go
// admin/server.go
package admin

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"log"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
	"your_project_name/task"
	"your_project_name/scheduler"
)

// AdminServerConfig 配置
type AdminServerConfig struct {
	Port string
}

// AdminServer 调度中心服务器
type AdminServer struct {
	cfg        AdminServerConfig
	router     *gin.Engine
	jobStore   JobStore // 调度器需要的存储方法；完整接口见第 3 节
	executorStore ExecutorStore // 执行器存储接口 (需要新定义)
	ctx        context.Context
	cancel     context.CancelFunc
}

// NewAdminServer 创建新的调度中心服务器
func NewAdminServer(cfg AdminServerConfig, js JobStore, es ExecutorStore) *AdminServer {
	r := gin.Default()
	r.Use(gin.Recovery())

	s := &AdminServer{
		cfg:        cfg,
		router:     r,
		jobStore:   js,
		executorStore: es,
	}
	s.setupRoutes()
	s.ctx, s.cancel = context.WithCancel(context.Background())
	return s
}

// setupRoutes 设置API路由
func (s *AdminServer) setupRoutes() {
	api := s.router.Group("/api")
	{
		// 任务管理API
		api.POST("/job", s.createJob)
		api.PUT("/job/:id", s.updateJob)
		api.DELETE("/job/:id", s.deleteJob)
		api.GET("/job/:id", s.getJob)
		api.GET("/jobs", s.listJobs)
		api.POST("/job/:id/pause", s.pauseJob)
		api.POST("/job/:id/resume", s.resumeJob)
		api.POST("/job/:id/trigger", s.triggerJobManually) // 手动触发

		// 执行器管理API (接收执行器心跳和注册)
		api.POST("/executor/register", s.registerExecutor)
		api.GET("/executors", s.listExecutors)

		// 任务日志API
		api.GET("/job/logs/:job_id", s.listJobLogs)
		api.POST("/job/log/update", s.updateJobLog) // 接收执行器回调的日志更新
	}
}

// Start 启动Admin Server
func (s *AdminServer) Start() {
	log.Printf("Admin Server starting on :%s", s.cfg.Port)
	server := &http.Server{
		Addr:              ":" + s.cfg.Port,
		Handler:           s.router,
		ReadHeaderTimeout: 5 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	// 启动定期清理不健康执行器的Goroutine
	go s.cleanupInactiveExecutors()

	go func() {
		if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatalf("Admin server listen error: %v", err)
		}
	}()

	<-s.ctx.Done()
	log.Println("Shutting down admin server...")

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := server.Shutdown(ctx); err != nil {
		log.Printf("Admin server forced to shutdown: %v", err)
	}
	log.Println("Admin Server stopped.")
}

// Stop 停止Admin Server
func (s *AdminServer) Stop() {
	s.cancel()
}

// API 实现 (示例，具体实现需要与jobStore和executorStore交互)

func (s *AdminServer) createJob(c *gin.Context) { /* ... */ }
func (s *AdminServer) updateJob(c *gin.Context) { /* ... */ }
func (s *AdminServer) deleteJob(c *gin.Context) { /* ... */ }
func (s *AdminServer) getJob(c *gin.Context) { /* ... */ }
func (s *AdminServer) listJobs(c *gin.Context) { /* ... */ }
func (s *AdminServer) pauseJob(c *gin.Context) { /* ... */ }
func (s *AdminServer) resumeJob(c *gin.Context) { /* ... */ }

// triggerJobManually 手动触发任务
func (s *AdminServer) triggerJobManually(c *gin.Context) {
	jobID := c.Param("id")
	job, err := s.jobStore.GetJobByID(jobID)
	if err != nil {
		c.JSON(http.StatusNotFound, gin.H{"error": "Job not found"})
		return
	}

	executor, err := s.executorStore.SelectHealthyExecutor(job.ExecutorID) // 调度中心选择一个执行器
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": fmt.Sprintf("No healthy executor available: %v", err)})
		return
	}
	logID, err := s.jobStore.LogExecution(job.ID, executor.ID, task.JobStatusRunning, "", "", 0)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": fmt.Sprintf("Failed to create execution log: %v", err)})
		return
	}

	// 教学简化：Admin 直接派发。生产环境应把“立即执行”作为持久化触发请求，
	// 由 leader 或抢占该请求的 worker 处理，否则多调度器部署时仍可能重复触发。
	go func() {
		log.Printf("Manually triggering job %s on executor %s...", job.ID, executor.ID)
		// 仅等待接收 ACK；任务在后台异步执行。
		client := &http.Client{Timeout: 5 * time.Second}
		executeURL := fmt.Sprintf("%s/execute", executor.Address)

		reqBody := gin.H{
			"job_id": job.ID,
			"job_type": job.JobType,
			"payload": job.Payload,
			"timeout": job.Timeout,
			"log_id": logID,
		}
		jsonBytes, err := json.Marshal(reqBody)
		if err != nil {
			log.Printf("Failed to marshal manual trigger for job %s: %v", job.ID, err)
			_ = s.jobStore.UpdateExecutionLog(logID, task.JobStatusFailed, "", err.Error(), 0)
			return
		}
		req, err := http.NewRequest("POST", executeURL, bytes.NewBuffer(jsonBytes))
		if err != nil {
			log.Printf("Failed to create manual trigger request for job %s: %v", job.ID, err)
			_ = s.jobStore.UpdateExecutionLog(logID, task.JobStatusFailed, "", err.Error(), 0)
			return
		}
		req.Header.Set("Content-Type", "application/json")

		resp, err := client.Do(req)
		if err != nil {
			log.Printf("Manual trigger failed for job %s: %v", job.ID, err)
			_ = s.jobStore.UpdateExecutionLog(logID, task.JobStatusFailed, "", err.Error(), 0)
			return
		}
		defer resp.Body.Close()

		if resp.StatusCode != http.StatusAccepted {
			bodyBytes, _ := io.ReadAll(resp.Body)
			log.Printf("Manual trigger failed for job %s, status: %d, response: %s", job.ID, resp.StatusCode, string(bodyBytes))
			_ = s.jobStore.UpdateExecutionLog(logID, task.JobStatusFailed, string(bodyBytes), fmt.Sprintf("Executor rejected request with status %d", resp.StatusCode), 0)
		} else {
			log.Printf("Manual trigger sent for job %s successfully.", job.ID)
		}
	}()

	c.JSON(http.StatusAccepted, gin.H{"message": "Job manually triggered.", "log_id": logID})
}

// registerExecutor 接收执行器注册和心跳
func (s *AdminServer) registerExecutor(c *gin.Context) {
	var execInfo task.ExecutorInfo
	if err := c.BindJSON(&execInfo); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": fmt.Sprintf("Invalid request: %v", err)})
		return
	}
	execInfo.Heartbeat = time.Now() // 记录心跳时间
	execInfo.Status = "UP"
	err := s.executorStore.SaveExecutor(execInfo)
	if err != nil {
		log.Printf("Failed to save/update executor %s: %v", execInfo.ID, err)
		c.JSON(http.StatusInternalServerError, gin.H{"error": "Failed to register executor"})
		return
	}
	c.JSON(http.StatusOK, gin.H{"message": "Executor registered/heartbeat received."})
}

func (s *AdminServer) listExecutors(c *gin.Context) {
	executors, err := s.executorStore.GetHealthyExecutors()
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "Failed to retrieve executors"})
		return
	}
	c.JSON(http.StatusOK, executors)
}

func (s *AdminServer) listJobLogs(c *gin.Context) { /* ... */ }

// updateJobLog 接收执行器上报的任务执行结果
func (s *AdminServer) updateJobLog(c *gin.Context) {
	logID := c.Query("log_id")
	if logID == "" {
		c.JSON(http.StatusBadRequest, gin.H{"error": "Missing log_id parameter"})
		return
	}
	var result scheduler.ExecutorResult
	if err := c.BindJSON(&result); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": fmt.Sprintf("Invalid request: %v", err)})
		return
	}
	if result.Status != task.JobStatusSuccess && result.Status != task.JobStatusFailed {
		c.JSON(http.StatusBadRequest, gin.H{"error": "Callback status must be SUCCESS or FAILED"})
		return
	}
	err := s.jobStore.UpdateExecutionLog(logID, result.Status, result.Output, result.Error, result.Duration)
	if err != nil {
		log.Printf("Failed to update execution log %s: %v", logID, err)
		c.JSON(http.StatusInternalServerError, gin.H{"error": "Failed to update execution log"})
		return
	}
	c.JSON(http.StatusOK, gin.H{"message": "Execution log updated."})
}

// cleanupInactiveExecutors 定期清理不健康的执行器
func (s *AdminServer) cleanupInactiveExecutors() {
	ticker := time.NewTicker(30 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-s.ctx.Done():
			return
		case <-ticker.C:
			log.Println("Cleaning up inactive executors...")
			err := s.executorStore.CleanupInactive(15 * time.Second) // 15秒没有心跳则认为不活跃
			if err != nil {
				log.Printf("Error cleaning up inactive executors: %v", err)
			}
		}
	}
}

// JobStore 只列出此处需要的方法；完整 CRUD 接口见第 3 节。
type JobStore interface {
	GetJobByID(id string) (task.Job, error)
	LogExecution(jobID, executorID string, status task.JobStatus, output, errMsg string, duration int64) (string, error)
	UpdateExecutionLog(logID string, status task.JobStatus, output, errMsg string, duration int64) error
}

// ExecutorStore 接口定义了调度中心与执行器存储交互的方法
type ExecutorStore interface {
	SaveExecutor(info task.ExecutorInfo) error
	GetExecutorByID(id string) (task.ExecutorInfo, error)
	GetHealthyExecutors() ([]task.ExecutorInfo, error) // 获取所有健康的执行器
	SelectHealthyExecutor(executorID string) (task.ExecutorInfo, error) // 调度中心选择执行器
	CleanupInactive(threshold time.Duration) error // 清理不活跃的执行器
}

```

#### 2.5 持久化 (Persistence)

对于任务调度系统，数据持久化至关重要。

*   **关系型数据库**: `MySQL` 或 `PostgreSQL` 是存储任务元数据 (`task.Job`)、执行日志 (`task.JobExecutionLog`) 和执行器信息 (`task.ExecutorInfo`) 的理想选择。它们提供事务支持、复杂查询和数据完整性。
*   **Go ORM 库**:
    *   `GORM` (github.com/go-gorm/gorm): 功能丰富、易于使用的 ORM 库，支持多种数据库，提供了模型定义、CRUD 操作、关联查询等。
    *   `SQLX` (github.com/jmoiron/sqlx): 对 Go 标准库 `database/sql` 的扩展，提供更方便的结构体与 SQL 结果集的映射。

```go
// storage/mysql.go (示例，非完整代码)
package storage

import (
	"fmt"
	"math/rand"
	"time"

	"github.com/gofrs/uuid/v5"
	"gorm.io/driver/mysql"
	"gorm.io/gorm"
	"gorm.io/gorm/clause"
	"gorm.io/gorm/logger"
	"your_project_name/task" // 假设你的任务定义在 your_project_name/task 包中
)

// MySQLJobStore 实现 task.JobStore 接口
type MySQLJobStore struct {
	db *gorm.DB
}

// NewMySQLJobStore 创建MySQL Job Store实例
func NewMySQLJobStore(dsn string) (*MySQLJobStore, error) {
	db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
		Logger: logger.Default.LogMode(logger.Info), // 打印SQL日志
	})
	if err != nil {
		return nil, err
	}

	// 自动迁移数据库Schema
	err = db.AutoMigrate(
		&task.Job{},
		&task.JobExecutionLog{},
	)
	if err != nil {
		return nil, fmt.Errorf("failed to auto migrate database: %w", err)
	}

	return &MySQLJobStore{db: db}, nil
}

func (s *MySQLJobStore) GetRunnableJobs() ([]task.Job, error) {
	var jobs []task.Job
	// 筛选出状态为PENDING, SUCCESS, FAILED（允许重试）且未暂停的任务
	// 这里需要根据实际调度逻辑来筛选，例如只获取未暂停且调度类型为Cron/Interval的
	err := s.db.Where("status != ?", task.JobStatusPaused).Find(&jobs).Error
	if err != nil {
		return nil, err
	}
	return jobs, nil
}

func (s *MySQLJobStore) GetJobByID(id string) (task.Job, error) {
	var job task.Job
	err := s.db.Where("id = ?", id).First(&job).Error
	if err != nil {
		return task.Job{}, err
	}
	return job, nil
}

func (s *MySQLJobStore) UpdateJobStatus(id string, status task.JobStatus) error {
	res := s.db.Model(&task.Job{}).Where("id = ?", id).Updates(map[string]interface{}{
		"status":     status,
		"updated_at": time.Now().UTC(),
	})
	if res.Error != nil {
		return res.Error
	}
	if res.RowsAffected == 0 {
		return fmt.Errorf("job %s not found", id)
	}
	return nil
}

func (s *MySQLJobStore) LogExecution(jobID, executorID string, status task.JobStatus, output, errMsg string, duration int64) (string, error) {
	id, err := uuid.NewV4()
	if err != nil {
		return "", fmt.Errorf("generate execution id: %w", err)
	}
	logEntry := task.JobExecutionLog{
		ID:         id.String(),
		JobID:      jobID,
		ExecutorID: executorID,
		StartTime:  time.Now(),
		Status:     status,
		Output:     output,
		Error:      errMsg,
		Duration:   duration,
		CreatedAt:  time.Now(),
	}
	if err := s.db.Create(&logEntry).Error; err != nil {
		return "", err
	}
	return logEntry.ID, nil
}

func (s *MySQLJobStore) UpdateExecutionLog(logID string, status task.JobStatus, output, errMsg string, duration int64) error {
	// 只有运行中的尝试才能进入终态；重复回写同一终态视为幂等成功，拒绝回退/迟到改写。
	res := s.db.Model(&task.JobExecutionLog{}).
		Where("id = ? AND status = ?", logID, task.JobStatusRunning).
		Updates(map[string]interface{}{
		"status":   status,
		"output":   output,
		"error":    errMsg,
		"end_time": time.Now(),
		"duration": duration,
	})
	if res.Error != nil {
		return res.Error
	}
	if res.RowsAffected == 1 {
		return nil
	}
	var current task.JobExecutionLog
	if err := s.db.Select("id", "status").Where("id = ?", logID).First(&current).Error; err != nil {
		return fmt.Errorf("execution log %s not found: %w", logID, err)
	}
	if current.Status == status {
		return nil
	}
	return fmt.Errorf("invalid execution state transition for %s: %s -> %s", logID, current.Status, status)
}


// MySQLExecutorStore 实现 ExecutorStore 接口
type MySQLExecutorStore struct {
	db *gorm.DB
}

// NewMySQLExecutorStore 创建MySQL Executor Store实例
func NewMySQLExecutorStore(dsn string) (*MySQLExecutorStore, error) {
	db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
		Logger: logger.Default.LogMode(logger.Info),
	})
	if err != nil {
		return nil, err
	}
	err = db.AutoMigrate(&task.ExecutorInfo{})
	if err != nil {
		return nil, fmt.Errorf("failed to auto migrate executor table: %w", err)
	}
	return &MySQLExecutorStore{db: db}, nil
}

func (s *MySQLExecutorStore) SaveExecutor(info task.ExecutorInfo) error {
	// Upsert操作：如果存在则更新，不存在则创建
	return s.db.Clauses(clause.OnConflict{
		Columns:   []clause.Column{{Name: "id"}},
		DoUpdates: clause.AssignmentColumns([]string{"address", "heartbeat", "status", "updated_at"}),
	}).Create(&info).Error
}

func (s *MySQLExecutorStore) GetExecutorByID(id string) (task.ExecutorInfo, error) {
	var execInfo task.ExecutorInfo
	err := s.db.Where("id = ?", id).First(&execInfo).Error
	if err != nil {
		return task.ExecutorInfo{}, err
	}
	return execInfo, nil
}

func (s *MySQLExecutorStore) GetHealthyExecutors() ([]task.ExecutorInfo, error) {
	var executors []task.ExecutorInfo
	// 假设10秒内有心跳的为健康执行器
	threshold := time.Now().Add(-10 * time.Second)
	err := s.db.Where("status = ? AND heartbeat >= ?", "UP", threshold).Find(&executors).Error
	if err != nil {
		return nil, err
	}
	return executors, nil
}

func (s *MySQLExecutorStore) SelectHealthyExecutor(executorID string) (task.ExecutorInfo, error) {
	// 显式指定执行器时，不可静默改为随机路由；否则“固定路由”在故障时会漂移。
	if executorID != "" {
		execInfo, err := s.GetExecutorByID(executorID)
		if err != nil {
			return task.ExecutorInfo{}, fmt.Errorf("specified executor %s lookup failed: %w", executorID, err)
		}
		if execInfo.Status != "UP" || !execInfo.Heartbeat.After(time.Now().Add(-10*time.Second)) {
			return task.ExecutorInfo{}, fmt.Errorf("specified executor %s is unhealthy", executorID)
		}
		return execInfo, nil
	}

	// 随机选择一个健康的执行器
	executors, err := s.GetHealthyExecutors()
	if err != nil {
		return task.ExecutorInfo{}, fmt.Errorf("list healthy executors: %w", err)
	}
	if len(executors) == 0 {
		return task.ExecutorInfo{}, fmt.Errorf("no healthy executors available")
	}
	// 简单的随机选择
	return executors[rand.Intn(len(executors))], nil
}

func (s *MySQLExecutorStore) CleanupInactive(threshold time.Duration) error {
	// 将超过阈值未更新心跳的执行器标记为DOWN
	inactiveTime := time.Now().Add(-threshold)
	return s.db.Model(&task.ExecutorInfo{}).Where("heartbeat < ? AND status = ?", inactiveTime, "UP").Update("status", "DOWN").Error
}


```

#### 2.6 分布式协调

在分布式环境下，Go 语言在分布式协调方面可以依赖以下工具和库：

*   **Redis**：截至 2026-12 核对，维护中的 Go 客户端是 `github.com/redis/go-redis/v9`；原稿使用的 `github.com/go-redis/redis/v8` 路径已过时。简单单实例锁用 `SET key token NX PX ttl`，释放时必须比较 token 再删除；只写 `DEL` 会误删锁过期后别人重新拿到的锁。Redis 官方文档也明确建议：对可能超时的关键流程使用 fencing token，不能把“持有锁”当成永久排他证明；基于副本/故障转移的锁还受异步复制与时钟漂移影响。
*   **etcd**：用 `go.etcd.io/etcd/client/v3` 与 `client/v3/concurrency` 做选主。客户端 session 绑定租约并自动续租，`concurrency.Mutex` 通过事务实现抢占；只有 session 仍有效、拿到领导权的一方才派发，并监控 `session.Done()` 停止接新触发。租约同样有到期边界：旧 leader 可能仍在运行，故仍要数据库唯一占用与 fencing token，不能仅靠互斥锁。
*   **职责选择**：任务定义、触发记录和业务幂等键以数据库为事实来源；Redis/etcd 负责租约/协调；Kafka 适合解耦派发与削峰，但不是调度唯一性的替代品。不要把“Redis 有个锁”误当成 exactly-once。

```go
// distributed/redis_lock.go (示例，简化版)
package distributed

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"sync"
	"time"

	"github.com/redis/go-redis/v9"
)

// RedisLocker 实现 scheduler.DistributedLocker 接口
type RedisLocker struct {
	client *redis.Client
	tokens sync.Map // 简化接口下保存本客户端 key -> 随机 token；生产代码应显式传递锁句柄
}

var unlockIfTokenMatches = redis.NewScript(`
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
end
return 0
`)

// NewRedisLocker 创建 Redis Locker 实例
func NewRedisLocker(addr string) *RedisLocker {
	rdb := redis.NewClient(&redis.Options{
		Addr: addr,
	})
	return &RedisLocker{client: rdb}
}

func (l *RedisLocker) Lock(key string, expiration time.Duration) (bool, error) {
	random := make([]byte, 16)
	if _, err := rand.Read(random); err != nil {
		return false, err
	}
	token := hex.EncodeToString(random)
	ok, err := l.client.SetNX(context.Background(), key, token, expiration).Result()
	if err != nil {
		return false, err
	}
	if ok {
		l.tokens.Store(key, token)
	}
	return ok, nil
}

func (l *RedisLocker) Unlock(key string) error {
	value, ok := l.tokens.LoadAndDelete(key)
	if !ok {
		return nil
	}
	// 只有值仍等于本次 Lock 写入的随机 token 才删除。
	return unlockIfTokenMatches.Run(context.Background(), l.client, []string{key}, value.(string)).Err()
}

// 这个接口没有 token 返回值和续期方法，只适用于本文“保护一次加载”的教学用法；
// leader 选主请优先使用 etcd session/Mutex，并配合 2.7 的触发占用与 fencing。

// ServiceDiscoveryClient 的实现示例 (基于HTTP回调，实际可能用Consul/etcd)
// service_discovery/http_sd.go (示例)
package servicediscovery

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"log"
	"net/http"
	"time"
	"your_project_name/task" // 假设你的任务定义在 your_project_name/task 包中
)

type HTTPSDClient struct {
	adminAddr string // 调度中心的地址
	httpClient *http.Client
}

func NewHTTPSDClient(adminAddr string) *HTTPSDClient {
	return &HTTPSDClient{
		adminAddr: adminAddr,
		httpClient: &http.Client{Timeout: 5 * time.Second},
	}
}

func (c *HTTPSDClient) RegisterExecutor(info task.ExecutorInfo) error {
	registerURL := fmt.Sprintf("%s/api/executor/register", c.adminAddr)
	jsonData, err := json.Marshal(info)
	if err != nil {
		return fmt.Errorf("failed to marshal executor info: %w", err)
	}

	req, err := http.NewRequest("POST", registerURL, bytes.NewBuffer(jsonData))
	if err != nil {
		return fmt.Errorf("failed to create register request: %w", err)
	}
	req.Header.Set("Content-Type", "application/json")

	resp, err := c.httpClient.Do(req)
	if err != nil {
		return fmt.Errorf("failed to send register request: %w", err)
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		bodyBytes, _ := io.ReadAll(resp.Body)
		return fmt.Errorf("register failed with status %d: %s", resp.StatusCode, string(bodyBytes))
	}
	log.Printf("Executor %s registered/heartbeat sent successfully.", info.ID)
	return nil
}

func (c *HTTPSDClient) GetHealthyExecutors() ([]task.ExecutorInfo, error) {
	listURL := fmt.Sprintf("%s/api/executors", c.adminAddr)
	resp, err := c.httpClient.Get(listURL)
	if err != nil {
		return nil, fmt.Errorf("failed to get healthy executors: %w", err)
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		bodyBytes, _ := io.ReadAll(resp.Body)
		return nil, fmt.Errorf("failed to get healthy executors with status %d: %s", resp.StatusCode, string(bodyBytes))
	}

	var executors []task.ExecutorInfo
	if err := json.NewDecoder(resp.Body).Decode(&executors); err != nil {
		return nil, fmt.Errorf("failed to decode executors response: %w", err)
	}
	return executors, nil
}

```

通过上述 Go 语言的实现细节和代码示例，我们初步构建了任务调度系统的核心组件。第三章节将提供一个更完整的、类似 XXL-Job 的 Go 语言实现代码。

#### 2.7 生产化边界与 2026-12 核对

这一节不是再加一层框架，而是列出从上面的教学骨架走到线上系统前必须补齐的契约。原稿里最危险的遗漏，按影响排序如下。

**（1）触发唯一性、leader 与状态机**

不要用“任务级 `Status`”表达运行尝试：一个周期任务可以处于启用状态，同时上一次执行失败、下一次已经排队。至少拆成三层：

| 对象 | 作用 | 建议状态/字段 |
| --- | --- | --- |
| 任务定义 `job` | 配置和启停 | `ENABLED / PAUSED`、`schedule_kind`、`cron_spec`、`interval_seconds`、`timezone`、`misfire_policy`、`max_catchup`、`spec_version` |
| 逻辑触发 `occurrence` | 一次“应当发生”的触发 | `PENDING / QUEUED / RUNNING / SUCCEEDED / FAILED / CANCELLED / EXPIRED / UNKNOWN`、`scheduled_for_utc`、`next_attempt_at` |
| 执行尝试 `attempt` | occurrence 的一次实际执行 | `RUNNING / SUCCEEDED / FAILED / CANCELLED / LOST`、`executor_id`、`lease_token`、`lease_expires_at`、`heartbeat_at`、`attempt_no` |

暂停只阻止生成新 occurrence，不自动杀掉正在运行的 attempt；取消是幂等请求，只有 worker 确认终止或租约到期后才落终态。重试创建新的 attempt，不把同一个 attempt 从终态重新打开。终态写入用条件更新（CAS）：`WHERE attempt_id=? AND status='RUNNING' AND lease_token=?`；重复的同一终态可返回成功，迟到的旧回调不可覆盖新结果。

多实例触发流程应为：**etcd/数据库选主且持续续租 → leader 在一个数据库事务里推进 `next_run_at` 并插入唯一 occurrence → worker 以租约领取 attempt → 执行 → 带租约/attempt ID 回写。** 唯一键至少要包括 `(job_id, trigger_kind, trigger_key)`：周期触发用规范化 UTC 的 `scheduled_for` 作 `trigger_key`，手动触发用客户端生成的 `request_id`，一次性任务用其唯一触发标识。这样即使两个 leader 短暂并存，重复的一方也只能撞唯一键而无法生成第二条待执行记录。

锁过期不表示旧进程停止。给每次领导权/执行领取一个单调递增的 fencing token，并让关键写入（数据库状态、业务幂等表、或支持令牌的外部资源）拒绝小于最新 token 的请求。仅在“写入结果”时比较 token，仍阻止不了旧 worker 在租约失效前已经发起的计费/转账等副作用，所以业务操作还必须带稳定幂等键，或把业务变更和结果确认放进同一个受 fencing 保护的事务。etcd 的 `client/v3/concurrency` session/Mutex 适合选主，但同样只是租约协调，不能替代这一层。

**（2）Cron、固定间隔、一次性任务与 misfire**

- **Cron**：`robfig/cron/v3` 默认解析 5 字段（分钟在前）；原稿启用 6 字段表达式却没有 `cron.WithSeconds()`，任务会在注册时直接解析失败。默认时区是 `time.Local`，可通过 `WithLocation` 或表达式前缀 `CRON_TZ=Asia/Shanghai` 指定。官方文档（截至 2026-12 核对）明确说明：因夏令时“春季拨快”而不存在的本地时刻不会触发；间隔任务 `@every` 按加入时刻开始计周期，**不扣除任务运行时间**，小于 1 秒会向上取整。当前代码改成 `WithSeconds + WithLocation(time.UTC)` 后，示例的 `*/10 * * * * *` 才与每 10 秒的说明一致。
- **固定间隔**：先选语义。固定速率（start-to-start）是 `next_scheduled = previous_scheduled + interval`，即使上一次超时也不漂移；固定延迟（delay-after-completion）是“上一次结束后再等 interval”。二者不能共用 `cron.Every`。若要求重叠策略（允许并发、跳过、单机串行、丢弃后续），应绑定任务定义并在分布式层面执行；原稿的 `cron.DelayIfStillRunning` 只包住“派发函数”，而该函数立即启动 goroutine 返回，所以它没有限制真正执行的重叠。
- **一次性**：保存绝对的 `run_at_utc` 与 `deadline`，生成唯一 occurrence；成功后任务定义结束。重启补偿必须先过 `deadline`（逾期跳过并记录 `EXPIRED`），否则可能在恢复时突然补跑过期操作。原稿模型只有 `CronSpec` 和 `Interval`，`GetRunnableJobs` 还把它们作为过滤条件，因此“一次性任务”实际上没有实现。
- **Misfire 策略**：对每个错过的时刻显式选择 `SKIP` / `FIRE_ONCE` / 有上限的追赶（`max_catchup` + 全局追赶速率限制）；默认不要对停机几小时的任务逐秒补跑。可参考 Kubernetes CronJob 的 `startingDeadlineSeconds` 与 `concurrencyPolicy` 语义（截至 2026-12 核对）。`SKIP` 也要留下一条 `EXPIRED/SKIPPED` 记录和指标，不能静默消失。
- **时区与时钟**：持久化 UTC 时间，同时给日历型任务单独存 IANA 时区（如 `Asia/Shanghai`）；不要把本地时间字符串或数据库服务器的 `Local` 当事实。DST 回拨的重复本地时刻要选“第一次/第二次/都执行”，跳过的本地时刻按策略顺延或跳过。`time.Time` 的单调时钟只适合进程内测时长；写入数据库和比较 `next_run_at` 用墙上时钟，靠 NTP/单调偏差监控保证足够精确，不能因进程时钟回拨把已推进的 `next_run_at` 写回去。跨时区固定间隔应加真实经过时间，而不是加“本地日历的一天”。

**（3）重试、超时、取消与故障恢复**

- 原稿定义了 `RetryTimes`，但调度器和执行器从未读取它。重试应只针对可重试错误（429、连接重置、执行器容量不足等），使用指数退避 + 抖动 + 最大尝试次数/总时限，并在创建新 attempt 前检查任务的并发和追赶策略；永久错误进入失败/死信，不参与无限重试。
- `context.WithTimeout` 是协作式取消。HTTP 客户端取消只停止本地等待，服务端可能已提交副作用；`exec.CommandContext` 默认终止直接进程，子进程可能继续运行，原稿的 `/bin/bash -c` 尤其容易留下孙进程。教学代码加了 `WaitDelay` 只能缓解管道阻塞，生产要在 Unix 用进程组、在 Linux 用 cgroups/容器隔离，并明确超时后的 `TIMEOUT/UNKNOWN` 与对账，不能简单断言“超时 = 一定没执行”。
- 执行器失联时，以“连续多个心跳周期未续租”触发 LOST 扫描；扫描与旧 worker 的上报竞争必须靠租约条件更新解决。只有业务声明了幂等键、确认重试安全，才自动重新入队；否则进入 `UNKNOWN` 并报警/人工核对。进程内 `defer` 回调在崩溃时会丢失，结果要本地可恢复或由服务端租约扫描补判。

**（4）心跳、路由、分片与并发**

- 心跳是**存活信号**，不是负载或业务成功信号。数据库查询阈值应至少覆盖 3 个心跳周期并预留调度抖动；心跳最好带 `inflight / capacity`、负载和版本，阈值从预计的迟到上限推导。原稿 10 秒心跳配 15 秒判定，只容得下一次抖动，且清理每 30 秒才跑一次，状态更新会迟到。
- 指定 `ExecutorID` 是固定路由时，不可像原稿 `SelectHealthyExecutor` 那样找不到就随机兜底；若想故障转移，应单独配置 `FAILOVER` 路由并接受“可能重试已运行任务”的语义。选择随机/轮询之后最好做容量预留，否则“查到健康”与“真正接收”之间会发生竞态；执行器返回 503 时由调度方按重试策略处理。
- 分片广播要固定一次 occurrence 的分片总数 `N` 和 `[0, N)` 的索引，每个分片是独立可重试的尝试，并汇总“全部成功才算成功”；扩缩容只影响后续 occurrence，不能在运行中临时改变 N。重分配需要租约过期 + fencing，旧分片若仍在运行，必须由幂等键或 fencing 阻止重复副作用。原稿仅提到随机路由，不能据此声称已具备动态分片或精确故障转移。

**（5）结果回写、日志和接口边界**

- 派发接口明确返回 `202 Accepted`（或等价 ACK）和 attempt ID，不等于任务成功；完成结果由执行器回调/服务端拉取。回调必须鉴权、带 attempt ID，并按 2.7（1） 的条件状态迁移处理重试和乱序；只拿 `log_id` 查询参数且无鉴权的写法最多用于同机教学。原稿的异步 ACK 被调度器误当最终 `ExecutorResult`，导致“刚接收就写失败”，这一点已在代码中改正。
- 控制面与数据面分开超时：派发 ACK 客户端可以 5 秒超时，任务请求由任务 deadline 控制；否则原稿 30 秒 HTTP Client 会把配置为 60 秒以上的 HTTP 任务提前截断。`http.NewRequestWithContext` 接收 `strings.Reader` 时才能正确设置长度与重定向重放；读响应体应加大小上限。回调失败要重试/落盘，不能只打印日志。
- 日志是审计而非执行本身：用 `job_id / occurrence_id / attempt_id / executor_id / trace_id` 串起来，区分 stdout/stderr 与错误分类，设置单次输出上限（示例限制为 1 MiB）和保留/清理策略，避免 `LONGTEXT` 无界增长。对敏感参数、请求头和输出做脱敏。
- 管理 API、执行器 `/execute`、结果回调都应认证授权并限制网络入口；原稿均未实现。HTTP 回调任务只允许受控协议/地址（防 SSRF 到元数据地址或内网）、限制重定向和响应大小；Shell 任务只接受可信定义，按租户/任务隔离资源。HTTP Server 还应设置 `ReadHeaderTimeout`、合理的 `IdleTimeout`，并对请求体设上限。

**（6）Kafka、offset 与“至少一次”**

Kafka 可以在“调度器生成 occurrence”之后承担派发和削峰，但**不能把 Kafka 当唯一调度真相或靠它获得 exactly-once 执行**：

- 写任务状态和投递消息若分属两个系统，用事务 outbox（同一本地事务写 occurrence/outbox，再由 relay 发 Kafka），消费端以 `occurrence_id` 或业务幂等键去重；否则双写之间崩溃会出现只落库未发消息或只发消息未落库。
- Kafka 消费组 offset 是“下一次从哪里读”。`enable.auto.commit=true` 时客户端会周期性后台提交（截至 2026-12 核对，默认 true）；消费后、副作用完成前崩溃会重放，副作用完成后、提交前崩溃也会重放。先提交后处理则可能丢任务。因此处理完成后才手动提交 offset，并且处理与提交之间仍要幂等；提交更大 offset 会隐含前面同分区 offset 已处理，异步并发处理时尤其要防止“先完成 11、后完成 10”导致 10 被跳过。
- 若处理可能超过 `max.poll.interval.ms`（官方当前文档默认 300000 ms），消费者会被认为失败并触发再平衡，另一实例可能重复处理同一批；拆小批、异步但持续 `poll`、暂停分区或提高该阈值的代价都必须评估，并以租约/fencing 防止旧实例回写。
- Kafka 生产者的 `enable.idempotence` 只能抑制重试导致的重复生产与分区内乱序（Kafka 4.4 文档核对：需 `acks=all`、`retries>0`、`max.in.flight.requests.per.connection<=5` 等；无冲突配置时默认开启）。它不等于“业务任务只执行一次”，也不覆盖业务层重试或生产者进程重启。

**（7）版本与参考实现核对**

截至 2026-12-29，Go 模块代理给出的最新稳定版本为：`github.com/gin-gonic/gin v1.13.0`、`github.com/redis/go-redis/v9 v9.24.1`、`gorm.io/gorm v1.31.2`、`gorm.io/driver/mysql v1.6.1`、`github.com/gofrs/uuid/v5 v5.5.1`；`github.com/robfig/cron/v3` 仍是 v3.0.1。Gin v1.13.0 和 go-redis v9.24.1 的 `go.mod` 要求 Go 1.26，Go 官方发布页在该日最新为 1.27.5（1.26/1.27 系仍受支持），所以原稿的 Go 1.22 + Gin 1.10 + go-redis v8 依赖组合已过时，且 `gorm.io/driver/mysql <= v1.6.0` 已被官方模块文件标为 retract；第 3 节 `go.mod` 已更新。XXL-JOB 官方 GitHub 最新 release 为 v3.5.0（2026-10-09），其能力包括调度过期/阻塞策略、分片广播、故障转移、OpenAPI 和按执行器配置的访问令牌等；本文只是受其启发的简化模型，不是对等实现（截至 2026-12 核对）。

官方核对来源（访问日期 2026-12-29）：[robfig/cron v3 文档](https://pkg.go.dev/github.com/robfig/cron/v3)、[Redis 分布式锁](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)、[etcd API guarantees](https://etcd.io/docs/v3.5/learning/api_guarantees/)、[Kafka 4.4 consumer configs](https://kafka.apache.org/44/configuration/consumer-configs/)、[Kafka 4.4 producer configs](https://kafka.apache.org/44/configuration/producer-configs/)、[Kubernetes CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)、[Go 发布历史](https://go.dev/doc/devel/release)、[XXL-JOB v3.5.0](https://github.com/xuxueli/xxl-job/releases/tag/3.5.0)。


### 3. 一个完备的类比 XXL-Job 的任务调度系统的 Golang 实现代码完整版

#### 分析设计

*   **目标**: 提供一个受 XXL-Job 启发的、按模块拆分的教学骨架，覆盖核心调度、执行、管理和单机生命周期。**它不是直接可投产的完整平台**：一次性任务/依赖任务、持久化 occurrence、真正的分叉路由与分片、重试调度、多调度器防重、鉴权、迁移脚本等仍需按 2.7 补齐；原稿“复制即可运行、多个调度器只有一个活跃”的表述已纠正。
*   **架构设计**:
    *   **模块化**: 将系统划分为 `config`, `task`, `storage`, `scheduler`, `executor`, `admin`, `distributed`, `service_discovery` 等模块。
    *   **独立服务**: `scheduler`、`executor`、`admin` 将作为独立的 Go 应用程序运行。
    *   **通信**: 各组件之间主要通过 HTTP/JSON 进行通信。
    *   **持久化**: 使用 MySQL 存储任务、日志和执行器信息。
    *   **分布式协调**: Redis 令牌校验锁只用于教学中的“并发加载保护”。单 Scheduler 部署才能与本示例的正确性假设一致；多实例方案必须改为 leader 租约 + occurrence 唯一占用 + fencing，见 2.7。
*   **核心功能点**:
    *   任务的 CRUD 操作。
    *   Cron 和固定间隔任务的调度。
    *   任务分发到执行器。
    *   执行器接收并执行 HTTP/Shell 命令/Go 函数类型任务。
    *   任务执行结果上报及日志记录。
    *   执行器心跳与健康检查。
    *   单调度器的本地 Cron/间隔触发与派发（不等价于分布式唯一触发）。
*   **运行说明**: 提供如何启动各个组件以及数据库、Redis 的简要说明。

#### 详细代码实现与说明

我们将构建一个包含以下目录结构的项目：

```
your_project_name/
├── main.go               # 程序的入口点，用于启动不同的服务
├── config/               # 配置管理
│   └── config.go
├── task/                 # 任务模型定义
│   └── model.go
├── storage/              # 数据持久化层（MySQL实现）
│   └── mysql.go
├── scheduler/            # 调度器逻辑
│   └── scheduler.go
├── executor/             # 执行器逻辑
│   └── executor.go
├── admin/                # 调度中心管理逻辑（Web API）
│   └── server.go
├── distributed/          # 分布式组件（如Redis锁）
│   └── redis_lock.go
├── service_discovery/    # 服务发现客户端（Admin Server 充当服务端）
│   └── http_sd.go
├── go.mod
├── go.sum
└── db_schema.sql         # 数据库表结构
```

**1. `db_schema.sql` (数据库表结构)**

```sql
-- db_schema.sql
-- 约定：所有 DATETIME 都按 UTC 写入和读取；应用连接使用 loc=UTC，并将会话时区设为 UTC。
-- 任务表
CREATE TABLE IF NOT EXISTS `jobs` (
    `id` VARCHAR(36) PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL,
    `description` TEXT,
    `job_type` VARCHAR(50) NOT NULL,
    `cron_spec` VARCHAR(255) DEFAULT '',
    `interval` INT DEFAULT 0,
    `payload` TEXT,
    `executor_id` VARCHAR(36) DEFAULT '',
    `timeout` INT DEFAULT 60,
    `retry_times` INT DEFAULT 0,
    `status` VARCHAR(50) NOT NULL,
    `created_at` DATETIME NOT NULL,
    `updated_at` DATETIME NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 任务执行日志表
CREATE TABLE IF NOT EXISTS `job_execution_logs` (
    `id` VARCHAR(36) PRIMARY KEY,
    `job_id` VARCHAR(36) NOT NULL,
    `executor_id` VARCHAR(36) NOT NULL,
    `start_time` DATETIME NOT NULL,
    `end_time` DATETIME,
    `status` VARCHAR(50) NOT NULL,
    `output` LONGTEXT,
    `error` TEXT,
    `duration` BIGINT DEFAULT 0, -- 毫秒
    `created_at` DATETIME NOT NULL,
    KEY `idx_job_id` (`job_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 执行器信息表
CREATE TABLE IF NOT EXISTS `executor_infos` (
    `id` VARCHAR(36) PRIMARY KEY,
    `address` VARCHAR(255) NOT NULL,
    `heartbeat` DATETIME NOT NULL,
    `status` VARCHAR(50) NOT NULL,
    `created_at` DATETIME NOT NULL,
    `updated_at` DATETIME NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

```

**2. `go.mod` (Go 模块文件)**

```go
// go.mod
module your_project_name

go 1.26.0

// 截至 2026-12-29 按 Go module proxy 的官方最新 tag 核对。
// 间接依赖不手写版本，由 go mod tidy 按所选版本计算。
require (
	github.com/gin-gonic/gin v1.13.0
	github.com/gofrs/uuid/v5 v5.5.1 // for generating UUIDs
	github.com/redis/go-redis/v9 v9.24.1 // for distributed lock
	github.com/robfig/cron/v3 v3.0.1 // for cron scheduling
	gorm.io/driver/mysql v1.6.1 // v1.0.0~v1.6.0 已被该模块 retract
	gorm.io/gorm v1.31.2 // ORM
)
```

**3. `config/config.go`**

```go
// config/config.go
package config

import (
	"fmt"
	"os"
)

// AppConfig 应用程序配置
type AppConfig struct {
	AdminPort  string
	SchedulerPort string // 调度器不直接对外暴露端口，这里只是用于标识或内部通信
	ExecutorPort string
	MySQLDSN   string
	RedisAddr  string
}

// LoadConfig 从环境变量加载配置
func LoadConfig() (*AppConfig, error) {
	cfg := &AppConfig{
		AdminPort:  os.Getenv("ADMIN_PORT"),
		SchedulerPort: os.Getenv("SCHEDULER_PORT"), // Placeholder
		ExecutorPort: os.Getenv("EXECUTOR_PORT"),
		MySQLDSN:   os.Getenv("MYSQL_DSN"),
		RedisAddr:  os.Getenv("REDIS_ADDR"),
	}

	if cfg.AdminPort == "" {
		cfg.AdminPort = "8080" // 默认端口
	}
	if cfg.SchedulerPort == "" {
		cfg.SchedulerPort = "8081" // Placeholder
	}
	if cfg.ExecutorPort == "" {
		cfg.ExecutorPort = "8082" // 默认端口
	}

	if cfg.MySQLDSN == "" {
		return nil, fmt.Errorf("MYSQL_DSN environment variable not set")
	}
	if cfg.RedisAddr == "" {
		return nil, fmt.Errorf("REDIS_ADDR environment variable not set")
	}

	return cfg, nil
}
```

**4. `task/model.go`**

```go
// task/model.go (与前面章节相同，无需修改)
package task

import (
	"time"
)

// JobType 定义任务的类型，例如 HTTP_CALLBACK, SHELL_COMMAND, GO_FUNCTION
type JobType string

const (
	JobTypeHTTPCallback JobType = "HTTP_CALLBACK"
	JobTypeShellCommand JobType = "SHELL_COMMAND"
	JobTypeGoFunction   JobType = "GO_FUNCTION" // 表示由执行器内部Go函数直接执行
)

// JobStatus 定义任务的状态
type JobStatus string

const (
	JobStatusPending   JobStatus = "PENDING"   // 待调度
	JobStatusScheduling JobStatus = "SCHEDULING" // 调度中
	JobStatusRunning   JobStatus = "RUNNING"   // 执行中
	JobStatusSuccess   JobStatus = "SUCCESS"   // 执行成功
	JobStatusFailed    JobStatus = "FAILED"    // 执行失败
	JobStatusPaused    JobStatus = "PAUSED"    // 已暂停
)

// Job 定义一个任务的结构体
type Job struct {
	ID          string    `json:"id" gorm:"primarykey"`           // 任务唯一ID
	Name        string    `json:"name"`         // 任务名称
	Description string    `json:"description"`  // 任务描述
	JobType     JobType   `json:"job_type"`     // 任务类型
	CronSpec    string    `json:"cron_spec" gorm:"default:''"`    // Cron表达式，用于定时任务
	Interval    int       `json:"interval" gorm:"default:0"`     // 间隔时间（秒），用于循环任务
	Payload     string    `json:"payload"`      // 任务执行参数（JSON字符串或其他格式）
	ExecutorID  string    `json:"executor_id" gorm:"default:''"`  // 指定执行器ID，可选
	Timeout     int       `json:"timeout" gorm:"default:60"`      // 执行超时时间（秒）
	RetryTimes  int       `json:"retry_times" gorm:"default:0"`  // 重试次数
	Status      JobStatus `json:"status"`       // 任务状态
	CreatedAt   time.Time `json:"created_at"`   // 创建时间
	UpdatedAt   time.Time `json:"updated_at"`   // 更新时间
}

// JobExecutionLog 记录任务的每次执行日志
type JobExecutionLog struct {
	ID          string    `json:"id" gorm:"primarykey"`
	JobID       string    `json:"job_id"`
	ExecutorID  string    `json:"executor_id"`
	StartTime   time.Time `json:"start_time"`
	EndTime     *time.Time `json:"end_time"` // 运行中为 null，完成后写入
	Status      JobStatus `json:"status"` // 本次执行的状态 (SUCCESS/FAILED)
	Output      string    `json:"output" gorm:"type:longtext"` // 任务执行的输出/日志
	Error       string    `json:"error"`  // 错误信息
	Duration    int64     `json:"duration" gorm:"default:0"` // 执行耗时（毫秒）
	CreatedAt   time.Time `json:"created_at"`
}

// ExecutorInfo 记录执行器的信息
type ExecutorInfo struct {
	ID        string    `json:"id" gorm:"primarykey"`        // 执行器唯一ID
	Address   string    `json:"address"`   // 执行器地址 (e.g., "http://127.0.0.1:8081")
	Heartbeat time.Time `json:"heartbeat"` // 最后一次心跳时间
	Status    string    `json:"status"`    // 执行器状态 (e.g., "UP", "DOWN")
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

```

**5. `storage/mysql.go`**

```go
// storage/mysql.go (与前面章节基本相同，添加了CRUD方法)
package storage

import (
	"fmt"
	"math/rand"
	"time"

	"github.com/gofrs/uuid/v5"
	"gorm.io/driver/mysql"
	"gorm.io/gorm"
	"gorm.io/gorm/clause"
	"gorm.io/gorm/logger"
	"your_project_name/task" // 假设你的任务定义在 your_project_name/task 包中
)

// MySQLJobStore 实现 task.JobStore 接口
type MySQLJobStore struct {
	db *gorm.DB
}

// NewMySQLJobStore 创建MySQL Job Store实例
func NewMySQLJobStore(dsn string) (*MySQLJobStore, error) {
	db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
		Logger: logger.Default.LogMode(logger.Info), // 打印SQL日志
	})
	if err != nil {
		return nil, err
	}

	// 自动迁移数据库Schema
	err = db.AutoMigrate(
		&task.Job{},
		&task.JobExecutionLog{},
	)
	if err != nil {
		return nil, fmt.Errorf("failed to auto migrate database: %w", err)
	}

	return &MySQLJobStore{db: db}, nil
}

// Implement JobStore interface
func (s *MySQLJobStore) CreateJob(job *task.Job) error {
	id, err := uuid.NewV4()
	if err != nil {
		return fmt.Errorf("generate job id: %w", err)
	}
	job.ID = id.String()
	job.Status = task.JobStatusPending // 不信任客户端传来的运行态
	if job.Timeout <= 0 {
		job.Timeout = 60
	}
	now := time.Now().UTC()
	job.CreatedAt = now
	job.UpdatedAt = now
	return s.db.Create(job).Error
}

func (s *MySQLJobStore) UpdateJob(job *task.Job) error {
	// 不用 Save：请求体没有 CreatedAt 等字段时，Save 会把零值写回，甚至覆盖 status。
	res := s.db.Model(&task.Job{}).Where("id = ?", job.ID).Updates(map[string]interface{}{
		"name":         job.Name,
		"description":  job.Description,
		"job_type":     job.JobType,
		"cron_spec":    job.CronSpec,
		"interval":     job.Interval,
		"payload":      job.Payload,
		"executor_id":  job.ExecutorID,
		"timeout":      job.Timeout,
		"retry_times":  job.RetryTimes,
		"updated_at":   time.Now().UTC(),
	})
	if res.Error != nil {
		return res.Error
	}
	if res.RowsAffected == 0 {
		var count int64
		if err := s.db.Model(&task.Job{}).Where("id = ?", job.ID).Count(&count).Error; err != nil {
			return err
		}
		if count == 0 {
			return fmt.Errorf("job %s not found", job.ID)
		}
	}
	return nil
}

func (s *MySQLJobStore) DeleteJob(id string) error {
	res := s.db.Delete(&task.Job{}, "id = ?", id)
	if res.Error != nil {
		return res.Error
	}
	if res.RowsAffected == 0 {
		return fmt.Errorf("job %s not found", id)
	}
	return nil
}

func (s *MySQLJobStore) GetJobByID(id string) (task.Job, error) {
	var job task.Job
	err := s.db.Where("id = ?", id).First(&job).Error
	if err != nil {
		return task.Job{}, err
	}
	return job, nil
}

func (s *MySQLJobStore) ListJobs(page, pageSize int) ([]task.Job, int64, error) {
	if page < 1 {
		page = 1
	}
	if pageSize < 1 {
		pageSize = 20
	}
	if pageSize > 100 {
		pageSize = 100
	}
	var jobs []task.Job
	var total int64
	if err := s.db.Model(&task.Job{}).Count(&total).Error; err != nil {
		return nil, 0, err
	}
	err := s.db.Order("created_at DESC").Limit(pageSize).Offset((page - 1) * pageSize).Find(&jobs).Error
	if err != nil {
		return nil, 0, err
	}
	return jobs, total, nil
}


func (s *MySQLJobStore) GetRunnableJobs() ([]task.Job, error) {
	var jobs []task.Job
	// 教学简化：status 仅表示是否暂停，不支持一次性任务的“完成后结束”状态。
	// 生产模型应读取 next_run_at <= now 的 occurrence/任务，见 2.7。
	err := s.db.Where("status != ? AND (cron_spec != '' OR `interval` > 0)", task.JobStatusPaused).Find(&jobs).Error
	if err != nil {
		return nil, err
	}
	return jobs, nil
}

func (s *MySQLJobStore) UpdateJobStatus(id string, status task.JobStatus) error {
	res := s.db.Model(&task.Job{}).Where("id = ?", id).Updates(map[string]interface{}{
		"status":     status,
		"updated_at": time.Now().UTC(),
	})
	if res.Error != nil {
		return res.Error
	}
	if res.RowsAffected == 0 {
		return fmt.Errorf("job %s not found", id)
	}
	return nil
}

func (s *MySQLJobStore) LogExecution(jobID, executorID string, status task.JobStatus, output, errMsg string, duration int64) (string, error) {
	id, err := uuid.NewV4()
	if err != nil {
		return "", fmt.Errorf("generate execution id: %w", err)
	}
	logEntry := task.JobExecutionLog{
		ID:         id.String(),
		JobID:      jobID,
		ExecutorID: executorID,
		StartTime:  time.Now(),
		Status:     status,
		Output:     output,
		Error:      errMsg,
		Duration:   duration,
		CreatedAt:  time.Now().UTC(),
	}
	if err := s.db.Create(&logEntry).Error; err != nil {
		return "", err
	}
	return logEntry.ID, nil
}

func (s *MySQLJobStore) UpdateExecutionLog(logID string, status task.JobStatus, output, errMsg string, duration int64) error {
	// CAS：只允许 RUNNING -> SUCCESS/FAILED；同一终态的重复回调视为成功，旧回调不能覆盖新终态。
	res := s.db.Model(&task.JobExecutionLog{}).
		Where("id = ? AND status = ?", logID, task.JobStatusRunning).
		Updates(map[string]interface{}{
		"status":   status,
		"output":   output,
		"error":    errMsg,
		"end_time": time.Now().UTC(),
		"duration": duration,
	})
	if res.Error != nil {
		return res.Error
	}
	if res.RowsAffected == 1 {
		return nil
	}
	var current task.JobExecutionLog
	if err := s.db.Select("id", "status").Where("id = ?", logID).First(&current).Error; err != nil {
		return fmt.Errorf("execution log %s not found: %w", logID, err)
	}
	if current.Status == status {
		return nil
	}
	return fmt.Errorf("invalid execution state transition for %s: %s -> %s", logID, current.Status, status)
}

func (s *MySQLJobStore) GetJobLogs(jobID string, page, pageSize int) ([]task.JobExecutionLog, int64, error) {
	if page < 1 {
		page = 1
	}
	if pageSize < 1 {
		pageSize = 20
	}
	if pageSize > 100 {
		pageSize = 100
	}
	var logs []task.JobExecutionLog
	var total int64
	query := s.db.Model(&task.JobExecutionLog{}).Where("job_id = ?", jobID)
	if err := query.Count(&total).Error; err != nil {
		return nil, 0, err
	}
	err := query.Order("created_at DESC").Limit(pageSize).Offset((page - 1) * pageSize).Find(&logs).Error
	if err != nil {
		return nil, 0, err
	}
	return logs, total, nil
}

// MySQLExecutorStore 实现 admin.ExecutorStore 和 scheduler.ExecutorManager 的部分接口
type MySQLExecutorStore struct {
	db *gorm.DB
}

// NewMySQLExecutorStore 创建MySQL Executor Store实例
func NewMySQLExecutorStore(dsn string) (*MySQLExecutorStore, error) {
	db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
		Logger: logger.Default.LogMode(logger.Info),
	})
	if err != nil {
		return nil, err
	}
	err = db.AutoMigrate(&task.ExecutorInfo{})
	if err != nil {
		return nil, fmt.Errorf("failed to auto migrate executor table: %w", err)
	}
	return &MySQLExecutorStore{db: db}, nil
}

// Implement admin.ExecutorStore interface
func (s *MySQLExecutorStore) SaveExecutor(info task.ExecutorInfo) error {
	info.UpdatedAt = time.Now()
	// Upsert操作：如果存在则更新，不存在则创建
	return s.db.Clauses(clause.OnConflict{
		Columns:   []clause.Column{{Name: "id"}},
		DoUpdates: clause.AssignmentColumns([]string{"address", "heartbeat", "status", "updated_at"}),
	}).Create(&info).Error
}

func (s *MySQLExecutorStore) GetExecutorByID(id string) (task.ExecutorInfo, error) {
	var execInfo task.ExecutorInfo
	err := s.db.Where("id = ?", id).First(&execInfo).Error
	if err != nil {
		return task.ExecutorInfo{}, err
	}
	return execInfo, nil
}

func (s *MySQLExecutorStore) GetHealthyExecutors() ([]task.ExecutorInfo, error) {
	var executors []task.ExecutorInfo
	// 假设15秒内有心跳的为健康执行器
	threshold := time.Now().Add(-15 * time.Second)
	err := s.db.Where("status = ? AND heartbeat >= ?", "UP", threshold).Find(&executors).Error
	if err != nil {
		return nil, err
	}
	return executors, nil
}

func (s *MySQLExecutorStore) SelectHealthyExecutor(executorID string) (task.ExecutorInfo, error) {
	// 显式指定即固定路由；执行器不可用时返回错误，是否故障转移由独立的路由策略决定。
	if executorID != "" {
		execInfo, err := s.GetExecutorByID(executorID)
		if err != nil {
			return task.ExecutorInfo{}, fmt.Errorf("specified executor %s lookup failed: %w", executorID, err)
		}
		if execInfo.Status != "UP" || !execInfo.Heartbeat.After(time.Now().Add(-15*time.Second)) {
			return task.ExecutorInfo{}, fmt.Errorf("specified executor %s is unhealthy", executorID)
		}
		return execInfo, nil
	}

	// 随机选择一个健康的执行器
	executors, err := s.GetHealthyExecutors()
	if err != nil {
		return task.ExecutorInfo{}, fmt.Errorf("list healthy executors: %w", err)
	}
	if len(executors) == 0 {
		return task.ExecutorInfo{}, fmt.Errorf("no healthy executors available")
	}
	// 简单的随机选择
	return executors[rand.Intn(len(executors))], nil
}

func (s *MySQLExecutorStore) CleanupInactive(threshold time.Duration) error {
	// 将超过阈值未更新心跳的执行器标记为DOWN
	inactiveTime := time.Now().Add(-threshold)
	return s.db.Model(&task.ExecutorInfo{}).Where("heartbeat < ? AND status = ?", inactiveTime, "UP").Update("status", "DOWN").Error
}

```

**6. `distributed/redis_lock.go`**

```go
// distributed/redis_lock.go (与前面章节相同)
package distributed

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"sync"
	"time"

	"github.com/redis/go-redis/v9"
)

// RedisLocker 实现 scheduler.DistributedLocker 接口
type RedisLocker struct {
	client *redis.Client
	tokens sync.Map
}

var unlockIfTokenMatches = redis.NewScript(`
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
end
return 0
`)

// NewRedisLocker 创建 Redis Locker 实例
func NewRedisLocker(addr string) *RedisLocker {
	rdb := redis.NewClient(&redis.Options{
		Addr: addr,
	})
	return &RedisLocker{client: rdb}
}

func (l *RedisLocker) Lock(key string, expiration time.Duration) (bool, error) {
	random := make([]byte, 16)
	if _, err := rand.Read(random); err != nil {
		return false, err
	}
	token := hex.EncodeToString(random)
	ok, err := l.client.SetNX(context.Background(), key, token, expiration).Result()
	if err != nil {
		return false, err
	}
	if ok {
		l.tokens.Store(key, token)
	}
	return ok, nil
}

func (l *RedisLocker) Unlock(key string) error {
	value, ok := l.tokens.LoadAndDelete(key)
	if !ok {
		return nil
	}
	return unlockIfTokenMatches.Run(context.Background(), l.client, []string{key}, value.(string)).Err()
}

```

**7. `service_discovery/http_sd.go`**

```go
// service_discovery/http_sd.go (与前面章节相同，添加了必要的导入)
package servicediscovery

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"log"
	"net/http"
	"time"
	"your_project_name/task" // 假设你的任务定义在 your_project_name/task 包中
	"your_project_name/scheduler"
)

type HTTPSDClient struct {
	adminAddr string // 调度中心的地址
	httpClient *http.Client
}

func NewHTTPSDClient(adminAddr string) *HTTPSDClient {
	return &HTTPSDClient{
		adminAddr: adminAddr,
		httpClient: &http.Client{Timeout: 5 * time.Second},
	}
}

func (c *HTTPSDClient) RegisterExecutor(info task.ExecutorInfo) error {
	registerURL := fmt.Sprintf("%s/api/executor/register", c.adminAddr)
	jsonData, err := json.Marshal(info)
	if err != nil {
		return fmt.Errorf("failed to marshal executor info: %w", err)
	}

	req, err := http.NewRequest("POST", registerURL, bytes.NewBuffer(jsonData))
	if err != nil {
		return fmt.Errorf("failed to create register request: %w", err)
	}
	req.Header.Set("Content-Type", "application/json")

	resp, err := c.httpClient.Do(req)
	if err != nil {
		return fmt.Errorf("failed to send register request: %w", err)
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		bodyBytes, _ := io.ReadAll(resp.Body)
		return fmt.Errorf("register failed with status %d: %s", resp.StatusCode, string(bodyBytes))
	}
	log.Printf("Executor %s registered/heartbeat sent successfully.", info.ID)
	return nil
}

func (c *HTTPSDClient) GetHealthyExecutors() ([]task.ExecutorInfo, error) {
	listURL := fmt.Sprintf("%s/api/executors", c.adminAddr)
	resp, err := c.httpClient.Get(listURL)
	if err != nil {
		return nil, fmt.Errorf("failed to get healthy executors: %w", err)
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		bodyBytes, _ := io.ReadAll(resp.Body)
		return nil, fmt.Errorf("failed to get healthy executors with status %d: %s", resp.StatusCode, string(bodyBytes))
	}

	var executors []task.ExecutorInfo
	if err := json.NewDecoder(resp.Body).Decode(&executors); err != nil {
		return nil, fmt.Errorf("failed to decode executors response: %w", err)
	}
	return executors, nil
}


// HTTPExecutorManager 实现 scheduler.ExecutorManager 接口，通过HTTP调用执行器
type HTTPExecutorManager struct {
	adminAddr string // 调度中心的地址，用于获取执行器列表
	httpClient *http.Client
	sdClient   *HTTPSDClient // 服务发现客户端，用于获取健康的执行器
}

func NewHTTPExecutorManager(adminAddr string) *HTTPExecutorManager {
	return &HTTPExecutorManager{
		adminAddr: adminAddr,
		httpClient: &http.Client{Timeout: 5 * time.Second}, // 只等待“已接收”的 ACK，任务本身异步执行
		sdClient: NewHTTPSDClient(adminAddr),
	}
}

func (m *HTTPExecutorManager) SelectExecutor(executorID string) (task.ExecutorInfo, error) {
	// 如果指定了executorID，尝试获取该执行器
	if executorID != "" {
		executors, err := m.sdClient.GetHealthyExecutors()
		if err != nil {
			return task.ExecutorInfo{}, fmt.Errorf("failed to get healthy executors: %w", err)
		}
		for _, exec := range executors {
			if exec.ID == executorID {
				return exec, nil
			}
		}
		return task.ExecutorInfo{}, fmt.Errorf("specified executor %s not found or unhealthy", executorID)
	}

	// 否则随机选择一个健康的执行器
	executors, err := m.sdClient.GetHealthyExecutors()
	if err != nil {
		return task.ExecutorInfo{}, fmt.Errorf("failed to get healthy executors: %w", err)
	}
	if len(executors) == 0 {
		return task.ExecutorInfo{}, fmt.Errorf("no healthy executors available")
	}
	return executors[rand.Intn(len(executors))], nil
}

func (m *HTTPExecutorManager) Execute(executor task.ExecutorInfo, job task.Job, logID string) (scheduler.ExecutorResult, error) {
	executeURL := fmt.Sprintf("%s/execute", executor.Address)
	reqBody := struct {
		JobID   string       `json:"job_id"`
		JobType task.JobType `json:"job_type"`
		Payload string       `json:"payload"`
		Timeout int          `json:"timeout"`
		LogID   string       `json:"log_id"` // 调度器创建尝试记录后显式传入
	}{
		JobID:   job.ID,
		JobType: job.JobType,
		Payload: job.Payload,
		Timeout: job.Timeout,
		LogID:   logID,
	}

	jsonData, err := json.Marshal(reqBody)
	if err != nil {
		return scheduler.ExecutorResult{}, fmt.Errorf("failed to marshal job request: %w", err)
	}

	req, err := http.NewRequest("POST", executeURL, bytes.NewBuffer(jsonData))
	if err != nil {
		return scheduler.ExecutorResult{}, fmt.Errorf("failed to create execute request: %w", err)
	}
	req.Header.Set("Content-Type", "application/json")

	resp, err := m.httpClient.Do(req)
	if err != nil {
		return scheduler.ExecutorResult{Status: task.JobStatusFailed, Error: fmt.Sprintf("HTTP request to executor failed: %v", err)}, err
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusAccepted {
		bodyBytes, _ := io.ReadAll(io.LimitReader(resp.Body, 64<<10))
		msg := fmt.Sprintf("executor returned status %d: %s", resp.StatusCode, string(bodyBytes))
		return scheduler.ExecutorResult{Status: task.JobStatusFailed, Error: msg}, fmt.Errorf("%s", msg)
	}
	// ACK 没有完成状态。清空响应体以复用连接；最终状态只走执行器回调。
	_, _ = io.Copy(io.Discard, io.LimitReader(resp.Body, 64<<10))
	return scheduler.ExecutorResult{}, nil
}

```

**8. `scheduler/scheduler.go`**

```go
// scheduler/scheduler.go (与前面章节基本相同，集成了新的ExecutorManager)
package scheduler

import (
	"context"
	"fmt"
	"log"
	"sync"
	"time"

	"github.com/robfig/cron/v3"
	"your_project_name/task" // 假设你的任务定义在 your_project_name/task 包中
)

// Scheduler 结构体
type Scheduler struct {
	cron       *cron.Cron
	jobStore   JobStore // 用于获取和更新任务状态的接口
	executorMgr ExecutorManager // 用于管理和选择执行器的接口
	// 分布式锁，用于多调度器实例环境
	distributedLocker DistributedLocker
	ctx        context.Context
	cancel     context.CancelFunc
	mu         sync.Mutex // 保护对cron实例和jobIDToEntryID映射的并发操作

	// 辅助映射，用于管理cron entry
	jobIDToEntryID sync.Map // map[string]cron.EntryID
	entryIDToJobID sync.Map // map[cron.EntryID]string
	jobFingerprints sync.Map // map[string]string：上次注册时的执行配置指纹
}

// NewScheduler 创建一个新的调度器实例
func NewScheduler(jobStore JobStore, executorMgr ExecutorManager, locker DistributedLocker) *Scheduler {
	c := cron.New(
		cron.WithSeconds(),          // 6 字段：秒 分 时 日 月 周
		cron.WithLocation(time.UTC), // 示例统一按 UTC 解释，业务时区见 2.7
		cron.WithChain(cron.Recover(cron.DefaultLogger)),
	)
	ctx, cancel := context.WithCancel(context.Background())
	return &Scheduler{
		cron:       c,
		jobStore:   jobStore,
		executorMgr: executorMgr,
		distributedLocker: locker,
		ctx:        ctx,
		cancel:     cancel,
	}
}

// Start 启动调度器
func (s *Scheduler) Start() {
	log.Println("Scheduler started...")
	s.cron.Start()
	// 启动一个Goroutine定期加载和注册任务
	go s.loadAndRegisterJobs()
	<-s.ctx.Done() // 等待上下文取消
	log.Println("Scheduler stopped.")
}

// Stop 停止调度器
func (s *Scheduler) Stop() {
	s.cancel()
	// Stop 等待的是 cron 回调，而回调只负责异步派发，不能据此认为在跑的任务已结束。
	<-s.cron.Stop().Done()
	log.Println("Cron scheduler stopped.")
}

// loadAndRegisterJobs 启动后立即刷新，以后每 30 秒刷新一次。
// 该刷新锁只保护“读取并注册本地条目”，不是 leader 租约，不能阻止多个实例各自触发。
// 单机/教学部署可运行；多实例必须按 2.7 改成 leader + occurrence 占位 + fencing。
func (s *Scheduler) loadAndRegisterJobs() {
	ticker := time.NewTicker(30 * time.Second) // 每30秒加载一次任务
	defer ticker.Stop()

	s.loadOnce()
	for {
		select {
		case <-s.ctx.Done():
			return
		case <-ticker.C:
			s.loadOnce()
		}
	}
}

// loadOnce 避免在循环里 defer：原来的 defer 只在函数退出时执行，锁实际长期不释放。
func (s *Scheduler) loadOnce() {
	if s.distributedLocker != nil {
		lockKey := "scheduler_job_load_lock"
		locked, err := s.distributedLocker.Lock(lockKey, 20*time.Second)
		if err != nil {
			log.Printf("Failed to acquire distributed lock for job loading: %v", err)
			return
		}
		if !locked {
			log.Println("Another scheduler instance is loading jobs, skipping.")
			return
		}
		defer func() {
			if err := s.distributedLocker.Unlock(lockKey); err != nil {
				log.Printf("Failed to release distributed lock: %v", err)
			}
		}()
	}

	s.mu.Lock()
	defer s.mu.Unlock()
	log.Println("Loading and registering jobs...")
	jobs, err := s.jobStore.GetRunnableJobs()
	if err != nil {
		log.Printf("Failed to get runnable jobs: %v", err)
		return
	}
	s.clearInactiveJobs(jobs)
	for _, job := range jobs {
		s.addOrUpdateJob(job)
	}
	log.Println("Job loading and registration complete.")
}

// addOrUpdateJob 添加或更新任务到cron
func (s *Scheduler) addOrUpdateJob(job task.Job) {
	fingerprint := jobFingerprint(job)
	entryIDVal, exists := s.jobIDToEntryID.Load(job.ID)
	var entryID cron.EntryID
	if exists {
		entryID = entryIDVal.(cron.EntryID)
	}

	if exists {
		// 原代码调用 entry.Schedule.String() 既不是 cron.Schedule 接口的方法，
		// 又会在 Every 类型上比较失败，导致每 30 秒刷新都重置间隔任务。
		if saved, ok := s.jobFingerprints.Load(job.ID); ok && saved.(string) == fingerprint {
			return
		}
		// 调度或执行配置任一变化时，重建闭包以捕获新值。
		s.cron.Remove(entryID)
		s.removeEntryID(job.ID) // 移除映射
	}

	// 添加新任务或更新任务
	// 任务执行逻辑，这是一个闭包，捕获了job的信息
	jobFunc := func() {
		// 在这里，调度器选择一个合适的执行器来执行任务
		log.Printf("Job %s (%s) triggered.", job.Name, job.ID)
		executor, err := s.executorMgr.SelectExecutor(job.ExecutorID) // 根据ID或路由策略选择执行器
		if err != nil {
			log.Printf("Failed to select executor for job %s: %v", job.ID, err)
			if _, logErr := s.jobStore.LogExecution(job.ID, "N/A", task.JobStatusFailed, "", fmt.Sprintf("Failed to select executor: %v", err), 0); logErr != nil {
				log.Printf("Failed to record dispatch error for job %s: %v", job.ID, logErr)
			}
			return
		}

		// 回调立即返回；DelayIfStillRunning 不能据此约束实际任务的重叠。
		go s.executeJobOnExecutor(job, executor)
	}

	var entryIDToAdd cron.EntryID
	var err error
	if job.CronSpec != "" {
		entryIDToAdd, err = s.cron.AddFunc(job.CronSpec, jobFunc)
	} else if job.Interval > 0 {
		// 使用Cron.Every来支持间隔任务
		entryIDToAdd, err = s.cron.AddJob(cron.Every(time.Duration(job.Interval)*time.Second), cron.FuncJob(jobFunc))
	} else {
		log.Printf("Job %s (%s) has no valid cron spec or interval. Skipping.", job.Name, job.ID)
		return
	}

	if err != nil {
		log.Printf("Failed to add job %s (%s) to cron: %v", job.Name, job.ID, err)
		return
	}
	s.setEntryID(job.ID, entryIDToAdd)
	s.jobFingerprints.Store(job.ID, fingerprint)
	log.Printf("Job %s (%s) added/updated with EntryID: %d", job.Name, job.ID, entryIDToAdd)
}

// clearInactiveJobs 移除不再活跃的任务
func (s *Scheduler) clearInactiveJobs(activeJobs []task.Job) {
	activeJobIDs := make(map[string]struct{})
	for _, job := range activeJobs {
		activeJobIDs[job.ID] = struct{}{}
	}

	s.jobIDToEntryID.Range(func(key, value interface{}) bool {
		jobID := key.(string)
		entryID := value.(cron.EntryID)
		if _, isActive := activeJobIDs[jobID]; !isActive {
			s.cron.Remove(entryID)
			s.removeEntryID(jobID)
			log.Printf("Removed inactive job with JobID: %s, EntryID: %d", jobID, entryID)
		}
		return true
	})
}


// executeJobOnExecutor 实际调用执行器执行任务
func (s *Scheduler) executeJobOnExecutor(job task.Job, executor task.ExecutorInfo) {
	// 在此处生成logID，并传递给执行器
	logID, err := s.jobStore.LogExecution(job.ID, executor.ID, task.JobStatusRunning, "", "", 0)
	if err != nil {
		log.Printf("Failed to log job start for %s: %v", job.ID, err)
		return
	}

	// logID 作为独立字段传给执行器，不能包进 payload，否则任务的 JSON/Shell 输入会被改坏。
	// 这里只等待接收 ACK；最终状态由执行器回调按 CAS 写入。
	result, err := s.executorMgr.Execute(executor, job, logID)
	if err != nil {
		log.Printf("Failed to dispatch job %s on executor %s: %v", job.ID, executor.ID, err)
		if updateErr := s.jobStore.UpdateExecutionLog(logID, task.JobStatusFailed, "", fmt.Sprintf("Dispatch failed: %v", err), result.Duration); updateErr != nil {
			log.Printf("Failed to finalize dispatch failure for %s: %v", logID, updateErr)
		}
	}
}

// jobFingerprint 包含所有会影响“如何调度/执行”的字段。
func jobFingerprint(job task.Job) string {
	return fmt.Sprintf("%q|%d|%q|%q|%d|%d|%q",
		job.CronSpec, job.Interval, job.JobType, job.Payload, job.Timeout, job.RetryTimes, job.ExecutorID)
}

// 辅助函数，维护 JobID 到 EntryID 的映射，使用sync.Map保证并发安全
func (s *Scheduler) setEntryID(jobID string, entryID cron.EntryID) {
	s.jobIDToEntryID.Store(jobID, entryID)
	s.entryIDToJobID.Store(entryID, jobID)
}

func (s *Scheduler) removeEntryID(jobID string) {
	if entryIDVal, ok := s.jobIDToEntryID.Load(jobID); ok {
		entryID := entryIDVal.(cron.EntryID)
		s.jobIDToEntryID.Delete(jobID)
		s.entryIDToJobID.Delete(entryID)
		s.jobFingerprints.Delete(jobID)
	}
}

// JobStore 接口定义了调度器与任务存储交互的方法
type JobStore interface {
	GetRunnableJobs() ([]task.Job, error)
	GetJobByID(id string) (task.Job, error)
	UpdateJobStatus(id string, status task.JobStatus) error
	LogExecution(jobID, executorID string, status task.JobStatus, output, errMsg string, duration int64) (string, error)
	UpdateExecutionLog(logID string, status task.JobStatus, output, errMsg string, duration int64) error
	// Add other methods for CRUD operations on jobs if needed for scheduler internal use
}

// ExecutorManager 接口定义了调度器与执行器管理交互的方法
type ExecutorManager interface {
	SelectExecutor(executorID string) (task.ExecutorInfo, error) // 根据策略选择执行器
	Execute(executor task.ExecutorInfo, job task.Job, logID string) (ExecutorResult, error) // 派发任务；nil error 仅表示 ACK
	// Add other methods for executor registration, heartbeat, etc.
}

// ExecutorResult 定义执行器返回的结果
type ExecutorResult struct {
	Status   task.JobStatus `json:"status"`
	Output   string         `json:"output"`
	Error    string         `json:"error"`
	Duration int64          `json:"duration"` // 毫秒
}

// DistributedLocker 定义分布式锁接口
type DistributedLocker interface {
	Lock(key string, expiration time.Duration) (bool, error)
	Unlock(key string) error
}

```

**9. `executor/executor.go`**

```go
// executor/executor.go (与前面章节基本相同，集成了新的ServiceDiscoveryClient和结果回调)
package executor

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"log"
	"net/http"
	"os/exec"
	"strings"
	"sync"
	"time"

	"github.com/gin-gonic/gin"
	"your_project_name/scheduler" // 假设你的任务定义在 your_project_name/task 包中
	"your_project_name/task"
)

// ExecutorConfig 执行器配置
type ExecutorConfig struct {
	ID        string
	Port      string
	AdminAddr string // 调度中心地址
}

// Executor 结构体
type Executor struct {
	cfg        ExecutorConfig
	router     *gin.Engine
	httpClient *http.Client
	reportClient *http.Client
	// goroutine池用于限制并发执行的任务数量
	workerPool chan struct{}
	wg         sync.WaitGroup
	// 注册到调度中心的服务发现客户端
	serviceDiscoveryClient ServiceDiscoveryClient
	ctx        context.Context
	cancel     context.CancelFunc
}

// NewExecutor 创建一个新的执行器实例
func NewExecutor(cfg ExecutorConfig, sdc ServiceDiscoveryClient) *Executor {
	r := gin.Default()
	r.Use(gin.Recovery()) // 崩溃恢复

	e := &Executor{
		cfg:        cfg,
		router:     r,
		httpClient: &http.Client{}, // HTTP 任务由 ctx 控制超时
		reportClient: &http.Client{Timeout: 5 * time.Second},
		workerPool: make(chan struct{}, 100), // 限制同时执行的任务数量为100
		serviceDiscoveryClient: sdc,
	}
	e.setupRoutes()
	e.ctx, e.cancel = context.WithCancel(context.Background())
	return e
}

// setupRoutes 设置执行器对外暴露的HTTP接口
func (e *Executor) setupRoutes() {
	e.router.POST("/execute", e.handleExecuteJob)
	e.router.GET("/health", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"status": "UP", "id": e.cfg.ID})
	})
}

// Start 启动执行器
func (e *Executor) Start() {
	log.Printf("Executor %s starting on :%s", e.cfg.ID, e.cfg.Port)

	// 启动心跳Goroutine
	go e.startHeartbeat()

	// 启动HTTP服务
	server := &http.Server{
		Addr:              ":" + e.cfg.Port,
		Handler:           e.router,
		ReadHeaderTimeout: 5 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	go func() {
		if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatalf("Executor server listen error: %v", err)
		}
	}()

	<-e.ctx.Done() // 等待上下文取消
	log.Println("Shutting down executor server...")

	// 优雅关闭HTTP服务
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := server.Shutdown(ctx); err != nil {
		log.Printf("Executor server forced to shutdown: %v", err)
	}
	e.wg.Wait()
	log.Println("Executor stopped.")
}

// Stop 停止执行器
func (e *Executor) Stop() {
	e.cancel()
}

// handleExecuteJob 处理任务执行请求
func (e *Executor) handleExecuteJob(c *gin.Context) {
	var req struct {
		JobID      string `json:"job_id"`
		JobType    task.JobType `json:"job_type"`
		Payload    string `json:"payload"`
		Timeout    int    `json:"timeout"` // 任务超时时间
		LogID      string `json:"log_id"`  // 调度器传来的日志ID
	}
	if err := c.BindJSON(&req); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": fmt.Sprintf("Invalid request: %v", err)})
		return
	}

	log.Printf("Received job %s (%s) for execution. LogID: %s", req.JobID, req.JobType, req.LogID)

	// 使用goroutine池来限制并发
	select {
	case e.workerPool <- struct{}{}: // 尝试获取一个 worker slot
		e.wg.Add(1)
		go func() {
			defer e.wg.Done()
			defer func() { <-e.workerPool }() // 释放 worker slot
			e.executeTask(req.JobID, req.JobType, req.Payload, req.Timeout, req.LogID)
		}()
		c.JSON(http.StatusAccepted, gin.H{"status": task.JobStatusRunning, "log_id": req.LogID})
	default:
		errMsg := "Executor is busy, too many concurrent tasks."
		log.Printf("Job %s rejected: %s", req.JobID, errMsg)
		c.JSON(http.StatusServiceUnavailable, gin.H{"error": errMsg})
	}
}

// executeTask 实际执行任务逻辑
func (e *Executor) executeTask(jobID string, jobType task.JobType, payload string, timeout int, logID string) {
	startTime := time.Now()
	var status task.JobStatus
	var output string
	var errMsg string

	// 设置任务执行的上下文和超时
	ctx, cancel := context.WithTimeout(e.ctx, time.Duration(timeout)*time.Second)
	defer cancel()

	defer func() {
		if r := recover(); r != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("executor panic: %v", r)
		}
		if status == "" {
			status = task.JobStatusFailed
			errMsg = "task exited without a terminal status"
		}
		duration := time.Since(startTime).Milliseconds()
		e.reportExecutionResult(jobID, logID, status, output, errMsg, duration)
	}()

	switch jobType {
	case task.JobTypeHTTPCallback:
		// 执行HTTP回调任务
		log.Printf("Executing HTTP_CALLBACK for job %s with payload: %s", jobID, payload)
		var httpReqPayload struct {
			URL    string            `json:"url"`
			Method string            `json:"method"`
			Headers map[string]string `json:"headers"`
			Body   string            `json:"body"`
		}
		// 尝试解析payload为HTTP请求结构
		if err := json.Unmarshal([]byte(payload), &httpReqPayload); err != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("Invalid HTTP payload JSON: %v", err)
			return
		}

		method := httpReqPayload.Method
		if method == "" {
			method = http.MethodPost
		}
		var body io.Reader
		if httpReqPayload.Body != "" {
			body = strings.NewReader(httpReqPayload.Body)
		}
		req, err := http.NewRequestWithContext(ctx, method, httpReqPayload.URL, body)
		if err != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("Failed to create HTTP request: %v", err)
			return
		}
		for k, v := range httpReqPayload.Headers {
			req.Header.Set(k, v)
		}

		resp, err := e.httpClient.Do(req)
		if err != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("HTTP request failed: %v", err)
			if ctx.Err() == context.DeadlineExceeded {
				errMsg = "HTTP request timed out."
			}
			return
		}
		defer resp.Body.Close()

		bodyBytes, readErr := io.ReadAll(io.LimitReader(resp.Body, 1<<20))
		if readErr != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("Read HTTP response failed: %v", readErr)
			return
		}
		output = string(bodyBytes)
		if resp.StatusCode >= 200 && resp.StatusCode < 300 {
			status = task.JobStatusSuccess
		} else {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("HTTP status code %d: %s", resp.StatusCode, output)
		}

	case task.JobTypeShellCommand:
		// 执行Shell命令任务
		log.Printf("Executing SHELL_COMMAND for job %s with command: %s", jobID, payload)
		cmd := exec.CommandContext(ctx, "/bin/bash", "-c", payload) // 注意安全性，生产环境需更严格的沙箱或白名单
		stdout := &bytes.Buffer{}
		stderr := &bytes.Buffer{}
		cmd.Stdout = stdout
		cmd.Stderr = stderr
		cmd.WaitDelay = 2 * time.Second

		err := cmd.Run()
		output = stdout.String()
		if err != nil {
			status = task.JobStatusFailed
			errMsg = fmt.Sprintf("Shell command failed: %v, Stderr: %s", err, stderr.String())
			if ctx.Err() == context.DeadlineExceeded {
				errMsg = "Shell command timed out."
			}
			return
		}
		status = task.JobStatusSuccess

	case task.JobTypeGoFunction:
		// 执行Go函数任务
		log.Printf("Executing GO_FUNCTION for job %s with payload: %s", jobID, payload)
		// 这是一个模拟，实际需要一个注册机制来调用Go函数
		// 例如：
		// funcMap := map[string]func(ctx context.Context, payload string) (string, error){
		//     "my_go_func": func(ctx context.Context, payload string) (string, error) { /* ... */ return "success", nil },
		// }
		// if fn, ok := funcMap[payload]; ok {
		//     funcOutput, funcErr := fn(ctx, payload)
		//     output = funcOutput
		//     if funcErr != nil {
		//         status = task.JobStatusFailed
		//         errMsg = fmt.Sprintf("Go function execution failed: %v", funcErr)
		//         return
		//     }
		//     status = task.JobStatusSuccess
		// } else {
		//     status = task.JobStatusFailed
		//     errMsg = fmt.Sprintf("Go function '%s' not registered.", payload)
		// }
		status = task.JobStatusSuccess // 未接入函数注册表的模拟分支，不是实际执行成功
		output = "Go function executed successfully (simulated)."

	default:
		status = task.JobStatusFailed
		errMsg = fmt.Sprintf("Unsupported job type: %s", jobType)
	}
}

// reportExecutionResult 上报任务执行结果给调度中心
func (e *Executor) reportExecutionResult(jobID, logID string, status task.JobStatus, output, errMsg string, duration int64) {
	reportURL := fmt.Sprintf("%s/api/job/log/update", e.cfg.AdminAddr)

	result := scheduler.ExecutorResult{
		Status:   status,
		Output:   output,
		Error:    errMsg,
		Duration: duration,
	}

	jsonData, err := json.Marshal(result)
	if err != nil {
		log.Printf("Failed to marshal execution result for job %s: %v", jobID, err)
		return
	}

	req, err := http.NewRequest("POST", reportURL, bytes.NewBuffer(jsonData))
	if err != nil {
		log.Printf("Failed to create result report request for job %s: %v", jobID, err)
		return
	}
	req.Header.Set("Content-Type", "application/json")
	// 将logID作为查询参数传递，以便Admin Server更新
	q := req.URL.Query()
	q.Add("log_id", logID)
	req.URL.RawQuery = q.Encode()


	resp, err := e.reportClient.Do(req)
	if err != nil {
		log.Printf("Failed to report execution result for job %s: %v", jobID, err)
		return
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		bodyBytes, _ := io.ReadAll(resp.Body)
		log.Printf("Failed to report execution result for job %s, status: %d, response: %s", jobID, resp.StatusCode, string(bodyBytes))
	} else {
		log.Printf("Successfully reported execution result for job %s (Status: %s) to Admin.", jobID, status)
	}
}

// startHeartbeat 启动心跳机制，定期向调度中心注册/报告存活
func (e *Executor) startHeartbeat() {
	ticker := time.NewTicker(10 * time.Second) // 每10秒发送一次心跳
	defer ticker.Stop()

	for {
		select {
		case <-e.ctx.Done():
			return
		case <-ticker.C:
			// 向调度中心注册或更新心跳
			execInfo := task.ExecutorInfo{
				ID:        e.cfg.ID,
				Address:   fmt.Sprintf("http://127.0.0.1:%s", e.cfg.Port), // 实际应该是可访问的外部地址
				Heartbeat: time.Now(),
				Status:    "UP",
			}
			err := e.serviceDiscoveryClient.RegisterExecutor(execInfo)
			if err != nil {
				log.Printf("Failed to send heartbeat to admin: %v", err)
			}
		}
	}
}

// ServiceDiscoveryClient 定义服务发现客户端接口
type ServiceDiscoveryClient interface {
	RegisterExecutor(info task.ExecutorInfo) error
	GetHealthyExecutors() ([]task.ExecutorInfo, error)
	// Add other methods for executor management
}

```

**10. `admin/server.go`**

```go
// admin/server.go (与前面章节基本相同，集成了JobStore和ExecutorStore)
package admin

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"log"
	"net/http"
	"strconv"
	"strings"
	"time"

	"github.com/gin-gonic/gin"
	"your_project_name/scheduler"
	"your_project_name/task"
)

// AdminServerConfig 配置
type AdminServerConfig struct {
	Port string
}

// AdminServer 调度中心服务器
type AdminServer struct {
	cfg        AdminServerConfig
	router     *gin.Engine
	jobStore   JobStore // 任务存储接口
	executorStore ExecutorStore // 执行器存储接口
	ctx        context.Context
	cancel     context.CancelFunc
}

// NewAdminServer 创建新的调度中心服务器
func NewAdminServer(cfg AdminServerConfig, js JobStore, es ExecutorStore) *AdminServer {
	r := gin.Default()
	r.Use(gin.Recovery())

	s := &AdminServer{
		cfg:        cfg,
		router:     r,
		jobStore:   js,
		executorStore: es,
	}
	s.setupRoutes()
	s.ctx, s.cancel = context.WithCancel(context.Background())
	return s
}

// setupRoutes 设置API路由
func (s *AdminServer) setupRoutes() {
	api := s.router.Group("/api")
	{
		// 任务管理API
		api.POST("/job", s.createJob)
		api.PUT("/job/:id", s.updateJob)
		api.DELETE("/job/:id", s.deleteJob)
		api.GET("/job/:id", s.getJob)
		api.GET("/jobs", s.listJobs)
		api.POST("/job/:id/pause", s.pauseJob)
		api.POST("/job/:id/resume", s.resumeJob)
		api.POST("/job/:id/trigger", s.triggerJobManually) // 手动触发

		// 执行器管理API (接收执行器心跳和注册)
		api.POST("/executor/register", s.registerExecutor)
		api.GET("/executors", s.listExecutors)

		// 任务日志API
		api.GET("/job/logs/:job_id", s.listJobLogs)
		api.POST("/job/log/update", s.updateJobLog) // 接收执行器回调的日志更新
	}
}

// Start 启动Admin Server
func (s *AdminServer) Start() {
	log.Printf("Admin Server starting on :%s", s.cfg.Port)
	server := &http.Server{
		Addr:              ":" + s.cfg.Port,
		Handler:           s.router,
		ReadHeaderTimeout: 5 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	// 启动定期清理不健康执行器的Goroutine
	go s.cleanupInactiveExecutors()

	go func() {
		if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatalf("Admin server listen error: %v", err)
		}
	}()

	<-s.ctx.Done()
	log.Println("Shutting down admin server...")

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := server.Shutdown(ctx); err != nil {
		log.Printf("Admin server forced to shutdown: %v", err)
	}
	log.Println("Admin Server stopped.")
}

// Stop 停止Admin Server
func (s *AdminServer) Stop() {
	s.cancel()
}

// API 实现

func validateJob(job *task.Job) string {
	if strings.TrimSpace(job.Name) == "" {
		return "name is required"
	}
	if job.Timeout <= 0 {
		job.Timeout = 60
	}
	if job.RetryTimes < 0 || job.Interval < 0 {
		return "retry_times and interval must be non-negative"
	}
	// 本示例只实现 Cron 与固定间隔；一次性任务需要 2.7 的 run_at 模型。
	if job.CronSpec == "" && job.Interval == 0 {
		return "either cron_spec or a positive interval is required"
	}
	if job.CronSpec != "" && job.Interval > 0 {
		return "choose either cron_spec or interval"
	}
	return ""
}

func (s *AdminServer) createJob(c *gin.Context) {
	var job task.Job
	if err := c.BindJSON(&job); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": fmt.Sprintf("Invalid request: %v", err)})
		return
	}
	if msg := validateJob(&job); msg != "" {
		c.JSON(http.StatusBadRequest, gin.H{"error": msg})
		return
	}
	if err := s.jobStore.CreateJob(&job); err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": fmt.Sprintf("Failed to create job: %v", err)})
		return
	}
	c.JSON(http.StatusCreated, job)
}

func (s *AdminServer) updateJob(c *gin.Context) {
	jobID := c.Param("id")
	var job task.Job
	if err := c.BindJSON(&job); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": fmt.Sprintf("Invalid request: %v", err)})
		return
	}
	job.ID = jobID // 确保ID匹配
	if msg := validateJob(&job); msg != "" {
		c.JSON(http.StatusBadRequest, gin.H{"error": msg})
		return
	}
	if err := s.jobStore.UpdateJob(&job); err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": fmt.Sprintf("Failed to update job: %v", err)})
		return
	}
	c.JSON(http.StatusOK, job)
}

func (s *AdminServer) deleteJob(c *gin.Context) {
	jobID := c.Param("id")
	if err := s.jobStore.DeleteJob(jobID); err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": fmt.Sprintf("Failed to delete job: %v", err)})
		return
	}
	c.JSON(http.StatusNoContent, nil)
}

func (s *AdminServer) getJob(c *gin.Context) {
	jobID := c.Param("id")
	job, err := s.jobStore.GetJobByID(jobID)
	if err != nil {
		c.JSON(http.StatusNotFound, gin.H{"error": "Job not found"})
		return
	}
	c.JSON(http.StatusOK, job)
}

func (s *AdminServer) listJobs(c *gin.Context) {
	page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
	pageSize, _ := strconv.Atoi(c.DefaultQuery("pageSize", "10"))
	jobs, total, err := s.jobStore.ListJobs(page, pageSize)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": fmt.Sprintf("Failed to list jobs: %v", err)})
		return
	}
	c.JSON(http.StatusOK, gin.H{"data": jobs, "total": total})
}

func (s *AdminServer) pauseJob(c *gin.Context) {
	jobID := c.Param("id")
	if err := s.jobStore.UpdateJobStatus(jobID, task.JobStatusPaused); err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": fmt.Sprintf("Failed to pause job: %v", err)})
		return
	}
	c.JSON(http.StatusOK, gin.H{"message": "Job paused successfully."})
}

func (s *AdminServer) resumeJob(c *gin.Context) {
	jobID := c.Param("id")
	// 恢复任务状态，这里假设恢复为PENDING，实际可能需要根据任务类型或历史状态来决定
	if err := s.jobStore.UpdateJobStatus(jobID, task.JobStatusPending); err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": fmt.Sprintf("Failed to resume job: %v", err)})
		return
	}
	c.JSON(http.StatusOK, gin.H{"message": "Job resumed successfully."})
}

// triggerJobManually 手动触发任务
func (s *AdminServer) triggerJobManually(c *gin.Context) {
	jobID := c.Param("id")
	job, err := s.jobStore.GetJobByID(jobID)
	if err != nil {
		c.JSON(http.StatusNotFound, gin.H{"error": "Job not found"})
		return
	}

	executor, err := s.executorStore.SelectHealthyExecutor(job.ExecutorID) // 调度中心选择一个执行器
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": fmt.Sprintf("No healthy executor available: %v", err)})
		return
	}

	// 1. 先在数据库中记录任务执行日志，获取logID
	logID, err := s.jobStore.LogExecution(job.ID, executor.ID, task.JobStatusRunning, "", "", 0)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": fmt.Sprintf("Failed to log manual trigger: %v", err)})
		return
	}

	// 2. 通过HTTP/RPC调用执行器
	go func() {
		log.Printf("Manually triggering job %s on executor %s...", job.ID, executor.ID)
		client := &http.Client{Timeout: 5 * time.Second} // 只等接收 ACK，不等整个任务执行完
		executeURL := fmt.Sprintf("%s/execute", executor.Address)

		reqBody := struct {
			JobID   string       `json:"job_id"`
			JobType task.JobType `json:"job_type"`
			Payload string       `json:"payload"`
			Timeout int          `json:"timeout"`
			LogID   string       `json:"log_id"` // 传递日志ID给执行器
		}{
			JobID: job.ID,
			JobType: job.JobType,
			Payload: job.Payload,
			Timeout: job.Timeout,
			LogID:   logID,
		}
		jsonBytes, _ := json.Marshal(reqBody)
		req, err := http.NewRequest("POST", executeURL, bytes.NewBuffer(jsonBytes))
		if err != nil {
			log.Printf("Failed to create manual trigger request for job %s: %v", job.ID, err)
			s.jobStore.UpdateExecutionLog(logID, task.JobStatusFailed, "", fmt.Sprintf("Admin failed to send request: %v", err), 0)
			return
		}
		req.Header.Set("Content-Type", "application/json")

		resp, err := client.Do(req)
		if err != nil {
			log.Printf("Manual trigger failed for job %s: %v", job.ID, err)
			s.jobStore.UpdateExecutionLog(logID, task.JobStatusFailed, "", fmt.Sprintf("Executor connection failed: %v", err), 0)
			return
		}
		defer resp.Body.Close()

		if resp.StatusCode != http.StatusAccepted {
			bodyBytes, _ := io.ReadAll(io.LimitReader(resp.Body, 64<<10))
			log.Printf("Manual trigger failed for job %s, status: %d, response: %s", job.ID, resp.StatusCode, string(bodyBytes))
			s.jobStore.UpdateExecutionLog(logID, task.JobStatusFailed, string(bodyBytes), fmt.Sprintf("Executor rejected request with status %d", resp.StatusCode), 0)
		} else {
			log.Printf("Manual trigger sent for job %s successfully.", job.ID)
			// Admin 仅负责触发，后续结果由 Executor 回调 Admin 的 updateJobLog
		}
	}()

	c.JSON(http.StatusAccepted, gin.H{"message": "Job manually triggered.", "log_id": logID})
}

// registerExecutor 接收执行器注册和心跳
func (s *AdminServer) registerExecutor(c *gin.Context) {
	var execInfo task.ExecutorInfo
	if err := c.BindJSON(&execInfo); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": fmt.Sprintf("Invalid request: %v", err)})
		return
	}
	execInfo.Heartbeat = time.Now().UTC() // 记录心跳时间
	execInfo.Status = "UP"
	if execInfo.CreatedAt.IsZero() {
		execInfo.CreatedAt = time.Now().UTC()
	}
	execInfo.UpdatedAt = time.Now().UTC()

	err := s.executorStore.SaveExecutor(execInfo)
	if err != nil {
		log.Printf("Failed to save/update executor %s: %v", execInfo.ID, err)
		c.JSON(http.StatusInternalServerError, gin.H{"error": "Failed to register executor"})
		return
	}
	c.JSON(http.StatusOK, gin.H{"message": "Executor registered/heartbeat received."})
}

func (s *AdminServer) listExecutors(c *gin.Context) {
	executors, err := s.executorStore.GetHealthyExecutors()
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "Failed to retrieve executors"})
		return
	}
	c.JSON(http.StatusOK, executors)
}

func (s *AdminServer) listJobLogs(c *gin.Context) {
	jobID := c.Param("job_id")
	page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
	pageSize, _ := strconv.Atoi(c.DefaultQuery("pageSize", "10"))

	logs, total, err := s.jobStore.GetJobLogs(jobID, page, pageSize)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": fmt.Sprintf("Failed to retrieve job logs: %v", err)})
		return
	}
	c.JSON(http.StatusOK, gin.H{"data": logs, "total": total})
}

// updateJobLog 接收执行器上报的任务执行结果
func (s *AdminServer) updateJobLog(c *gin.Context) {
	logID := c.Query("log_id") // 从查询参数获取日志ID
	if logID == "" {
		c.JSON(http.StatusBadRequest, gin.H{"error": "Missing log_id parameter"})
		return
	}
	var result scheduler.ExecutorResult
	if err := c.BindJSON(&result); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": fmt.Sprintf("Invalid request: %v", err)})
		return
	}
	if result.Status != task.JobStatusSuccess && result.Status != task.JobStatusFailed {
		c.JSON(http.StatusBadRequest, gin.H{"error": "Callback status must be SUCCESS or FAILED"})
		return
	}

	err := s.jobStore.UpdateExecutionLog(logID, result.Status, result.Output, result.Error, result.Duration)
	if err != nil {
		log.Printf("Failed to update execution log %s: %v", logID, err)
		c.JSON(http.StatusInternalServerError, gin.H{"error": "Failed to update execution log"})
		return
	}
	c.JSON(http.StatusOK, gin.H{"message": "Execution log updated."})
}

// cleanupInactiveExecutors 定期清理不健康的执行器
func (s *AdminServer) cleanupInactiveExecutors() {
	ticker := time.NewTicker(30 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-s.ctx.Done():
			return
		case <-ticker.C:
			log.Println("Cleaning up inactive executors...")
			// 15秒没有心跳则认为不活跃
			err := s.executorStore.CleanupInactive(15 * time.Second)
			if err != nil {
				log.Printf("Error cleaning up inactive executors: %v", err)
			}
		}
	}
}


// JobStore 接口定义了调度中心与任务存储交互的方法
type JobStore interface {
	CreateJob(job *task.Job) error
	UpdateJob(job *task.Job) error
	DeleteJob(id string) error
	GetJobByID(id string) (task.Job, error)
	ListJobs(page, pageSize int) ([]task.Job, int64, error)
	UpdateJobStatus(id string, status task.JobStatus) error
	LogExecution(jobID, executorID string, status task.JobStatus, output, errMsg string, duration int64) (string, error)
	UpdateExecutionLog(logID string, status task.JobStatus, output, errMsg string, duration int64) error
	GetJobLogs(jobID string, page, pageSize int) ([]task.JobExecutionLog, int64, error)
	GetRunnableJobs() ([]task.Job, error) // For scheduler to fetch jobs
}

// ExecutorStore 接口定义了调度中心与执行器存储交互的方法
type ExecutorStore interface {
	SaveExecutor(info task.ExecutorInfo) error
	GetExecutorByID(id string) (task.ExecutorInfo, error)
	GetHealthyExecutors() ([]task.ExecutorInfo, error) // 获取所有健康的执行器
	SelectHealthyExecutor(executorID string) (task.ExecutorInfo, error) // 调度中心选择执行器
	CleanupInactive(threshold time.Duration) error // 清理不活跃的执行器
}
```

**11. `main.go` (应用程序入口)**

```go
// main.go
package main

import (
	"fmt"
	"log"
	"os"
	"os/signal"
	"syscall"
	"your_project_name/admin"
	"your_project_name/config"
	"your_project_name/distributed"
	"your_project_name/executor"
	"your_project_name/scheduler"
	"your_project_name/service_discovery"
	"your_project_name/storage"
)

func main() {
	cfg, err := config.LoadConfig()
	if err != nil {
		log.Fatalf("Failed to load config: %v", err)
	}

	// 初始化数据库存储
	jobStore, err := storage.NewMySQLJobStore(cfg.MySQLDSN)
	if err != nil {
		log.Fatalf("Failed to connect to MySQL for job store: %v", err)
	}
	executorStore, err := storage.NewMySQLExecutorStore(cfg.MySQLDSN)
	if err != nil {
		log.Fatalf("Failed to connect to MySQL for executor store: %v", err)
	}

	// 根据命令行参数或环境变量启动不同的服务
	serviceType := os.Getenv("SERVICE_TYPE") // ADMIN, SCHEDULER, EXECUTOR

	// 原代码在 Start() 后面 defer Stop()：Start 会阻塞到 ctx 取消，而 ctx 只有
	// 等到后面的信号处理结束后才会取消，导致信号处理永远到不了。这里把启动放进
	// goroutine，main 负责等待信号、调用 Stop 并等待清理完成。
	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)
	defer signal.Stop(sigChan)

	var stop func()
	finished := make(chan struct{})
	switch serviceType {
	case "ADMIN":
		log.Println("Starting Admin Server...")
		adminServer := admin.NewAdminServer(admin.AdminServerConfig{Port: cfg.AdminPort}, jobStore, executorStore)
		go func() {
			defer close(finished)
			adminServer.Start()
		}()
		stop = adminServer.Stop
	case "SCHEDULER":
		log.Println("Starting Scheduler...")
		redisLocker := distributed.NewRedisLocker(cfg.RedisAddr)
		executorManager := servicediscovery.NewHTTPExecutorManager(fmt.Sprintf("http://127.0.0.1:%s", cfg.AdminPort)) // 假设Admin Server在本地
		sched := scheduler.NewScheduler(jobStore, executorManager, redisLocker)
		go func() {
			defer close(finished)
			sched.Start()
		}()
		stop = sched.Stop
	case "EXECUTOR":
		log.Println("Starting Executor...")
		executorID := os.Getenv("EXECUTOR_ID") // 每个执行器需要一个唯一的ID
		if executorID == "" {
			log.Fatal("EXECUTOR_ID environment variable not set")
		}
		// 初始化服务发现客户端
		sdClient := servicediscovery.NewHTTPSDClient(fmt.Sprintf("http://127.0.0.1:%s", cfg.AdminPort)) // 假设Admin Server在本地
		execSvc := executor.NewExecutor(executor.ExecutorConfig{
			ID:        executorID,
			Port:      cfg.ExecutorPort,
			AdminAddr: fmt.Sprintf("http://127.0.0.1:%s", cfg.AdminPort),
		}, sdClient)
		go func() {
			defer close(finished)
			execSvc.Start()
		}()
		stop = execSvc.Stop
	default:
		log.Fatalf("Unknown SERVICE_TYPE: %s. Must be ADMIN, SCHEDULER, or EXECUTOR.", serviceType)
	}

	<-sigChan
	log.Println("Shutting down gracefully...")
	stop()
	<-finished
	log.Println("Service stopped.")
}

```

### 4. 如何运行这个系统

> **范围说明**：下面给出的是“组装后如何做本地最小验证”的步骤，不代表本文片段已经在本仓库中拼成完整模块并通过构建/集成测试。第 3 节仍是分文件片段：需按目录补齐 `go.mod`、导入、SQL 和完整 `main.go` 后才能运行。验证应只使用本机的 MySQL、Redis 和回调接收器，不调用真实外部服务；不以日志中出现“模拟成功”判断 Go 函数任务已实现。Shell 执行器示例使用 `/bin/bash`，应在 Linux 容器/WSL 中运行；原生 Windows 需要换成对应平台的命令执行实现，下面的 PowerShell 环境变量写法只解决启动命令的语法差异。

1.  **准备环境**:
    *   安装 Go 1.26+（截至 2026-12-29，Go module proxy 最新稳定版依赖要求 Go 1.26；Go 官方最新补丁为 1.27.5，建议使用受支持的 1.26/1.27 安全补丁）。
    *   安装 Docker (或本地安装 MySQL 和 Redis)。

2.  **启动 MySQL 和 Redis**:
    你可以使用 Docker 来快速启动它们。
    ```bash
    # 启动MySQL
    docker run --name mysql-db -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=task_scheduler -p 3306:3306 -d mysql:8.0

    # 启动Redis
    docker run --name redis-server -p 6379:6379 -d redis:latest
    ```
    等待容器启动完成。
    `redis:latest` 和明文 root 口令仅用于一次性本机实验；可复现环境应固定镜像 digest、单独创建低权限数据库账号，并使用强口令/密钥管理。

3.  **创建数据库表**:
    连接到你的 MySQL 数据库（例如使用 `mysql -u root -p`），然后执行 `db_schema.sql` 中的 SQL 语句。

    ```bash
    mysql -u root -proot task_scheduler < db_schema.sql
    ```

4.  **初始化 Go 模块**:
    在项目根目录（`your_project_name/`）下运行：
    ```bash
    go mod tidy
    ```

5.  **启动 Admin Server**:
    在第一个终端中，设置环境变量并运行 `main.go`：
    ```bash
    export SERVICE_TYPE=ADMIN
    export ADMIN_PORT=8080
    export MYSQL_DSN="root:root@tcp(127.0.0.1:3306)/task_scheduler?charset=utf8mb4&parseTime=True&loc=UTC"
    export REDIS_ADDR="127.0.0.1:6379"
    go run main.go
    ```
    你应该会看到 Admin Server 启动的日志。

6.  **启动 Executor (可以启动多个实例)**:
    在第二个终端中，设置环境变量并运行 `main.go`。`EXECUTOR_ID` 必须是唯一的。
    ```bash
    export SERVICE_TYPE=EXECUTOR
    export EXECUTOR_ID=executor-001
    export EXECUTOR_PORT=8082 # 可以是其他端口，如8083, 8084等
    export ADMIN_PORT=8080 # 指向Admin Server的端口
    export MYSQL_DSN="root:root@tcp(127.0.0.1:3306)/task_scheduler?charset=utf8mb4&parseTime=True&loc=UTC"
    export REDIS_ADDR="127.0.0.1:6379"
    go run main.go
    ```
    执行器启动后，会定期向 Admin Server 发送心跳。你可以在 Admin Server 的日志中看到执行器注册的信息，也可以通过 Admin API (`GET /api/executors`) 查看。

7.  **启动 Scheduler（教学验证只启动一个实例）**:
    在第三个终端中，设置环境变量并运行 `main.go`。**不要按旧说明同时启动多个 Scheduler**：它们会各自注册本地 cron 并重复触发；加载锁不能修复这个问题。多实例必须先完成 2.7 的 leader 租约、唯一 occurrence 与 fencing 改造。
    ```bash
    export SERVICE_TYPE=SCHEDULER
    export ADMIN_PORT=8080 # 指向Admin Server的端口
    export MYSQL_DSN="root:root@tcp(127.0.0.1:3306)/task_scheduler?charset=utf8mb4&parseTime=True&loc=UTC"
    export REDIS_ADDR="127.0.0.1:6379"
    go run main.go
    ```
    调度器启动后会立即加载一次，此后每 30 秒刷新；Cron 使用 6 字段并按 UTC 解释。Redis 锁只避免两个加载动作同时执行，不决定哪个实例有权触发。

8.  **测试任务调度 (使用 cURL 或 Postman)**:

    以下命令按 bash 语法书写；在 PowerShell 中把 `export NAME=value` 改成 `$env:NAME="value"`，并使用 `curl.exe`（否则 `curl` 可能是别名且 JSON 引号规则不同）。

    *   **创建任务**:
        例如，创建一个每 10 秒执行一次的 Shell 命令任务：
        ```bash
        curl -X POST http://127.0.0.1:8080/api/job -H "Content-Type: application/json" -d '{
            "name": "My First Cron Job",
            "description": "Prints current time to stdout",
            "job_type": "SHELL_COMMAND",
            "cron_spec": "*/10 * * * * *",
            "payload": "echo \"Hello from cron job! Current time: $(date)\"",
            "timeout": 30,
            "retry_times": 0,
            "status": "PENDING"
        }'
        ```
        或者一个 HTTP 回调任务：
        ```bash
        curl -X POST http://127.0.0.1:8080/api/job -H "Content-Type: application/json" -d '{
            "name": "HTTP Callback Test",
            "description": "Calls a test HTTP endpoint",
            "job_type": "HTTP_CALLBACK",
            "interval": 20,
            "payload": "{\"url\":\"http://127.0.0.1:9000/callback\",\"method\":\"POST\",\"headers\":{\"Content-Type\":\"application/json\"},\"body\":\"{\\\"data\\\":\\\"test_payload\\\"}\"}",
            "timeout": 15,
            "retry_times": 0,
            "status": "PENDING"
        }'
        ```
        确保 `payload` 中的 JSON 字符串被正确转义。HTTP 任务需要你自己在本机启动一个能返回 2xx 的接收器；本文没有提供该接收器，不能只启动调度器就断言该类型已跑通。这里把 `retry_times` 设为 0：模型保存了该字段，但教学代码尚未实现失败重试调度。

    *   **查看任务列表**:
        ```bash
        curl http://127.0.0.1:8080/api/jobs
        ```

    *   **手动触发任务**: (替换 `YOUR_JOB_ID` 为你创建的任务 ID)
        ```bash
        curl -X POST http://127.0.0.1:8080/api/job/YOUR_JOB_ID/trigger
        ```

    *   **查看任务执行日志**: (替换 `YOUR_JOB_ID` 为你创建的任务 ID)
        ```bash
        curl http://127.0.0.1:8080/api/job/logs/YOUR_JOB_ID
        ```

**最小验证清单（建议组装后执行）**：创建每 10 秒执行的 Shell 任务 → 查询 `GET /api/job/logs/YOUR_JOB_ID`，应看到 `RUNNING` 后进入 `SUCCESS/FAILED` 且 `end_time` 非空；手动触发应返回 `202 + log_id`，最终终态来自回调；暂停后等待一个刷新周期，确认不再新增触发；把 Redis 停掉后观测加载锁超时，不能把“没有触发”误判成成功。SQL 索引/唯一约束、多调度器防重、重试与超时未知态应在 2.7 的 occurrence/attempt 改造后再测。

## 总结

一个任务调度系统的核心在于其能够高效、可靠地在预设时间点触发并执行各种类型的任务。我们通过 **任务定义**、**调度器**、**执行器** 和 **调度中心** 这四个主要组件，并结合 **数据持久化** 和 **分布式协调** 来实现了这一目标。

*   **核心机制简述**:
    *   **任务**: 定义了执行逻辑、调度策略和配置，是系统的基本执行单元。
    *   **调度器**: 负责按 Cron、固定间隔等策略计算触发时刻并派发到执行器；教学示例只保证单实例本地触发。多实例必须使用 leader 租约、触发唯一占用与 fencing，分布式锁本身不保证唯一执行。
    *   **执行器**: 接收调度器指令，实际执行任务（如 HTTP 回调、Shell 命令、Go 函数），并将执行结果和日志反馈给调度中心。
    *   **调度中心**: 提供统一的管理界面和 API，用于任务的增删改查、执行器管理、任务日志查询和监控。
    *   **数据持久化**: 确保任务定义、执行日志、执行器状态等关键数据不丢失，通常使用关系型数据库。
    *   **分布式协调**: 协调服务（如 etcd session/lease、Redis 令牌锁）负责选主、心跳与租约；数据库的 occurrence 唯一键、条件更新与 fencing token 负责拒绝重复/过期触发；业务幂等键负责拒绝重复副作用。三者缺一不可。

*   **实现中的难点**:
    1.  **时间精度与并发管理**: 在高并发场景下，如何保证任务调度的准时性和执行的并发限制，避免资源耗尽。
    2.  **分布式环境下的数据一致性**: 多个调度器实例之间，以及调度器与执行器、调度中心之间的数据同步和状态一致性，防止任务重复调度或漏调。
    3.  **任务执行的隔离与安全性**: 特别是对于 Shell 命令等类型任务，如何在执行器层面提供安全沙箱环境，防止恶意命令或资源争抢。
    4.  **系统容错与故障恢复**: 如何设计任务失败重试机制、调度器/执行器故障时的自动发现、故障转移和数据恢复能力，保证系统的高可用性。
    5.  **监控与告警体系**: 构建全面的监控指标（如任务成功率、失败率、执行耗时、各组件资源利用率）和及时的告警机制是确保系统稳定运行的关键。
    6.  **灵活的任务类型扩展**: 抽象任务接口，使其能够方便地扩展新的任务类型而无需修改核心调度逻辑。

*   **运行中重点关注**:
    *   **日志**: 确保任务执行日志、调度器日志和执行器日志的完整性、可追溯性，便于问题排查。
    *   **监控**: 实时关注任务的执行状态（成功/失败）、执行器健康状况、分布式锁的争用情况，以及各服务实例的 CPU、内存、网络等资源使用情况。
    *   **告警**: 对任务执行失败、超时、执行器离线、调度器异常等关键事件设置告警，并确保告警的及时性。
    *   **系统负载**: 监控任务总量、并发量和每个组件的负载，及时发现瓶颈。

*   **后续扩展方向（类比 XXL-Job）**:
    要将此基础系统扩展为像 XXL-Job 那样功能完备的企业级调度平台，可以考虑以下方向：
    1.  **可视化管理界面**: 提供直观的 Web UI，进行任务配置、执行器管理、日志查询、统计报表等。
    2.  **更丰富的调度策略**: 支持依赖任务、子任务、生命周期钩子等高级调度能力。
    3.  **高级路由策略**: 除了简单的随机/指定路由，可实现负载均衡、故障转移、忙碌转移、分片广播等。
    4.  **任务参数化与版本控制**: 任务支持动态参数传递、任务模板化，以及任务版本的管理和回滚。
    5.  **任务分片与并行处理**: 支持大任务拆分为多个子任务并行执行，提高吞吐量。
    6.  **权限与安全**: 细粒度的用户权限控制、API 安全认证、任务执行的沙箱机制等。
    7.  **高可用与弹性伸缩**: 更完善的调度器集群、执行器动态扩缩容，与 Kubernetes 等容器编排平台深度集成。
    8.  **故障转移与恢复**: 自动检测故障，并进行任务的自动重试、失败回调、通知告警。
    9.  **数据统计与趋势分析**: 提供历史数据统计、执行趋势分析，辅助运营决策。
    10. **多租户支持**: 允许不同团队或业务线独立管理各自的任务。

通过逐步迭代和完善这些功能，一个从零开始构建的 Golang 任务调度系统可以逐步成长为媲美 XXL-Job 的强大平台。

## 相关阅读

- [如何快速实现一个小型数据库](/posts/reading/note/quesiton/small-database/)——顺带看任务元数据、日志索引与唯一约束背后的存储实现取舍。
