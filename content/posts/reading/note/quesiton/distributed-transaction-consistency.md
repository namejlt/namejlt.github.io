---
title: "分布式事务如何保证一致性"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["分布式事务", "一致性", "golang"]
---

## 问题

在微服务架构中，一个业务操作往往涉及多个服务的数据变更，如何保证这些变更要么全部成功、要么全部回滚？2PC、TCC、Saga、本地消息表这些分布式事务方案各自的原理、优劣和适用场景是什么？

## 回答

> 截至 2026-12 核对。协议行为与方案边界来自分布式事务/消息投递的公开规范与官方文档；SQL 示例按 PostgreSQL 语义书写，Go 片段是流程伪代码，不能替代事务日志、恢复器和幂等设计的生产实现。

分布式事务要解决的核心问题是：多个独立资源管理器（数据库、消息队列、外部服务）如何在一个业务操作中达成一致的全局结果。微服务通常按服务拆分数据库，**不能把一个本地 ACID 事务跨网络免费延伸**。CAP 说明网络分区期间一致性与可用性存在取舍；BASE 和最终一致性是大多数互联网业务的工程选择，但“最终一致”不是“暂时忽略错误”——它要求失败可检测、状态可恢复、重复可收敛，并且业务能量化最长不一致窗口。

### 一、理论基础与先问的问题

#### CAP 与 BASE

- **CAP**：常被简写为“分区时在 C 与 A 中选一个”。更准确地说，C 指线性一致性（linearizability），A 指非故障节点仍能在有限时间内返回结果；P 指网络分区容忍。部分系统在无分区时同时提供 C、A；发生分区时，关联副本若要维持线性一致响应就必须拒绝/等待部分请求，若始终可响应就可能返回不一致状态。把 CAP 当作“系统只能选两个字母”的营销口号会忽略延迟、事务隔离与恢复语义，CAP 本身也不直接规定 ACID 分布式事务设计（参见 Brewer 的“CAP Twelve Years Later”讨论与 Gilbert–Lynch 证明）。
- **PACELC**：分区时在 C/A 间权衡，否则（正常）也要在延迟 L 与一致性 C 间权衡；这更贴近跨区复制与强一致写入的实际成本。
- **BASE**：Basically Available（允许降级/延迟）、Soft State（允许中间状态）、Eventually Consistent（收敛到一致）。它是宽泛的可用性目标，不是某种协议的同义词；即使选最终一致，也要具体定义“收敛到什么状态、谁负责重试、重复如何幂等、最长多久、如何对账”。

#### 先判断是否真的需要分布式事务

先尝试减少分布式事务的必要性：把必须在同一原子边界内的数据放进同一个服务/数据库，使用本地事务；跨服务只发布不可变事件，由各自服务在本地事务里更新数据并处理幂等。**Outbox/Inbox + 幂等 + 对账**通常比引入跨库 2PC 更简单、可用性更高，但它只保证“消息最终被处理且业务效果不重复（在被覆盖的资源上）”，不提供跨服务的即时隔离或撤销已经发生的外部副作用。只有确实必须原子协调多个事务性资源，或流程存在长时业务补偿时，再选 2PC/XA、TCC 或 Saga。

### 二、2PC（两阶段提交）与 XA

#### 原理与失败边界

2PC 让协调者（Coordinator/Transaction Manager）驱动多个参与者（Participants/Resource Managers）：

```
阶段 1（Prepare / 投票）：
  Coordinator ── Prepare(txID) ──→ P1, P2, ...
  P_i：检查约束、写 WAL、锁定/预留资源并持久记录 PREPARED；
       回复 VOTE-COMMIT 或 VOTE-ABORT（超时/错误不等价于未 Prepare）。
阶段 2（Decision / 完成）：
  只有全部参与者明确投 COMMIT 且协调者持久记录 COMMIT，才发 Commit；
  否则持久记录 ABORT，发送 Rollback（若已 Prepare 则撤销；未 Prepare 的阶段未生效）。
```

- **协调者必须在发送最终决定前持久记录决定**。决定一旦是 COMMIT，就不能因为某个参与者超时或报错改成 ABORT；前者可能已经提交，后者可能没收到 Commit。协调者/参与者都必须支持宕机恢复和幂等重放决定。
- **阻塞**：已 Prepare 的参与者持有锁/预留直到收到决定，其他事务可能被阻塞；协调者在 Prepare 之后宕机、或参与者无法联系协调者时，参与者处于“不确定”状态，通常要等协调者恢复、查询其他参与者或执行终止协议。若协调者没有持久日志、也无恢复者，才可能无限阻塞；有恢复机制也仍有可用性/延迟代价，生产系统不能宣称“绝不阻塞”。
- **部分提交**：阶段 2 的消息可能部分送达；协调者必须重试提交/回滚并处理“启发式完成”（heuristic commit/rollback/mixed）。参与者擅自回滚一个可能已全局提交的事务会破坏原子性，因此需要人工/对账处理。
- **性能与可用性**：同步日志落盘、跨节点往返、参与者长锁事务会放大延迟和死锁概率；参与者故障时可能无法推进。适合同构、支持 XA/2PC 的数据库/消息资源，事务短、参与者少、可接受协调者与恢复成本；不应把跨公网或高争用长事务轻易接进 2PC。
- **XA 与 2PC**：XA 是 X/Open 定义的事务管理器与资源管理器接口（prepare/commit/rollback 等），2PC 是典型协调协议；XA 实现细节、崩溃恢复、日志和启发式结果仍需选型验证。它并不等于“无阻塞强一致”。

原稿 Coordinator 用调用方的 `ctx` 进行 Prepare 和 Rollback，且遇到第一个 Commit 错误就返回，这是不正确的：调用方超时不应让已经 Prepare 的资源失去回滚/提交机会；返回错误也不意味着参与者没提交。原则上是：

```
txID := newStableID()
logDurable(txID, "BEGIN")
defer recoverOrCleanup(txID) // 独立于请求上下文的后台恢复，而非在 handler 内赌运气
decision := COMMIT
for each participant:
    vote, err := Prepare(txID, hashedBusinessArgs) // 幂等；超时则查询/重试，不能当作无副作用
    if err != nil || vote != COMMIT {
        decision = ABORT
        break
    }
logDurable(txID, decision) // fsync/复制后决定不可更改
for each participant: // 可并发，但必须持续重试直到 ack 或人工处置
    retryUntilAck(participant, txID, decision)
```

生产实现还需要每个事务的唯一业务键、参与者幂等、决定查询接口、死锁/锁超时监控、协调者主备/分区恢复与人工补偿入口；这些远比上面的伪代码复杂。**同库多表优先本地事务，不要为使用 2PC 而拆库。**

### 三、TCC（Try-Confirm-Cancel）

TCC 把事务的提交/回滚提升到业务资源层，由业务实现三个幂等操作：

- **Try**：预留资源（冻结库存/余额、预占额度、创建待确认记录），不是最终扣减；需要满足业务约束，如库存不足直接拒绝。
- **Confirm**：用预留凭证完成最终扣减/确认；只做业务提交，不再检查可能已变化的资源。
- **Cancel**：释放预留；只取消该事务的预留，不误释放别人的资源。

示例：余额支付 100 元，应使用“分”为单位的整数；Try 校验可用余额足够后把 100 分从 available 转入 frozen，并记录 `(tx_id, account, amount)` 唯一业务键；Confirm 将 frozen 扣掉并形成支付成功账务；Cancel 将 frozen 转回 available。每个步骤都在本地事务里更新状态表与预留表，通过条件更新/唯一约束防止并发超卖；不要用浮点金额，也不要只靠“先查余额再 Approve”的应用层判断。

```text
try: INSERT reserve(tx_id, business_key, amount, status=TRIED)
     ON CONFLICT(tx_id) DO NOTHING;  -- 或查询同一 tx 的已有状态
     UPDATE account SET available = available - :amt, frozen = frozen + :amt
     WHERE id = :acct AND available >= :amt AND EXISTS(该 tx 的 TRIED 预留)
confirm(tx_id): 幂等；校验状态为 TRIED，将 frozen 扣减并记录 CONFIRMED
cancel(tx_id):  幂等；若为 TRIED 则把 frozen 退回 available；记录 CANCELLED
```

**TCC 的关键边界**：

- **空回滚与防悬挂**：Cancel 可能先于 Try 到达或 Try 的结果超时未知。参与者应允许“没有 Try 记录时可登记 CANCELLED 空回滚”，并在之后收到迟到的 Try 时拒绝，避免取消后资源又被冻结；若 Cancel 没有 Try 记录就随意释放预留，可能误伤另一个事务。用同一 `tx_id` 的记录和状态转换保证。反之，已经 Confirm 后不能再 Cancel。
- **全局决定不可逆**：协调者一旦决定 Confirm，某个参与者失败只能持续重试 Confirm/走人工，不能改成 Cancel。协调者需持久化全局状态与事务日志，不能在内存里“重试三次失败就返回”；否则部分参与者 Confirm、部分 Cancel 会破坏业务原子性。
- **Try 失败≠一定没预留**：请求超时可能表示服务端已经冻结；协调者对每个 participant 调用可查询的幂等 Cancel（或在确认未执行后标记无需取消），不要只取消本地记录的 `tried[i]` 布尔值。Try 调用前要先持久化事务记录，否则进程崩溃后不知道要取消谁。
- **隔离性不是自动得到**：TCC 只是业务层面的提交协议，其他事务可能看见 frozen 状态或中间状态。需要业务状态可见性设计、锁/版本号/唯一约束、限制并发修改同一资源，并处理“可用余额已冻结但 Confirm 尚未到”的查询语义。若需要严格隔离，就要额外做业务锁或读视图，并承受相应可用性成本。
- **性能与侵入性**：Try/Confirm/Cancel 每个都要网络调用与持久化，通常比单一本地事务慢；业务侵入高。适合核心账务、库存、优惠券等资源边界清晰、能预留、可幂等且愿意为可控一致支付开发成本的场景。Seata 官方列出的 TCC 模式即由应用实现资源预留、提交与回滚；框架不会自动生成正确业务语义。

### 四、Saga（长流程补偿）

Saga 将长事务拆成一系列本地事务 `T1, T2, ..., Tn`；每个 `Ti` 有对应的补偿 `Ci`。正常路径按顺序提交；某一步失败后，对已经产生业务效果的前序步骤按逆序执行补偿，或者从失败点前向重试。由于补偿不是数据库回滚，原状态在中间步骤期间对外可见，Saga 不提供隔离性（除非引入语义锁/预留/只读隔离等额外机制）。

```
旅游预订：订机票 T1 → 订酒店 T2 → 租车 T3
若 T3 失败：补偿 C2（取消酒店）→ C1（取消机票）
```

**两种协调方式**（原稿把中英文标签写反了，这里更正）：

| 方式 | 控制流 | 优点 | 代价 |
|---|---|---|---|
| 协同式/编舞式 Choreography | 各服务发布事件、订阅事件决定下一步，无中心流程引擎 | 松耦合、局部自治 | 流程分散，依赖与超时难追踪，可能形成循环/隐式耦合 |
| 编排式 Orchestration | 中心 orchestrator 持久化状态机、发命令、收结果、驱动补偿 | 流程显式、可观测、可集中重试 | orchestrator 和状态库成为关键组件，需防单点与版本兼容 |

一个可恢复的实现需要：持久化 `saga_id`、每步状态（开始/完成/补偿中/补偿完成/人工）、输入与幂等键、重试次数和下次执行时间；步骤执行前先写意图，成功或失败后记录结果；调用超时后不能假设失败，补偿/重试必须按相同业务键幂等；后台 worker 持续重试，不能因原始 HTTP 请求断开或进程重启而丢失补偿任务。协调器崩溃后由日志/状态库恢复，而不是靠内存 goroutine。

**补偿的边界**：

- 补偿是业务逆操作，不是数据库 ROLLBACK：退款不等于从未收款，取消订单不等于撤回已下载内容、已发送短信或已发货商品。设计流程时应把可补偿步骤放在前面，把不可逆/外部副作用放在“决策点”（pivot transaction，超过此点后只向前恢复）之后，或设置暂停/人工处理。
- 重试不能只做 3 次然后放弃并保持不一致；应持久化重试/退避直到成功或进入明确的人工处置队列，并告警。重复调用 Compensate 也必须幂等；已完成的步骤不能再次扣库存/退款。
- 并发 Saga 可能同时修改同一业务实体，需业务约束/版本号/预留库存等避免写偏；对于“余额不足”“库存超卖”这类不变量，最终一致不能替代本地原子约束。
- Saga 适合跨服务、耗时较长、步骤有明确补偿且能在中间状态上做业务设计的流程；不适合要求即时一致读取、每一步都不可补偿或分钟级内高并发资金扣减的流程，除非有更细粒度资源预留与对账设计。

原稿 `Saga.Execute` 在失败时同步调用最多三次补偿、失败后仅记录日志并返回，存在“补偿也失败但事务被忘掉”的数据不一致风险；不能把这种演示代码直接用于支付/订单。正确方向是持久化 Saga 状态并交给可恢复的协调器。

### 五、Transactional Outbox、Inbox 与幂等

这是微服务集成最常用的“本地事务 + 可靠消息”方案，**解决的是生产者数据库提交与消息发布之间的双写原子性**，不是跨服务 ACID。

#### 1. Outbox 写入与发布

业务事务内同时写业务表与 outbox 行：

```sql
BEGIN;
-- 业务变更：例如扣减可用库存并写入订单，全部是本地数据库事务
INSERT INTO outbox (aggregate_id, seq, topic, message_key, payload, headers)
VALUES (:aggregate_id, :seq, :topic, :aggregate_id, :payload_json, :headers_json);
COMMIT;
```

只有事务 COMMIT 后 outbox 行才对后续 relay 可见；业务回滚时消息也不存在。消息 `message_id` 在业务事务内生成并保持稳定；`aggregate_id + seq` 唯一约束可防止重复插入同一业务版本。**不要在本地数据库事务中直接调用外部 HTTP 或 MQ 并等待成功**：外部副作用无法随数据库回滚，属于双写/悬空补偿问题；可靠集成使用 outbox/CDC，或在必要时配合业务状态机与幂等对账。

示意 schema（PostgreSQL）：

```sql
CREATE TABLE outbox (
  id            BIGSERIAL PRIMARY KEY,
  aggregate_id  TEXT        NOT NULL,
  seq           BIGINT      NOT NULL,
  topic         TEXT        NOT NULL,
  message_key   TEXT        NOT NULL,
  payload       JSONB       NOT NULL,
  headers       JSONB       NOT NULL DEFAULT '{}'::jsonb,
  status        TEXT        NOT NULL DEFAULT 'PENDING', -- PENDING/PROCESSING/SENT/DEAD
  attempts      INT         NOT NULL DEFAULT 0,
  next_attempt_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  lease_owner   TEXT,
  lease_until   TIMESTAMPTZ,
  last_error    TEXT,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  sent_at       TIMESTAMPTZ,
  UNIQUE (aggregate_id, seq)
);
CREATE INDEX outbox_due_idx ON outbox (status, next_attempt_at, id);
```

Relay 可从多个 worker 并发领取到期行，利用 `FOR UPDATE SKIP LOCKED` 避免重复认领（PostgreSQL 9.5+）：

```sql
WITH due AS (
  SELECT id FROM outbox
  WHERE (status = 'PENDING' AND next_attempt_at <= now())
     OR (status = 'PROCESSING' AND lease_until < now())
  ORDER BY id
  LIMIT 100
  FOR UPDATE SKIP LOCKED
)
UPDATE outbox o
SET status = 'PROCESSING',
    lease_owner = :worker,
    lease_until = now() + interval '30 seconds',
    attempts = attempts + 1
FROM due
WHERE o.id = due.id
RETURNING o.*;
```

发布成功后：

```sql
UPDATE outbox
SET status = 'SENT', sent_at = now(), lease_owner = NULL, lease_until = NULL
WHERE id = :id AND lease_owner = :worker;
```

发布失败则按退避设置 `status='PENDING', next_attempt_at=now()+backoff, last_error=...`；超过可重试上限后进入 `DEAD` 并告警，提供重放工具。**必须能让失败重试**；原稿把失败状态设成 `FAILED`，但扫描只查 `PENDING`，结果消息永久不再投递，这是严重丢消息路径。租约过期可让崩溃 worker 的工作被接手，但“发布成功、标记 SENT 前崩溃”会让新 worker再次发布，所以下游必须幂等；试图先标 SENT 再发布则会在崩溃时丢消息。可靠投递只能在这两个窗口间选择并明确接受重复。

**顺序**：多个 worker 并发发送同一 `aggregate_id` 的事件可能乱序；如果业务要求按聚合顺序处理，应保证同一 `aggregate_id` 同时只有一个 in-flight 任务（按 key 分片/锁/单分区顺序发送），Kafka 端选择以聚合键分区；不能只依赖 `ORDER BY id` 在多 worker 下保证顺序。跨分区全局顺序通常不提供，需要业务 seq 和消费端重排/检测缺口。SENT 数据量持续增长，需要按时间归档/删除，但清理不能删掉尚未处理的重试；SENT 与 PENDING 用索引/分区隔离，避免历史表拖慢扫描。

也可使用 CDC（如 Debezium 的 Outbox Event Router）从数据库日志读取 outbox，减少轮询，但 CDC 连接/快照/重放仍可能重复投递，消费者仍需幂等；它不是“自动 exactly-once”。若 outbox 表变化与业务事务一起提交，要确认连接器捕获的日志顺序/事件路由配置和表清理策略，避免早删行或读到未提交数据（应使用已提交变更）。

#### 2. Inbox 与“有效一次”

消费者处理消息后崩溃、ACK 丢失或 producer 重试都会产生重复。典型 Inbox：

```sql
CREATE TABLE inbox (
  consumer   TEXT        NOT NULL,
  message_id TEXT        NOT NULL,
  result     JSONB,
  processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (consumer, message_id)
);
```

对本地数据库可事务化的效果，处理步骤应在**同一个本地事务**里完成：插入 `inbox(consumer, message_id, result)`（唯一约束）→ 执行业务变更（与 inbox 在同一 DB 事务）→ COMMIT → 再 ACK 消息。重复消息插入冲突时，读取已存结果并成功 ACK；并发重复由唯一约束阻塞/裁决，不要把“先 SELECT 不存在再单独执行 handler”作为幂等，因为两个消费者都可能看到不存在，且业务效果不在同一事务里。若业务处理调用第三方 API、发邮件或写另一个服务，Inbox 无法与其原子提交：需要第三方幂等键、持久化“处理中/结果”状态、重试与对账，只能保证每个系统的可观察效果在约束下收敛，不能变出跨系统的免费 exactly-once。

`inbox` 只记录已经提交的结果；事务提交前崩溃会重试，提交后 ACK 前崩溃会重复命中 inbox 并直接成功。业务 handler 必须真正可重复执行（唯一键、条件更新、结果不变等），并且幂等记录保留时间要大于消息/重试/回放可能存活的最长时间。对没有稳定 `message_id` 的消息，先让生产者生成并在重试间保持不变；按 offset 去重会因重平衡、换 topic/分区、回放或生产者重试而失效。

### 六、Kafka 事务与“Exactly-once”的准确边界

Kafka 事务用于 Kafka 内部的 **read-process-write**：消费者读取输入、产生输出、发送消费 offset 放在同一个事务，配合 `isolation.level=read_committed` 让下游不读未提交记录，并借助 `transactional.id`、producer epoch 与 broker 事务协调器实现恰好一次的 Kafka 状态变更和 fencing（旧 producer 被隔离）。这不是说任何连接到的数据库、HTTP 服务、缓存都自动进入同一事务。Kafka 生产者重试还可能产生重复记录，除非开启幂等生产者/事务；`acks=all` 只解决副本确认，不解决业务重复。

原稿的 `kafka.Writer{TransactionalID: &txID}` 示例既不 `InitTransactions`，也不 `BeginTransaction`/`Commit`/`Abort`，还把本地 `businessFn` 与发送混在一起；这不会提供 Kafka 事务，更不会提供数据库与 Kafka 的原子性。概念流程应是：

```text
producer.InitTransactions()                    // 取得 transactional.id 的 epoch，隔离旧实例
for each input batch:
    producer.BeginTransaction()
    消费输入并执行业务计算（只读/纯计算；本地 DB 写入不属于 Kafka 事务）
    producer.Produce(outputTopic, records)
    producer.SendOffsetsToTransaction(inputOffsets, consumerGroupMetadata)
    producer.CommitTransaction()              // 失败则 AbortTransaction 并重试/重建 producer
```

客户端库 API 名称、幂等默认值和重试/超时支持随版本和库变化，应按所选的 Kafka 版本、客户端官方文档验证（例如 Java 客户端的 `initTransactions`、`beginTransaction`、`sendOffsetsToTransaction`、`commitTransaction`）。如果业务还要写关系数据库，通常用 Outbox + Inbox/CDC；只在 Kafka 内完成输入输出与 offset 时，才可讨论 Kafka EOS。所谓 “At-least-once + 幂等消费 = Exactly-once”也应更严谨：它得到的是**在被幂等机制覆盖的副作用上可观察的等效一次**；重复投递仍会发生，未被事务/幂等覆盖的外部副作用仍可能重复，无法给任意跨系统操作发“exactly-once 保证”。

### 七、方案对比与选型

| 方案 | 主要保证 | 隔离/可见性 | 可用性与成本 | 适用场景 |
|---|---|---|---|---|
| 2PC / XA | 多个支持 XA 的资源原子提交；决定持久化后可恢复，但有阻塞/启发式结果 | 取决于资源管理器隔离；Prepare 后持锁 | 同步往返、协调者/恢复器、长锁，分区时可能不可用 | 短事务、少量同构 XA 数据库/资源，能接受运维复杂度 |
| TCC | 业务资源预留后 Confirm/Cancel；异步重试达到最终一致 | 不是自动可串行化；业务状态可见，需要预留/锁设计 | 业务侵入高，三接口幂等、空回滚/防悬挂、协调器持久化 | 账务、库存等可预留且要求精细控制的资源 |
| Saga | 本地事务序列 + 业务补偿，最终一致 | 无隔离，中间状态可见；补偿是语义逆操作 | 长流程、状态机/重试/人工处置；不保证跨服务回滚即时 | 旅行预订、订单履约等长流程、可补偿步骤 |
| Outbox + Inbox | 本地业务变更与事件记录同事务；消息至少一次发布，消费者本地效果幂等 | 无跨库隔离，最终收敛；有重复窗口 | 低侵入、依赖数据库与 relay/CDC；需表清理与监控 | 事件驱动、服务解耦、异步数据同步；默认优先考虑 |
| Kafka 事务 | Kafka 内 read-process-write/offset 原子可见与 fencing | 仅限参与 Kafka 事务的 topic/offset | 事务协调、消费者 `read_committed`、延迟与超时 | 流处理/ Kafka 内部 ETL，不跨任意数据库 |

**选型路径**：

1. 先看能否合并事务边界/改为单库本地事务；能则不要分布式事务。
2. 跨服务但只需“状态变更后可靠通知其他服务”→ Outbox + Inbox + 幂等；不要为了通知引入 2PC。
3. 核心资源可预留、必须防止超卖/超额且能接受最终确认→ TCC（配业务约束与协调器持久化）。
4. 长业务流程、可补偿且有中心流程编排需求→ Saga（编排式优先保证可追踪，搭配合规的补偿与人工队列）。
5. 只有确需同步跨资源原子提交、参与者支持 XA、事务短且能承担恢复运维时才考虑 2PC/XA；不要把“引入 Seata/AT 就能自动全局强一致”当作无需学习隔离与锁的前提。Seata 官方列出的模式有 AT、TCC、Saga、XA，选模式前要读其隔离/回滚限制与版本文档。

原文的“强一致只能 2PC”“TCC 一定比 2PC 快”“Saga 无锁所以高并发绝对安全”“本地消息表保证 exactly-once”“金融必须 TCC/2PC”都是过度概括。TCC/Saga/Outbox 的性能取决于操作数、持久化、重试、锁争用和资源设计；最终一致并不意味着对账可以省掉。

### 八、验证、对账与上线检查

- **故障注入**：在 Prepare 后杀协调者/参与者、网络分区、丢弃 Commit 响应；验证恢复器能重放决定、无部分提交被擅自回滚；TCC 验证 Try 超时后 Cancel、Cancel 早于 Try、重复 Confirm/Cancel、尝试 Confirm 已 Cancel 的事务；Saga 验证补偿失败、重复补偿、进程重启后自动继续，绝不只重试三次后静默放弃。
- **Outbox**：并发启动多个 relay，验证同一行不会被重复发布或被标记为 SENT 前消失；在发布成功与 `UPDATE SENT` 之间杀进程，确认消息可由租约重放且消费者 Inbox 幂等；制造持续 MQ 故障，确认重试而非永久卡在 `FAILED`，超过上限进入可观测的 DEAD 并有重放手册；验证同一聚合事件顺序与 SENT 数据清理不误删 PENDING。
- **Inbox/幂等**：同一 `message_id` 并发投递两次，只有一个事务能提交业务效果；业务提交后 ACK 前崩溃，重投命中去重且返回相同结果；幂等记录保留时间覆盖最大重试/回放窗口；第三方 API 使用其幂等键，不把“本地去重表”当外部系统的原子事务。
- **对账**：建立订单/支付/库存/消息的业务不变式（总账平衡、库存守恒、订单与出库单关联），定期或近实时比对；对 DEAD/人工队列设置告警和回放工具。最终一致系统的正确性来自可收敛状态机 + 对账，而不是仅靠“消息不丢”的口号。
- **观测与容量**：记录事务/消息/追踪 ID，监控 PENDING 积压最老年龄、重试次数、租约冲突、补偿失败、Outbox 表增长、消费者延迟与重复命中、数据库锁等待；设置容量和超时预算，避免故障时重试风暴。压力/混沌测试验证指标能区分“消息未发出”“已发出未提交”“已提交重复到达”。

### 九、总结

分布式事务没有银弹。2PC/XA 是带阻塞和恢复成本的原子提交协议；TCC 通过业务预留换取更细粒度控制，但要求幂等、防悬挂和持久化协调；Saga 适合可补偿长流程，但要正视无隔离和补偿失败；Outbox/Inbox 是集成事件最常见且侵入较低的选择，核心是同事务写入、可靠 relay 与幂等消费，而不是魔法式 exactly-once。先缩小事务边界，再用与业务不变式匹配的方案，并把恢复、对账、人工处置和可观测性当作方案的一部分。

相关阅读：[消息队列可靠性](/posts/reading/note/quesiton/message-queue-reliability/)、[大文件分片上传](/posts/reading/note/quesiton/file-chunk-upload-resume/)。

### 参考

- [Gilbert & Lynch：Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services](https://doi.org/10.1145/564585.564601)
- [Microservices.io：Pattern: Saga](https://microservices.io/patterns/data/saga.html)
- [Microservices.io：Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Apache Seata：事务模式概览](https://seata.apache.org/zh-cn/home/feature/)
- [Apache Kafka Documentation：Transactions / Semantics](https://kafka.apache.org/documentation/#semantics)
- [Debezium：Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- [PostgreSQL：SELECT ... FOR UPDATE / SKIP LOCKED](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
- [Kafka：Producer Configs（幂等与 acks）](https://kafka.apache.org/44/configuration/producer-configs/)
