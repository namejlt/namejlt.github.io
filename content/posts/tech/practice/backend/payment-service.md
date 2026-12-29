---
title: "支付系统设计"
date: 2025-07-21T22:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: true
categories: ["技术/实践/后端"]
tags: ["系统设计"]
---


## 摘要

本方案旨在设计一个支持全球多PSP（Payment Service Provider）的统一支付平台。平台核心功能包括**聚合收单**、**批量付款**、**内部记账**和**自动化对账清算**。设计遵循业界领先的实践，强调系统的**高可用**、**高一致性**、**安全**与**可扩展性**，并采用微服务架构实现功能解耦。

**阅读边界（截至 2026-12 核对）**：这是一份系统设计蓝图，不是已经通过资金审计的实现。下文区分“支付指令状态”“PSP 交易状态”“结算状态”和“账务分录”：支付请求超时只表示结果未知，不等于失败；PSP 通知需要验签、去重和二次查询；内部账本记录的是内部债权债务，真实资金到账以 PSP 及银行结算对账单为准。安全基线参照 PCI DSS v4.0.1（PCI SSC 当前有效版本）。

-----

## 1\. 功能性需求 (Functional Requirements)

### 1.1 核心支付功能

  * **统一收单网关**:
      * 提供统一的API，接收来自业务方的收款请求。
      * 支持多种支付方式（信用卡、电子钱包、银行转账等）。
      * 根据规则（如费用、成功率、地区）动态路由到最优的PSP通道。
      * 处理来自PSP的同步返回和异步回调通知。
  * **统一付款服务**:
      * 提供API，支持向个人或企业账户进行单笔或批量付款。
      * 支持付款前的审批流（可选）。
      * 管理付款订单的生命周期。
  * **PSP适配层**:
      * 为每个集成的PSP（如Stripe, Adyen, PayPal）提供标准化的适配器。
      * 封装各PSP的API差异，对上层服务提供统一接口。
      * 管理各PSP的API密钥和配置。

### 1.2 账务核心功能

  * **内部账本 (Ledger)**:
      * 采用复式记账法，确保账务平衡。
      * 为每个商户、平台、PSP等实体设立虚拟账户。
      * 记录每一笔资金流动的借贷条目。
      * 提供账户余额查询和交易流水查询功能。
  * **对账与清算**:
      * 自动化下载和解析PSP的交易对账单和资金结算单。
      * 将PSP账单与系统内部支付订单进行逐笔匹配。
      * 自动识别和处理差异（长款、短款、状态不一致），生成差异报告。
      * 根据对账结果，进行内部资金清算，更新商户可提现余额。

### 1.3 支撑功能

  * **状态机管理**:
      * 所有支付、付款、退款单分别维护显式状态机，并通过数据库条件更新（CAS）或等价的串行化机制推进。支付单可经历 `CREATED -> PROCESSING -> SUCCEEDED / FAILED`，另设非终态 `REVIEW_REQUIRED` 承接超时、结果不明或金额冲突。**只有 PSP 给出明确终局失败时才进入 `FAILED`；网络超时、连接中断、内部定时器到期都不构成失败。** 进入 `SUCCEEDED`/`FAILED` 后不得因普通重试回退；若早先错把未知结果记为失败、随后权威证据证明已扣款，则进入异常处理并做退款或经审批的账务更正，详见后文“迟到成功”。
  * **商户管理**:
      * 商户入网、信息管理、费率配置。
  * **风控与合规**:
      * 基础的交易限额、黑名单校验。
      * 为符合KYC/AML要求预留扩展点。

-----

## 2\. 非功能性需求 (Non-Functional Requirements)

  * **高可用性 (High Availability)**:
      * 核心收单 API 的可用性目标为 99.99%，该目标需要多副本、无状态服务、数据库/消息队列容灾与演练支撑，不是微服务划分本身带来的结果。
      * 关键服务按业务单元采用同城多活或主备部署，并明确 RPO/RTO；跨地域强一致写入的代价很高，先按资金账户或商户分片，再评估多活范围。
  * **数据一致性 (Consistency)**:
      * 账务核心数据必须保证强一致性（ACID）。
      * 对于分布式流程，采用最终一致性，并提供补偿和对账机制确保最终结果正确。
  * **可扩展性 (Scalability)**:
      * 系统应能水平扩展，以应对未来交易量的增长。
      * 无状态服务设计，便于动态扩缩容。
  * **安全性 (Security)**:
      * 遵循PCI-DSS安全标准，敏感信息（如银行卡号）不落库，采用Tokenization方案。
      * 所有通信必须使用TLS加密。
      * API访问需经过严格认证和授权。
      * 防止SQL注入、CSRF等常见Web攻击。
  * **低延迟 (Low Latency)**:
      * “内部受理成功”响应的 P99 目标为 500ms：完成验权、幂等占位、订单落库和待发送任务落库，不等待 PSP 同步回调。若产品要求同步返回 PSP 授权结果，应把 PSP 网络耗时单独建 SLO，通常需要数秒，并允许返回“处理中”。
  * **幂等性 (Idempotency)**:
      * 所有对外接口（特别是创建和更新操作）必须支持幂等性，防止因网络重试导致重复交易。
  * **可观测性 (Observability)**:
      * 提供全面的日志记录、指标监控（Metrics）和分布式追踪（Tracing）。

-----

## 3\. 顶层设计 (High-Level Design)

我们将采用基于微服务的架构，将系统解耦为专注不同领域的服务。

### 3.1 服务划分

  * **API Gateway**: 统一入口，负责鉴权、路由、限流、协议转换。
  * **Payment Service**: 核心收单服务，处理支付订单创建、状态机流转、路由选择。
  * **Payout Service**: 核心付款服务，处理付款请求和状态管理。
  * **PSP Adapter Service**: PSP适配器层，一个无状态的服务，负责与具体的PSP API交互。
  * **Ledger Service**: 账务核心，提供原子化的复式记账操作，是**内部账务记录**的事实来源；外部真实资金结果由 PSP 交易查询和银行结算对账单确认。账本保存不可变分录，余额是可重算的物化结果。
  * **Reconciliation Service**: 对账服务，通常是定时或事件触发的批处理任务，负责拉取PSP账单并进行核对。

### 3.2 核心流程 - 收单示例

1.  **创建订单**: 业务方通过API Gateway调用Payment Service，请求创建支付订单，并提供幂等键 (`Idempotency-Key`)。
2.  **状态初始化**: Payment Service在数据库中创建一条支付订单记录，初始状态为 `CREATED`。
3.  **路由与落任务**: Payment Service 固定商户、金额、币种、支付方式、幂等键和 PSP 请求号，选择 PSP 后，在同一数据库事务中写入订单、发件箱任务和状态 `PROCESSING`。消息投递是“至少一次”，PSP 调用才是结果来源。
4.  **与PSP交互**: PSP Adapter Service调用相应PSP的API发起支付。
5.  **处理回调**: PSP Adapter 先保留原始请求体并验证签名/HMAC 和时间戳，通过后只把规范化事件写入持久化 Inbox，随后尽快返回 2xx；业务处理异步执行。通知不是“可信任的终态命令”，必须核对商户、订单号、金额、币种、PSP 交易号，并在状态不明时调用查询接口确认。
6.  **更新终态**: Payment Service 按“已验真的 PSP 结果 + 查询确认”推进状态；重复通知通过事件唯一键和状态 CAS 变为无副作用操作。结果不明时保持/转入 `REVIEW_REQUIRED`，由主动查询或对账解决。
7.  **记账**: Payment Service 在同一个本地事务里更新订单并写入待记账 Outbox；Ledger 消费后以业务幂等键只记一次。例如，一笔成功的交易会产生如下分录：
      * 借：PSP应收账款账户
      * 贷：商户待结算账户
      * 贷：平台手续费收入账户

-----

## 4\. 技术选型 (Technology Stack)

| 类别             | 技术/工具                                                    | 理由                                                                                                        |
| ---------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| **编程语言** | **Go (Golang)** | 高并发性能、静态类型安全、强大的标准库、部署简单，非常适合构建高性能网络服务。                                |
| **Web/API框架** | **Gin** 或 **Echo** | 轻量级、高性能，生态成熟。                                                                                  |
| **RPC框架** | **gRPC** | 用于服务间通信，基于HTTP/2，性能高效，提供强类型的服务定义。                                                |
| **数据库** | **PostgreSQL** | 强大的ACID事务支持，适用于账务等核心数据。JSONB字段可用于存储非结构化元数据。                                 |
| **缓存/幂等性** | **Redis** | 用于缓存热点数据、存储幂等键处理状态、实现分布式锁。                                                          |
| **消息队列** | **Kafka** | 高吞吐量、持久化、可重放的事件流平台，用于服务解耦和异步任务处理，是对账和事件溯源的理想选择。              |
| **容器化与编排** | **Docker & Kubernetes (K8s)** | 实现标准化部署、弹性伸缩和高可用性。                                                                          |
| **可观测性** | **Prometheus** (监控), **Grafana** (可视化), **OpenTelemetry** (追踪), **ELK/Loki** (日志) | 业界标准的组合，提供全方位的系统洞察力。                                                                    |
| **CI/CD** | **GitLab CI/CD** 或 **Jenkins** | 自动化构建、测试和部署流程。                                                                                |

-----

## 5\. 业界最佳实践的表设计

我们采用`DECIMAL`或`BIGINT`（存储分单位）来精确表示金额，避免浮点数精度问题。主键使用`UUID`以避免在分布式环境下ID冲突。

### `payment_orders` - 支付订单表

```sql
CREATE TABLE payment_orders (
    id UUID PRIMARY KEY,
    merchant_id UUID NOT NULL,
    amount NUMERIC(19, 4) NOT NULL CHECK (amount > 0), -- 正数；币种小数位另行校验
    currency CHAR(3) NOT NULL, -- ISO 4217 货币代码
    status VARCHAR(20) NOT NULL
        CHECK (status IN ('CREATED','PROCESSING','REVIEW_REQUIRED','SUCCEEDED','FAILED')),
    psp_id UUID, -- 使用的PSP配置ID
    psp_transaction_id VARCHAR(255), -- PSP返回的交易ID
    idempotency_key VARCHAR(128) NOT NULL, -- 同一商户、同一操作内唯一
    request_hash CHAR(64) NOT NULL, -- 规范化请求的 SHA-256，用于识别同键不同参
    error_code VARCHAR(50),
    error_message TEXT,
    metadata JSONB, -- 其他元数据
    version BIGINT NOT NULL DEFAULT 0, -- 乐观锁版本
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_payment_merchant_idem UNIQUE (merchant_id, idempotency_key)
);
CREATE INDEX idx_payment_orders_status ON payment_orders(status);
CREATE INDEX idx_payment_orders_merchant_id ON payment_orders(merchant_id);
CREATE INDEX idx_payment_orders_created_at ON payment_orders(created_at);
-- 同一 PSP 交易只能绑定一张支付单；NULL 表示尚未获得 PSP 交易号。
CREATE UNIQUE INDEX uq_payment_psp_txn
    ON payment_orders(psp_id, psp_transaction_id)
    WHERE psp_transaction_id IS NOT NULL;
```

### `ledger_accounts` - 会计账户表 (复式记账)

```sql
CREATE TABLE ledger_accounts (
    id UUID PRIMARY KEY,
    account_name VARCHAR(255) UNIQUE NOT NULL, -- e.g., 'merchant_A_payable', 'psp_B_receivable'
    account_type VARCHAR(20) NOT NULL, -- ASSET, LIABILITY, EQUITY, REVENUE, EXPENSE
    currency VARCHAR(3) NOT NULL,
    balance DECIMAL(19, 4) NOT NULL DEFAULT 0.00,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### `ledger_transactions` - 账务交易表

```sql
CREATE TABLE ledger_transactions (
    id UUID PRIMARY KEY,
    idempotency_key VARCHAR(128) UNIQUE NOT NULL, -- 例如 pay:<payment_order_id>:capture
    currency CHAR(3) NOT NULL,
    kind VARCHAR(32) NOT NULL, -- CAPTURE, REFUND, FEE, ADJUSTMENT ...
    reference_type VARCHAR(32) NOT NULL,
    reference_id UUID NOT NULL,
    description VARCHAR(255),
    transaction_date DATE NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (kind, reference_type, reference_id) -- 同一业务事件只生成一笔账务交易
);
```

### `ledger_entries` - 账务分录表

```sql
CREATE TABLE ledger_entries (
    id UUID PRIMARY KEY,
    transaction_id UUID NOT NULL REFERENCES ledger_transactions(id),
    account_id UUID NOT NULL REFERENCES ledger_accounts(id),
    direction VARCHAR(10) NOT NULL, -- DEBIT or CREDIT
    amount NUMERIC(19, 4) NOT NULL CHECK (amount > 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_ledger_entries_transaction_id ON ledger_entries(transaction_id);
CREATE INDEX idx_ledger_entries_account_id ON ledger_entries(account_id);
-- 仅靠上面的列约束不足以证明整笔交易平衡：记账服务须在同一事务内
-- 验证“同一币种的借方合计 = 贷方合计且至少各有一条”，再写分录。
-- 若要让数据库兜底，可增加延迟约束触发器，在 COMMIT 时检查汇总。
```

### `reconciliation_batches` - 对账批次表

```sql
CREATE TABLE reconciliation_batches (
    id UUID PRIMARY KEY,
    psp_id UUID NOT NULL,
    statement_date DATE NOT NULL,
    status VARCHAR(20) NOT NULL, -- PENDING, PROCESSING, COMPLETED, FAILED
    raw_file_url VARCHAR(512),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### `reconciliation_items` - 对账明细表

```sql
CREATE TABLE reconciliation_items (
    id UUID PRIMARY KEY,
    batch_id UUID NOT NULL REFERENCES reconciliation_batches(id),
    payment_order_id UUID REFERENCES payment_orders(id), -- 内部订单ID
    psp_transaction_id VARCHAR(255), -- 系统无单可匹配时可能不存在
    currency CHAR(3) NOT NULL,
    status VARCHAR(30) NOT NULL, -- MATCHED, MISMATCH_AMOUNT, MISSING_IN_SYSTEM, MISSING_IN_PSP
    internal_amount NUMERIC(19, 4),
    psp_amount NUMERIC(19, 4),
    discrepancy NUMERIC(19, 4), -- 仅表示双方金额之差；手续费、退款需单独归类
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_reconciliation_items_batch_id ON reconciliation_items(batch_id);
CREATE INDEX idx_reconciliation_items_status ON reconciliation_items(status);
```

-----

## 6\. GoLang 关键核心代码实现

以下是几个核心逻辑的简化版Go代码示例。

### 6.1 PSP 适配器模式 (Adapter Pattern)

定义一个统一的接口，所有PSP的实现都遵循这个接口。

```go
package psp

import (
	"context"
	"errors"
)

// ErrAdapterNotImplemented 仅用于让示例接口保持可编译，真实适配器须实现查询与签名。
var ErrAdapterNotImplemented = errors.New("psp adapter: not implemented in this example")

// PaymentRequest contains all info for creating a payment.
type PaymentRequest struct {
	OrderID        string
	Amount         int64 // Use minor units (e.g., cents)
	Currency       string
	IdempotencyKey string // Stable per merchant, order and operation; never regenerate on retry.
}

// PaymentResponse is the result from a PSP.
type PaymentResponse struct {
	PSPTransactionID string
	Status         string // e.g., "SUCCEEDED", "FAILED"
}

type PaymentLookup struct {
	OrderID          string
	PSPTransactionID string // 尚未拿到 PSP 交易号时可为空，按商户订单号查询。
}

// Gateway defines the standard interface for any payment provider.
type Gateway interface {
	CreatePayment(ctx context.Context, req *PaymentRequest) (*PaymentResponse, error)
	GetPaymentStatus(ctx context.Context, ref PaymentLookup) (*PaymentResponse, error)
}

// StripeAdapter is an implementation for Stripe.
type StripeAdapter struct {
	// client for stripe sdk
}

func (s *StripeAdapter) CreatePayment(ctx context.Context, req *PaymentRequest) (*PaymentResponse, error) {
	// TODO: 使用 Stripe 官方客户端调用真实 API，并在请求中携带稳定幂等键。
	return &PaymentResponse{PSPTransactionID: "pi_stripe_placeholder", Status: "PENDING"}, nil
}

func (s *StripeAdapter) GetPaymentStatus(ctx context.Context, ref PaymentLookup) (*PaymentResponse, error) {
	return nil, ErrAdapterNotImplemented
}

// AdyenAdapter is an implementation for Adyen.
type AdyenAdapter struct {
	// client for adyen sdk
}

func (a *AdyenAdapter) CreatePayment(ctx context.Context, req *PaymentRequest) (*PaymentResponse, error) {
	// TODO: 使用 Adyen 官方客户端调用真实 API，并按商户订单号或幂等键查询结果。
	return &PaymentResponse{PSPTransactionID: "ady_placeholder", Status: "PENDING"}, nil
}

func (a *AdyenAdapter) GetPaymentStatus(ctx context.Context, ref PaymentLookup) (*PaymentResponse, error) {
	return nil, ErrAdapterNotImplemented
}
```

### 6.2 支付订单状态机 (State Machine)

确保状态单向流转。

```go
package payment

import "fmt"

type OrderStatus string

const (
	StatusCreated        OrderStatus = "CREATED"
	StatusProcessing     OrderStatus = "PROCESSING"
	StatusReviewRequired OrderStatus = "REVIEW_REQUIRED"
	StatusSucceeded      OrderStatus = "SUCCEEDED"
	StatusFailed         OrderStatus = "FAILED"
)

// transitionRules 只描述正常推进；FAILED 仅由 PSP 明确终局失败触发。
var transitionRules = map[OrderStatus][]OrderStatus{
	StatusCreated:        {StatusProcessing},
	StatusProcessing:     {StatusSucceeded, StatusFailed, StatusReviewRequired},
	StatusReviewRequired: {StatusSucceeded, StatusFailed},
	StatusSucceeded:      {},
	StatusFailed:         {},
}

func (current OrderStatus) CanTransitionTo(next OrderStatus) bool {
	allowedStates, ok := transitionRules[current]
	if !ok {
		return false
	}
	for _, s := range allowedStates {
		if s == next {
			return true
		}
	}
	return false
}

func CheckTransition(from, to OrderStatus) error {
	if !from.CanTransitionTo(to) {
		return fmt.Errorf("invalid state transition from %s to %s", from, to)
	}
	return nil
}

// 状态命令不能直接 UPDATE ... SET status。以 CAS 固定旧状态与版本号：
//
// UPDATE payment_orders
// SET status = $2, version = version + 1, updated_at = NOW()
// WHERE id = $1 AND status = $3 AND version = $4;
//
// 受影响行数为 0 表示重复事件、并发推进或版本冲突；先重新读取并核对 PSP 结果，
// 不要把它解释成“失败”，也不要在旧状态上继续叠加副作用。
// 成功推进状态与写入业务事件/账务 Outbox 必须处于同一数据库事务。
```

### 6.3 幂等性：数据库记录为准，Redis 只做加速

原稿的 Gin 中间件适合演示 Redis 原子操作，但作为资金接口的正确性来源不够：原始键没有包含商户和操作维度；缺少幂等键时直接放行；没有比较请求体，同键不同金额会复用旧结果；处理失败也会被标为完成；把 Redis 响应缓存当事实源，且锁过期后可能删除其他实例的锁。下面是应落在支付服务数据库中的幂等记录：

```sql
CREATE TABLE api_idempotency (
    owner_id UUID NOT NULL,              -- 商户或调用方，不能只用全局键
    operation VARCHAR(64) NOT NULL,      -- create_payment、refund、payout ...
    idem_key VARCHAR(128) NOT NULL,
    request_hash CHAR(64) NOT NULL,      -- 规范化后的方法、路径、金额、币种、业务参数摘要
    status VARCHAR(16) NOT NULL
        CHECK (status IN ('IN_PROGRESS','SUCCEEDED','FAILED')),
    resource_id UUID,
    response_status SMALLINT,
    response_body JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (owner_id, operation, idem_key)
);
```

请求处理顺序：

1. 资金写入接口要求 `Idempotency-Key`，并限制长度与字符集；缺失时返回 `400`，不进入业务。键在“调用方 + 操作 + key”内唯一。
2. 规范化请求参数并计算摘要。重复请求必须同时命中键和摘要；同键不同金额、币种、收款方或操作，返回 `409`/`422`，不得返回上一次的成功结果。
3. 在一个短事务中 `INSERT ... ON CONFLICT DO NOTHING` 建立 `IN_PROGRESS` 占位，同时完成本地订单落库和待发送 Outbox。并发相同请求读到 `IN_PROGRESS` 时返回 `409`/`202` 并附查询位置，不重复调用 PSP。
4. 记录 `SUCCEEDED` 时，把业务结果、响应快照和状态更新放在同一事务。响应可重放，但实际扣款/退款只发生一次。
5. `IN_PROGRESS` 超时不代表可删除。先按内部订单号和 PSP 幂等键主动查询，确认未受理或已失败后，才允许用同一请求语义重试；确认已成功则补全记录。保留期由 PSP 幂等窗口、退款/拒付窗口和对账周期共同决定，不统一设成 Redis 的 24 小时。
6. Redis `SET NX` 锁只用于降低并发争抢，必须用唯一 token 和 Lua 比较删除，并设置短 TTL；丢失 Redis 时，数据库唯一约束仍应兜底。有支付单号时，外部调用和回调处理都以支付单状态机、PSP 幂等键为准。

对接 PSP 的幂等键必须稳定：创建支付时生成并持久化，重试、重发任务、进程重启都复用它；只有业务意图改变（例如用户重新下单）才生成新键。

### 6.4 复式记账核心逻辑 (Double-Entry Ledger Logic)

确保记账操作的原子性和平衡性。

```go
package ledger

import (
	"context"
	"database/sql"
	"fmt"
)

type Entry struct {
	AccountID string
	Direction string // "DEBIT" or "CREDIT"
	Amount    int64  // Use minor units
}

type LedgerService struct {
	db *sql.DB
}

// CreateTransaction creates a balanced, double-entry transaction.
func (s *LedgerService) CreateTransaction(ctx context.Context, entries []Entry) error {
	if len(entries) < 2 {
		return fmt.Errorf("a ledger transaction needs at least one debit and one credit")
	}
	var debitSum, creditSum int64
	for _, entry := range entries {
		if entry.Amount <= 0 {
			return fmt.Errorf("invalid entry amount: %d", entry.Amount)
		}
		if entry.Direction == "DEBIT" {
			debitSum += entry.Amount
		} else if entry.Direction == "CREDIT" {
			creditSum += entry.Amount
		} else {
			return fmt.Errorf("invalid entry direction: %s", entry.Direction)
		}
	}

	if debitSum != creditSum {
		return fmt.Errorf("unbalanced transaction: debits (%d) != credits (%d)", debitSum, creditSum)
	}

	// Use a database transaction to ensure atomicity
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback() // Rollback on error

	// 1. Create the transaction record
	// ... tx.ExecContext(...) to insert into ledger_transactions

	// 2. Create each entry record
	for _, entry := range entries {
		// ... tx.ExecContext(...) to insert into ledger_entries
		// 3. Update account balances
		// ... tx.ExecContext("UPDATE ledger_accounts SET balance = balance + ? WHERE id = ?", ...)
	}

	// If all good, commit the transaction
	return tx.Commit()
}

```

生产实现还应把 `idempotency_key` 作为记账入口参数，并先尝试插入 `ledger_transactions`：唯一键冲突时读取原交易，核对币种、分录和金额摘要一致后直接返回成功；同键不同内容则报错。交易内所有账户的币种必须与入参 `currency` 一致，每个分录单独校验，不能只比较借贷合计。余额更新只应在同一数据库事务中按已校验分录增减，采用行锁或等价的串行化控制，并可用 `CHECK`/触发器校验“余额 = 期初 + 全部分录汇总”的日终重算结果；余额表是缓存，分录才是审计依据。

---
## 异常处理机制设计

系统运行时的必然会遇到一些异常，我们继续深化设计，解决在实际运行中必然会遇到的几个关键问题。这些异常处理机制是支付系统健壮性的核心体现。

---

## 1. 支付系统调用PSP的重试机制设计

在与外部PSP服务通信时，网络抖动、对方服务临时不可用等问题是常态。一个健壮的重试机制至关重要，但必须智能地执行，避免造成重复支付或加剧系统雪崩。

### 1.1. 错误分类

首先，必须对PSP返回的错误进行分类：

* **可带同幂等键重试的前置拒绝**:
    * HTTP `429 Too Many Requests`（遵守 `Retry-After`），或 PSP 明确说明“请求未受理，可稍后重试”的 503/业务码。
    * 连接建立失败、请求尚未写出前的本地排队超时等可以证明“请求未到达 PSP”的故障。判断依据是请求阶段与客户端错误类型，不是笼统的“网络异常”。

* **结果不明的歧义错误 (Ambiguous Outcome)**:
    * Read Timeout、连接在请求写出后断开、HTTP `502 Bad Gateway`、`504 Gateway Timeout`、客户端上下文取消，以及任何无法判断 PSP 是否已受理的传输错误。
    * 这些情况必须用同一商户订单号、PSP 请求号和幂等键主动查询或等待回调；在确认未受理之前，订单保持 `PROCESSING`/`REVIEW_REQUIRED`。直接当作失败或换新键重试，都可能造成重复扣款。

* **可确认未发生扣款的终局拒绝 (Permanent Decline)**:
    * **客户端请求错误**: HTTP `400 Bad Request` (如参数格式错误), `401 Unauthorized` (密钥错误), `403 Forbidden`。
    * **业务逻辑失败**: HTTP `402 Payment Required` 或 `200 OK` 但返回明确的失败码，如“余额不足”、“卡号无效”、“风险交易被拒”。
    * 这里只包括 PSP 明确表示未受理或交易被拒的响应。HTTP 状态码本身不足以证明“未扣款”，例如 PSP 可能在返回 500 前已经受理；以该 PSP 的错误语义和主动查询为准。

### 1.2. 重试策略：带抖动的指数退避 (Exponential Backoff with Jitter)

这是业界标准的重试策略，可以有效避免在下游服务恢复时，大量重试请求瞬间涌入导致的“惊群效应” (Thundering Herd)。

* **指数退避**: 每次重试的间隔时间呈指数级增长。例如：1s, 2s, 4s, 8s...
* **抖动 (Jitter)**: 在指数退避的基础上增加一个随机值。例如，第3次重试的基础等待时间是4s，加入抖动后，实际等待时间可能是 `4s + random(0ms, 1000ms)` 之间的一个值。这可以打散重试请求，使其在时间上分布得更均匀。
* **最大重试次数与总时限**: 仅对“确认未受理”的可重试错误计数，例如 3-5 次并设定总时限。达到上限后，将订单转入 `REVIEW_REQUIRED` 并交给主动查询/对账，不写成终局 `FAILED`。若某次响应结果不明，立即停止盲目重试，先查询。

### 1.3. 设计实现

1.  **同步调用场景 (用户等待中)**:
    * 同步窗口可做 1-2 次快速重试，但仅限 PSP 明确“未受理”且该通道支持幂等重试的错误；总时长受本地请求截止时间约束。
    * **关键**: 每次重试都复用持久化的商户订单号、PSP 幂等键与相同业务参数。若通道不保证幂等，只做连接前重试或直接转为异步查询。
    * 遇到歧义错误时立即返回“处理中/查询编号”，不向用户显示“失败”，也不引导其重新下单。

2.  **异步处理场景 (后台任务)**:
    * 这是重试机制的主要应用场景。
    * **流程**:
        a. 支付服务（Payment Service）将调用PSP的任务放入消息队列（如Kafka）。
        b. PSP适配器服务（PSP Adapter）消费消息，并执行首次调用。
        c. **如果遇到可重试错误**:
            i. 计算下一次重试的时间点（`now() + base_interval * 2^attempt + random_jitter`）。
            ii. 将该任务重新投递到**一个专门的延迟队列**中，或在消息体中附加“下次执行时间”的属性，由消费者判断是否执行。
            iii. 增加消息的“已重试次数”计数器。
        d. **如果遇到明确终局拒绝**: 记录 PSP 错误码、原始响应和查询证据，通知支付服务按状态机更新为 `FAILED`。
        e. **如果达到最大重试次数或进入歧义状态**: 转 `REVIEW_REQUIRED`，由主动查询、回调和对账确认，不写 `FAILED`。
        f. **如果成功**: 通知支付服务，按支付单号幂等更新状态并写账务 Outbox；重发通知不会重复记账。

### 1.4. 失败判定与对账闭环

每次 PSP 调用先记录 `attempt_id`、幂等键、请求摘要、开始/结束时间、PSP 返回的原始交易号与错误码。取消或超时只能取消本地等待，不会撤销已到达 PSP 的请求。后台“结果确认器”按商户订单号/PSP 请求号查询，覆盖三类结果：已成功则补记成功；确认未受理且允许重试则重新排队；持续未知则升级人工对账。只有“查询证明未成功”或“PSP 明确终局拒绝”才可形成失败结论。

---

## 2. PSP回调成功，但支付系统订单已Failed的处理

这是一个经典的分布式系统状态冲突问题，通常由系统超时引起。

### 2.1. 问题场景

1.  `T0`: 支付服务发起支付，将订单状态置为`PROCESSING`，并开始等待PSP的回调。
2.  `T0 + 15min`: 支付服务设置的内部等待超时触发。订单仍处于 `PROCESSING`，随后被转入 `REVIEW_REQUIRED` 并安排主动查询；**内部超时本身不产生 `FAILED`**。
3.  若历史实现误把超时写成 `FAILED`，`T0 + 16min` 又收到 PSP 的成功回调或查询确认成功，才会产生下面的“迟到成功”异常场景。新设计应在触发器层避免把未知结果落成终局失败。

### 2.2. 处理原则

* **事实优先**: 经签名验证的回调、主动查询结果以及 PSP 对账单共同构成外部资金事实。单条回调可能重复、乱序或来自配置错误，需核对交易号、金额、币种并保留证据，不把它当成无条件的终态命令。
* **先防止错判，再处理历史错误**: 正常情况下，`FAILED` 只由 PSP 明确终局拒绝产生，是终态；超时进入 `REVIEW_REQUIRED`。如果旧逻辑已经把未知结果写成 `FAILED`，随后证据证明扣款成功，应保留原始异常事实，以新的异常/退款/更正流程处理，而不是静默改写状态掩盖错判。
* **异常记录与告警**: 记录原订单、证据摘要、决策人、资金动作和关联退款，高优先级告警并进入人工复核。上游已释放库存等副作用要先补偿，再决定是否确认收入。

### 2.3. 具体处理方式

1.  **识别冲突**: 当回调处理器接收到PSP的成功通知时，它会加载内部订单。此时发现 `internal_order.status == 'FAILED'`，冲突被识别。

2.  **创建冲正交易 (Reversal Transaction)**:
    * 系统不修改原`FAILED`订单。
    * 在`reconciliation_items`（对账明细表）或一个专门的`payment_anomalies`（支付异常表）中，创建一条记录，标记为`LATE_SUCCESS_ON_FAILED_ORDER`。记录下内部订单ID、PSP交易ID、金额等所有相关信息。

3.  **人工干预队列与告警**:
    * 将这条异常记录推送到一个需要人工审核的“异常处理队列”中。
    * 立即通过监控系统（如PagerDuty, Slack）向财务运营团队和技术团队发送**高优告警**。

4.  **人工或半自动化处理**:
    * **业务决策**: 运营团队根据证据决定资金归属，不把“客户没收到货”自动等同于可以截留资金，也不在证据不足时自动入账。
        * **场景A：商品/服务未提供**: 通过退款单发起全额退款，复用原 PSP 交易号，保存稳定退款幂等键；退款单独立推进，不能由运营直接改支付单状态。只有 PSP 确认退款成功后才冲回对应负债。
        * **场景B：服务已提供且不可撤销**: 由财务与业务复核后确认收入或冲抵已释放的预留，生成经审批的会计调整；对应库存和履约补偿另行处理。不得仅凭一笔迟到回调就直接扣减已释放的库存。
    * **账务修正**: 无论是退款还是收入确认，都通过正式业务单据触发新的账务交易，不直接改历史分录。
        * **手动入账分录**:
            * 借：PSP应收账款
            * 贷：商户待结算账户
            * 贷：平台手续费收入
        * 上述分录只在“已确认服务提供、应确认收入”时使用；描述必须指向原始订单、异常事件、证据和审批单，便于审计。若走退款，应记退款负债的清偿，而不是再次确认收入。

---

## 3. 对账异常的具体处理方式

对账的核心是把内部支付/退款/账务记录、PSP 交易与结算报表、银行入账流水按订单号、PSP 交易号和金额币种逐层匹配。至少分开三层：**交易对账**（是否成功、金额、币种、手续费）、**退款对账**（部分退款、状态、累计退款额）、**结算对账**（净额、结算批次、银行到账、汇兑）。差异不是简单 SQL `JOIN` 结果；报表有账期、时区、撤销与重出，批次需要版本化、幂等重跑并保留原始文件摘要。

### 3.1. Case 1: PSP有，系统无 (长款 - We Owe Money)

* **描述**: PSP的对账单里有一笔成功的交易，但在我们的`payment_orders`表中找不到对应的记录。
* **可能原因**:
    * 用户在支付流程中，请求到达了PSP，但在写入我们自己数据库前，我们的系统崩溃了。
    * 有人绕过系统，直接在PSP的后台（Dashboard）创建了一笔收款。
* **处理流程**:
    1.  **记录差异**: 在`reconciliation_items`表中创建一条记录，`status`为`MISSING_IN_SYSTEM`。
    2.  **高优告警**: 通知财务和技术团队。
    3.  **人工调查**:
        * 财务人员需要根据PSP账单中的信息（如购买者邮箱、备注）来确定这笔资金的归属。
        * 联系对应的商户，确认是否有这笔交易。
    4.  **资金处理**:
        * **若能找到归属**: 通过后台工具**补单**，即手动创建`payment_order`记录和相应的账务分录，然后将这笔对账差异标记为“已解决”。
        * **若仍无法识别归属**: 这笔资金先作为待认领余额挂入“暂收应付款”，不进入商户可提现余额。后续处理按适用会计准则、合同和公司审批制度执行；系统不按固定月数自动确认收入，也不因为长期挂账就删除原始差异。

### 3.2. Case 2: 系统有，PSP无 (短款 - We are Owed Money)

* **描述**: 我们的系统里有一笔`SUCCEEDED`的订单，但在PSP的对账单（包括交易单和结算单）里都找不到。
* **可能原因**:
    * 我们错误地处理了PSP的回调，将一个失败的请求记为了成功。
    * PSP的结算周期问题，这笔交易可能在下一期的账单中。
* **处理流程**:
    1.  **设置宽限期**: 区分“交易账单未见”和“结算账单未见”。前者可等待 1-2 个报表周期，后者需考虑结算周期、时区与批次延迟；不要立即冲正。
    2.  **主动查询**: 宽限期后仍无记录时，使用商户订单号和 `psp_transaction_id` 调用 PSP 查询接口，并保留查询时间、请求号与原始响应；不要只查一次就下结论。
    3.  **确认差异**: 多个独立证据均确认交易未发生或已失败，才标记 `MISSING_IN_PSP`，此时才是严重的内部状态错误。
        * 在`reconciliation_items`中标记为`MISSING_IN_PSP`。
        * **严重告警**: 通知开发团队和财务团队，这通常意味着系统存在Bug。
    4.  **账务冲正**:
        * 运营或财务人员需要执行一个**内部冲正**操作。
        * 在账务核心中，做一笔与原始入账分录完全相反的会计分录，以轧平账目。
        * **状态与审计修正**: 增加只追加的 `payment_adjustments` 记录或等价的更正表，记录原状态、证据、原因、审批、关联冲正账务交易；对原订单采用受控状态机命令并保留前后镜像，不直接覆盖历史事件。原始支付、账务交易和回调证据应保留，符合审计追踪要求。

### 3.3. Case 3: 金额/货币不匹配

* **描述**: 系统和PSP都有记录，但金额或货币不一致。
* **可能原因**:
    * **手续费**: 交易层面对账使用交易金额，结算层面对账使用净额；手续费应单列费用分录，不应混成“支付金额少了”的差异。
    * **退款**: 发生了部分退款。
    * **货币换算**: 涉及跨境支付时，汇率差或换汇手续费导致金额不一致。
* **处理流程**:
    1.  **记录差异**: 先指明差异所在层面（交易金额、退款累计、结算净额或银行到账），在`reconciliation_items`中记录币种、双方金额和差额。不同币种先换汇到同一报表币种，保留原币种、汇率来源与日期，不直接把两个数字相减。
    2.  **自动化规则匹配**:
        * 系统可以预置带生效日期的费率规则。用定点小数/最小货币单位计算费用，若差额精确等于规则结果，才自动归因于“手续费”并关闭该项差异；四舍五入尾差要有明确规则和阈值。
        * 同样，如果差额与系统中的退款记录匹配，也可以自动核销。
    3.  **人工审核**: 对于无法被规则自动解释的差额，推送到人工审核队列。
    4.  **账务调整**: 财务人员审核后，通过新的调整单计入正确科目，如“银行手续费”“汇兑损益”等；调整单、账务分录与对账差异状态在同一受控流程中关联，重复审核不会重复入账。

---

## 4. 资金一致性深化：幂等、回调、账本与结算

### 4.1 三种“键”各自解决什么问题

| 键 | 生成方 | 作用域 | 防的是什么 |
| :--- | :--- | :--- | :--- |
| `Idempotency-Key` | 商户/调用方 | 商户 + 操作 + 键 | 同一创建请求被网络重试或重复点击 |
| 商户订单号 `merchant_order_id` | 平台 | 一个商户账户内唯一 | 把支付、查询、回调、对账关联到同一业务单 |
| PSP 幂等键 / 商户参考号 | 支付平台映射后传给 PSP | PSP 商户账户内唯一 | 平台重试或进程重启导致 PSP 重复受理 |

三者不能混为一个随机字符串。API 幂等键验证“我有没有处理过这个请求”；商户订单号是业务身份；PSP 幂等键是对外承诺。退款、付款也要分别有独立单据号和幂等键，不能复用原支付的键。对码方幂等键要在第一次调用前落库，后续无论由哪个实例执行都读取同一个值；更换请求参数意味着新业务，须新建订单和新键。

以 **Stripe** 为例，官方文档说明 API v1 的幂等键在至少 24 小时后会被移除，之后复用同键会被当作新请求；同键不同参数会报幂等错误。429 限流发生在幂等层之前，重复收到 429 时不能假定已缓存了首次结果。**Adyen** 的重复 webhook 可能具有相同的 `eventCode` 和 `pspReference`，但 `eventDate` 等字段可能不同，官方建议始终采用最新事件的详情。平台适配层应封装这些差异，不能把某一家规则写成行业通例。

### 4.2 回调处理：先落证据，再动账

推荐的接收链路：

1. 在网关/WAF 限制来源、请求体和速率，保留原始路径与时间戳，不对公网提供后台写接口。
2. 读取原始字节，用 PSP 当前有效密钥按官方算法验证 HMAC/签名、时间戳和容忍窗口；比较使用常量时间实现，密钥支持双版本轮换。验签通过前不执行业务。
3. 以“供应商 + PSP 交易号/事件码 + 业务动作”或供应商事件 ID 作为持久化去重键，把原始载荷、摘要、验签结果和接收时间写入 Inbox。通知本身只作触发信号，真正状态以查询确认或已验真的终态事件为准。
4. 尽快返回 2xx。Adyen 官方要求在 10 秒内响应并把事件放入队列，再处理业务；Stripe 也建议先快速返回 2xx，再执行耗时会计更新。超时会被重试，重试是常态。
5. 异步 worker 消费 Inbox；核对币种、金额、商户账户和内部订单，通过状态机 CAS 推进；同一事务写业务事件/账务 Outbox。重复事件返回既有的处理结果，不改账。
6. 无匹配订单、金额不同、已退款后收到扣款成功、乱序旧事件进入隔离表并告警，不自动建单、不直接入账。

事件去重和状态推进是两个层面：同一事件重投不应重复产生副作用；不同事件（例如先成功后被拒付）则应各自保留。用事件时间与版本拒绝旧状态覆盖新状态，若 PSP 只提供事件时间且时钟精度有限，可查询当前状态作为最终依据。验签失败、解析失败、内部规则失败要分别计数，便于区分网络重试与配置错误。

### 4.3 账本、余额与结算：内部记录必须能重算

**金额表示**：网络与 API 统一用最小货币单位的整数（如 USD 分、JPY 元），同时携带币种和指数；数据库若使用 `NUMERIC(19,4)`，写入前要按 ISO 4217 币种小数位校验，不能把 12.345 美元当成合法金额。汇率、手续费、舍入规则按币种和合同固定版本，禁止用二进制浮点计算资金。

**余额来源**：`ledger_entries` 是事实，`ledger_accounts.balance` 是物化结果。余额只能在写入分录的同一数据库事务内由差额更新，并可用重放全部分录验证。对外展示的“可提现余额”应与账面余额分开：

`可提现余额 = 已结算且无保留的商户应付款 - 已占用提现 - 退款/拒付准备 - 风控冻结`

一笔收单成功不等于资金已结算。典型分录如下（以 USD 分为最小单位）：

| 事件 | 借方 | 贷方 | 说明 |
| :--- | :--- | :--- | :--- |
| 收单成功 100，费 3 | PSP 应收 100 | 商户应付款 97；平台手续费收入 3 | 仅当支付确有成功证据后记 |
| 结算到银行 97 | 银行现金 97 | PSP 应收 97 | 以结算报告和银行流水为准 |
| 退款 20，费用不退且从 PSP 待结算净额中扣减 | 商户应付款 20 | PSP 应收/待结算 20 | 新交易，不删除原收单分录；形成对 PSP 的负应收/待结算余额 |
| 拒付/争议冻结 100 | 商户应付款 100 | 争议准备负债 100 | 争议结案后按结果转回或核销 |

每一行必须满足同一币种借贷相等；退款、手续费返还、网络费、汇兑差异分别成行，不把不同币种直接相加。账务交易用业务幂等键（如 `capture:<payment_id>`）唯一约束；更正用反向分录或调整交易，原分录保持不可变。支付订单状态更新、待记账任务写入、业务 Outbox 插入必须处于同一本地事务；Ledger 消费任务时再以 Inbox 去重和记账幂等键提交，使“订单成功但账未记”“消息重复导致记两次”都可被对账发现和修复。

### 4.4 状态推进矩阵

| 当前状态 | 事件/证据 | 下一状态 | 约束 |
| :--- | :--- | :--- | :--- |
| `CREATED` | 本地任务已持久化 | `PROCESSING` | 同事务写订单、任务、Outbox |
| `PROCESSING` | 权威证据为成功 | `SUCCEEDED` | 核对金额、币种、商户、PSP 交易号 |
| `PROCESSING` | PSP 明确终局拒绝且未扣款 | `FAILED` | 记录拒绝码与证据；超时不走此分支 |
| `PROCESSING` | 超时、结果未知、金额待核 | `REVIEW_REQUIRED` | 停自动终态，安排主动查询 |
| `REVIEW_REQUIRED` | 查询/回调证明成功 | `SUCCEEDED` | 审计留痕，检查下游副作用后补记账 |
| `REVIEW_REQUIRED` | 查询/对账证明未扣款 | `FAILED` 或关闭 | 需可复核的“未成功”证据 |
| `SUCCEEDED` | 部分/全额退款成功 | 支付单仍成功；退款单记录 | 用 `refunded_amount` 视图/字段汇总，不把原成功改为失败 |
| `SUCCEEDED` | 拒付/争议 | 争议单独立状态 | 先冻结相应余额，不直接改成 `FAILED` |

“支付成功”之后仍可能有退款、拒付、调单和结算差异，所以支付单终态不等于交易生命周期结束。业务侧看到成功后再发货，仍需对后续退款/拒付做库存和应收处理。

### 4.5 对账、清算与差异闭环

对账任务按 `psp_id + statement_date + report_type + file_hash` 建幂等批次；原始文件归档并记录摘要，解析出的每一行有来源行号，规范化为最小单位整数。匹配优先级：PSP 交易号（严唯一）→ 商户订单号/PSP 参考号 → 金额+币种+日期窗口候选，最后一种只能形成候选，不能自动核销。匹配结果不可变，重跑生成新版本并保留旧版本，避免把已人工处理的差异覆盖掉。

每日至少核对：内部支付成功集合与 PSP 交易集合；内部退款累计与 PSP 退款集合；PSP 结算净额与银行入账；账本各币种借贷合计与余额；商户可提现余额与账本负债。每类差异记录金额、币种、账龄、责任方和处置状态，长账龄自动升级。自动调整只允许精确命中规则、权限受控且可回放的场景；其余四眼复核。清算入账同样以银行实际到账和结算单为依据，不凭“预计明天到账”先行确认现金。

## 5. 安全、可观测性与上线验收

### 5.1 数据与访问安全

- PCI DSS 当前有效版本为 **v4.0.1（2024 年发布）**。若使用 PSP 托管收银台、字段或网络令牌化，可缩小持卡人数据环境范围，但仍需完成适用范围分析、配置管理和证据留存，不能写成“完全不存卡号即自动合规”。
- 服务器不落卡号、CVV、磁道数据和有效期明文；若业务确需保存 PAN 片段，先按 PCI 适用范围处理。日志、Trace、错误上报、队列死信中的 payload 均要脱敏；访问令牌、client_secret、PSP API 密钥只从密钥管理服务读取并定期轮换。
- 控制台/API 分权：发起付款、创建退款、修改费率、核销对账差异、导出商户资料分别授权，关键操作双人审批并记录不可抵赖审计日志；回调入口与后台 API 使用不同域名/证书/网络策略。
- 出站调用固定 PSP 证书校验与 TLS 主机名，入站不使用“IP 白名单即认证”；结合 HMAC、时间戳、nonce/事件去重与限流。不要通过邮件或工单传递生产密钥。

### 5.2 必须能观测到的异常

| 指标/日志 | 目的 |
| :--- | :--- |
| 按 PSP、支付方式、币种的授权/受理/成功/拒付率 | 区分通道故障与业务拒绝 |
| 结果不明的订单数、最老账龄、查询成功率 | 防止超时被误记为失败或长期悬挂 |
| 重复回调率、验签失败数、乱序/隔离事件数 | 发现密钥、配置、重放或适配层问题 |
| Outbox 堆积、Inbox 重试、账务记账失败数 | 发现“状态已推进但账未记” |
| 对账差异按类型/币种/账龄、超期未处理数 | 资金运营闭环 |
| 账本借贷合计差（应为 0）、余额重算差、退款累计超额数 | 资金一致性红线 |

Trace 只记录内部订单号、PSP 请求号、幂等键摘要和状态迁移，不记录完整卡数据或签名密钥。告警要带跳转链接、影响金额/币种、不过度刷屏；对账差异和账本不平衡应有“谁处理、何时解决”的状态。

### 5.3 验收清单（外部 PSP 需在测试环境复验）

1. 并发发送 20 个相同幂等键、相同请求体的创建请求：只产生一张支付单、一次 PSP 调用；其余得到同一结果或可查询的 `IN_PROGRESS`。
2. 同键改金额、币种、收款方或操作：返回冲突，不返回旧成功结果。
3. 在本地事务提交后、PSP 调用前终止进程：重启后复用同键完成任务，不生成第二张支付单。
4. 模拟 PSP 已受理但响应超时：订单不进入 `FAILED`；主动查询或回调能收敛到成功，且没有重复扣款。
5. 重放成功/失败回调、乱序发送旧状态、篡改载荷或签名：重复事件不重复入账，旧事件不覆盖新状态，验签失败不入业务。
6. 对同一笔退款重复请求：退款单号和幂等键唯一，累计退款不超过已成功收款；部分退款与全额退款分别核对。
7. 从 `ledger_entries` 重放全部余额：与余额表一致；每个币种、每笔交易的借贷合计相等；重复记账被幂等键拦截。
8. 注入 PSP 多记、少记、重复结算、金额/币种差异、银行延迟：对账能生成可追踪差异，调整单不会重复入账，超期差异有升级路径。
9. 轮换 PSP/回调密钥、切换通道和演练 PSP 长时间不可用：旧会话/旧密钥按灰度下线，重试遵守退避，未知结果通过查询收敛。
10. 检查日志与监控仪表盘无 PAN、CVV、密钥和完整签名；关键操作有审计记录和权限校验。

本文的 Go 与 SQL 片段是设计示例，**未连接真实 PSP 或 Kafka 运行**。其中对外 API 调用为占位实现；上线前应在沙箱账户验证 PSP 的具体幂等窗口、错误码、签名算法、重复通知规则与结算报表格式，并用故障注入测试证明状态机和账务约束成立。

## 参考资料

- [PCI Security Standards Council：PCI DSS](https://www.pcisecuritystandards.org/standards/pci-dss/)
- [Stripe：Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Stripe：Receive Stripe events in your webhook endpoint](https://docs.stripe.com/webhooks)
- [Adyen：Handle webhook events（含重复事件、验签与 10 秒响应建议）](https://docs.adyen.com/development-resources/webhooks/handle-webhook-events)
- [Adyen：Verify HMAC signatures](https://docs.adyen.com/development-resources/webhooks/secure-webhooks/verify-hmac-signatures)
- [PostgreSQL：Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)

相关阅读：[kafka事务机制探讨和使用](/posts/tech/practice/backend/kafka-transaction/)
