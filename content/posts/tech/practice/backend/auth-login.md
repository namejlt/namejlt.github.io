---
title: "登录流程的设计"
date: 2025-08-18T11:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: false
categories: ["技术/实践/后端"]
tags: ["系统设计"]
---

## 先把“登录、授权、会话”分开

登录解决“这个人是谁”，授权决定“能做什么”，会话负责把一次认证结果安全地延续到后续请求。三者概念混在一起，常导致“用了 JWT 就安全”“第三方登录就是 OAuth”“Passkey 所以永远不可能被盗”等过度结论。设计目标应是：凭据难以被窃取和重放、账户恢复不成为更弱的后门、用户可理解并能撤销设备、认证事件可审计。

截至 2026-12 核对，[WebAuthn Level 3 已成为 W3C Recommendation](https://www.w3.org/TR/webauthn-3/)；浏览器和服务端实现进度、支持算法、同步凭据行为仍随平台版本变化。接口、错误映射和数据库迁移必须按实际选型验证，不把版本号写在规范之外。

## 一、账号凭据：密码只验证，不保存

密码注册/修改时，在服务端用带独立随机盐的慢哈希：Argon2id 优先，或符合当前参数建议的 scrypt/bcrypt。参数以服务器实测成本为准并定期重估；不要把明文、可逆加密或单轮 SHA-256 当密码哈希。参考 [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)。

登录要统一错误、限制失败次数并防账号枚举：不要分别返回“用户不存在”和“密码错误”；按账号、IP、设备多维度限速时要考虑共享出口 IP，以及攻击者故意锁死他人账号的问题。密码重置令牌至少 128 位随机数，只存哈希，短有效期、一次使用，重置成功使旧会话与刷新令牌失效；链接不要经 Referer、访问日志或第三方分析脚本泄露。凭据填充和撞库需要限速、风险评分及多因素认证，不是加一个图形验证码就结束。

MFA 要区分“服务器验证了多个独立因素”和“发了二次验证码”。TOTP 有重放窗口和时钟漂移，WebAuthn 的 `UV` 才可以作为用户验证信号；短信验证码只应作为受限的恢复/二次步骤，并防止 SIM 交换与转发。敏感操作（改密码、换邮箱、绑 Passkey、提现）应重新验证。

## 二、会话与 JWT：浏览器常用的是会话，移动端可用令牌

JWT 默认只签名、不加密，任何能读到它的人都能解码 Payload；不要放密码、身份证号、密钥或完整授权快照。若确需携带敏感声明，使用合适的 JWE，并明确密钥轮换与解密权限。[RFC 7519](https://www.rfc-editor.org/rfc/rfc7519)只定义结构，不规定你的撤销策略。

### 浏览器会话

同源浏览器应用优先使用经 TLS 传输的随机会话标识或 BFF 模式：Cookie 设置 `Secure`、`HttpOnly`、合适的 `SameSite` 与作用域；高风险站点可加 `__Host-` 前缀。`SameSite` 不能取代 CSRF 防护，跨站表单或顶层导航场景应配合 CSRF Token、Origin/Referer 校验或双重提交策略。登录、提权、退出时轮换会话 ID，避免会话固定；服务端保存会话版本、设备、最近验证时间和撤销状态，并以哈希形式存会话标识。

`HttpOnly` Cookie 能降低脚本直接读取令牌的风险，但 XSS 仍可借用户浏览器发起动作，所以仍需输出编码、CSP、依赖治理。把长期令牌放 `localStorage` 会让任何 XSS 直接拿到可导出凭据；SPA 中若用 Access Token，应保证短期、最小权限并可撤销。

### JWT 校验清单

1. 固定允许的算法，验证签名后才信任声明；不接受 `none`、不使用令牌头里的任意 `jku`/`kid` 推导外部密钥；密钥按 `kid` 轮换并保留重叠期。
2. 校验 `iss`、`aud`、`exp`、`nbf`，按威胁模型决定 `iat` 与允许的时钟偏差；签名有效不代表令牌属于本系统。
3. `sub` 是不可变账号标识；角色、权限、租户和会话版本应能撤销。授权每次按资源归属与权限校验，不把客户端提交的对象 ID 当作已授权。
4. 修改密码、封禁、发现刷新令牌盗用时，撤销 Refresh Token 并提升会话版本；Access Token 寿命越长，实时撤销要求越高，可使用版本检查、opaque token introspection 或短期令牌配合刷新。

### Refresh Token 的正确落点

把 Refresh Token 当作高价值凭据：使用高熵随机值，数据库只存哈希，绑定客户端/设备（能安全绑定时），设置绝对有效期与闲置有效期。每次刷新执行**轮换**，旧值立即失效；同一旧值再次出现视为重放，撤销整个令牌家族并通知用户。并发刷新的竞态可通过服务端短暂宽限或串行刷新处理，但不能允许旧令牌长期复用。客户端只保留当前令牌；若在浏览器使用，放在受保护的 HttpOnly Cookie 并根据 CSRF 模型防护，或采用 BFF 由服务端管理刷新。

[RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) 汇总了 OAuth 2.0 安全最佳实践；OAuth 令牌与登录会话不是同一层。不要把刷新接口做成“提交任意 JWT 就换新”的无状态点。

## 三、第三方登录：用 OIDC，不是只拿 OAuth 换头像的昵称

OAuth 2.0 是授权框架；让用户登录本系统应使用 **OpenID Connect**（OIDC）的 Authorization Code 流程，并由受保护的 Backend-for-Frontend/服务端完成换码。[OIDC Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)与 [OAuth 2.0 for Browser-Based Apps](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-browser-based-apps)是核对依据。

流程与校验点：

1. 生成一次性 `state` 并绑定浏览器会话（防登录 CSRF），生成 PKCE 的 `code_verifier` 与 `S256` `code_challenge`；注册精确的 `redirect_uri`，禁止通配和任意回跳。即使能安全保存客户端密钥，PKCE 仍是推荐的防授权码注入措施。
2. 用户在授权服务器完成认证与同意；回调只接受一次性的授权码和匹配的 `state`。在服务端用授权码加 PKCE 交换 Token，`client_secret` 绝不进入前端、URL 或日志。
3. 校验 ID Token 的签名、固定 `iss`、匹配 `aud`（必要时 `azp`）、`exp`、`nonce`、允许的算法与密钥，确保身份声明来自预期签发方；普通 Access Token 不应直接当身份证明。
4. 用授权服务器的 userinfo 也仅作为补充，身份键是稳定的 `(iss, sub)`。**不要用邮箱、手机号或昵称自动合并账号**。绑定到已有账号要求已登录会话并验证双方控制权；首次登录可能创建新用户，也可能拒绝自动合并并引导显式绑定，避免攻击者用同邮箱注册造成接管。
5. 退出本系统要使本地会话失效，并可实现 RP-Initiated Logout；授权服务器上的单点退出通常需要提供方支持，别假定清一个本地 Cookie 就撤销所有 Token。

第三方故障、账号被封或政策改变可能让用户进不来，应允许绑定多种登录方式并保留安全的恢复路径。不要为“减少摩擦”默认持久化不必要的头像、联系人等资料；遵循数据最小化和授权撤销。

## 四、Passkey/WebAuthn：无密码，但不是“无风险”

WebAuthn 私钥由 authenticator 产生并保存，网站只存公钥；认证器可以是本机平台模块、手机、USB 安全密钥，也可以是由密码管理器管理、跨设备同步的 passkey。**同步 passkey 的私钥可能被用户选择的提供商备份/复制，并非永远只在一台设备上**；服务器应记录凭据生命周期，让用户能命名、查看并撤销设备/同步凭据。

### 注册（attestation）

1. 已登录用户发起注册。服务端生成至少 128 位随机 challenge，与用户、会话、操作类型、过期时间绑定后存服务端；客户端提交后原子消费一次。不要把 challenge 当可反复使用的 nonce。
2. 返回 `PublicKeyCredentialCreationOptions`：`rp.id` 是本站及子域的授权范围，`rp.name`、不暗示敏感信息的 `user.name`、`user.id`、challenge、`pubKeyCredParams`（如 ES256 `-7`、RS256 `-257`，以库和客户端支持为准）、`authenticatorSelection`、`excludeCredentials`。`userVerification` 与 `residentKey` 按业务选择，不要盲目追求一个组合导致所有设备不可用。
3. 服务端验证 `clientDataJSON.type` 为 `webauthn.create`、challenge 匹配、`origin` 属于本站、RP ID hash 与 `rp.id` 一致、`UP`（用户在场）满足策略，要求 UV 时检查 `UV`。按标准验证 attestation 和 COSE 公钥，提取 credential ID、公钥算法与公钥；默认 `attestation: none` 即可减少隐私与兼容成本，只有强合规设备证明场景才要求可信证明并处理隐私、证书撤销和厂商差异。
4. 只保存校验后的公钥与元数据；凭据 ID 本身不能作为认证结果。注册前检查该 credential ID 是否已绑定其他账号，避免同设备误注册导致冲突。保存 `signCount`、`transports`、`aaguid`、backup flags、创建/最近使用时间、用户可见名称。

### 登录（assertion）

无用户名登录可让服务器发空 `allowCredentials` 并允许可发现的凭据；account chooser 由客户端完成。用户选了凭据后，服务端再按返回的 credential ID 查记录。若业务需要明确用户，发送对该用户已注册凭据的 `allowCredentials`，不要在返回时暴露账号是否存在。

服务端验证 `clientDataJSON.type == "webauthn.get"`、challenge 一次性匹配、origin/RP ID hash、`UP` 及策略所需 `UV`，然后用已保存公钥验证对 `authenticatorData || SHA-256(clientDataJSON)` 的签名。签名通过才建立会话。

**计数器不是唯一安全闸门。** WebAuthn 允许同步/备份凭据，备份凭据的计数器可能不增加，平台也可能把 `signCount` 置 0。仅在凭据元数据表明适合依赖计数器且新值非零时，把回退视为风险信号、审计或按策略拒绝，不要把它作为跨设备 passkey 的通用拒绝条件。备份状态与备份资格可被认证器报告，但服务端要理解它表示“可备份/已备份”，不是“已同步到所有设备”。

### 防钓鱼的边界与恢复

RP ID 与浏览器 origin 校验使经典仿冒域名、中间人诱导无法直接取得有效 assertion；但钓鱼者仍可骗用户登录**真正的**站点后诱导其执行操作，XSS、恶意扩展、被盗恢复邮箱、平台账号接管都可能绕过“密码学上无密码”。因此仍需 CSP、依赖安全、会话撤销、敏感操作再验证、异常登录告警和恢复审批。恢复通道是最薄弱环节：提供多个已注册凭据、一次性恢复码（高熵、哈希后保存、使用即失效），高风险恢复设等待期并通知用户；不能仅凭客服口头信息重置主凭据。Passkey 不意味着用户不会被锁定，也不替代服务端授权。

## 五、其他无密码入口与去中心化身份

* **Magic Link**：令牌高熵、绑定账号和用途、短时、一次消费、只存哈希；不要把令牌放 Referer 可见的页面，也不要在访问日志记录完整链接。邮件账号本身被接管时链接同样会失效。
* **OTP**：短期、逐次或按时间窗口验证、限尝试次数；短信/邮件收件箱不是强多因素。OTP 登录成功只证明控制该通道，不能证明设备私钥在场。
* **DID/Verifiable Credentials**：能在不集中存个人数据的场景实现可验证声明，但解决的是签发方信任、密钥管理、撤销、可选择性披露和互操作治理问题；不是“上链即去信任、无需身份提供方”。没有明确签发与业务验证需求时，可用已成熟的 OIDC/WebAuthn，不必为技术趋势引入钱包和 DID。

## 六、落地清单与演练

| 主题 | 上线前验证 |
| --- | --- |
| 密码 | 慢哈希成本压测；限速与账号锁定防误伤；重置令牌一次消费；错误文案不泄账号存在 |
| 浏览器会话 | 登录/提权轮换 ID；Cookie 标志；CSRF 向量；注销与改密后旧会话失效 |
| JWT | 算法/签发者/受众/过期/轮换；密钥泄露轮换演练；长度与时钟偏差 |
| 刷新 | 轮换、重用检测、家族撤销、并发刷新测试、丢失设备撤销 |
| OIDC | state 重放、PKCE、redirect URI 精确匹配、错 `iss`/`aud`/`nonce`、同邮箱未验证不自动合并 |
| Passkey | 注册/登录成功各平台矩阵；错误 challenge、错 origin/RP ID、错签名拒绝；计数器为零/同步凭据兼容；恢复码演练 |
| 运维 | 告警只记录事件类型和匿名标识，不打印令牌/OTP/密码；审计与隐私保留期审查 |

建议默认组合为“Passkey/硬件密钥优先 + 受保护的浏览器会话 + 其他登录方式作为经过保护的备选”，而不是强制全量切换。任何认证方案都要靠真实浏览器、异常输入、并发重放和恢复演练来证明，而不是单看登录成功页面。

## 七、可直接落地的实现骨架

### 会话与刷新令牌的数据边界

不要在一个“万能 users 表”里混放密码哈希、验证码、Passkey 公钥和长期令牌。推荐拆分为：`users(id, status, created_at)`；`password_credentials(user_id, password_hash, changed_at)`；`sessions(id_hash, user_id, auth_method, created_at, last_seen_at, expires_at, revoked_at, device_label)`；`refresh_tokens(token_hash, family_id, user_id, session_id, parent_id, expires_at, used_at, revoked_at)`；`webauthn_credentials(id, user_id, credential_id, public_key, algorithm, sign_count, transports, backup_eligible, backup_state, aaguid, name, created_at, last_used_at)`；以及单次 `auth_challenges(id_hash, user_id, purpose, challenge_hash, binding_hash, expires_at, consumed_at)`。令牌只保存摘要，摘要查询需唯一索引；原始令牌仅返回一次。不要把凭据 ID、邮箱验证状态和角色塞进客户端可改写 Cookie。

登录成功的伪代码：

```text
verify credential (password + optional TOTP/WebAuthn)
  -> if success: rotate/create session id; store only hash
  -> issue access token (short exp, sub, sid, issuer, audience) or opaque session cookie
  -> create refresh token random 256 bit; store hash + family_id + session_id + expiry
  -> return refresh only over TLS to the intended client; Set-Cookie with Secure/HttpOnly/SameSite
  -> audit event: user, method, rough device, outcome; never token/OTP
on refresh:
  -> atomically mark old refresh used only if not used and not expired
  -> concurrent reuse is success for exactly one caller; issue next token in same family
  -> if already used (outside a narrowly scoped grace protocol): revoke family + session, alert
```

数据库事务要原子地把旧刷新令牌标为已使用并插入新令牌；若先发新令牌后更新失败，会出现重放异常。浏览器并发刷新可以由前端单飞或 BFF 串行化，但服务端约束才是最终边界。访问令牌里的角色可为缓存，但资源级授权靠服务端最新权限；将 `sid`/版本号与服务器注销表配合，在封禁或高风险操作后能迅速失效。分布式缓存里的撤销记录若丢，应默认拒绝不确定令牌还是允许，取决于安全等级；高敏感系统宁可回源数据库。

### Passkey 服务端校验的字段清单

```text
registration request:
  challenge(random >=128 bit), rp{id,name}, user{id,name,displayName},
  pubKeyCredParams[{type:"public-key", alg:-7}, {alg:-257}],
  authenticatorSelection{residentKey,userVerification}, excludeCredentials[...], timeout
registration response (base64url decode):
  id, rawId, type == "public-key",
  response.clientDataJSON, response.attestationObject, transports(optional)

verify registration:
  parse clientDataJSON -> type == webauthn.create
  verify challenge is the stored single-use challenge for this user/session
  verify origin == expected HTTPS origin and crossOrigin policy
  authData.rpIdHash == SHA-256(rp.id)
  flags: UP required; UV if policy requires
  parse attestedCredentialData and COSE public key; verify attestation statement
  save credentialId/publicKey/algorithm; reject duplicate credentialId on another user

login:
  parse assertion -> type must be webauthn.get; verify same challenge/origin/RP
  lookup credential by rawId; verify ECDSA/EdDSA/RSA signature over
  authData || SHA-256(clientDataJSON) using stored public key
  update signCount under transaction using safe monotonic rule; update lastUsedAt
```

特殊实现细节：Base64URL 需要正确处理填充与无填充，`rawId` 才是查库键；`user.id` 不超过规范上限且不要使用邮箱/手机号等会变或泄露的 PII；`excludeCredentials` 减少同 authenticator 重复注册但客户端可能忽略，服务端唯一约束仍要做。凭据公钥算法只接受明确 allowlist；解析 CBOR 要限制长度/深度，防止恶意大对象。`signCount=0` 通常表示认证器不支持计数器；非零后回退需记录并评估。平台/漫游认证器、backup eligible（BE）与 backup state（BS）是不同位。Passkey 迁移/重置可能丢失私钥，备份码应视同高价值凭据。Chrome/Safari/Android 对 conditional UI、跨设备认证和 passkey 同步各有支持矩阵，做 E2E 测试同步不可用时的降级。

### 常见攻击的定位

| 攻击/失误 | 触发条件 | 防护落点 |
| --- | --- | --- |
| 账号枚举 | 注册/重置/登录错误文案和时延不同 | 统一响应与时延近似，重置不泄露账号；限速按多维度 |
| 撞库/密码喷洒 | 密码泄露库、无限次尝试 | 慢哈希、MFA/Passkey、风险引擎、限速和凭证泄露检测 |
| Session fixation | 登录前后不换会话 ID | 登录成功、权限提升时重新生成会话 ID 和 Cookie |
| CSRF | Cookie 被跨站自动携带 | SameSite 作为纵深防御，叠加 CSRF token/Origin 校验 |
| XSS 窃取令牌 | 任意脚本执行 | 输出编码、CSP、依赖与富文本治理；HttpOnly 仅保护 Cookie 不被读 |
| OAuth 授权码注入/重放 | 未绑定 state/PKCE、回调 URI 宽泛 | 一次性 state、S256 PKCE、精确 redirect URI、服务端换码 |
| 同邮箱账号合并接管 | 未验证邮箱或仅以 email 关联 | 使用 `(iss, sub)`，显式已验证绑定，记录解绑/变更 |
| Passkey 中继钓鱼 | 攻击者实时转发登录到真站点 | WebAuthn 能阻止假源直接签名，但需要用户意图与风险控制；敏感动作再验证 |
| 恢复通道绕过 | 客服重置、邮箱/短信接管 | 恢复码哈希存储、一次性使用、等待期、通知和审计 |
| 重放/时钟 | JWT 秒级 `exp`、验证码多窗口、刷新并发 | 一次性 challenge、正确时钟同步、原子轮换、有限 skew |

### 上线参数与验证脚本思路

* 密码哈希：按登录机器的 CPU/内存测出目标成本（单次数十到数百毫秒由风险与吞吐目标决定），并确保攻击者离线破解成本足够高；写注册、登录、重置分别校验并发与队列，不能为“快”放松成本。
* 令牌：Access Token 5–15 分钟或更短，Refresh Token 7–30 天只是业务起点；会话绝对有效期与闲置有效期分别设置。Cookie 设置明确 SameSite 策略，并验证跨站回调、iframe、WebView、移动端自定义 scheme 与深链场景。
* 审计：登录成功/失败、MFA、绑定/解绑、恢复、密码修改、退出/撤销、异常并发刷新；日志带 request_id 和匿名 user/设备 ID，禁止记录完整令牌、密码、OTP、passkey 断言原文。
* 测试：用 Playwright/设备真机走注册-登录-退出-重绑-恢复；篡改 challenge/origin/clientData/签名/alg 必须失败；同一 challenge 第二次必须失败；同刷新令牌并发两次只能一个成功，其余触发策略；禁用 JS/Cookie/跨站请求、慢网络、服务时钟偏移均验证。使用 WebAuthn 虚拟认证器做自动化，再做真实硬件密钥的备用手动测试。
* 可用性：身份服务不可用不自动绕过认证；关键密钥/证书轮换有重叠期和回滚；数据库不可用时不要退回默认密码/允许旧令牌无限重试。对高风险管理操作加降级开关和联系电话之外的经过审核恢复流程。

## 相关阅读

* [登录流程评审：可观测性与审计](https://www.w3.org/TR/webauthn-3/#sctn-rp-operations)
* [高并发设计](/posts/tech/practice/backend/10k-system/)
