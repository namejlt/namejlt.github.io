---
title: "评论系统设计"
date: 2025-08-26T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/实践/设计"]
tags: ["设计"]
---

## 评论系统设计

本文要设计一个评论系统，参考“大众点评”的实现。

> **审校提示（截至 2026-12 核对）**：原文的分层、读写分离和缓存思路仍然成立；但“提交数据库后在 goroutine 里发 MQ / 清缓存”、把审核状态当作单一布尔值、以及只按热度值做分页，都不足以支撑可恢复的一致性。下文的技术选型和实现细节，以文末“工程审校与补强”为准。

### **1. 核心挑战分析 (Core Challenges)**

设计一个“大众点评”级别的评论系统，我们面临的核心挑战与通用网站的评论系统有显著不同，主要体现在以下几个方面：

  * **海量数据 & 高并发读写：**

      * **写入 (Write):** 每天可能有数百万甚至上千万的新评论、点赞、回复产生。写操作必须高效、可靠，并保证数据一致性。
      * **读取 (Read):** 读取量远大于写入量（通常为10:1甚至100:1）。用户浏览商家、商品时，会高并发地拉取评论列表。读取性能是系统的生命线。
      * **读写模式不一：** 写入是事务性的，要求强一致性；读取是信息流式的，要求高性能和最终一致性，并且有复杂的多维度查询需求（如排序、筛选）。

  * **复杂查询需求 (Complex Queries):**

      * **多维度排序：** 按时间最新、按热度（点赞数、回复数）、按评价等级（好评/差评）等。
      * **多维度筛选：** 按是否有图、按评价标签（如“服务好”、“环境优雅”）、按用户等级等。
      * **个性化推荐：** 根据用户画像，展示好友的评论或“可能感兴趣”的评论。

  * **服务高可用与数据可靠性 (High Availability & Reliability):**

      * 评论是用户的核心资产，绝对不能丢失。
      * 作为核心服务，评论服务的任何抖动都会直接影响用户体验和交易转化率，必须保证99.99%以上的可用性。

  * **内容安全与反作弊 (Content Security & Anti-Spam):**

      * 需要有效识别和处理垃圾广告、恶意评价、虚假评论（刷单）等。这是一个持续对抗的过程。

  * **低延迟要求 (Low Latency):**

      * 用户打开页面，评论列表必须在毫秒级加载完成，否则会严重影响用户体验。

### **2. 总体架构设计 (High-Level Architecture)**

基于以上挑战，我们将采用**微服务架构**、**读写分离**、**数据异构**的核心思想来构建系统。

  * **API Gateway (API 网关):**
      * **职责：** 统一入口，负责认证、鉴权、路由、限流、熔断、日志等通用功能。客户端（App/Web）的所有请求都先经过网关。
  * **Comment Service (评论核心服务):**
      * **职责：** 系统的核心，处理所有评论的**写操作**（发布、删除、修改）和部分**读操作**（如获取单条评论详情）。它是数据一致性的唯一保障者。
      * **特点：** 无状态服务，可水平扩展。
  * **Comment Feed/Search Service (评论查询/搜索服务):**
      * **职责：** 处理所有复杂的**读操作**，如获取评论列表、排序、筛选。数据源来自搜索引擎，与核心服务解耦。
      * **特点：** 高性能、高可用，针对读优化。
  * **依赖的中间件 (Middleware):**
      * **数据库 (MySQL/PostgreSQL):** 存储评论的主数据，保证事务和数据一致性。采用分库分表策略来应对海量数据。
      * **搜索引擎 (Elasticsearch):** 用于评论的搜索、筛选和聚合。评论数据通过消息队列从主库同步到ES。这是解决复杂查询需求的关键。
      * **分布式缓存 (Redis):**
          * **结果缓存：** 缓存热点商家的第一页评论，大幅降低DB和ES的压力。
          * **计数器缓存：** 缓存评论的点赞数、回复数等，避免频繁写DB。
          * **分布式锁：** 用于处理并发场景。
      * **消息队列 (Kafka/Pulsar):**
          * **系统解耦：** 评论核心服务完成写操作后，将数据变更消息发送到MQ，由下游消费者（如ES同步、内容审核、消息推送等）异步处理。
          * **削峰填谷：** 应对突发的写入高峰。
  * **后台异步任务 (Backend Async Tasks):**
      * **数据同步 (Data Sync):** 消费MQ消息，将MySQL中的评论数据同步到Elasticsearch。
      * **内容审核 (Content Moderation):** 调用第三方或自研的AI审核服务，对评论进行黄、赌、毒、广告等内容的机审和人审。
      * **统计与计算 (Stats & Calculation):** 异步计算评论的热度分、商家的总评分等。

### **3. 模块详细设计 (Detailed Module Design)**

##### **3.1 API 设计 (RESTful API)**

```
// 发布新评论
POST /v1/comments
Body: {
  "user_id": 123,
  "subject_id": "shop_456", // 评论对象ID，如商铺、商品
  "subject_type": "shop",    // 评论对象类型
  "content": "这家店味道真不错！",
  "rating": 5,               // 评分
  "images": ["url1", "url2"],
  "parent_id": 0             // 0表示主评论，非0表示回复
}

// 查询评论列表
GET /v1/subjects/{subject_id}/comments
Query Params:
  ?page=1
  &size=10
  &sort_by=hotness // hotness, time_desc, time_asc
  &filter=has_image // has_image, high_rating

// 删除评论（逻辑删除）
DELETE /v1/comments/{comment_id}

// 点赞评论
POST /v1/comments/{comment_id}/like
```

##### **3.2 数据模型设计 (Data Model)**

**MySQL 主表 (存储核心数据)**

采用**分库分表**策略，例如按 `subject_id` 的哈希值进行分片，将同一个商家的评论落到同一个库表中，便于后续查询。

`comments` 表 (`t_comment_0000` to `t_comment_1023`):

```sql
CREATE TABLE `t_comment_xxxx` (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '评论ID',
  `comment_id` BIGINT UNSIGNED NOT NULL COMMENT '全局唯一评论ID (由雪花算法生成)',
  `subject_id` VARCHAR(128) NOT NULL COMMENT '评论对象ID',
  `subject_type` TINYINT NOT NULL COMMENT '对象类型 1:商铺 2:商品',
  `user_id` BIGINT UNSIGNED NOT NULL COMMENT '用户ID',
  `parent_id` BIGINT UNSIGNED NOT NULL DEFAULT 0 COMMENT '父评论ID，用于回复',
  `content` TEXT COMMENT '评论内容',
  `rating` TINYINT UNSIGNED NOT NULL DEFAULT 0 COMMENT '评分 (1-5)',
  `images` JSON COMMENT '图片列表',
  `videos` JSON COMMENT '视频列表',
  `tags` VARCHAR(255) COMMENT '标签',
  `status` TINYINT NOT NULL DEFAULT 0 COMMENT '状态 0:待审核 1:审核通过 2:用户删除 3:审核驳回',
  `like_count` INT UNSIGNED NOT NULL DEFAULT 0 COMMENT '点赞数',
  `reply_count` INT UNSIGNED NOT NULL DEFAULT 0 COMMENT '回复数',
  `create_time` DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  `update_time` DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_comment_id` (`comment_id`),
  KEY `idx_subject_user` (`subject_id`, `user_id`),
  KEY `idx_create_time` (`create_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

  * **`comment_id`**: 全局唯一ID，使用Snowflake等算法生成，避免分库分表后主键冲突。
  * **`status`**: 审核状态，新评论默认为“待审核”，通过异步任务更新状态。

**Elasticsearch 文档 (用于搜索和读取)**

ES文档是一个宽表（denormalized），包含所有用于查询和展示的字段，避免查询时的多表JOIN。

```json
{
  "comment_id": 1234567890123456,
  "subject_id": "shop_456",
  "subject_type": 1,
  "user_id": 123,
  "user_info": { // 用户信息冗余
    "nickname": "架构师小明",
    "avatar": "url_to_avatar",
    "level": 5
  },
  "parent_id": 0,
  "content": "这家店味道真不错！",
  "rating": 5,
  "images": ["url1", "url2"],
  "tags": ["服务好", "环境优雅"],
  "status": 1, // 只同步审核通过的评论
  "like_count": 102,
  "reply_count": 5,
  "hotness_score": 98.7, // 热度分，通过异步计算得出
  "create_time": "2025-08-26T10:00:00Z"
}
```

##### **3.3 核心流程时序图 (Sequence Diagram)**

**发布评论 (写流程)**

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Gateway as API网关
    participant CommentSvc as 评论核心服务
    participant MySQL as 主数据库
    participant Kafka as 消息队列
    participant Redis as 缓存

    Client->>Gateway: POST /v1/comments (携带评论数据)
    Gateway->>CommentSvc: RPC 调用 CreateComment
    CommentSvc->>CommentSvc: 1. 参数校验 & 内容预审核
    CommentSvc->>MySQL: 2. BEGIN TRANSACTION
    CommentSvc->>MySQL: 3. INSERT INTO t_comment (status=0 待审核)
    CommentSvc->>MySQL: 4. COMMIT
    MySQL-->>CommentSvc: 写入成功
    CommentSvc->>Kafka: 5. 发送消息 (topic: comment_created)
    Kafka-->>CommentSvc: 发送成功
    CommentSvc->>Redis: 6. 清除缓存 (e.g., 该商家的第一页评论缓存)
    CommentSvc-->>Gateway: 返回成功，评论提交成功
    Gateway-->>Client: HTTP 201 Created

    Note right of Kafka: 后续异步消费者处理：\n- 数据同步到ES\n- 内容安全审核\n- 更新统计数据
```

**查询评论列表 (读流程)**

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Gateway as API网关
    participant SearchSvc as 评论查询服务
    participant Redis as 缓存
    participant Elasticsearch as 搜索引擎

    Client->>Gateway: GET /v1/subjects/shop_456/comments?sort_by=hotness
    Gateway->>SearchSvc: RPC 调用 QueryComments
    SearchSvc->>Redis: 1. 尝试读取缓存 (Key: "comments:shop_456:hot:1")
    alt 缓存命中 (Cache Hit)
        Redis-->>SearchSvc: 返回缓存的评论列表
        SearchSvc-->>Gateway: 返回结果
        Gateway-->>Client: HTTP 200 OK
    else 缓存未命中 (Cache Miss)
        SearchSvc->>Elasticsearch: 2. 查询ES (按 hotness_score 排序)
        Elasticsearch-->>SearchSvc: 返回评论列表
        SearchSvc->>Redis: 3. 将结果写入缓存 (设置TTL)
        SearchSvc-->>Gateway: 返回结果
        Gateway-->>Client: HTTP 200 OK
    end
```

### **4. 核心逻辑 Go 源码实现**

以下是评论核心服务 `Comment Service` 中“发布评论”的核心逻辑伪代码，展示了其设计思路和分层。

**目录结构 (简化)**

```
/comment_service
  /cmd
    main.go
  /internal
    /handler    // HTTP/RPC 处理器
      comment_handler.go
    /service    // 业务逻辑层
      comment_service.go
    /repository // 数据访问层
      comment_repo.go
      mq_producer.go
      cache_repo.go
    /model      // 数据模型
      comment.go
  /pkg
    /snowflake  // 雪花算法
```

**`internal/model/comment.go`**

```go
package model

import "time"

type Comment struct {
	ID          int64     `json:"id" db:"id"`
	CommentID   int64     `json:"comment_id" db:"comment_id"`
	SubjectID   string    `json:"subject_id" db:"subject_id"`
	SubjectType int8      `json:"subject_type" db:"subject_type"`
	UserID      int64     `json:"user_id" db:"user_id"`
	ParentID    int64     `json:"parent_id" db:"parent_id"`
	Content     string    `json:"content" db:"content"`
	Rating      int8      `json:"rating" db:"rating"`
	Images      []string  `json:"images" db:"images"` // 在DB中可以用JSON类型
	Status      int8      `json:"status" db:"status"`
	CreateTime  time.Time `json:"create_time" db:"create_time"`
	UpdateTime  time.Time `json:"update_time" db:"update_time"`
}

type CreateCommentRequest struct {
	SubjectID   string   `json:"subject_id" binding:"required"`
	SubjectType int8     `json:"subject_type" binding:"required"`
	UserID      int64    `json:"user_id" binding:"required"`
	ParentID    int64    `json:"parent_id"`
	Content     string   `json:"content" binding:"required"`
	Rating      int8     `json:"rating" binding:"gte=0,lte=5"`
	Images      []string `json:"images"`
}

// Kafka消息结构
type CommentMessage struct {
	Type      string   `json:"type"` // "create", "delete"
	Comment   *Comment `json:"comment"`
}
```

**`internal/service/comment_service.go`** (核心业务逻辑)

```go
package service

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"comment_service/internal/model"
	"comment_service/internal/repository"
	"comment_service/pkg/snowflake"
)

// 定义依赖接口，方便单元测试和解耦
type CommentRepo interface {
	Create(ctx context.Context, comment *model.Comment) error
}

type MessageQueueProducer interface {
	Publish(ctx context.Context, topic string, key string, payload []byte) error
}

type CacheRepo interface {
	ClearSubjectCommentCache(ctx context.Context, subjectID string) error
}

type CommentService struct {
	repo     CommentRepo
	producer MessageQueueProducer
	cache    CacheRepo
}

func NewCommentService(repo CommentRepo, producer MessageQueueProducer, cache CacheRepo) *CommentService {
	return &CommentService{
		repo:     repo,
		producer: producer,
		cache:    cache,
	}
}

// CreateComment 是核心的创建评论方法
func (s *CommentService) CreateComment(ctx context.Context, req *model.CreateCommentRequest) (*model.Comment, error) {
	// 1. 内容风控预检查 (可以调用一个简单的同步检查，如关键词过滤)
	if isSpam(req.Content) {
		return nil, fmt.Errorf("content contains sensitive words")
	}

	// 2. 构建Comment对象
	comment := &model.Comment{
		CommentID:   snowflake.GenID(), // 使用雪花算法生成唯一ID
		SubjectID:   req.SubjectID,
		SubjectType: req.SubjectType,
		UserID:      req.UserID,
		ParentID:    req.ParentID,
		Content:     req.Content,
		Rating:      req.Rating,
		Images:      req.Images,
		Status:      0, // 初始状态为“待审核”
		CreateTime:  time.Now(),
		UpdateTime:  time.Now(),
	}

	// 3. 写入主数据库 (Repository层会处理分库分表逻辑)
	// 这里包含了一个事务
	if err := s.repo.Create(ctx, comment); err != nil {
		// Log error
		return nil, fmt.Errorf("failed to save comment to db: %w", err)
	}

	// 4. 发送异步消息到Kafka，用于数据同步和后续处理
	// 这一步是非阻塞的，即使失败也不应影响主流程的成功返回
	// 但需要做好监控和重试
	go func() {
		msg := model.CommentMessage{
			Type:    "create",
			Comment: comment,
		}
		payload, _ := json.Marshal(msg)
        // 使用带超时的context
		publishCtx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
		defer cancel()

		err := s.producer.Publish(publishCtx, "comment_events", comment.SubjectID, payload)
		if err != nil {
			// 记录日志，并告警
			fmt.Printf("Error: failed to publish message to kafka: %v\n", err)
		}
	}()

	// 5. 清除相关缓存 (Cache-Aside Pattern中的写操作)
	// 清除该商家下的评论列表缓存，保证下次读取时能获取最新数据
	go func() {
		// 同样使用独立的context
		cacheCtx, cancel := context.WithTimeout(context.Background(), 1*time.Second)
		defer cancel()
		if err := s.cache.ClearSubjectCommentCache(cacheCtx, comment.SubjectID); err != nil {
			// 记录日志
			fmt.Printf("Warning: failed to clear cache for subject %s: %v\n", comment.SubjectID, err)
		}
	}()

	return comment, nil
}

func isSpam(content string) bool {
	// 简单的关键词检查逻辑
	// 复杂的应调用风控服务
	return false
}
```

### **5. 高可用与可扩展性设计 (HA & Scalability)**

  * **无状态服务：** 所有服务（Comment Service, Search Service）都是无状态的，可以部署多个实例，通过负载均衡（如Nginx, K8s Service）分发流量，轻松实现水平扩展。
  * **数据库扩展：**
      * **读写分离：** 主库处理写，多个从库处理部分读请求（如后台管理系统的查询）。
      * **分库分表：** 使用如 `subject_id` HASH 的方式进行水平分片，将压力分散到多个物理库上。
  * **缓存策略：**
      * 热点数据缓存：对高频访问的商家第一页评论进行缓存，设置较短的过期时间（如1-5分钟）。
      * 缓存击穿/雪崩防护：使用分布式锁保证同一时间只有一个请求回源；设置随机过期时间。
  * **异步解耦：** 通过消息队列，核心服务与非核心任务（审核、同步）解耦。即使下游服务暂时不可用，核心的评论发布功能也不受影响。
  * **服务降级与熔断：** 当非核心依赖（如用户服务、风控服务）出现故障时，可以降级处理（如暂时不显示用户信息，或跳过预审核），保证核心功能可用。API网关层面配置熔断规则，避免雪崩效应。
  * **限流：** 在网关和Service层针对用户ID、IP地址、接口路径设置不同维度的限流策略，防止恶意攻击。

### **6. 总结 (Conclusion)**

此设计方案遵循了大型互联网公司的最佳实践，核心思想在于：

1.  **服务拆分 (Service Decomposition):** 将单一的评论功能拆分为职责明确的微服务，便于独立开发、部署和扩展。
2.  **读写分离 (CQRS - Command Query Responsibility Segregation):** 写操作由`Comment Service`处理，保证数据一致性；复杂的读操作由`Search Service`处理，追求极致性能。
3.  **数据异构 (Data Heterogeneity):** 针对不同场景使用最合适的存储方案。MySQL负责事务和主数据存储，Elasticsearch负责搜索和分析，Redis负责缓存和加速。
4.  **最终一致性 (Eventual Consistency):** 通过消息队列实现数据的异步同步，接受读写路径之间短暂的数据不一致，以换取系统整体的高性能和高可用性。

这套架构不仅能满足大众点评级别的海量评论需求，而且具备良好的可扩展性和容错能力，可以作为构建任何大规模、高并发系统的通用范本。

## 工程审校与补强（截至 2026-12 核对）

原稿最有价值的部分是将**写主库、复杂读查询、异步审核/同步、热点缓存**分开。真正落地时，一致性边界要再明确一层：MySQL 中的评论聚合是事实来源，Elasticsearch 和 Redis 都是可重建的派生视图；派生视图可以延迟，但已经展示的内容必须可撤回，计数的重试不能多算。

### 1. 写路径：Outbox 代替“事务提交后异步发消息”

原稿第 4 节在 `repo.Create` 成功后启动 goroutine 发布 Kafka，并另起 goroutine 删除缓存。两个动作都可能丢失：进程在提交后崩溃，或 Kafka/Redis 短暂不可用，评论已经提交却没有同步或失效任务。数据库提交与 MQ 发布不是同一个原子操作，重试也不能靠内存 goroutine 保底。

推荐把“评论变更 + 待发布事件”放进同一个分片上的本地事务：

```sql
CREATE TABLE comment_outbox (
  event_id          BIGINT UNSIGNED NOT NULL,
  aggregate_id      BIGINT UNSIGNED NOT NULL,
  aggregate_version INT UNSIGNED NOT NULL,
  event_type        VARCHAR(32) NOT NULL, -- created / edited / hidden / deleted
  payload           JSON NOT NULL,
  created_at        DATETIME(3) NOT NULL,
  published_at      DATETIME(3) NULL,
  PRIMARY KEY (event_id),
  KEY idx_unpublished (published_at, created_at)
) ENGINE=InnoDB;
```

业务事务提交 `comment`、计数变更任务和 `comment_outbox`；独立 relay 按主键顺序拉取未发布行，至少一次投递到 Kafka，收到 Broker 确认后再回写 `published_at`。投递成功但回写失败会重复发布，这是允许的，因此消费者必须幂等。表膨胀时按时间归档已发布行；告警看未发布最老事件的年龄，而不是只看队列长度。Debezium 的 [Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) 支持从 outbox 表捕获变更，可用于替代自研 relay；也可以保留自研扫描器，但必须有行锁、租约或单分片串行化，避免多个 relay 重复抢占同一批次。

发布到 Kafka 的键使用 `subject_id`，只保证该主题分区内的追加顺序，不保证全局顺序；消费者仍按 `aggregate_version` 丢弃旧事件。审核任务和 ES 同步应各有消费者组，不能因为一个消费组已提交位点就推断另一个也成功了。

### 2. 审核状态机和可见性

单字段 `status` 无法同时表达“用户删除”“平台隐藏”“审核中”“审核驳回”“编辑后重审”。建议把**发布状态**与**审核任务状态**分开：

| 维度 | 状态示例 | 对公开读的影响 |
| --- | --- | --- |
| 发布状态 | `PENDING`、`PUBLISHED`、`DELETED` | 只有 `PUBLISHED` 进入公开列表 |
| 审核状态 | `QUEUED`、`APPROVING`、`APPROVED`、`REJECTED` | 编辑后回到 `QUEUED`，旧版立即不可见 |
| 平台动作 | `HIDDEN`、`SHADOWED`、`RESTORED` | 平台动作优先于用户的普通编辑 |

状态更新采用条件写：`UPDATE ... SET status=?, version=version+1 WHERE comment_id=? AND version=?`，影响行数为 0 时读取最新状态重试。机器审核结果必须带回 `comment_id + version`，旧版本的 `APPROVED` 不能覆盖用户刚提交的新版。图片、视频先经预签名 URL 直传对象存储，由存储回调确认对象已落地，再提交评论；服务端校验 MIME、大小、解码结果，剥离 EXIF 等元数据，异步做病毒和内容扫描。

默认建议“先审后发”：普通用户新评论返回 `202 Accepted` 和 `comment_id`，前端展示“审核中”；可信老用户可以在命中低风险规则后先发后审，但平台仍可秒级隐藏。审核服务故障时应进入积压队列或转人工，不能把“调用超时”解释为审核通过。用户编辑同样产生新版本并重新审核，历史版本保留在审计表，不把正文直接覆盖到不可追溯。

### 3. 幂等、防刷与计数

仅靠 `trade_token` 式的“先检查、后删除”会在进程崩溃时丢请求，也会在并发重试时把同一个 token 消费两次。创建接口应要求客户端生成高熵 `Idempotency-Key`，在评论所在的同一分片保存：

```sql
CREATE TABLE comment_idempotency (
  user_id      BIGINT UNSIGNED NOT NULL,
  idem_key     VARCHAR(64) NOT NULL,
  request_hash BINARY(32) NOT NULL,
  comment_id   BIGINT UNSIGNED NULL,
  state        TINYINT NOT NULL, -- 0 处理中，1 已完成
  created_at   DATETIME(3) NOT NULL,
  PRIMARY KEY (user_id, idem_key),
  UNIQUE KEY uk_comment_id (comment_id)
) ENGINE=InnoDB;
```

同一 `Idempotency-Key`、同一请求摘要的并发请求只能有一个插入成功，其余等待或返回同一 `comment_id`；同 key 但请求摘要不同返回 `409 Conflict`。接口返回的不是“消费了 token”，而是“这笔业务已经产生了哪个结果”。响应丢失后的重试能拿回同一个评论，不会生成第二条。

防刷至少分四层，不能只靠一个按 IP 的 Redis 计数器：

1. **身份和权限**：`user_id` 从登录态获取，不能信任请求体；校验用户是否被禁言、是否已购买/到店（若业务要求）、是否能回复该评论。
2. **频率和成本**：网关按账号、设备、IP 前缀做令牌桶；服务层按 `user_id + subject_id` 控制短时重复，按用户风险等级决定验证码、人工审核或直接拒绝。NAT 后很多用户共享出口 IP，IP 限额只能作为粗粒度保护。
3. **内容与关系**：正文规范化和摘要去重（例如 10 分钟内同用户同对象同文本只保留一条）、链接/联系方式数量、图片感知哈希、新账号信誉、商家关联关系和团伙图。垃圾内容对抗规则需要版本化、回放和误伤申诉，不能把单一关键词表当最终判决。
4. **写入保护**：对热点商家使用每对象队列和公平调度，避免一个商家刷满全部 worker；对突发洪水返回 `429` 和 `Retry-After`；把审核重试与用户发布限流分开，避免审核积压重试继续放大流量。

点赞是关系数据，不是可以随意 `INCR` 的缓存数字。建立 `(comment_id, user_id)` 唯一记录，在一个本地事务中插入/删除关系并更新计数，再经 outbox 同步 ES/Redis。重复消息只重放唯一键，不重复加一；展示层可缓存近似值，但后台校正必须能从关系表重算。回复数同理，删除回复时按有效子回复数重算或幂等扣减，禁止在“请求成功但响应超时”时直接扣两次。

### 4. 排序、游标与 Elasticsearch 可见性

`sort_by=hotness` 时只按 `hotness_score` 排序，同分记录顺序不稳定，翻页会漏/重。热度应使用可解释、可重算的公式，例如 `score = w1*log1p(like_count) + w2*log1p(reply_count) + w3*rating_component - w4*age_hours`，权重和反作弊参数随索引版本发布。先按时间窗口召回，再按分数排序；不要把实时全量重算塞进用户请求。

分页使用键集游标而不是深 `offset`：时间排序以 `(created_at, comment_id)` 为游标；Elasticsearch 中使用 [Point in Time 与 `search_after`](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-open-point-in-time) 固定一次查询视图，响应里返回下一页游标。点赞/审核状态变化导致排序变化时，允许刷新游标重新查，但要保证同一游标内不因重复/漏项而无法继续。Redis `/` 的集合缓存键要包含 `subject_type + subject_id + sort + filter + 索引版本 + 第一页游标`，原稿示例的 `comments:shop_456:hot:1` 漏掉了筛选和版本，筛选页会错误复用未筛选结果。

Elasticsearch 是近实时检索，不是每次写入后立即对搜索可见；按 ID 的实时 GET 与搜索可见性是两套语义。写同步至少要做到：

- 以 `comment_id` 作为 ES 文档 `_id`，在文档中保存 `version`、`visibility`、`updated_at`；消费 `edited/deleted/hidden` 事件时也更新文档或写入删除墓碑。不要只同步 `APPROVED` 后对后续删除不作处理。
- 用外部版本或先读后条件写，阻止 Kafka 重投和重分区使旧版本覆盖新版本；若使用 `version_type=external`，版本必须由业务单调生成，不能用处理时间。
- 创建成功后的“我的评论”从主库/本地乐观状态回显，不能假设立刻能在 ES 搜到；搜索索引落后时返回可用页面而不是空页。后台定时对账：SQL 已发布数量/版本与 ES 文档数/版本对比，按主键重建别名索引，再原子切别名。
- 删除/封禁走单独的撤回链路，不等待重建全量索引。审核驳回和平台隐藏事件优先于普通同步，并通过读侧拦截保证缓存里的旧正文不会继续展示。

### 5. 缓存、降级与参数边界

缓存采用 Cache-Aside 时，写路径的正确顺序是“先提交主库，再通过 outbox 失效缓存”，读路径未命中时回源、回填并设置 TTL。仍有经典竞态：读请求在提交前读到旧值，写请求删缓存后，读请求又把旧值回填。实践上用版本化值（缓存内容带 `version`，回填只允许不比现有版本旧）、短 TTL、删除后再延迟一次失效三者组合；对撤回类内容优先用读侧可见性判断兜底。Redis 官方对 [Cache-Aside 的失效与回填](https://redis.io/docs/latest/develop/use-cases/cache-aside/java-jedis/) 有实现示例，但版本条件是应用层必须补的部分。

建议的起点是：首页列表 TTL 30–120 秒并加 10% 随机抖动；低风险详情 5–30 分钟；评论详情可短于列表。负缓存只对确认不存在保留 30–60 秒，避免新建后立刻被旧负缓存挡住。热点 key 用一个进程内 `singleflight` 合并回源，跨实例再加分片锁或逻辑过期；逻辑过期要让请求返回旧值并异步刷新，不能所有请求一起等锁。Redis 故障时，读路径降级到主库的小页查询或直接返回已有静态片段；写路径继续保证主库提交，不让缓存故障反向拖垮主库。

限流参数必须压测后确定：给普通用户、可信用户、商家运营、匿名读分别配置 QPS/并发和突发桶；对 `subject_id` 增加每对象并发上限；把 429、审核排队时长、ES 积压和 outbox 最老事件年龄做成仪表盘。99.99% 是组合可用性目标，需按关键路径分别计算预算，不能因为“有 MQ”就宣称达到。缓存、ES、审核、MQ 任一不可用时，要有明确的降级文案和恢复流程。

### 6. 可操作验证清单

1. 对同一 `(user_id, Idempotency-Key)` 并发发起 20 个创建请求：只出现一条有效评论，其余请求拿到同一 `comment_id` 或明确的处理中状态；用不同正文复用同一 key 返回冲突。
2. 在事务提交后、relay 运行前杀掉进程：恢复后事件仍被发布；人为重复投递 10 次，ES 文档只有最终版本，计数不增加。
3. 评论版本 v1 审核通过后立刻编辑为 v2，再投递 v1 的审核回调：v2 仍为 `PENDING`，不会出现 v1 通过后覆盖公开。
4. 对一条已缓存评论执行平台隐藏，检查 API、列表页和搜索页都不再返回正文；再重建 Redis/ES，结论不变。
5. 对最热商家做 10 倍突发读：验证单飞回源、热点缓存和限流；对深页请求验证使用游标后无重复、无长期漏项。
6. 每天对账：已发布评论数、点赞关系数与缓存/ES 数值偏差在可解释范围内；outbox 未发布最老年龄、ES lag、审核队列 age、429 比例均设告警。

### 7. 参考资料

- [Debezium：Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- [Elasticsearch：Refresh 参数与近实时搜索](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/refresh-parameter)
- [Elasticsearch：Get a document by id（实时 GET 与搜索可见性的区别）](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-get)
- [Elasticsearch：Open Point in Time](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-open-point-in-time)
- [Redis：Cache-Aside 与失效回填示例](https://redis.io/docs/latest/develop/use-cases/cache-aside/java-jedis/)
- [PostgreSQL：事务隔离](https://www.postgresql.org/docs/current/transaction-iso.html)
