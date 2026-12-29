---
title: "通用多语言（i18n）服务设计"
date: 2025-07-16T10:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: true
categories: ["技术/实践/后端"]
tags: ["系统设计"]
---

## 需求

> **2026-12 审校说明。** 下文是原始方案与可对照的实现；其中“客户端缓存保证中央服务宕机时功能完全正常”“`version` 可直接当 ETag”“取 Accept-Language 第一项即可”“gob 文件安全持久化”“精确 key 查表就满足多语言”均需要修订。重要缺陷与生产落地方式见文末“审校补充：协议、并发与本地化正确性”，不要将原 `updater.go` 当作未经加固的生产库。

面向国际市场，IT系统需提供多语言服务，一个通用的多语言服务设计比较重要。

这套设计旨在实现**集中化管理**、**高性能**、**高可用**和**易于接入**的目标，并提供一个生产可用的 Golang SDK 详细示例。

-----

### **摘要 (Executive Summary)**

本设计方案提出一个独立部署的**中央多语言服务 (I18n Center)**。它统一负责所有业务系统、所有模块的文案（Key-Value）存储和翻译管理。业务系统通过集成本方案提供的 **SDK**，在运行时从 I18n Center 拉取最新的多语言文案，并缓存在本地。SDK 会自动处理请求上下文中的语言标识，无感地为业务逻辑提供正确的翻译文本，从而实现业务代码与多语言文案的彻底解耦。

-----

### **核心设计原则**

1.  **集中化管理 (Centralization)**: 所有多语言文案在一个地方维护，避免散落在各个项目的配置文件中，确保一致性和可维护性。
2.  **高性能 (High Performance)**: 客户端（业务系统）通过 SDK 内置的**多级缓存**（内存 + 可能的持久化缓存）直接获取文案，网络请求仅用于定期同步，对正常业务请求的性能影响降至最低。
3.  **高可用 (High Availability)**: 即使中央服务宕机，由于客户端有缓存，业务系统依然可以正常提供多语言功能，具备强大的容错能力。
4.  **语言与业务解耦 (Decoupling)**: 业务代码中只使用抽象的 `Key`，无需关心具体语言的翻译。翻译人员或产品经理可以直接在管理后台修改文案，无需开发人员介入和重新部署。
5.  **易于集成与使用 (Ease of Use)**: 提供轻量级、无依赖或少依赖的 SDK，几行代码即可完成接入。
6.  **可观测性 (Observability)**: 服务和 SDK 都应提供必要的日志和监控指标（如：缓存命中率、同步成功/失败次数）。

-----

### **系统架构**

系统主要由以下四个部分组成：

1.  **数据存储 (Data Store)**

      * **职责**: 持久化存储所有多语言 KV 数据。
      * **技术选型**:
          * **首选: PostgreSQL**。利用其强大的 `JSONB` 类型，可以非常高效地存储一个 Key 对应的所有语言翻译，查询性能优秀。
          * **备选: MySQL** (使用 `JSON` 类型) 或 **MongoDB** (文档型数据库天然契合)。

2.  **多语言中心服务 (I18n Center)**

      * **职责**: 提供 API 接口，供 SDK 拉取数据和供管理后台进行数据管理。
      * **技术选型**: **Golang**。编译后为单一二进制文件，部署简单，性能高，并发能力强，非常适合做中间件服务。

3.  **管理后台 (Admin Panel)**

      * **职责**: 提供一个 Web UI，供非技术人员（如 PM、运营、翻译）管理多语言文案。功能包括：按系统/模块（命名空间）增删改查 Key、为 Key 添加/修改不同语言的翻译、发布/版本控制、导入/导出等。
      * **技术选型**: **React/Vue** + **Go** (提供后端 API)。

4.  **客户端 SDK (Client SDK)**

      * **职责**: 集成在各个业务系统中，负责：
          * 初始化时从 I18n Center 拉取全量或增量数据。
          * 将数据缓存在业务系统本地内存中。
          * 启动后台 Goroutine 定期与 I18n Center 同步数据。
          * 提供简洁的 API (`Get`, `T`, `Translate`) 供业务代码调用。
          * 自动从 HTTP 请求头 (`Accept-Language`) 或 RPC Context 中解析语言标识。

-----

### **详细设计**

#### **1. 数据模型 (Data Model)**

我们使用 PostgreSQL 的 `JSONB` 类型来设计核心表。

**表名**: `translations`

| 字段名 | 类型 | 描述 | 示例 |
| :--- | :--- | :--- | :--- |
| `id` | `BIGSERIAL` | 主键，自增 ID | `1001` |
| `namespace` | `VARCHAR(128)` | **命名空间**。用于隔离不同系统或模块，防止 Key 冲突。复合主键之一。| `user_service` |
| `key` | `VARCHAR(256)` | **文案键**。在同一 `namespace` 下唯一。复合主键之一。| `profile.greeting` |
| `translations` | `JSONB` | **翻译内容**。一个 JSON 对象，Key 是语言代码 (IETF BCP 47)，Value 是翻译。| `{"en-US": "Hello, {name}!", "zh-CN": "你好, {name}!"}` |
| `description`| `TEXT` | **描述**。方便翻译人员理解 Key 的使用场景。| `用户个人页面的欢迎语，{name}是占位符` |
| `created_at` | `TIMESTAMPTZ` | 创建时间 | `2025-07-16 00:00:00Z` |
| `updated_at` | `TIMESTAMPTZ` | 最后更新时间 | `2025-07-16 00:00:00Z` |

**索引**:

  * `PRIMARY KEY (namespace, key)`: 确保 Key 的唯一性并加速查找。
  * `GIN index on translations`: 如果需要根据翻译内容反向搜索，可以创建 GIN 索引。

#### **2. API 接口设计 (I18n Center)**

使用 RESTful API 风格。所有响应都应是 JSON 格式。

**核心接口：获取指定命名空间的所有翻译**

这是 SDK 拉取数据的主要接口。一次性拉取一个命名空间的所有数据可以显著减少网络请求次数。

  * **Endpoint**: `GET /api/v1/translations/{namespace}`

  * **描述**: 获取一个命名空间下的所有 Key 及其所有语言的翻译。

  * **URL 参数**:

      * `namespace`: `string`, 必填。

  * **成功响应 (200 OK)**:

    ```json
    {
      "code": 0,
      "message": "success",
      "data": {
        "namespace": "user_service",
        "translations": {
          "profile.greeting": {
            "en-US": "Hello, {name}!",
            "zh-CN": "你好, {name}!",
            "ja-JP": "こんにちは、{name}さん！"
          },
          "button.submit": {
            "en-US": "Submit",
            "zh-CN": "提交"
          }
        },
        "version": "e8a3f5c7" // 数据版本号，可以是内容的 hash 或时间戳
      }
    }
    ```

      * **为什么要返回 `version`?** SDK 可以缓存这个版本号。在下一次同步时，通过 `If-None-Match` 请求头带上这个版本号。如果服务端数据没有变化，可以直接返回 `304 Not Modified`，节省带宽。

  * **失败响应 (404 Not Found)**:

    ```json
    {
      "code": 40401,
      "message": "namespace not found"
    }
    ```

#### **3. 缓存策略 (Caching Strategy)**

SDK 的缓存是高性能的关键。

1.  **内存缓存**: SDK 将从 API 获取的数据构建成一个 `map[string]map[string]string` 结构（`map[key]map[lang]value`）并存储在内存中。使用 `sync.RWMutex` 保证并发安全。
2.  **后台同步**: SDK 初始化后，会启动一个独立的 Goroutine，使用 `time.Ticker` 定期（例如，每 5 分钟）调用 I18n Center 的 API。
3.  **原子替换**: 当后台 Goroutine 获取到新数据后，它会构建一个新的 map。为了避免在更新缓存时出现长时间的写锁定，它会直接用新的 map **原子地替换**掉旧的 map 的指针 (`atomic.Value` 或 指针赋值配合锁)。这保证了读操作（`Get` 方法）几乎不受更新过程的影响。
4.  **启动时缓存**: 为了应对业务系统重启后 I18n Center 恰好不可用的情况，SDK 可以在第一次成功拉取数据后，将数据以文件形式（如 gob/json）缓存到本地磁盘。应用重启时，如果无法从远端服务拉取，则优先加载本地磁盘缓存，进一步提升可用性。

-----

### **Golang SDK 详细实现**

下面是一个生产可用的 Go SDK 包的详细代码。

#### **项目结构**

```
i18n-sdk-go/
├── client.go       # SDK 核心客户端
├── cache.go        # 缓存实现
├── updater.go      # 后台数据同步器
├── options.go      # 配置选项
└── go.mod
```

#### **`options.go`**

```go
package i18nsdk

import "time"

// Option 是用于配置 Client 的函数类型
type Option func(*Options)

// Options 存储了 Client 的所有配置
type Options struct {
	Endpoint        string        // I18n Center 的 API 地址
	Namespace       string        // 当前服务所需的命名空间
	UpdateInterval  time.Duration // 后台同步数据的周期
	DefaultLanguage string        // 默认语言
	EnableFileCache bool          // 是否启用文件缓存
	FileCachePath   string        // 文件缓存路径
}

// 默认配置
func defaultOptions() Options {
	return Options{
		UpdateInterval:  5 * time.Minute,
		DefaultLanguage: "en-US",
		EnableFileCache: false,
		FileCachePath:   "./i18n_cache.gob",
	}
}

func WithEndpoint(endpoint string) Option {
	return func(o *Options) {
		o.Endpoint = endpoint
	}
}

func WithNamespace(ns string) Option {
	return func(o *Options) {
		o.Namespace = ns
	}
}

func WithUpdateInterval(d time.Duration) Option {
	return func(o *Options) {
		o.UpdateInterval = d
	}
}

func WithDefaultLanguage(lang string) Option {
	return func(o *Options) {
		o.DefaultLanguage = lang
	}
}

func WithFileCache(path string) Option {
	return func(o *Options) {
		o.EnableFileCache = true
		o.FileCachePath = path
	}
}
```

#### **`cache.go`**

```go
package i18nsdk

import (
	"encoding/gob"
	"os"
	"sync"
)

// translationMap 定义了缓存的数据结构: map[key]map[lang]value
type translationMap map[string]map[string]string

// cache 是线程安全的内存缓存
type cache struct {
	mu   sync.RWMutex
	data translationMap
}

func newCache() *cache {
	return &cache{
		data: make(translationMap),
	}
}

// get 从缓存中获取一个翻译
func (c *cache) get(key, lang string) (string, bool) {
	c.mu.RLock()
	defer c.mu.RUnlock()

	if langMap, ok := c.data[key]; ok {
		if value, ok := langMap[lang]; ok {
			return value, true
		}
	}
	return "", false
}

// update 使用新数据原子地替换整个缓存
func (c *cache) update(newData translationMap) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.data = newData
}

// saveToFile 将缓存数据序列化到文件
func (c *cache) saveToFile(path string) error {
	c.mu.RLock()
	defer c.mu.RUnlock()

	file, err := os.Create(path)
	if err != nil {
		return err
	}
	defer file.Close()

	encoder := gob.NewEncoder(file)
	return encoder.Encode(c.data)
}

// loadFromFile 从文件加载缓存
func (c *cache) loadFromFile(path string) error {
	file, err := os.Open(path)
	if err != nil {
		return err // 文件不存在是正常情况
	}
	defer file.Close()

	decoder := gob.NewDecoder(file)
	var data translationMap
	if err := decoder.Decode(&data); err != nil {
		return err
	}

	c.update(data) // 加载数据到内存
	return nil
}
```

#### **`updater.go`**

```go
package i18nsdk

import (
	"encoding/json"
	"fmt"
	"io"
	"log"
	"net/http"
	"time"
)

// apiResponse 是从 I18n Center 获取的数据结构
type apiResponse struct {
	Data struct {
		Translations translationMap `json:"translations"`
		Version      string         `json:"version"`
	} `json:"data"`
}

// updater 负责定期从远端同步数据
type updater struct {
	opts    Options
	cache   *cache
	version string
	client  *http.Client
	ticker  *time.Ticker
	closeCh chan struct{}
}

func newUpdater(opts Options, cache *cache) *updater {
	return &updater{
		opts:    opts,
		cache:   cache,
		version: "",
		client: &http.Client{Timeout: 10 * time.Second},
		closeCh: make(chan struct{}),
	}
}

// start 启动后台同步任务
func (u *updater) start() {
	// 立即执行一次，以尽快获得初始数据
	if err := u.fetch(); err != nil {
		log.Printf("[i18n-sdk] initial fetch failed: %v. Trying to load from file cache.", err)
		if u.opts.EnableFileCache {
			if err := u.cache.loadFromFile(u.opts.FileCachePath); err != nil {
				log.Printf("[i18n-sdk] failed to load file cache: %v", err)
			} else {
				log.Printf("[i18n-sdk] successfully loaded from file cache: %s", u.opts.FileCachePath)
			}
		}
	}

	u.ticker = time.NewTicker(u.opts.UpdateInterval)
	go func() {
		for {
			select {
			case <-u.ticker.C:
				if err := u.fetch(); err != nil {
					log.Printf("[i18n-sdk] background update failed: %v", err)
				}
			case <-u.closeCh:
				u.ticker.Stop()
				return
			}
		}
	}()
}

// stop 停止同步任务
func (u *updater) stop() {
	close(u.closeCh)
}

// fetch 执行一次数据拉取和更新
func (u *updater) fetch() error {
	url := fmt.Sprintf("%s/api/v1/translations/%s", u.opts.Endpoint, u.opts.Namespace)
	req, err := http.NewRequest("GET", url, nil)
	if err != nil {
		return fmt.Errorf("failed to create request: %w", err)
	}

	// 使用 ETag/If-None-Match 机制进行缓存控制
	if u.version != "" {
		req.Header.Set("If-None-Match", u.version)
	}

	resp, err := u.client.Do(req)
	if err != nil {
		return fmt.Errorf("http request failed: %w", err)
	}
	defer resp.Body.Close()

	if resp.StatusCode == http.StatusNotModified {
		log.Println("[i18n-sdk] data not modified, skipping update.")
		return nil
	}

	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("received non-200 status code: %d", resp.StatusCode)
	}

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		return fmt.Errorf("failed to read response body: %w", err)
	}

	var apiResp apiResponse
	if err := json.Unmarshal(body, &apiResp); err != nil {
		return fmt.Errorf("failed to unmarshal json response: %w", err)
	}

	// 更新内存缓存
	u.cache.update(apiResp.Data.Translations)
	// 更新版本号
	u.version = apiResp.Data.Version
	if u.version == "" { // 如果 API 未提供 version，则使用 ETag
		u.version = resp.Header.Get("ETag")
	}

	log.Printf("[i18n-sdk] successfully updated translations for namespace '%s', new version: %s", u.opts.Namespace, u.version)

	// 如果启用了文件缓存，则写入文件
	if u.opts.EnableFileCache {
		if err := u.cache.saveToFile(u.opts.FileCachePath); err != nil {
			log.Printf("[i18n-sdk] failed to save cache to file: %v", err)
		}
	}

	return nil
}

```

#### **`client.go`**

```go
package i18nsdk

import (
	"context"
	"fmt"
	"log"
	"strings"
)

// langCtxKey 是用于在 context.Context 中传递语言标识的 key
type langCtxKey struct{}

// Client 是 SDK 的主客户端
type Client struct {
	opts    Options
	cache   *cache
	updater *updater
}

// NewClient 创建并初始化一个新的 I18n 客户端
// 这是 SDK 的入口点
func NewClient(opts ...Option) (*Client, error) {
	options := defaultOptions()
	for _, o := range opts {
		o(&options)
	}

	if options.Endpoint == "" || options.Namespace == "" {
		return nil, fmt.Errorf("endpoint and namespace are required")
	}

	c := &Client{
		opts:  options,
		cache: newCache(),
	}
	c.updater = newUpdater(c.opts, c.cache)
	c.updater.start()

	log.Println("[i18n-sdk] client initialized successfully.")
	return c, nil
}

// T 是 Translate 的简写形式，用于获取翻译
// 它会自动从 context 中解析语言，如果失败则使用默认语言
func (c *Client) T(ctx context.Context, key string) string {
	return c.Translate(ctx, key, nil)
}

// Translate 是获取翻译的核心方法
// key: 要翻译的文案键
// data: 用于格式化字符串的占位符数据，例如：map[string]interface{}{"name": "Bob"}
func (c *Client) Translate(ctx context.Context, key string, data map[string]interface{}) string {
	lang := c.getLangFromContext(ctx)

	// 从缓存中查找翻译
	format, ok := c.cache.get(key, lang)
	if !ok {
		// 如果指定语言找不到，尝试回退到默认语言
		if lang != c.opts.DefaultLanguage {
			format, ok = c.cache.get(key, c.opts.DefaultLanguage)
		}
		// 如果仍然找不到，返回原始的 key，便于问题排查
		if !ok {
			return key
		}
	}

	// 替换占位符
	return replacePlaceholders(format, data)
}

// Close 平滑地关闭 SDK 客户端，停止后台任务
func (c *Client) Close() {
	c.updater.stop()
	log.Println("[i18n-sdk] client closed.")
}

// getLangFromContext 从 context 中提取语言信息
func (c *Client) getLangFromContext(ctx context.Context) string {
	if lang, ok := ctx.Value(langCtxKey{}).(string); ok && lang != "" {
		return lang
	}
	return c.opts.DefaultLanguage
}

// WithLang 将语言标识存入 context，用于下游的 Translate 调用
// 通常在 HTTP Middleware 或 RPC Interceptor 中调用
func WithLang(ctx context.Context, lang string) context.Context {
	return context.WithValue(ctx, langCtxKey{}, lang)
}

// replacePlaceholders 替换形如 {key} 的占位符
func replacePlaceholders(format string, data map[string]interface{}) string {
	if len(data) == 0 {
		return format
	}
	for k, v := range data {
		placeholder := fmt.Sprintf("{%s}", k)
		format = strings.ReplaceAll(format, placeholder, fmt.Sprintf("%v", v))
	}
	return format
}
```

### **如何在业务系统中使用 SDK**

1.  **初始化 (在 `main.go` 或服务启动时)**

    ```go
    import "your-repo/i18n-sdk-go"

    var i18nClient *i18nsdk.Client

    func main() {
        var err error
        i18nClient, err = i18nsdk.NewClient(
            i18nsdk.WithEndpoint("http://your-i18n-center.com"),
            i18nsdk.WithNamespace("my_awesome_app"),
            i18nsdk.WithUpdateInterval(10*time.Minute),
            i18nsdk.WithDefaultLanguage("zh-CN"),
            i18nsdk.WithFileCache("/var/data/i18n_cache.gob"), // 推荐在生产环境启用
        )
        if err != nil {
            log.Fatalf("failed to init i18n client: %v", err)
        }
        defer i18nClient.Close()
        
        // ... 启动你的 web 服务 ...
    }
    ```

2.  **创建中间件 (Middleware) 来注入语言**

    对于 HTTP 服务（如 Gin），创建一个中间件来解析 `Accept-Language` 头，并将语言注入到 `context` 中。

    ```go
    import "github.com/gin-gonic/gin"

    func I18nMiddleware(client *i18nsdk.Client) gin.HandlerFunc {
        return func(c *gin.Context) {
            lang := c.GetHeader("Accept-Language")
            // 这里可以添加更复杂的逻辑来解析 Accept-Language，例如：
            // zh-CN,zh;q=0.9,en;q=0.8
            // 并选择最匹配的一个
            if lang == "" {
                lang = "zh-CN" // fallback to a default
            } else {
                // 简化处理，只取第一个
                parts := strings.Split(lang, ",")
                lang = strings.TrimSpace(parts[0])
            }
            
            // 将语言注入 context
            ctxWithLang := i18nsdk.WithLang(c.Request.Context(), lang)
            c.Request = c.Request.WithContext(ctxWithLang)
            
            c.Next()
        }
    }

    // 注册中间件
    // r := gin.Default()
    // r.Use(I18nMiddleware(i18nClient))
    ```

3.  **在业务逻辑中使用**

    ```go
    func GetUserProfile(c *gin.Context) {
        // ...
        
        // 直接使用，无需关心当前是什么语言
        greeting := i18nClient.T(c.Request.Context(), "profile.greeting")
        // -> 如果语言是 zh-CN, greeting = "你好"
        // -> 如果语言是 en-US, greeting = "Hello"

        // 使用占位符
        welcomeMsg := i18nClient.Translate(c.Request.Context(), "welcome.message", map[string]interface{}{
            "username": "张三",
        })
        
        c.JSON(http.StatusOK, gin.H{
            "greeting":    greeting,
            "welcome_msg": welcomeMsg,
        })
    }
    ```

### **部署与运维**

1.  **I18n Center 部署**: 使用 Docker + Kubernetes 进行部署，轻松实现水平扩展和高可用。
2.  **数据库**: 使用云厂商提供的托管数据库服务（如 AWS RDS, Google Cloud SQL），简化运维。
3.  **CI/CD (文案更新流程)**:
      * **推荐流程**: 将文案的源文件（如 YAML 或 JSON）存储在 Git 仓库中。
      * 当有文案变更时，翻译人员或 PM 提交 Merge Request。
      * MR 合并后，触发 CI/CD 流水线，执行一个脚本，该脚本解析 Git 中的文案文件，并通过调用 I18n Center 的内部管理 API 将变更同步到数据库中。
      * 这个流程为所有文案变更提供了**版本控制**和**审计追踪**。

这个设计方案兼顾了性能、可用性和可维护性，能够作为一个稳定可靠的基础设施，支撑公司内所有业务的多语言需求。

## 审校补充：协议、并发与本地化正确性

### 先修正原代码中的会出问题的点

| 原实现 | 风险/错误 | 修订 |
| --- | --- | --- |
| 用业务 `version` 直接填 `If-None-Match`，成功后优先取 body version | HTTP ETag 是实体标签，格式、弱/强比较、引号、生成规则由服务器决定；业务版本与 ETag 不是同一个协议字段 | 响应同时给 `version`（不可变/单调修订）与 `ETag`；客户端发送服务器上次给的完整 `ETag`（含引号），只用它做条件请求；body version 用于排序、审计和冲突检测 |
| 收到 200 就覆盖缓存，不检查版本/命名空间/响应完整性 | 慢请求乱序返回会用旧版本覆盖新版本；代理缓存错误响应或不同 namespace 会造成串数据 | 请求带 namespace + 当前版本/ETag；响应绑定 namespace、内容 schema；仅当版本按定义更新且完整校验通过才替换；并发同步用 single-flight/串行化 |
| 初始化先同步阻塞网络再返回，文件缓存只在失败后读 | 启动最长等 10 秒；远端成功时文件缓存不更新语义、进程崩溃可能截断文件；无数据时服务照常启动并回退到裸 key | 先校验加载本地可信快照再异步刷新；无默认语言/命名空间关键 key 时 readiness 不通过或业务显式降级；对过期版本发出告警 |
| `os.Create` 直接写 gob，无临时文件/原子 rename/权限/校验 | 写到一半进程崩溃留下损坏文件；多 goroutine 写同一路径竞争；gob 反序列化会分配内存且不适用于不受信的本地文件 | 用 JSON+envelope 或受控格式，限制大小，写临时文件→fsync→原子 rename；文件目录最小权限；多进程共享同一路径需各自临时名/锁；不要把下载内容当 gob 解码 |
| `saveToFile` 持 RLock 期间做磁盘 I/O；`stop()` 对未启动/重复调用直接 close channel | 更新/读取被慢盘阻塞；二次 Close panic；`fetch` 和 `stop` 有竞态 | 快照内存指针（原子/RCU 类似替换）后释放锁写文件；Stop 用 `sync.Once` + cancel context；每个 fetch 有 timeout，结果先检查是否已取消 |
| `Accept-Language` 只取逗号前第一项 | 忽略 q 值、通配符、区域回退，可能把 `zh-CN,zh;q=.9,en;q=.8` 解析成带 q 的字符串 | 按 [RFC 9110 内容协商](https://www.rfc-editor.org/rfc/rfc9110) 与语言标签语法解析，按 q 排序，拒绝 q=0；用 `golang.org/x/text/language` 做匹配和回退 |
| `Translate` 只做 `{key}` 文本替换；缺 key 返回 key | 不支持复数、性别、选择、数字/日期/货币本地化；占位符转义、顺序、重入替换、HTML 注入没处理 | 用 ICU MessageFormat/CLDR 复数规则或成熟库；数据与模板分开，按 locale 预编译；普通文本输出不拼 HTML；用户数据输出按上下文编码 |
| 所有 namespace 一个无认证 GET | 文案可能含未发布活动/内部术语，枚举或越权读取；管理写接口未定义鉴权审计 | 读接口按环境/租户/版本授权，写接口 RBAC/审批/审计；管理面与运行时读取面隔离、CDN 缓存规则分别设；服务账号短期凭证 |
| “中央服务宕机不影响业务”无前提 | 首次启动/新实例没有缓存、更新发布未同步、缓存损坏都可能失败 | 定义滞后期望与降级：本地持久快照 + 前一版本；关键路径不因非关键文案阻塞；发布需先分发/预热并验证版本覆盖目标实例 |

**并发安全替换示意**（不要复制原 `mu` 直接包全流程）：

```go
type snapshot struct {
	namespace string
	version   int64
	messages  map[string]map[string]string // 构建完成后只读
}

type store struct {
	current atomic.Pointer[snapshot]
}

func (s *store) get(key, lang string) (string, bool) {
	snap := s.current.Load()
	if snap == nil { return "", false }
	if value, ok := snap.messages[key][lang]; ok { return value, true }
	return "", false
}

func (s *store) install(next *snapshot) bool {
	for {
		old := s.current.Load()
		if old != nil && old.namespace == next.namespace && next.version <= old.version {
			return false
		}
		if s.current.CompareAndSwap(old, next) { return true }
	}
}
```

更新器只有一个写入者仍在应用层检查，CAS 只是防丢更新；单实例起一个 updater goroutine，多实例各自持有只读副本。上游发布先产生不可变 `version`（单调递增或内容确定的版本），服务端从单个数据库快照读出一致版本，不能边分页读边写导致响应混版本。版本递增策略不要依赖墙钟回拨；内容地址 hash 也可作版本但需要确定规范化方式和缓存语义。

```json
{
  "namespace": "checkout",
  "schema": 2,
  "version": 174,
  "etag": "\"checkout-174-sha256-...\"",
  "messages": {
    "cart.items": {
      "zh-CN": "{count, plural, =0 {购物车是空的} one {# 件商品} other {# 件商品}}",
      "en": "{count, plural, =0 {Your cart is empty} one {# item} other {# items}}"
    }
  }
}
```

`ETag` 可等于 `"checkout-174-<digest>"`，但必须由服务端按同一规则生成并且 `If-None-Match` 原样比较/按 HTTP 规则做弱比较；304 响应没有 body，客户端保留旧快照和对应版本。不要将旧的业务 `version` 拿去和新的 ETag 比较。HTTP 缓存层若在中间，需设置 `Vary`（若有内容协商）、`Cache-Control`、认证隔离并及时失效；CDN 缓存文案 API 可能导致发布延迟，版本化 URL 更容易精确失效。

### 语言协商、回退与格式规范

语言标签按 [BCP 47（RFC 5646）](https://www.rfc-editor.org/rfc/rfc5646) 规范化，例如 `zh-Hans-CN`、`pt-BR`；用 [golang.org/x/text/language](https://pkg.go.dev/golang.org/x/text/language) 的 Parser/Matcher 处理 `Accept-Language` 并得到最佳匹配。协商输入可以来自请求头、URL 查询参数、用户设置，优先级由产品明确；不要仅靠 IP 推断语言（VPN/跨国团队/共享出口会错）。解析 q 值并处理 `*`、无效标签、重复标签，按顺序协商可用 locale。回退例如 `pt-BR → pt → default` 要显式配置，地区差异（货币、日期、数字分隔符）不可只靠语言字符串；`zh-TW` 与 `zh-CN` 不能假设同一译文。

```go
// 示意：supported 应来自已加载命名空间；ctx 的语言由中间件解析并写入。
func negotiate(header string, supported []language.Tag, fallback language.Tag) language.Tag {
	candidates := append([]language.Tag{fallback}, supported...)
	matcher := language.NewMatcher(candidates)
	if header == "" { return fallback }
	tags, _, _ := language.ParseAcceptLanguage(header)
	if len(tags) == 0 { return fallback }
	_, idx, conf := matcher.Match(tags...)
	if conf == language.No || idx < 0 || idx >= len(candidates) { return fallback }
	return candidates[idx] // 用原始候选项作译文键，避免推断出的区域/脚本没有对应文案键
}
```

`Matcher.Match` 返回匹配 tag、候选项索引和置信度；可能带区域/脚本推断，因此这里返回原始候选项作为译文键，而不是用推断 tag 拼不存在的 JSON 键。`supported` 应来自实际发布的 locale 集合并使用规范化后的标签，空集合/重复标签需在加载时校验；测试 `zh-CN,zh;q=0.9,en;q=0.8`、`*`、`q=0`、非法标签与无支持语言。多语言回退同时要处理“语言缺失”和“该 key 在该语言缺失”两个层次。

本地化内容不应让译者自由拼未转义 HTML/Markdown 后直接输出；普通前端文本用框架转义，富文本走严格白名单 sanitizer，变量插入位置/词序由消息格式定义。占位符数据由代码传入并转义，不能把用户输入再当作模板解析（二次注入）。ICU MessageFormat 支持 plural/select，CLDR 复数类别因语言而异（英语 one/other，阿拉伯语有多类；`=0` 是精确匹配而非复数类别）；用 `golang.org/x/text/message` 或经审计的 ICU/MessageFormat 实现并做各语言快照测试。数字、货币、日期时间、时区要按 locale 格式化（`golang.org/x/text`/`NumberFormat`/前端 `Intl`），后端只存规范 UTC/整数最小单位，不存已格式化字符串。文案中不要硬编码“1 件/3 件”的英文词形；同一 key 的变量集合、类型、复数参数要由 schema/CI 校验，避免某语言多变量或缺参数运行时报错。字体、文本膨胀（德语常显著更长）、RTL（阿拉伯语/希伯来语镜像布局）和双向文本隔离是前端验收项，不仅是后端翻译。

### 数据模型、发布流程与服务端接口

原 `JSONB translations` 适合“一个 key 多语言”但不利于按语言增量同步、译文级审核、缺失检查和大列表冲突控制。可保留 JSONB 作为运行时聚合，同时增加关系表或变更日志：`message(namespace, key, description, context, owner, version)`、`translation(namespace, key, locale, value, state, updated_by, updated_at, revision)`、`release(namespace, version, created_at, published_by, digest)`、`release_item(release_id, namespace, key, locale, value_digest)`。唯一键约束 `(namespace,key,locale)`，发布是复制/引用不可变版本而非直接覆盖线上草稿。只返回所选 release 的已发布译文；草稿、机器翻译待审、已下架内容不得混入生产响应。翻译记忆里可能含 PII，应设保留期、最小权限，调用外部机器翻译前确认数据处理条款和去除敏感字段。

接口建议：`GET /api/v1/namespaces/{ns}/releases/current?locale=...` 或整包；条件请求带 ETag；支持按版本差量或压缩包但必须可校验 digests 与顺序，差量失败能全量恢复。响应包含 `schemaVersion`、`releaseVersion`、`locale`、缺失/回退信息、最大大小；解压和 JSON 体设上限。管理端写入使用幂等键、乐观版本/If-Match 防止两个译者互相覆盖；审批、发布、回滚分离权限，审计记录谁改了哪个 key/语言、前后摘要，不记录 token。CI 校验：所有 key 唯一、占位符跨语言一致、JSON 格式、禁止未授权 HTML、ICU 语法、语言标签合法、未翻译比例在阈值内、关键 key 覆盖目标语言、发布包大小/解压上限。Git 为源文件时，CI 产物发布到中心/制品库并版本化，运行时不能直接依赖 Git 分支；紧急下架要有单条覆盖/黑名单与审计，同时避免把运行时变成任意覆盖入口。

### SDK 修正与运维

1. **启动顺序**：配置校验（endpoint 必须是 HTTPS 或明确仅本地测试、namespace 非空且不用于路径拼接）→ 读取本地快照（校验 schema/namespace/digest）→ 标记可读 → 异步拉远端；runtime 服务只在文案最低要求满足时 readiness 通过。内网/双向 TLS 与认证按部署架构，客户端超时、重定向、代理、证书轮换配置明确；不要关闭 TLS 校验来“解决连接问题”。
2. **更新状态机**：单 goroutine ticker/退避+jitter；按 `ETag/If-None-Match` 请求，304 只在当前版本未被替换、同 namespace 时有效；200 校验 schema/namespace/ETag 完整性后 CAS 安装。连续失败指数退避并告警“当前版本年龄”，恢复后立即成功一次；后台更新不阻塞业务读。`Close()` 取消 context，等后台退出，幂等；不要写信号或时钟到业务 context 值。
3. **磁盘缓存与多实例**：默认一个进程内仅写自己的路径或只读共享制品，写临时文件后 rename、限制权限、保留上一个可用版本；损坏文件删除并拉全量，不尝试反序列化不可信 gob。若每 Pod 临时盘不持久，重启后必须可从中心服务拿全量，或挂载只读预热卷。中心服务不可用但缓存仍在时提供旧版本，不代表热更新会生效；版本滞后超过安全阈值要报警。缓存文件/镜像与 release 版本可追溯，回滚服务版本与回滚文案版本是两件操作。
4. **失效与一致性**：TTL/poll 间隔决定最长可见延迟；希望秒级发布用显式通知/长轮询/版本化 CDN，但必须容忍通知丢失，最终靠轮询/比对 digest；不保证强一致实时切换。每个响应只用一个 snapshot，不能在一次请求中先读旧版本再读新版本导致混合文案；跨服务同一发布批次用 release id/事务性发布和端到端校验，局部旧版本在允许窗口内但需可观测。
5. **测试与指标**：单元测试 plural/select 各 locale、缺失 key、坏模板、语言协商 q 值、重复 gzip、415/304/超时；并发读写 race test（`go test -race`）；升级 schema/缓存损坏/磁盘只读；端到端用真实客户端语言、时区、货币和长文本/RTL 截图验收。指标至少 `cache_build_seconds`、当前版本/目标版本差、fetch 成功率/耗时、304 比例、安装次数、回退率、缺 key 次数、文件写失败、最后成功同步时间；日志包含 namespace/version（不打印完整敏感文案/用户数据）。高基数 key 维度不要做指标 label，缺 key 采样聚合防止监控爆炸。

中心服务本身可用副本/只读副本/本地缓存/CDN，但数据库仍是发布事实源；多区域发布要明确副本延迟与读一致性。无状态 SDK 不等于无需运维：文案发布是配置变更，要灰度、校验、回滚与责任人；多语言内容质量由术语表、审校、伪本地化（测试文本膨胀/截断）和用户反馈闭环保证，机器翻译不能跳过发布质量门槛。
