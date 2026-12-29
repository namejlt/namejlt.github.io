---
title: "SSO相关设计"
date: 2025-08-18T18:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: false
categories: ["技术/实践/后端"]
tags: ["系统设计"]
---

## SSO设计

**截至 2026-12 核对**：OIDC 授权码流程仍以 OpenID Connect Core 1.0 与各扩展规范为准；IETF 的 OAuth 2.0 Security BCP 已发布为 RFC 9700（2025-01），而 OAuth 2.1 截至 2026-12-11 仍是 Internet-Draft（`draft-ietf-oauth-v2-1-18`），不应标成正式 RFC。OIDC 的 RP-Initiated Logout、Session Management、Front/Back-Channel Logout 规范均在 2022 年定稿，Back-Channel Logout 另有 2023-12 的 errata set 1 版本。下面区分规范要求、推荐实践和具体产品的可选实现。

### 一、 SSO 核心设计方案

单点登录（Single Sign-On，简称 SSO）的核心思想是“一次登录，处处通行”。用户只需在独立的身份提供商（IdP）登录一次，就可以访问所有相互信任的业务应用（SP），无需在每个应用中重复输入用户名和密码。

#### 1. 核心组件

一个典型的 SSO 系统包含以下三个核心角色：

*   **用户 (User)**：希望访问多个应用的最终用户。
*   **身份提供商 (Identity Provider, IdP)**：负责验证用户身份、维护全局登录状态，并向业务应用提供用户身份信息的服务。通常被称为“SSO认证中心”。
*   **服务提供商 (Service Provider, SP)**：指用户的目标业务应用，它信任 IdP 提供的身份信息。

#### 2. 架构图

```mermaid
sequenceDiagram
    participant User as 用户
    participant SP as 业务应用 (SP)
    participant IdP as 认证中心 (IdP)

    User->>+SP: 1. 访问受保护资源
    SP-->>User: 2. 发现未登录, 重定向至IdP (携带回调地址)
    User->>+IdP: 3. 访问IdP登录页面
    IdP-->>User: 4. 要求输入凭证
    User->>IdP: 5. 提交用户名和密码
    IdP->>IdP: 6. 验证凭证, 创建全局会话
    IdP-->>-User: 7. 生成授权凭证(如code), 重定向回SP回调地址
    User->>+SP: 8. 携带授权凭证访问SP回调地址
    SP->>+IdP: 9. 后端验证授权凭证 (拿code换token)
    IdP-->>-SP: 10. 验证通过, 返回JWT(包含用户信息)
    SP->>SP: 11. 解析JWT, 创建本地会话
    SP-->>-User: 12. 登录成功, 返回受保护资源
```

#### 3. 详细流程

**登录流程 (Login Flow):**

1.  **用户访问SP**：用户首次访问业务应用（SP）的某个受保护页面。
2.  **SP检查会话**：SP检查本地是否存在用户的会话。如果不存在，说明用户未登录。
3.  **重定向至IdP**：SP将用户的浏览器重定向到IdP的登录页面。重定向时，通常会携带一个`redirect_uri`参数，告知IdP在认证成功后应该跳回哪个地址。
4.  **用户在IdP登录**：
    *   如果用户在IdP上也没有登录，IdP会展示登录页面，要求用户输入凭证（如用户名密码、二次验证码等）。
    *   如果用户已在IdP登录过（即存在全局会话），IdP会跳过此步骤。
5.  **IdP认证与授权**：IdP验证用户凭证。成功后，IdP会创建一个全局会话（通常通过在IdP域名下设置Cookie实现），并生成一个短暂的授权凭证（例如Authorization Code）。
6.  **IdP重定向回SP**：IdP将用户的浏览器重定向回第3步中SP提供的`redirect_uri`，并附上授权凭证。
7.  **SP获取令牌**：SP 后端收到授权码后，向 IdP 的令牌端点发起后端请求，用授权码和 PKCE `code_verifier` 换取 `id_token`、`access_token`，可选获得 `refresh_token`。公开客户端没有客户端密钥，但必须使用 PKCE；机密客户端使用 `client_secret` 或更强的私钥 JWT 客户端认证。
8.  **SP创建本地会话**：SP 后端验证 ID Token 的签名、签发者、受众、有效期和 nonce，核对 `sub` 后建立自己的服务端会话；浏览器只拿 SP 域下 `HttpOnly`、`Secure`、合理 `SameSite` 的会话 Cookie。ID Token 用于向 SP 证明“用户是谁”，不放进 `localStorage`，也不作为 API 的 Bearer Token 使用。

**登出流程 (Logout Flow / Single Log-Out, SLO):**

1.  **用户在SP登出**：用户在某个业务应用（SP1）上点击“登出”。
2.  **SP销毁本地会话**：SP1销毁自己的本地会话，并重定向用户到IdP的登出接口。
3.  **IdP销毁全局会话**：IdP接收到登出请求，销毁用户的全局会话（清除Cookie）。
4.  **IdP按已注册的注销能力通知 SP**：只有 RP 和 OP 都支持并注册了 Back-Channel Logout、Front-Channel Logout 或 Session Management 时，IdP 才能按对应规范通知；它不是“清除 IdP Cookie 就自动完成”的默认能力。SP 收到合法注销通知后销毁本地会话。已签发的自包含 access token 在到期前仍可能被资源服务器接受，除非另有撤销/内省会机制，详见后文。

#### 4. 标准协议详解 (以 OpenID Connect 授权码流程为例)

OpenID Connect (OIDC) 是构建在 OAuth 2.0 之上的身份认证层，是现代SSO最主流的实现标准。其核心流程“授权码流程” (Authorization Code Flow) 如下：

**第1步：发起授权请求 (SP -> IdP)**

SP通过浏览器重定向，将用户引导至IdP的授权端点 (`/authorize`)。

*   **请求方法**: `GET`
*   **示例URL**（均为占位值）：

```text
https://idp.example/authorize
  ?response_type=code
  &client_id=webapp-client-id
  &scope=openid%20profile%20email
  &redirect_uri=https%3A%2F%2Fapp.example%2Fcallback
  &state=<random-transaction-state>
  &nonce=<random-nonce>
  &code_challenge=<BASE64URL(SHA256(code_verifier))>
  &code_challenge_method=S256
```
*   **核心请求参数 (Query Parameters)**:

| 参数 | 说明 |
| :--- | :--- |
| `response_type` | **必须**为 `code`。表示使用授权码流程。 |
| `client_id` | **必须**。SP在IdP注册时获得的客户端ID。 |
| `redirect_uri` | **必须**。IdP完成授权后重定向回SP的URL，必须与在IdP注册的回调地址完全一致。 |
| `scope` | **必须**包含 `openid`。可包含其他scope（如`profile`, `email`）来请求额外用户信息。 |
| `state` | 推荐且事务级的一次性值，绑定用户代理的登录事务，用于关联回调并防御登录 CSRF；服务端应校验、消费并防重放，不能只生成不检查。 |
| `nonce` | 推荐且事务级的一次性值，会写入 ID Token；RP 在令牌校验时与本次事务保存的值比对，防止 ID Token 重放和授权码注入。OIDC 中 nonce 也参与 CSRF 防护。 |
| `code_challenge` / `code_challenge_method` | 当前最佳实践为所有客户端使用 PKCE，方法用 `S256`；公开客户端必须使用。授权请求只发送 challenge，令牌请求再发送对应 verifier。 |

**第2步：获取授权码 (IdP -> SP)**

用户在IdP完成登录和授权后，IdP将用户重定向回SP的`redirect_uri`。

*   **请求方法**: `GET` (浏览器重定向)
*   **示例URL**: `https://app.example/callback?code=<authorization-code>&state=<returned-state>`
*   **核心返回参数 (Query Parameters)**:

| 参数 | 说明 |
| :--- | :--- |
| `code` | IdP生成的、一次性有效的授权码，生命周期很短（常见为分钟级；以 IdP 元数据/配置为准），只通过前端通道返回，不在日志中记录。 |
| `state` | IdP原样返回 SP 第一步的值。SP 必须验证它对应自己发起且尚未消费的事务；不匹配或重放时中止登录。 |

若 IdP 返回 `error`、`error_description`，SP 记录脱敏后的错误码，不拿未验证的参数继续创建会话。授权响应还可能出现 RFC 9207 的 `iss` 参数；客户端连接多个 IdP 时应校验它以防 Mix-Up 攻击。

**第3步：用授权码交换令牌 (SP Backend -> IdP)**

SP的后端服务收到`code`后，立即向IdP的令牌端点 (`/token`) 发起一个**后端HTTP请求**。

*   **请求方法**: `POST`
*   **Content-Type**: `application/x-www-form-urlencoded`
*   **核心请求参数 (Request Body)**:

| 参数 | 说明 |
| :--- | :--- |
| `grant_type` | **必须**为 `authorization_code`。 |
| `code` | **必须**。上一步中获取的授权码。 |
| `redirect_uri` | **必须**。与第一步中发送的`redirect_uri`完全相同。 |
| `client_id` | 机密客户端按注册方式发送；公开客户端也用它标识客户端，但公开客户端没有密钥。 |
| `client_secret` | 仅机密客户端使用；通过 HTTP Basic 或注册的表单/私钥 JWT 等方式认证。公开客户端（如浏览器 SPA、原生 App）不持有密钥，改用 PKCE `S256`；不能把密钥写进前端。 |
| `code_verifier` | PKCE 必须参数，与授权请求的 `code_challenge` 对应；IdP 必须验证二者匹配，并防止授权请求含 challenge、令牌请求却不带 verifier 的降级。 |

机密客户端还可以使用 `private_key_jwt`（RFC 7523）或 mTLS（RFC 8705）等更强的客户端认证。无论哪种客户端，令牌请求都应直接发往预先配置的令牌端点，不跟随任意重定向；生产请求需 TLS。

**第4步：接收并解析令牌 (IdP -> SP Backend)**

IdP验证授权码和客户端密钥无误后，返回一个JSON对象，其中包含核心的`id_token`和`access_token`。

*   **核心返回数据 (JSON Response Body)**:

| 参数 | 说明 |
| :--- | :--- |
| `access_token` | OAuth 2.0的访问令牌，可用于请求IdP的用户信息端点 (`/userinfo`)。 |
| `token_type` | 通常为 `Bearer`。 |
| `expires_in` | `access_token`的有效期（秒）。 |
| `refresh_token` | (可选) 用于在`access_token`过期后，无需用户交互即可获取新的`access_token`。 |
| `id_token` | **OIDC的核心**。一个JWT格式的字符串，包含了用户的身份信息。 |

**第5步：验证 `id_token` 并创建本地会话**

SP的后端拿到`id_token`后，**必须**执行以下校验：
1.  **选择允许的算法**：只接受注册/发现阶段约定的签名算法（如 `RS256`、`ES256`），按 `kid` 从可信的 `jwks_uri` 取公钥；拒绝 `alg=none` 或令牌头临时指定的任意算法，处理密钥轮换和缓存，不依赖令牌头里的 `jku` 等未受信地址。
2.  **验证签名**：在解码业务 claims 前用 IdP 公钥验签；解析 JSON 成功不等于验签成功。
3.  **验证标准声明**：
    *   `iss` 与配置的签发者做精确匹配，不接受“看起来像同一域名”的模糊匹配；
    *   `aud` 包含本客户端 `client_id`；存在多个受众时按 OIDC Core 校验 `azp` 是否为本人；
    *   `exp` 未过期，`iat` 不在不可接受的时间范围内；存在 `nbf` 时验证已生效；允许的时钟偏差应很小；
    *   `nonce` 与 SP 事务中保存的值一致且只能消费一次；
    *   如返回 `at_hash`/`c_hash`，按对应算法验证。
4.  **只把 `sub` 当作该 Issuer 内的稳定标识**：用户信息以 `(iss, sub)` 为联合键；不要用可变的 email、手机号或昵称作为跨 IdP 唯一身份。
5.  **创建本地会话**：生成新的高熵服务端会话 ID，登录成功后轮换，设置 `HttpOnly`、`Secure`、合理 `SameSite` 的 Cookie；不要把 ID Token 本身当会话 Cookie，也不把原始令牌放进 URL、前端 `localStorage` 或日志。

OIDC 中 `id_token` 是认证结果，`access_token` 是访问受保护资源的凭据，`refresh_token` 只能用于向令牌端点换取新令牌。资源服务器接收的是 access token（通常经 Bearer 或 DPoP 头），不能把 ID Token 当通用 API 令牌。

---

### 二、 SSO 最佳实践标准

1.  **强制使用HTTPS**：所有IdP和SP之间的通信，包括前端重定向和后端API调用，都必须使用HTTPS，防止凭证和令牌在传输过程中被窃取。
2.  **使用标准协议**：优先采用成熟的SSO协议，如 **OAuth 2.0 + OpenID Connect (OIDC)** 或 **SAML 2.0**。这能确保安全性和互操作性，避免自研协议带来的安全漏洞。
3.  **保护IdP**：IdP是整个系统的安全核心，必须采取最高级别的安全防护，包括防范DDoS攻击、暴力破解、SQL注入等。同时，IdP应支持多因素认证（MFA）以增强账户安全。
4.  **短生命周期且最小权限的访问令牌**：访问令牌可为不透明令牌或签名 JWT；JWT 的 `exp` 宜短（如数分钟到数十分钟，按风险调整），并限定 `aud`、`scope`/`resource`。高风险 API 可进一步使用 DPoP 或 mTLS 绑定发送方；短有效期本身不等于可立即撤销。
5.  **刷新令牌要按客户端类型保护**：只有需要离线访问且业务确有必要时才签发。公开客户端的刷新令牌必须轮换或使用发送方约束（RFC 9700）；机密客户端/后端代理可把刷新令牌放在服务端会话或受保护的存储中，浏览器只持 HttpOnly、Secure 的会话 Cookie。
6.  **Cookie 策略**：IdP/SP 会话与 CSRF 防护分开设计。Cookie 使用 `HttpOnly`、`Secure`、合理的 `SameSite`，优先 `__Host-` 前缀（Path=/、不设 Domain、Secure），登录后轮换会话 ID，设置空闲与绝对超时。`SameSite` 是纵深防御，不替代同步器/双提交 CSRF token，也不解决 XSS。OIDC 跨站 POST 回调/注销流程需验证浏览器兼容性，不能为了让流程通过就一律设 `SameSite=None` 且省去 CSRF 校验。
7.  **单点登出按能力协商，不承诺瞬时全局失效**：优先 RP-Initiated Logout + Back-Channel Logout；Session Management/Front-Channel Logout 受 iframe、第三方 Cookie 和浏览器跟踪防护影响。资源服务器对敏感操作采用短 access token、内省或撤销检查、重新认证，接受并监控注销通知的最终一致性。
8.  **授权码与重定向 URL**：授权服务器对 `redirect_uri` 做精确字符串匹配（原生 localhost 端口例外）；客户端用事务级 `state`、PKCE `S256` 和 OIDC `nonce`，不把授权码、令牌、密码放进 URL 查询串的日志或 Referer。
9.  **防注入与防重放**：OIDC 客户端验证 `iss`、`aud`、`exp`、`nonce`，连接多个 IdP 时按 RFC 9207 校验 `iss` 防混充；资源服务器验证 access token 的发行人、受众、类型和权限，不把 ID Token 当 access token。
10. **浏览器端少存令牌**：Web 应用优先采用 BFF（后端为前端）模式：浏览器只持 SP 域下的会话 Cookie，令牌在服务端换取和保存。SPA 如直接走授权码 + PKCE，应接受没有不可见刷新令牌刷新方案，并防范 XSS；不要把 refresh token 放到 `localStorage`。
11. **密钥与客户端凭据分开管理**：IdP 签名私钥只在 IdP/KMS/HSM 内使用；每个 SP 使用独立客户端凭据，机密客户端用 `client_secret` 或 `private_key_jwt`/mTLS，公钥通过 `jwks_uri` 轮换；SP 内部会话另有自己的密钥或服务端存储，不能拿 IdP 私钥或共享对称密钥跨边界复用。
12. **可审计但不泄密**：记录登录事务 ID、客户端 ID、用户联合主键 `(iss, sub)`、认证方式、注销事件和错误码；不记录密码、授权码、refresh token、完整 ID Token/access token 或敏感断言。授权/管理操作保留审计并限权。

---

### 三、 SSO 与 OAuth2 的关系与区别

这是两个经常被混淆但本质不同的概念。

*   **核心区别**：
    *   **SSO (单点登录)**：一个关于 **认证 (Authentication)** 的解决方案。它的核心目标是解决“用户是谁”的问题，让用户登录一次即可访问多个应用。
    *   **OAuth 2.0 (开放授权)**：一个关于 **授权 (Authorization)** 的协议。它的核心目标是解决“应用可以做什么”的问题，允许用户授权第三方应用访问其在某个服务上的特定资源，而无需共享密码。例如，“允许XX应用访问你的微信头像和昵称”。

*   **关系**：
    *   **SSO可以基于OAuth 2.0实现**。现代SSO系统广泛使用 **OpenID Connect (OIDC)** 协议，而OIDC正是构建在OAuth 2.0之上的一个身份认证层。
    *   在OIDC流程中，OAuth 2.0负责处理授权流程（如用户同意授权、颁发`access_token`），而OIDC在其之上增加了`id_token`（一个JWT），专门用于传递用户的身份信息，从而实现了SSO。
    *   简单来说：**OAuth 2.0 是授权框架，OIDC + OAuth 2.0 = 认证 + 授权 = 现代SSO解决方案**。

---

### 四、 JWT 在 SSO 中的作用

JWT（JSON Web Token）在现代 SSO（特别是 OIDC）中是一种**可签名、紧凑、自包含**的声明载体。“可签名”指接收方能使用可信密钥验证完整性和签发者；“自包含”指令牌本身带声明，并不表示声明永远正确、权限永不过期或令牌可安全地放到任何位置。

1.  **身份凭证 (Identity Token)**：
    *   当IdP成功认证用户后，会生成一个包含用户身份信息的JWT（在OIDC中称为`id_token`）。
    *   这个JWT包含了用户的基本信息，如用户ID (`sub`)、签发者 (`iss`)、受众 (`aud`)、过期时间 (`exp`) 等。还可以包含自定义的`claims`，如用户名、角色、部门等。

2.  **可本地验证，但不是“验签就万事大吉”**：
    *   SP 在验证签名、算法、`iss`、`aud`、`exp`/`nbf`、`nonce`、用途类型等全部通过后，才可在既定信任模型内使用声明。公钥来自预先配置的 `jwks_uri`，需处理缓存、未知 `kid`、轮换和旧密钥退出。
    *   本地验签减少每次请求访问 IdP 的延迟和压力，但不会自动获知“用户已注销、密码已重置、角色刚被撤销”。短 TTL、内省、撤销检查、版本号或重新认证应视资源敏感度使用。
    *   角色、部门、订单权限等会变化的信息不依赖长寿命 JWT 中的副本；业务权限仍由资源服务器按权威数据判断。JWT 中的 `role`/`scope` 只应作为经过签发者授权、时效明确的声明。

3.  **防篡改**：
    *   JWT 由 Header、Payload、Signature 三部分组成。以非对称算法为例，Signature 由签发方私钥生成，接收方用对应公钥验签。
    *   篡改 Payload（例如把普通用户改为管理员）后旧签名不再匹配。此保证只在接收方正确固定算法、验证签名并用可信密钥完成校验时成立；把 `alg` 交给令牌头决定、误用公钥当 HMAC 密钥、接受 `alg=none` 等实现错误会破坏它。

---

### 五、 业务应用需要自己管理密钥吗？

这个问题的答案需要分两个层面来看：**对于IdP的信任验证** 和 **对于自身应用的会话管理**。

#### 层面一：验证 IdP 令牌时，SP 不持有 IdP 签名私钥

在SSO流程中，当SP需要验证从IdP收到的身份令牌（`id_token`）时，它扮演的是**验证方**角色。此时，遵循**信任中心化**原则：

*   **密钥管理模型**：采用非对称加密。
    *   **IdP (认证中心)**：持有**私钥**，用于对JWT进行签名。这是信任的根源。
    *   **SP (业务应用)**：通过可信配置的 `jwks_uri` 获取并缓存 IdP **公钥**，按 `kid` 和允许的算法验证 JWT 签名。

SP 不持有、也不需要 IdP 的签名私钥。但“不管理 IdP 私钥”不等于“SP 没有任何秘密”：**机密客户端**仍要管理自己的 `client_secret`（注册、轮换、存密钥管理服务）或用于 `private_key_jwt` 的私钥，并用它向 IdP 的令牌端点证明身份；**公开客户端**不持有客户端密钥，使用 PKCE，并可能受发送方约束机制保护。SP 还要验证 IdP 元数据/发现文档中的签发者、令牌端点和 `jwks_uri`。

#### 层面二：SP生成内部会话令牌时，需要自己管理密钥

当 SP 验证 IdP 的令牌成功、确认用户身份后，通常建立**属于自己的本地会话**。本地会话可以是服务端存储的不透明会话 ID，也可以是 SP 自己签发的 JWT；选择取决于撤销、共享存储和微服务边界，不是规范强制 JWT。

**若 SP 选择签发内部 JWT，就必须使用自己独立的密钥来签发和验证它；若使用服务端 opaque session，则要安全管理会话存储、Cookie 签名/加密密钥和高熵会话 ID。**

*   **为何必须如此**：
    1.  **关注点分离**：IdP的JWT用于**跨系统身份认证**，而SP的内部JWT用于**应用内会话管理和授权**。后者可能包含更多应用专属信息（如应用角色、权限ID），这些信息IdP不应也无需关心。
    2.  **安全风险隔离**：IdP的私钥是SSO体系的最高机密。SP使用独立的密钥，意味着即便SP的密钥泄露，也**仅危及自身应用**，不会影响到整个SSO体系和其他SP的安全。这是至关重要的安全设计。
    3.  **自主与灵活**：SP 可以独立管理内部会话生命周期和内容，权利变化时可立即在服务端撤销版本；但若使用自包含 JWT，撤销仍受 TTL 约束，需要版本号/黑名单或短 TTL。

*   **SP的密钥类型选择**：
    *   **对称密钥 (Symmetric Key)**：如果SP后端是单体应用，或前后端紧密耦合，使用一个高熵的共享密钥（Secret）通过**HMAC**算法签名即可，简单高效。
    *   **非对称密钥 (Asymmetric Keys)**：如果SP自身是微服务架构，可由其内部的“认证服务”使用私钥签发令牌，其他业务服务使用公钥验签，实现内部的信任传递。

**总结**：

| 场景 | 涉及的JWT | SP的角色 | 是否管理密钥 | 密钥类型 |
| :--- | :--- | :--- | :--- | :--- |
| **跨系统身份认证** | IdP 签发的 `id_token` | 验证方，并作为机密客户端认证 | 不管理 IdP 签名私钥；管理自身客户端凭据 | IdP 签名密钥对；SP 自己的 `client_secret`/私钥 |
| **应用内部会话管理** | 服务端 opaque session 或 SP 自签 `app_token` | 签发/验证或会话查询方 | 需要独立管理会话签名/加密密钥，或安全存储会话 | HS256/AES 密钥、非对称密钥或高熵随机会话 ID |

---

### 六、 全局登录态、令牌与静默续期

这里需要拆开三个对象，不能都用“JWT 过期了”概括。

*   **IdP 全局会话（OP Session）**：
    *   载体通常是 IdP 域下 `HttpOnly`、`Secure` 的会话 Cookie；它只证明浏览器在 IdP 看来仍处于登录状态，不等同于某个 SP 的本地会话。
    *   有滑动空闲超时和绝对超时，活动可延长但不能无限续期；高风险操作应 `max_age`/`auth_time` 触发重新认证，MFA 策略由 IdP 执行。
*   **SP 本地会话**：
    *   BFF/服务端 Web 应用在登录完成后建立自己的会话，浏览器只持 SP 的会话 Cookie；登出某个 SP 时销毁该会话。
    *   SPA/移动端可能直接保存短寿命 access token，但无法用隐藏 iframe 稳定获得第三方 Cookie，需把 XSS、令牌存储和刷新令牌风险纳入设计；优先 BFF 或系统浏览器授权流程。
*   **OIDC 令牌**：
    *   `id_token` 是给 SP 认证用户的身份断言，一般不用于后续 API 鉴权；
    *   `access_token` 是给资源服务器的授权凭据，短 TTL 降低泄露影响，但不是在 IdP 注销后自动失效；
    *   `refresh_token` 只发给令牌端点，供客户端续期；公开客户端的刷新令牌必须轮换或发送方约束，不能把它当永久登录 Cookie。

**续期并不是“隐藏 iframe 完美衔接”**：

1.  BFF 的本地会话即将过期时，服务端可使用加密保存的 refresh token 续期，或把用户重定向到 IdP 的授权端点。IdP 会话仍有效且策略允许时可静默返回新授权码；否则进入登录/MFA。
2.  SPA 若尝试 `prompt=none` 的隐藏 iframe 或重定向，能否读到 IdP Cookie 取决于浏览器对第三方内容、跨站 Cookie 和存储分区策略；被拦截时应有显式重新登录回退，不能陷入无限 iframe 循环。
3.  OIDC Session Management 规范本身也提示第三方内容被拦截会导致 `session_state` 检查失效；规范不是绕过浏览器隐私限制的保证。变更后应检测、提示用户重新登录，而不是无限刷新。
4.  续期时轮换 refresh token 并处理重用检测：旧 token 被重放可能说明泄露，应按策略撤销令牌族并告警；不要把 refresh token 放在 URL、日志、`localStorage` 或可被任意脚本读取的 Cookie 中。

因此，合理的平衡是：**短 access token + 服务端可控的 SP 会话 + 按需且可轮换的 refresh token + 可用的 IdP 会话**；三者各自有超时、撤销和失败回退，刷新失败不会阻塞用户登出。

---

### 七、 SSO系统设计中的常见问题与解决方案

1.  **问题：单点故障 (Single Point of Failure)**
    *   **描述**：IdP成为整个系统的核心，一旦IdP宕机，所有应用的登录功能都会瘫痪。
    *   **解决方案**：
        *   **高可用部署**：对IdP服务进行集群化部署，使用负载均衡器分发流量。
        *   **异地多活/灾备**：在不同地理位置部署IdP实例，当一个数据中心出现问题时，可以快速切换到备用中心。
        *   **数据同步**：确保会话数据、用户数据在多个IdP实例之间实时同步。

2.  **问题：单点登出 (SLO) 的复杂性与不可靠性**
    *   **描述**：通知所有SP登出的过程可能因为网络问题或某个SP宕机而失败，导致部分应用未成功登出。
    *   **解决方案**：
        *   **RP 发起，OP 通知**：SP 先销毁本地会话，再把浏览器送到 IdP 的 `end_session_endpoint`（可带 `id_token_hint`、经注册的 `post_logout_redirect_uri`、`state`）；IdP 校验后清理自身会话，并只对已注册并支持的 RP 执行 Back-Channel/Front-Channel Logout 或 Session Management。
        *   **后端通知优先**：Back-Channel Logout 由 OP 向 RP 注册的回调 POST 签名 Logout Token，RP 验签并核对 `iss`、`aud`、`events`、`jti`、`sid`/`sub` 后清理会话；它不依赖浏览器 iframe，但要求 RP 回调可从 OP 到达。Front-Channel/iframe 受第三方 Cookie、跟踪防护和页面状态影响，作为可选补充并需要超时/错误处理。
        *   **明确令牌边界**：已签发的无状态 access token 不会因 IdP 会话结束自动失效。高敏感资源使用短 TTL + 令牌内省/受控撤销列表或接受注销的最终一致性；不要把“有签名校验接口”说成自动获得全局即时撤销。
        *   **接受最终一致性**：监控注销通知失败、重试上限和停滞会话；对高风险操作要求重新认证，而不是承诺所有系统瞬时同时登出。`offline_access` 刷新令牌在 Back-Channel Logout 规范中通常不随会话撤销，需要单独的授权撤销流程。

3.  **问题：令牌安全与泄露风险**
    *   **描述**：JWT如果被截获，攻击者可以在其有效期内冒充用户。
    *   **解决方案**：
        *   **强制HTTPS**：从根源上防止中间人攻击。
        *   **缩短JWT有效期**：将风险窗口降到最低。
        *   **撤销/内省而非“验签即安全”**：IdP 可提供 RFC 7009 撤销端点和 RFC 7662 令牌内省；资源服务器在敏感接口或短缓存窗口内查询，自包含 JWT 则结合短 TTL、令牌版本、`jti` 拒绝表或 DPoP/mTLS。全局黑名单有可用性和一致性代价，设计时要明确接受的最大失效窗口。
        *   **发送方约束与存储**：支持时使用 DPoP（RFC 9449）或 mTLS（RFC 8705）降低 access token 被盗后的重放价值。Web 优先 BFF；浏览器只持 HttpOnly、Secure 的会话 Cookie，refresh token 留在服务端。`HttpOnly` 只挡脚本读取，不挡 XSS 借同源请求发起的操作，仍需 CSP、输出编码和 CSRF 防护。

4.  **问题：跨域问题 (CORS)**
    *   **描述**：IdP和多个SP通常部署在不同域名下，前端JavaScript交互会遇到跨域限制。
    *   **解决方案**：
        *   浏览器端直接访问 IdP 的令牌端点、发现文档/JWKS 时，IdP 可按允许的精确 Origin 配置 CORS；授权端点通过浏览器导航访问，按 RFC 9700 不启用 CORS。不要用 `Access-Control-Allow-Origin: *` 搭配凭据，也不要把 CORS 当成认证或 CSRF 防护。
        *   **BFF 优先**：浏览器把授权码交给同源 SP 后端，后端服务器间调用令牌端点；刷新令牌和客户端密钥留在服务端，从结构上减少浏览器跨域和令牌暴露。若 SPA 直接走授权码 + PKCE，令牌端点 CORS 只允许精确注册的来源，并限制可用的刷新令牌能力。
        *   **JSONP/任意代理不采用**：JSONP 已过时；也不要部署可转发任意目标 URL 的通用代理，它会把 IdP 凭据暴露成开放代理。确需代理时固定目标、方法和白名单。

---

## 八、SAML 2.0 与 OIDC：如何选择

SSO 不是只能基于 OIDC。企业已有 Microsoft Entra ID、ADFS、Okta 等身份体系时，SAML 2.0 仍大量用于 B2B、传统 Web 应用和 SaaS 联邦。两者都实现浏览器重定向的单点登录，但数据格式、信任配置和注销能力不同。

| 维度 | OIDC | SAML 2.0 |
| :--- | :--- | :--- |
| 身份层基础 | OAuth 2.0 上的身份层，JSON/JWT | OASIS XML 标准，Assertion/Protocol/Binding/Profile 分离 |
| 典型登录流 | Authorization Code + PKCE，SP 后端换取 ID Token | SP-Initiated 或 IdP-Initiated Web Browser SSO，POST/Redirect Binding 返回 SAML Response |
| 签名/加密对象 | JWT/JWS/JWE，`jwks_uri` 轮换 | XML Signature/Encryption；SP/IdP 元数据中交换证书和端点 |
| API 授权 | OAuth 2.0 access token，原生适配现代 API | SAML 主要解决浏览器 SSO；API 授权通常另用 OAuth/OIDC |
| 注销 | RP-Initiated、Back/Front-Channel Logout、Session Management | Single Logout（SLO）绑定与 Profile，同样受浏览器和实现差异影响 |
| 生态 | 现代 Web、移动端、CLI、API、社交登录/联邦 | 企业 IdP、SaaS、B2B、已有 SAML 投资 |

选型看现有 IdP、应用类型、注销/SCIM 配置、API 授权和运维能力，不按“XML 旧、JWT 新”做技术宗教判断。

### SAML 断言必须验证什么

SP 收到 SAML Response 后，至少完成：

1. 在受信元数据范围内找到 IdP 签名证书，验证 Response 或 Assertion 的 XML Signature；使用成熟 SAML 库和其安全默认配置，关闭任意 DTD/外部实体，并防范 XML Signature Wrapping（签名覆盖的节点与被消费的节点必须是同一份可信断言）。
2. 验证 `Issuer` 与预期 IdP 一致，`Destination` 与当前 ACS URL 一致；若 Response 含 `InResponseTo`，与 SP 发起的认证请求 ID 对应且事务未过期、未被消费。
3. 验证 `Audience` 等于本 SP 的 EntityID，`SubjectConfirmationData` 的 `Recipient` 等于 ACS URL、`NotOnOrAfter` 未过期，`SubjectConfirmation` 方法满足要求；条件 `NotBefore`/`NotOnOrAfter` 在允许的时钟偏差内。
4. 验证 NameID/属性映射，账号链接按受控流程完成，不自动用未验证的邮箱属性合并账号；属性用于授权前核对来源和完整性。
5. 先校验再创建会话；单次请求 ID、断言 ID 做短时防重放记录。IdP-Initiated 流缺少 `InResponseTo`，需要更严格地验证 `Destination`、受众、时间窗和中继状态，或按组织风险直接禁用。

## 九、登出与令牌校验的规范边界

### 1. 各注销机制的能力

| 机制 | 谁发起/传输 | 关键参数/校验 | 实际边界 |
| :--- | :--- | :--- | :--- |
| RP-Initiated Logout 1.0 | SP 把浏览器重定向到 OP 的 `end_session_endpoint` | `id_token_hint`（推荐）、`client_id`、已注册的 `post_logout_redirect_uri`、`state` | OP 校验 hint 的签发者和注册 URI，通常让用户确认是否结束 OP 会话；成功后按已注册的注销方式通知 RP。注销请求应幂等。 |
| Back-Channel Logout 1.0 | OP 服务器直接向 RP 注册的 `backchannel_logout_uri` POST `logout_token` | `logout_token` 为签名的 JWT；`iss`、`aud`、`iat`、`exp`、`jti`、`events` 必须，`sub` 与/或 `sid` 至少一个，禁止 `nonce` | 不依赖浏览器 iframe；RP 需可从 OP 网络访问。成功返回 200（框架可能返回 204），无效请求 400；应按 `sid`/`sub` 清理匹配会话。带 `offline_access` 的刷新令牌通常不随此次注销撤销。 |
| Front-Channel Logout 1.0 | OP 让浏览器加载多个 RP 的注销 iframe | RP 注销 URL 与 `iss`/`sid` 等参数 | 依赖第三方内容加载和 Cookie 可访问性，现代浏览器跟踪防护可能阻断；无可靠的送达确认。 |
| Session Management 1.0 | RP iframe 与 OP iframe 通过 `postMessage` 检查会话状态 | `check_session_iframe`、`session_state`、精确 Origin 校验 | 只解决浏览器内会话变更通知，不能覆盖离线令牌或所有 API 场景；第三方 Cookie 被拦截时会误报/循环，需有限重试与回退。 |

Back-Channel Logout 的 Logout Token 校验与 ID Token 类似但更严格：用与 ID Token 相同的可信密钥验证签名；核对 `iss`/`aud`/`iat`/`exp`；确认 `events` 包含 `http://schemas.openid.net/event/backchannel-logout`；确认存在 `sub` 或 `sid`；确认不含 `nonce`。新部署可要求 `typ` 为 `logout+jwt` 以降低 Cross-JWT Confusion，但既有生态常见无类型 Logout Token，需按兼容性计划迁移。为防重放，可短期记录 `jti`；官方建议 Logout Token 过期时间尽量控制在 2 分钟以内。RP 注销动作应按会话定位，不应仅凭某个 `sub` 就删除该用户在所有租户、所有设备的会话，除非协议语义和业务策略明确。

### 2. 三类令牌的验证清单

| 令牌 | 使用位置 | 最低验证 | 常见错误 |
| :--- | :--- | :--- | :--- |
| ID Token | SP 登录回调，证明认证事件 | 可信密钥验签、允许算法、`iss` 精确、`aud`/`azp`、`exp`、`iat`、`nonce`、必要 hash、`sub` | 把 ID Token 当 API Bearer；不校验 nonce；接受任意 `jku`；把 email 当唯一用户 ID |
| Access Token（JWT） | 资源服务器 API | 按 RFC 9068 等约定核对签发者、`aud`、`exp`/`nbf`、`scope`/权限、令牌类型/`typ`（如 `at+jwt`）、算法；必要时 DPoP/mTLS | 接受 ID Token 或 Logout Token 代替；忽略受众；把 `scope` 当 UI 隐藏而非服务端授权；长 TTL 无撤销 |
| Refresh Token | 仅令牌端点 | 客户端认证、客户端绑定、有效期、轮换与重用检测、授权范围/会话仍然有效 | 发给前端 JS 可读存储；同 token 并发刷新无重放处理；注销时不撤销；日志记录明文 |

不透明 access token 无法本地验签，资源服务器通过 RFC 7662 内省或向颁发方校验，按返回的 `active`、`aud`、`scope`、`exp` 决策，并缓存不超过令牌剩余寿命的短时间。注销/撤销不等于所有资源服务器立刻拒绝仍在有效期内的 JWT，需要按敏感度选择内省、短 TTL 或撤销事件。

## 十、常见攻击与实现检查

| 风险 | 失效方式 | 主要控制 |
| :--- | :--- | :--- |
| Open Redirect / 重定向 URI 校验缺陷 | 攻击者让授权码或错误响应跳到可控域名 | `redirect_uri` 精确匹配；注销后的 `post_logout_redirect_uri` 预注册；客户端不提供任意跳转参数 |
| 授权码注入与 CSRF | 攻击者把自己的 code 塞进受害者的登录事务 | 公开客户端强制 PKCE `S256`，机密客户端推荐 PKCE；事务级 state；ID Token nonce 校验；授权码一次性且短寿命 |
| Mix-Up | 客户端连接多个 IdP 时把 code 发给错误令牌端点/用错密钥验证 | 校验 RFC 9207 `iss` 或 ID Token `iss`；每个 IdP 独立端点、客户端配置和 JWKS 缓存；不从请求参数临时切换令牌端点 |
| `alg=none` / 算法混淆 | 伪造 JWT 或把公钥当 HMAC secret | 服务端固定允许算法和密钥类型，拒绝 `none`；不让令牌头控制验证密钥或远程 `jku` |
| XSS 窃取令牌 | 脚本读 localStorage 或借会话发请求 | BFF + HttpOnly Cookie；CSP、输出编码、依赖治理；短 TTL；避免把 token 放 DOM/URL |
| CSRF | 已登录浏览器被诱导向 SP 发起变更请求 | 同步器 token/双提交、Origin/Referer 校验、合理 SameSite；JSON API 也需验证内容类型 |
| 令牌/断言重放 | 旧授权响应、ID Token、Logout Token 被重用 | 一次性 code/state/nonce、短时间窗、jti 短期去重、时钟偏差受控 |
| 登出假安全 | 清掉 IdP Cookie 就认为所有系统失效 | 分系统实现 RP-Initiated/Back-Channel；敏感操作重新认证；短 access token/内省；监控未送达 |

## 十一、生产接入与验收清单

### 1. 配置清单

- IdP 与 SP 的 issuer、client_id、令牌/授权/JWKS/内省/撤销端点来自受信发现文档或人工白名单，开发、预发、生产完全隔离；
- 每个环境单独注册 `redirect_uri`、`post_logout_redirect_uri` 和 `backchannel_logout_uri`；不用通配子域，不把测试回调带入生产；
- 只启用需要的 grant type（OIDC 以 Authorization Code + PKCE 为主），禁用 Implicit 与密码模式；按客户端类型选择认证方法和发送方约束；
- scope/claims 最小化，按 API 受众隔离 access token；ID Token 只放认证所需声明，不塞敏感业务数据；
- 密钥、client_secret、refresh token 加密存储并纳入轮换；日志和监控脱敏；IdP admin 与 SP 后台启用 MFA 和最小权限；
- SP 会话 Cookie 安全属性、CSRF 防护、登录后 session ID 轮换、空闲/绝对超时、注销清理、并发设备策略已配置；
- 时钟同步（NTP）和可接受的时钟偏差；令牌过期、`nbf`、Logout Token 过期时间窗均按规范验证；
- 注销协议以实际联调为准：测试 OP 与 RP 是否双向支持、注销 URI 网络可达、重试/退避、失败告警与用户回退；
- 记录登录/注销审计事件（主体为 `(iss, sub)`），能够追溯 `sid`/会话但不记录原始凭据。

### 2. 验收用例（需在测试 IdP 幂等可重复执行）

1. 重放同一授权码：第一次换令牌成功，第二次被拒；并发交换最多一个成功。
2. 缺失/错误的 `state`、过期事务、重放回调：不创建会话；不把错误参数当登录成功。
3. 修改 ID Token 的 `iss`、`aud`、`exp`、`nonce` 或签名：全部拒绝；`alg=none`、未知 `kid`、错误算法类型被拒。
4. 篡改 `redirect_uri`、追加路径或开放重定向参数：授权服务器不重定向到未注册地址。
5. PKCE 降级：授权请求有 challenge 时，令牌请求缺 verifier 或 verifier 不匹配必须失败。
6. 多 IdP Mix-Up：把 B IdP 的 code/token 发给 A 客户端或用 A 的密钥验证，流程失败；`iss` 校验生效。
7. 注销：SP 发起 RP-Initiated Logout 后本地会话失效；OP 向其他 RP 发合法 Back-Channel Logout 后对应 `sid` 会话被清理；伪造签名、错误 `aud`、缺 `events`、带 `nonce` 的 Logout Token 被 400 拒绝；重复合法注销幂等。
8. 会话与 Cookie：登录前后 session ID 不同；Cookie 具备 HttpOnly/Secure/预期 SameSite；跨站变更请求被 CSRF 防护挡住；SP 页面 XSS 不能读取 HttpOnly 会话 Cookie。
9. 刷新令牌：轮换后旧 token 再次使用触发重用策略；refresh token 过期、客户端不匹配、会话已撤销时拒绝；并发刷新有确定结果。
10. 注销后的 access token：按设计验证最短失效窗口。若承诺敏感 API 立即失效，则验证内省/撤销/令牌版本机制确实拦住旧 token，而不是只验证本地验签。

### 3. 本文示例边界

文中的端点、客户端 ID、回调地址和令牌均为设计占位，未对真实 IdP 运行。不同产品对 PKCE、Back-Channel Logout、刷新令牌轮换、Front-Channel Logout 和 `sid` 的支持程度不同；上线前应使用目标产品的官方文档和测试租户逐项验证。特别是单点登出和“注销后旧 access token 是否仍被接受”，必须按自己的令牌形态和资源服务器策略做端到端测试。

## 参考资料

- [RFC 9700：OAuth 2.0 Security Best Current Practice（2025-01）](https://www.rfc-editor.org/rfc/rfc9700.html)
- [RFC 7636：Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636.html)
- [RFC 9207：OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207.html)
- [RFC 7009：OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009.html)
- [RFC 7662：OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662.html)
- [RFC 9449：OAuth 2.0 Demonstrating Proof of Possession（DPoP）](https://www.rfc-editor.org/rfc/rfc9449.html)
- [OpenID Connect Core 1.0（incorporating errata set 1）](https://openid.net/specs/openid-connect-core-1_0.html)
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)
- [OpenID Connect RP-Initiated Logout 1.0（2022-09-12）](https://openid.net/specs/openid-connect-rpinitiated-1_0.html)
- [OpenID Connect Back-Channel Logout 1.0 incorporating errata set 1](https://openid.net/specs/openid-connect-backchannel-1_0.html)
- [OpenID Connect Session Management 1.0（含第三方内容拦截说明）](https://openid.net/specs/openid-connect-session-1_0.html)
- [OAuth 2.1：draft-ietf-oauth-v2-1-18（2026-12-11 仍为 Internet-Draft）](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)
- [OASIS：SAML V2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf)
- [OASIS：SAML V2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf)
- [OASIS：SAML V2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf)

相关阅读：[SkyWalking 生产实践](/posts/tech/practice/backend/service-manage-skywalking/)
