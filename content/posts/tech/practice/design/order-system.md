---
title: "订单系统设计"
date: 2025-09-06T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/实践/设计"]
tags: ["设计"]
---

## 订单系统设计

本文要设计一个订单系统，并提供一套完整、可扩展、高可用的架构方案。

> **审校提示（截至 2026-12 核对）**：原文的金额用整数“分”、交易快照、状态历史、幂等和 Saga 意识都是正确方向。但“Redis 预扣库存后发 RocketMQ 半消息，失败就归还库存”不能当作可靠的分布式事务；RocketMQ 事务消息只绑定生产者本地事务与消息，不负责跨库存、优惠券的原子提交。支付回调、超时关单、退款、分片查询也必须有独立的幂等和状态机边界，详见文末“工程审校与补强”。

-----

### **1. 概述 (Overview)**

#### **1.1. 设计目标**

订单系统是电商交易流程的核心，其稳定性、可扩展性和性能直接影响用户体验和公司营收。本次设计旨在构建一个具备以下特点的现代化订单系统：

  * **高并发与高性能**: 能够从容应对大促、秒杀等瞬时高流量场景，实现订单创建的低延迟。
  * **高可用与数据一致性**: 保证系统7x24小时稳定运行，即使在部分服务故障时，也能确保订单数据的最终一致性。
  * **高扩展性与可维护性**: 采用微服务架构，业务模块解耦，支持未来业务的快速迭代和横向扩展。
  * **业务精细化**: 支持复杂的订单业务场景，如订单拆分、多种促销优惠、售后服务等。

#### **1.2. 核心挑战 (Key Challenges)**

  * **“写”操作的并发冲突**: 订单创建涉及库存扣减，是典型的“狼多肉少”场景，如何在高并发下保证库存数据的准确性是核心难点。
  * **分布式事务**: 订单创建流程跨越多个服务（商品、库存、优惠券、支付、用户），如何保证这些操作的原子性是一个巨大挑战。
  * **订单状态机管理**: 订单生命周期长且状态复杂，如何清晰、准确、可靠地管理订单状态流转至关重要。
  * **海量数据存储与查询**: 随着业务增长，订单数据将达到百亿甚至千亿级别，如何设计存储方案以保证高效的写入和查询。

### **2. 整体架构 (Overall Architecture)**

我们将采用成熟的**微服务架构**，将订单系统拆分为多个独立的服务，通过轻量级的通信机制（如gRPC或RESTful API）协作。

#### **2.1. 核心服务**

  * **订单网关 (Order Gateway)**: 作为流量入口，负责鉴权、路由、协议转换、限流熔断等。
  * **订单编排服务 (Order Orchestration Service)**: **核心中的核心**，负责协调整个订单创建流程。它不执行具体业务，而是像一个总指挥，调用其他原子服务完成任务。
  * **订单核心服务 (Order Core Service)**: 负责订单数据的持久化（写库）、状态机管理、以及订单的查询。
  * **购物车服务 (Cart Service)**: 管理用户的购物车数据。
  * **商品服务 (Product Service)**: 提供商品信息查询。
  * **库存服务 (Inventory Service)**: 提供库存查询和扣减原子能力。
  * **营销/优惠服务 (Promotion Service)**: 计算订单包含的优惠，如优惠券、满减等。
  * **支付服务 (Payment Service)**: 与支付网关交互，处理支付请求和回调。
  * **履约服务 (Fulfillment Service)**: 负责订单支付成功后的后续流程，如WMS（仓储管理）、TMS（物流管理）对接。

#### **2.2. 基础设施**

  * **消息队列 (Message Queue - 如Kafka/RocketMQ)**: 用于服务间的异步通信和解耦，是应对高并发写入的关键组件。
  * **分布式缓存 (Distributed Cache - 如Redis)**: 用于缓存热点数据（商品信息、库存），加速读取，并用于实现分布式锁等。
  * **数据库 (Database - 如MySQL/PostgreSQL)**: 采用关系型数据库保证核心交易数据的强一致性。
  * **分布式任务调度 (Job Scheduler - 如XXL-Job)**: 用于处理定时任务，如超时未支付订单的关闭。

### **3. 核心业务流程设计 (Core Business Flows)**

#### **3.1. 订单创建流程 (Order Creation Flow)**

这是整个系统最复杂、并发最高的流程。我们将采用\*\*“读写分离 + 异步化”\*\*的设计思想。

**流程拆解:**

1.  **阶段一：交易验证 (前端 -\> 订单网关 -\> 订单编排服务)**

      * 用户在购物车或商品页点击“结算”，前端携带商品SKU、数量、收货地址等信息发起请求。
      * **订单编排服务**开始工作：
        1.  **前置校验**: 并发调用**用户服务**、**商品服务**、**库存服务**、**营销服务**，进行一系列的“只读”验证。
              * 用户身份、收货地址是否合法？
              * 商品是否存在、是否上架、价格是否变动？
              * **库存是否充足？（只读，不下锁）**
              * 优惠券是否可用？
        2.  **价格试算**: 根据商品价格、运费模板、优惠活动，计算出订单的总金额、优惠金额、实付金额等，生成一个**交易快照（Trade Snapshot）**。
      * **返回给前端**: 将包含金额明细和交易令牌（`trade_token`）的交易快照返回给前端，供用户确认。`trade_token`用于防止重复提交。

2.  **阶段二：订单提交 (前端 -\> 订单网关 -\> 订单编排服务)**

      * 用户点击“提交订单”，前端携带`trade_token`和用户选择的支付方式等信息发起最终请求。
      * **订单编排服务**执行写操作：
        1.  **令牌校验**: 验证`trade_token`的有效性，防止重复提交。成功后立即销毁令牌。
        2.  **库存预扣减 (核心)**: 调用**库存服务**，使用 **Redis + Lua脚本** 原子性地扣减库存。这是应对高并发的关键，内存操作远快于DB。
              * *如果Redis库存扣减失败，立即终止流程，向上游返回“库存不足”。*
              * *这里也可以进行优惠劵预占、会员权益预占等类似库存的预占操作，这里是下单高并发的瓶颈所在！！！*
        3.  **发送半消息 (RocketMQ)**: 将包含了完整订单信息的DTO（Data Transfer Object）作为一条**事务半消息**发送到MQ。
              * \*这一步是保证分布式事务的关键，采用阿里的\*\*事务消息（TCC/SAGA的简化落地）\**方案。*
        4.  **执行本地事务**: 在半消息发送成功后，**订单编排服务**调用**订单核心服务**，将订单数据写入数据库。此时订单状态为“待支付”(`PENDING_PAYMENT`)。
        5.  **提交/回滚半消息**:
              * 如果本地事务（订单写库）成功，则**Commit** MQ中的半消息，下游服务（如履约、数据分析等）可以消费。
              * 如果本地事务失败，则**Rollback** MQ中的半消息，并调用库存服务**归还Redis中的预扣库存**。

3.  **阶段三：异步处理**

      * 订单创建成功后，立即响应用户，引导用户去支付。
      * **消费者**监听`ORDER_CREATED`消息，执行后续非核心业务，如：
          * 通知购物车服务清空已购商品。
          * 为数据仓库（Data Warehouse）提供实时数据源。
          * 启动“超时未支付自动关单”的延迟任务。

#### **3.2. 订单状态机 (Order State Machine)**

订单状态的流转必须是严谨且可追溯的。

| 状态 (State)                 | 状态码 (Code) | 描述                                       | 可流转至的状态                               |
| ---------------------------- | ------------- | ------------------------------------------ | -------------------------------------------- |
| **待支付 (Pending Payment)** | 10            | 订单已创建，等待用户支付                   | `PAID`, `CANCELED`, `CLOSED`                 |
| **已支付 (Paid)** | 20            | 用户已完成支付，等待仓库发货               | `FULFILLING`, `REFUNDING`                      |
| **处理中 (Fulfilling)** | 30            | 仓库正在打包、拣货                         | `SHIPPED`, `REFUNDING`                         |
| **已发货 (Shipped)** | 40            | 包裹已出库，正在运输                       | `DELIVERED`, `REFUNDING`                       |
| **已送达 (Delivered)** | 50            | 用户已签收                                 | `COMPLETED`                                  |
| **已完成 (Completed)** | 60            | 交易完成（超过售后期或用户确认）           | (终态)                                       |
| **已取消 (Canceled)** | 90            | 用户在支付前主动取消或系统超时关闭         | (终态)                                       |
| **退款中 (Refunding)** | 100           | 用户发起退款申请，正在处理                 | `REFUNDED`, (回到原状态如`PAID`)               |
| **已退款 (Refunded)** | 110           | 退款已完成                                 | (终态)                                       |

### **4. 数据库设计 (Database Schema)**

我们将采用\*\*“分库分表”\*\*的策略来应对未来的数据增长。初期可以不分，但设计上必须支持。分片键（Sharding Key）通常选择`user_id`或`order_id`。

#### **4.1. 核心表结构 (Core Tables)**

**注意**: 所有金额字段都应使用`BIGINT`类型，单位为“分”，以避免浮点数精度问题。所有表都包含`created_at`和`updated_at`字段。

1.  **订单主表 (order\_master)**: 存储订单的宏观信息。

    ```sql
    CREATE TABLE `order_master` (
      `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键ID',
      `order_id` BIGINT UNSIGNED NOT NULL COMMENT '订单全局唯一ID',
      `user_id` BIGINT UNSIGNED NOT NULL COMMENT '用户ID',
      `order_status` TINYINT NOT NULL DEFAULT 10 COMMENT '订单状态',
      `total_amount` BIGINT NOT NULL COMMENT '订单总金额（分）',
      `discount_amount` BIGINT NOT NULL DEFAULT 0 COMMENT '优惠总金额（分）',
      `shipping_fee` BIGINT NOT NULL DEFAULT 0 COMMENT '运费（分）',
      `payable_amount` BIGINT NOT NULL COMMENT '应付金额（分）',
      `paid_amount` BIGINT NOT NULL DEFAULT 0 COMMENT '实付金额（分）',
      `payment_method` TINYINT COMMENT '支付方式',
      `paid_at` DATETIME COMMENT '支付时间',
      `completed_at` DATETIME COMMENT '订单完成时间',
      `cancel_reason` VARCHAR(255) COMMENT '取消原因',
      `memo` VARCHAR(500) COMMENT '用户备注',
      `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
      `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
      PRIMARY KEY (`id`),
      UNIQUE KEY `uk_order_id` (`order_id`),
      KEY `idx_user_id_status` (`user_id`, `order_status`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='订单主表';
    ```

2.  **订单明细表 (order\_item)**: 存储订单中的具体商品项。

    ```sql
    CREATE TABLE `order_item` (
      `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
      `order_id` BIGINT UNSIGNED NOT NULL COMMENT '订单ID',
      `sku_id` BIGINT UNSIGNED NOT NULL COMMENT '商品SKU ID',
      `spu_id` BIGINT UNSIGNED NOT NULL COMMENT '商品SPU ID',
      `product_name` VARCHAR(255) NOT NULL COMMENT '商品名称（快照）',
      `product_image` VARCHAR(512) COMMENT '商品图片（快照）',
      `quantity` INT UNSIGNED NOT NULL COMMENT '购买数量',
      `original_price` BIGINT NOT NULL COMMENT '商品原价（分）',
      `deal_price` BIGINT NOT NULL COMMENT '商品成交价（分）',
      `total_item_price` BIGINT NOT NULL COMMENT '该项商品总价（分）',
      `attributes` JSON COMMENT '商品销售属性（快照），如颜色、尺寸',
      `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
      `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
      PRIMARY KEY (`id`),
      KEY `idx_order_id` (`order_id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='订单明细表';
    ```

      * **设计思想**: `order_item`中的商品信息是**交易快照**，不能只存一个`sku_id`。因为商品信息（如名称、价格）可能会在后续发生变化，订单中的信息必须是下单那一刻的视图。

3.  **订单收货信息表 (order\_shipping\_info)**

    ```sql
    CREATE TABLE `order_shipping_info` (
      `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
      `order_id` BIGINT UNSIGNED NOT NULL COMMENT '订单ID',
      `receiver_name` VARCHAR(100) NOT NULL COMMENT '收货人姓名',
      `receiver_phone` VARCHAR(20) NOT NULL COMMENT '收货人电话',
      `province` VARCHAR(50) NOT NULL,
      `city` VARCHAR(50) NOT NULL,
      `district` VARCHAR(50) NOT NULL,
      `detailed_address` VARCHAR(255) NOT NULL COMMENT '详细地址',
      `shipping_method` TINYINT COMMENT '配送方式',
      `tracking_number` VARCHAR(100) COMMENT '物流单号',
      `shipping_company` VARCHAR(100) COMMENT '物流公司',
      `shipped_at` DATETIME COMMENT '发货时间',
      `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
      `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
      PRIMARY KEY (`id`),
      UNIQUE KEY `uk_order_id` (`order_id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='订单收货信息表';
    ```

4.  **订单状态历史表 (order\_state\_history)**: 记录每一次状态变更，用于追踪和审计。

    ```sql
    CREATE TABLE `order_state_history` (
      `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
      `order_id` BIGINT UNSIGNED NOT NULL COMMENT '订单ID',
      `previous_status` TINYINT COMMENT '前一状态',
      `current_status` TINYINT NOT NULL COMMENT '当前状态',
      `operator` VARCHAR(100) NOT NULL DEFAULT 'system' COMMENT '操作人',
      `remark` VARCHAR(500) COMMENT '备注',
      `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
      PRIMARY KEY (`id`),
      KEY `idx_order_id` (`order_id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='订单状态流转历史表';
    ```

#### **4.2. 订单拆分设计 (Order Splitting)**

对于平台型电商（如京东、天猫），一个订单可能包含多个商家的商品，需要拆分成多个子订单进行履约。

  * **引入`order_parent`和`order_sub`的概念。**
  * 用户支付是针对`order_parent`的。
  * 支付成功后，系统根据商家、仓库、商品类型等规则，将一个`order_parent`拆分成多个`order_sub`。
  * 后续的发货、退款等流程都在`order_sub`的维度上进行。

在这种设计下，`order_master`表可以演变为`order_sub`子订单表，并增加`parent_order_id`字段。再增加一个`order_parent`表来记录父订单的支付信息。

### **5. 核心代码实现 (Golang)**

下面是订单创建核心流程的伪代码和关键实现，使用`Gin`作为Web框架，`GORM`作为ORM。

#### **5.1. 项目结构 (Project Structure)**

```
/order-system
  /cmd
    /api
      main.go
  /internal
    /handler    // API层，处理HTTP请求
      order_handler.go
    /service    // 业务逻辑层
      order_service.go
    /repository // 数据访问层
      order_repo.go
      model.go    // GORM模型
    /dto        // 数据传输对象
      order_dto.go
  /pkg
    /util       // 工具类，如雪花算法生成ID
    /mq         // 消息队列封装
  /configs      // 配置文件
```

#### **5.2. 数据传输对象 (DTO)**

`internal/dto/order_dto.go`

```golang
package dto

// CreateOrderRequest 代表前端提交订单的请求体
type CreateOrderRequest struct {
	UserID         int64            `json:"user_id" binding:"required"`
	Items          []OrderItemDTO   `json:"items" binding:"required,min=1"`
	AddressID      int64            `json:"address_id" binding:"required"`
	PaymentMethod  int              `json:"payment_method"`
	Memo           string           `json:"memo"`
	TradeToken     string           `json:"trade_token" binding:"required"` // 防重令牌
}

// OrderItemDTO 代表订单中的一个商品项
type OrderItemDTO struct {
	SkuID    int64 `json:"sku_id" binding:"required"`
	Quantity int   `json:"quantity" binding:"required,gt=0"`
}

// CreateOrderResponse 是创建订单后的响应
type CreateOrderResponse struct {
	OrderID      string `json:"order_id"`
	PayableAmount int64  `json:"payable_amount"`
	// ... 其他支付所需信息
}
```

#### **5.3. 核心业务逻辑 (Service)**

`internal/service/order_service.go`

```golang
package service

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"gorm.io/gorm"
	"order-system/internal/dto"
	"order-system/internal/repository"
	"order-system/pkg/mq"
	"order-system/pkg/util"
)

type OrderService interface {
	CreateOrder(ctx context.Context, req *dto.CreateOrderRequest) (*dto.CreateOrderResponse, error)
}

type orderServiceImpl struct {
	repo         repository.OrderRepository
	// 依赖注入其他服务的客户端
	// productClient product.Client
	// inventoryClient inventory.Client
	// promotionClient promotion.Client
	mqProducer   mq.Producer
	idGenerator  util.IDGenerator // 雪花算法
}

func NewOrderService(repo repository.OrderRepository, producer mq.Producer) OrderService {
	return &orderServiceImpl{
		repo:         repo,
		mqProducer:   producer,
		idGenerator:  util.NewSnowflakeGenerator(),
	}
}

// CreateOrder 是订单创建的核心方法
func (s *orderServiceImpl) CreateOrder(ctx context.Context, req *dto.CreateOrderRequest) (*dto.CreateOrderResponse, error) {
	// 伪代码:
	// 1. 校验TradeToken，防重放攻击 (通常在Redis中检查和删除)
	// if !checkAndDelTradeToken(req.TradeToken) {
	//    return nil, errors.New("invalid trade token or duplicate submission")
	// }

	// 2. 编排: 并发调用其他服务进行数据获取和校验
	// address, err := userClient.GetAddress(ctx, req.AddressID)
	// itemsWithDetails, err := productClient.GetProductDetails(ctx, req.Items)
	// promotionResult, err := promotionClient.CalculatePromotions(ctx, itemsWithDetails)

	// 3. 计算最终价格
	// totalAmount, discountAmount, payableAmount := s.calculatePrice(itemsWithDetails, promotionResult)
	var payableAmount int64 = 10000 // 假设为100元

	// 4. 预扣减库存 (Redis) - 这是一个关键步骤，应该是原子操作
	// err := inventoryClient.PreDeductStock(ctx, req.Items)
	// if err != nil {
	//    return nil, err // 库存不足
	// }

	// === 分布式事务核心区域 ===
	orderID := s.idGenerator.Generate()
	orderModel := s.buildOrderModel(req, orderID, payableAmount)

	// 5. 将要写入数据库的订单数据作为消息体
	msgBody, _ := json.Marshal(orderModel)

	// 6. 使用事务消息来保证最终一致性
	err := s.mqProducer.SendMessageInTransaction(ctx, "ORDER_TOPIC", msgBody, func() error {
		// 这个函数是本地事务的执行单元
		// 7. 将订单数据写入数据库
		return s.repo.CreateOrderInTx(ctx, orderModel)
	})

	if err != nil {
		// 事务失败，需要进行补偿
		// inventoryClient.RevertPreDeductedStock(ctx, req.Items) // 归还预扣库存
		fmt.Printf("Create order failed, transaction rolled back. Error: %v\n", err)
		return nil, errors.New("failed to create order")
	}

	// 8. 成功，返回给前端支付所需信息
	return &dto.CreateOrderResponse{
		OrderID:       fmt.Sprintf("%d", orderID),
		PayableAmount: payableAmount,
	}, nil
}

func (s *orderServiceImpl) buildOrderModel(req *dto.CreateOrderRequest, orderID int64, payableAmount int64) *repository.OrderAllInOneModel {
	// ... 根据请求构建完整的订单模型，包括主表、明细表、地址表等
	// 返回一个聚合模型，方便在同一个DB事务中插入
	return &repository.OrderAllInOneModel{
		Master: &repository.OrderMaster{
			OrderID:       orderID,
			UserID:        req.UserID,
			OrderStatus:   10, // Pending Payment
			PayableAmount: payableAmount,
			// ...
		},
		Items: []*repository.OrderItem{
			// ...
		},
		Shipping: &repository.OrderShippingInfo{
			// ...
		},
	}
}
```

#### **5.4. 数据访问层 (Repository)**

`internal/repository/order_repo.go`

```golang
package repository

import (
	"context"
	"gorm.io/gorm"
)

type OrderRepository interface {
	CreateOrderInTx(ctx context.Context, orderData *OrderAllInOneModel) error
}

type orderRepositoryImpl struct {
	db *gorm.DB
}

func NewOrderRepository(db *gorm.DB) OrderRepository {
	return &orderRepositoryImpl{db: db}
}

// OrderAllInOneModel 是一个聚合模型，用于事务性写入
type OrderAllInOneModel struct {
	Master   *OrderMaster
	Items    []*OrderItem
	Shipping *OrderShippingInfo
	History  *OrderStateHistory
}

// CreateOrderInTx 在一个数据库事务中创建所有与订单相关的数据
func (r *orderRepositoryImpl) CreateOrderInTx(ctx context.Context, orderData *OrderAllInOneModel) error {
	return r.db.WithContext(ctx).Transaction(func(tx *gorm.DB) error {
		// 1. 插入主订单
		if err := tx.Create(orderData.Master).Error; err != nil {
			return err
		}

		// 2. 批量插入订单项
		for _, item := range orderData.Items {
			item.OrderID = orderData.Master.OrderID // 关联主订单ID
		}
		if err := tx.Create(&orderData.Items).Error; err != nil {
			return err
		}

		// 3. 插入配送信息
		orderData.Shipping.OrderID = orderData.Master.OrderID
		if err := tx.Create(orderData.Shipping).Error; err != nil {
			return err
		}

		// 4. 插入初始状态历史
		orderData.History = &OrderStateHistory{
			OrderID:       orderData.Master.OrderID,
			CurrentStatus: orderData.Master.OrderStatus,
			Operator:      "system",
			Remark:        "Order created",
		}
		if err := tx.Create(orderData.History).Error; err != nil {
			return err
		}

		// 如果所有操作都成功，事务会自动提交
		return nil
	}) // 如果任何步骤返回错误，事务会自动回滚
}
```

### **6. 总结 (Conclusion)**

这份设计文档提供了一个全面、健壮且可扩展的电商订单系统架构方案。其核心思想在于：

1.  **架构解耦**: 通过微服务划分业务边界，使得系统易于维护和扩展。
2.  **流量削峰**: 通过异步化和消息队列，将瞬时的高并发写请求平滑地分散到后端系统中处理，保证系统的稳定性。
3.  **数据一致性**: 采用成熟的分布式事务方案（如事务消息），确保在分布式环境下核心数据（订单、库存、支付）的最终一致性。
4.  **数据建模**: 采用交易快照和状态历史记录等设计，保证了数据的完整性和可追溯性。

这套架构能够支撑从初创电商到大型平台的业务需求，并通过横向扩展服务和数据库分片来应对未来的业务增长。后续的迭代可以围绕订单履约、逆向流程（退款/退货）、客服工单系统等进行深化设计。

## 工程审校与补强（截至 2026-12 核对）

订单系统的正确性标准很朴素：库存不能卖成负数，钱和订单不能互相“消失”，重复请求只能产生一笔有效业务，回调乱序不能把已付款改成已取消，关单与支付竞争不能让用户付了钱却没有处理路径。下面按这些不变量重排一致性边界。

### 1. 库存：Redis 只能做门卫，数据库账本才是真相

原稿第 3.1、5.3 节把 Redis 扣减作为核心库存，随后依赖事务消息和补偿归还库存，存在多个失败窗口：

- Redis 扣减成功、进程在发半消息前崩溃：库存被占但没有订单，补偿任务没有可追踪的依据。
- 订单库提交成功、半消息状态的确认丢失：Broker 回查本地事务，但下游预占未必可恢复；若回滚消息并归还 Redis，而订单又已存在，可能产生无库存订单。
- 补偿接口超时后重试：归还两次会把库存加多，造成超卖；只归还一次又需要额外幂等表。
- Redis 主从切换、淘汰、内存不足或集群迁移：预占状态丢失，缓存容量不能生成正确的库存账。

库存服务应当拥有权威数据库，缓存只读或做快速拒绝。每个 SKU 的 `sku_stock` 表保存 `total_qty`、`available_qty`、`reserved_qty`、`version`；预占在一个本地事务里写 `stock_reservation`（`reservation_id`、`order_id`、`sku_id`、`qty`、`state=HELD`、`expire_at`、唯一幂等键）并条件更新库存：

```sql
UPDATE sku_stock
SET available_qty = available_qty - :qty,
    reserved_qty  = reserved_qty + :qty,
    version       = version + 1
WHERE sku_id = :sku_id
  AND available_qty >= :qty;
```

校验影响行数为 1，否则整笔事务回滚。多 SKU 在同一库存库时按 `sku_id` 升序加锁/更新，降低死锁概率；若 SKU 分库，则为每个 SKU 建独立预占并持久化 Saga 状态，失败时按预留键幂等释放。`stock_reservation` 的唯一状态迁移只能是 `HELD -> CONFIRMED` 或 `HELD -> RELEASED`，重复确认/释放返回第一次结果，不可能回退或重复加回库存。缓存用版本号失效或扣减后删除，不能单靠缓存做最终判定。

大促可以把 Redis/Lua 或分段库存当作**限流器和高并发前置快速扣减**，但必须满足：Redis 每次扣减都带 `reservation_id` 持久落库，Redis 丢失能从数据库重建；数据库账本始终是最终裁判；异步订单创建失败时由持久化的补偿任务按 `reservation_id` 释放；定时对账 `available + reserved + sold == total`。如果团队还没有能力维护这套补偿和对账，优先选择数据库条件扣减加排队，而不是让 Redis 成为不可恢复的账本。

### 2. 创建订单：本地事务 + Outbox，不要用“事务消息”跨服务幻想原子性

订单核心服务和库存服务各自拥有数据库时，不存在一个普通的本地事务同时提交二者。Saga 是一串本地事务和可重试的补偿，必须把编排状态持久化；只在内存中 `if err != nil { 归还库存 }` 不够，因为崩溃、重复回调、网络超时都会打断假设。

推荐流程是：库存服务先做幂等预占并返回 `reservation_id`（或直接由库存服务发起本地持久化），订单服务在一个本地事务里写订单主表/明细/状态历史/Outbox；事务提交后由 relay 发布 `OrderCreated`，履约、清购物车、统计等消费者异步处理。失败则 Saga 编排器调用幂等 `ReleaseReservation`。库存预占与订单创建之间的时间窗口由可靠编排器重试直到有确定结果。`RocketMQ` 的事务消息确实通过半消息、提交/回滚和 Broker 回查来协调“生产者本地事务与消息发送”，可用于替代部分 outbox，但它不自动提交库存、优惠券或支付；要把补偿做成持久、幂等、可审计的步骤。参见 [RocketMQ 事务消息机制](https://rocketmq.apache.org/docs/featureBehavior/04transactionmessage/)。

创建接口还要有业务幂等键，不能只靠“先检查 token、再删除 token”：幂等记录与订单在同一个本地事务中落库，唯一约束 `(user_id, idempotency_key)` 或等价全局键保证只有一个请求能插入；同键同请求返回原订单号，同键不同请求摘要返回 `409`。请求超时后客户端重试拿回同一结果，而不是创建第二单。

价格快照应明确币种、商品原价、成交单价、数量、优惠分摊、运费、税费和舍入规则。金额统一用最小货币单位的整数；分摊优惠时按行确定性计算，最后一行承接舍入差额，不能让浮点数或“先展示价、后重算价”造成提交金额漂移。试算阶段只做校验并签发短时有效的交易上下文，最终提交时重新校验商品状态、价格版本、促销资格和地址，若已变化返回新的试算而不是沿用旧价。

### 3. 支付：回调是“可能重复、可能迟到”的事件

支付渠道的页面跳转只代表浏览器回到商户，不能当作收款成功证据。以服务端验签的通知和主动查单为准；通知要验证签名、证书/密钥来源、时间戳和重放窗口，原始报文留存供审计。不要相信通知里的金额直接记账：按 `order_id` 查订单应付金额/币种，再与渠道查单结果核对。Stripe 的[幂等请求](https://docs.stripe.com/api/idempotent_requests)和 Webhook 重试说明体现的是同一原则：网络重试是常态，业务必须用唯一键去重。

建议建立独立的支付流水表，唯一键 `(provider, provider_transaction_id)`，状态如 `RECEIVED -> VERIFIED -> POSTED`；每笔成功支付只能入账一次。订单只有在 `paid_amount >= payable_amount` 后才从 `PENDING_PAYMENT` 迁到 `PAID`，使用带条件的更新：

```sql
UPDATE order_master
SET order_status = 20, paid_amount = paid_amount + :amount, version = version + 1
WHERE order_id = :order_id
  AND order_status = 10
  AND version = :expected_version
  AND paid_amount + :amount >= payable_amount;
```

影响行数为 0 时读取最新状态和已入账流水判断：若同一渠道流水已经入账，直接返回成功；若是重复通知，不再记账；若金额不符则进入异常账并告警，不能擅自把订单改成已支付。部分支付允许多个支付流水逐步累加，支付完成事件必须由实际账面金额决定。退款是独立的 `refund_order`/`refund_transaction` 聚合，每次退款有唯一业务请求号和渠道幂等键，允许部分多次退款，退款成功只记负数流水一次；不要用订单主状态来回切换表达多笔退款。

### 4. 超时关单与支付竞争

延迟消息/定时任务只是“提醒去检查”，不是精确的定时器。Broker 重启、积压、重平衡都会延迟触发。以数据库 `expire_at` 为准，调度器按到期时间和主键分页扫描，或用延迟消息触发后回到数据库做条件判断；重复触发无副作用。

关单和支付可能同时发生。单纯执行 `UPDATE ... SET status=CANCELED WHERE status=PENDING_PAYMENT` 并不能证明渠道没有收款：若关单先提交、支付通知随后到达，就会出现钱已收但库存已释放的风险。可采用保守流程：到期后先把订单/预占置为 `CLOSING` 或“冻结待判定”，向支付渠道查询或等待其异步通知；确认未支付后再 `CANCELED` 并幂等释放库存。若渠道确认已支付，则继续履约，不释放库存。无法确定时不能随意释放；保留预占并重试/人工异常队列，按预先定义的业务规则处理。若确实发生晚到支付，也要进入可追踪的自动退款/补单流程，而不是丢弃回调。

库存预占过期不能替代支付判定；释放和确认库存都要基于同一个 `reservation_id` 做状态迁移，避免“支付成功确认库存”和“超时释放库存”互相覆盖。监控 `CLOSING` 年龄、无法判定的支付、重复通知比例和预占与账本差异。

### 5. 状态机与逆向流程：把正交状态拆开

原表把履约、退款、取消放在一条枚举里，`REFUNDING` 可以从多个状态进入、又能回到原状态，部分退款/多次售后时无法表达；`REFUNDED` 标成终态也会阻止后续操作。更稳妥的是拆成：**订单履约状态**、**支付状态**、**售后/退款状态**三个维度，由命令服务在一个受限上下文内更新，并写明前置条件和副作用。

| 命令 | 允许的源状态 | 目标状态 | 守卫/幂等要求 |
| --- | --- | --- | --- |
| `PayPosted` | `PENDING_PAYMENT` | `PAID` | 已验签、已核对金额、支付流水唯一入账；重复成功通知返回成功 |
| `TimeoutClose` | `PENDING_PAYMENT`、`CLOSING` | `CANCELED` | 已确认未支付/渠道查询无成功；释放预占幂等 |
| `StartFulfillment` | `PAID` | `FULFILLING` | 仓库接单且库存确认；重复消息不改状态 |
| `Ship` | `FULFILLING` | `SHIPPED` | 有有效物流单号；重复发货按出库单幂等 |
| `Deliver` | `SHIPPED` | `DELIVERED` | 物流/签收事件可信；迟到乱序回报需按事件版本丢弃 |
| `Complete` | `DELIVERED` | `COMPLETED` | 售后期结束或用户确认；重复命令幂等 |
| `RequestRefund` | `PAID`/`FULFILLING`/`SHIPPED`/`DELIVERED`/`COMPLETED` | 履约状态不变，创建售后单 | 单独聚合记录退款原因、金额、凭证和状态 |

每次状态变化在同一个数据库事务中写 `order_state_history`、递增 `version` 并写 outbox；命令处理从命令日志取幂等键，禁止直接 `UPDATE status`。对已取消订单的迟到发货、重复的“已签收”和渠道乱序的退款结果，都按状态机拒绝或幂等吸收，并记录审计，不静默覆盖。

### 6. 分库分表、查询与对账

按 `user_id` 分片便于“我的订单”查询，但订单详情、支付回调、商家后台、客服通常只有 `order_id` 或 `seller_id`。可选方案是让 `order_id` 编码分片位（或按 `order_id` 路由表）以供按订单号定位，同时为商家查询维护异步 CQRS 索引；不要让核心支付回调依赖全库扫描。明细、地址、状态历史尽量与主订单同分片，按 `order_id` 的全局唯一性由数据库约束或号段服务保证。若按 `user_id` 分片，创建幂等键必须落在同用户同一分片，这样才能和订单插入同事务；若按 `order_id` 分片，需要单独的幂等表/网关路由并处理重试到不同分片的问题。

大表按时间归档，热库只保留近期未完结订单和必要索引；归档任务按主键小批量复制并校验，删除前列出审计。对账至少分三层：支付渠道结算与支付流水、支付流水与订单实收、库存预占/出库与库存总账。每日任务比较笔数和金额，按 `order_id`/`transaction_id` 定位差异；“本地有单、渠道无单”“渠道成功、本地未入账”“退款已退、订单未记”分别进入不同处理队列。对账本身要幂等、可从原始明细重跑，结果留痕，不能只靠人工看报表。

### 7. 验证与生产清单

1. 并发抢最后一件库存：用多个线程/进程同时预占同一 SKU，验证成功数不超过可售数量、没有负库存、预占键唯一；模拟服务在“预占成功、订单未写”和“订单已写、消息未发”之间崩溃，恢复后只产生确定的补偿结果。
2. 同一创建幂等键同时提交 10 次，且在落库后注入超时重试：只有一张订单；同键不同金额/商品被拒绝。
3. Webhook 重放、乱序和金额不符：支付流水只入账一次，订单只进入一次 `PAID`；退款部分多次仍能逐笔核对。
4. 在超时边界同时触发关单和支付成功：最终只有 `PAID` 或可追踪的退款异常之一，库存不会在未确认支付时被错误释放；延迟消息重复投递无额外副作用。
5. 状态机随机命令回放：任何最终状态都存在合法路径，历史记录与当前版本一致；取消/完成后不再出现发货等非法迁移。
6. 监控 Outbox 最老未发布年龄、预占过期数、支付通知失败/验签失败、`CLOSING` 数量、退款差异、库存账本不变量和分片热点；示例代码是伪代码，生产实现需补事务边界、错误处理、拦截器和可观测性，不能直接复制上线。

### 8. 参考资料

- [Apache RocketMQ：Transaction Message](https://rocketmq.apache.org/docs/featureBehavior/04transactionmessage/)
- [Stripe：Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Stripe：Webhooks 与重复事件处理](https://docs.stripe.com/webhooks)
- [PostgreSQL：Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [Debezium：Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
