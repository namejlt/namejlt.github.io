---
title: "大文件分片上传与断点续传如何设计"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["文件上传", "分片", "golang"]
---

## 问题

大文件上传面临网络不稳定、上传超时、内存占用大等问题。如何设计分片上传和断点续传方案？如何保证上传的完整性？如何实现秒传？

## 回答

> 截至 2026-12 核对。分片协议有自研与应用厂商两类：引用 Amazon S3 约束时已核对当前官方文档；自建存储不能不经测试就照搬云厂商的限制或秒传语义。

大文件直接整包上传时，重试成本高、超时窗口长、服务端容易把请求体读入内存。分片上传把文件切成有编号的块，支持并发、逐块重试与断点续传；“秒传”是独立于传输协议的**服务端去重优化**，不是完整性校验的替代品。设计时先确定要保证什么：上传最终字节正确、服务端不越权访问、断点可恢复、并发与崩溃不产生坏文件、失败后可清理且可审计。

### 一、先定义协议与不变量

一个可实现的接口契约如下（路径、字段名为示意）：

| 阶段 | 请求 | 服务端职责 |
|---|---|---|
| 初始化 | `POST /uploads`，携带 `file_name`、`total_size`、可选整文件哈希 | 鉴权；限制大小/配额；生成不可猜测的 `upload_id`；选择分片大小并返回 `chunk_size`、`total_chunks`、过期时间 |
| 上传分片 | `PUT /uploads/{upload_id}/parts/{index}`，请求体为原始字节，附分片长度与 SHA-256 | 验证会话归属、索引、长度、流式校验与落盘；幂等处理重复分片；返回已提交状态 |
| 查询进度 | `GET /uploads/{upload_id}` | 只返回**已持久化且校验通过**的分片编号、大小、校验值，以及过期时间；不能把内存中的上传完成标记当真 |
| 完成 | `POST /uploads/{upload_id}/complete`，可带整文件哈希/对象元数据 | 验证数量、逐片元数据与整文件哈希；串行化 finalize；原子发布对象；幂等返回对象 ID |
| 取消/过期 | `DELETE /uploads/{upload_id}`，或生命周期清理 | 用状态转换获胜后再删除未提交分片；不删除已经完成的对象 |

协议上要明确：分片索引从 1 还是 0 开始、最后一小片是否允许短于 `chunk_size`、同一编号重传不同内容时如何处理（应拒绝冲突或让新版本取代旧版本，但不能悄悄拼接旧字节）、进度接口是否返回会话过期时间与重试建议。客户端不能自报一个 `total_chunks` 让服务端接受不一致的分片数量；`total_chunks = ceil(total_size / chunk_size)` 必须由服务端按已验证的大小计算。零字节文件单独走小文件接口，避免 `total_chunks = 0` 的边界状态。

**权限与路径**：`upload_id` 只用于定位会话，最终对象 key 由服务端生成（如 `objects/<tenant>/<uuid>`），不能使用客户端 `file_name`、`file_hash` 直接拼接磁盘路径。没有鉴权的上传接口会变成任意文件写入/磁盘填充入口；会话必须绑定租户和用户，下载授权与上传授权分离。文件名仅作为展示元数据，输出下载头时清洗控制字符，优先 `Content-Disposition: attachment`；不要与 HTML/JS 同源内联展示未经处理的用户文件。

### 二、服务端实现：先写临时文件，验证后再发布

原稿用进程内 `map` 保存进度、`os.Create` 直接覆盖最终分片路径、只检查 `written > 0`、合并后再校验整个文件，并直接用 `filepath.Join(uploadDir, fileName)` 作为最终路径。这些做法在并发、重启和多实例下不可用：内存进度重启即丢，直接覆盖会产生半片，文件名可穿越目录，校验失败前已经暴露最终文件。下面的核心函数展示正确的**分片落盘边界**：

```go
package upload

import (
	"crypto/sha256"
	"encoding/hex"
	"errors"
	"fmt"
	"io"
	"os"
	"strings"
)

const MaxPartBytes int64 = 5 << 30 // 与 S3 单片上限一致；自建存储按实际配置

var (
	ErrPartSize    = errors.New("chunk size mismatch")
	ErrPartHash    = errors.New("chunk checksum mismatch")
	ErrPartTooBig  = errors.New("chunk exceeds maximum")
)

// SpoolPart 将请求体流式写入临时文件，验证精确长度和 SHA-256 后 fsync。
// 返回的临时路径由调用方在数据库事务/CAS 成功后原子 rename 到唯一存储键。
// 它不验证会话、索引或租户归属，调用方必须先完成这些检查。
func SpoolPart(tmpDir string, expected int64, wantSHA256 string, body io.Reader) (tmpPath, digest string, err error) {
	if expected <= 0 || expected > MaxPartBytes {
		return "", "", ErrPartSize
	}
	f, err := os.CreateTemp(tmpDir, ".part-*.tmp")
	if err != nil {
		return "", "", err
	}
	tmpPath = f.Name()
	keep := false
	defer func() {
		_ = f.Close()
		if !keep {
			_ = os.Remove(tmpPath)
		}
	}()

	h := sha256.New()
	// 多读 1 字节以区分“刚好 expected”与“超过 expected”。
	n, err := io.Copy(io.MultiWriter(f, h), io.LimitReader(body, expected+1))
	if err != nil {
		return "", "", fmt.Errorf("write part: %w", err)
	}
	if n != expected {
		return "", "", ErrPartSize
	}
	digest = hex.EncodeToString(h.Sum(nil))
	want := strings.ToLower(strings.TrimSpace(wantSHA256))
	if want != "" && want != digest {
		return "", "", ErrPartHash
	}
	if err := f.Sync(); err != nil {
		return "", "", fmt.Errorf("sync part: %w", err)
	}
	if err := f.Close(); err != nil {
		return "", "", fmt.Errorf("close part: %w", err)
	}
	keep = true
	return tmpPath, digest, nil
}
```

`SpoolPart` 还需要外围保护：在进入它之前用 `http.MaxBytesReader` 限制请求总字节、给请求体设置读取超时、拒绝未知 JSON 字段并限制元数据请求体大小；不要把 `multipart.File` 整体读入内存，也不要用 `r.FormValue` 在超大请求上触发意外解析。分片到达后，存储流程应是：

1. 校验认证身份、`upload_id` 所属租户、会话状态未过期、索引范围、该索引预期长度（最后一片按总大小计算，其余等于 `chunk_size`）和分片校验头。
2. 把请求体流式写入本次上传唯一的临时文件并 `fsync`；校验失败删除临时文件，返回 4xx，不写入已提交位置。
3. 将临时文件原子 rename 到**本次尝试唯一的不可变分片键**，例如 `parts/<upload_id>/<index>/<attempt_uuid>`；不要覆盖已提交路径。然后在共享数据库中用唯一约束 `(upload_id, index)` 做 CAS/插入：若索引不存在则指向这个校验通过的分片；若已存在且摘要/长度相同则可幂等返回成功并清理刚写入的重复副本；若已存在不同内容则返回 409。数据库无法提交或并发竞争失败时，清理未引用的副本，**不能删除赢家仍在引用的分片**。
4. 进度以数据库里已提交的分片记录为准；内存 map、单个本地文件“存在”或对象存储 list 结果都不是跨实例真相。需要多实例、重启恢复、TTL 和审计时使用数据库事务/唯一约束，若用对象存储则以已完成 `UploadPart` 的分片记录为准，并在消费厂商响应失败时谨慎处理“服务端已成功、客户端没收到响应”的歧义。
5. 后台清理使用租约/CAS：先确认会话处于可删除状态并成功抢占删除租约，再删分片；合并任务持有会话租约，过期清理不能删掉正在被 `COMPLETING` 读取的分片。合并完成、数据库提交对象指针后再删除临时分片；中途崩溃时保留可重试状态，由恢复任务继续或回滚。

**验证最终文件**：合并应按索引顺序读取每个已提交分片，校验每个分片的实际长度与摘要，再计算整文件哈希；不要只数 `len(uploadedChunks) == totalChunks`。将输出流写入同文件系统的临时文件并 `fsync`，验证总长度与整文件摘要后关闭，再原子 rename 为最终对象路径或通过对象存储 Complete 接口发布。用状态 CAS 将 `UPLOADING` 改为 `COMPLETING`，同一会话只允许一个 finalize 执行者；第二个请求若看到 `COMPLETED` 返回同一个对象 ID，若看到 `COMPLETING` 返回 202/409 并可查询，不能并行重写最终文件。若校验失败，保留可诊断记录并按策略拒绝/重试，不能把坏文件占用最终对象 key。`fsync` 只保证数据到达存储层，若同时新建目录/文件项，还要考虑目录项持久化；分布式文件系统的语义要在目标环境验证。

### 三、哈希、断点续传与“秒传”

**哈希算法选择**：原稿使用 MD5。MD5 已被证明存在实用碰撞攻击，不适合作为对抗环境下的完整性或去重唯一依据；应采用全文件 SHA-256（或经评审的更强摘要），分片可使用 SHA-256/归档校验；摘要不是数字签名，下载完整性和来源认证仍需 TLS、签名或受控存储。分片 MD5/大小只能作为意外损坏检查，不能替代整文件校验。

**客户端断点续传状态**：客户端把本地文件身份（路径/大小/修改时间、选择的文件句柄）、`file_hash`、服务器 `upload_id`、`chunk_size` 与服务器返回的已完成分片集合持久化保存。恢复时先确认本地文件仍是同一个文件、重新计算或读取缓存的整文件哈希；若文件变化，旧分片不能拼到新文件上，应放弃旧会话重新初始化。只信任服务端返回的已完成列表：跳过这些片，其余片重试。并发建议控制在 4–6 左右并按带宽/失败率调整；遇到 429/5xx/网络错误用指数退避加随机抖动，尊重 `Retry-After`；4xx（坏校验、越界索引、鉴权、配额）不应无限重试。对每个请求设置总超时与空闲读写超时，别用无限长的 `http.Client`。

**进度查询**返回已提交分片往往足够，但若服务端返回列表较大，可使用分页或位图压缩；无论哪种，必须包含会话状态与过期时间，避免客户端在服务端已清理后继续上传。客户端应在本地记录原始文件哈希；用户重新选择同一内容时即使路径不同也可通过完整摘要复用会话（前提是服务端按会话归属和哈希校验，不跨租户匹配）。

**“秒传”不是协议核心，而是服务端可控的去重**：

- 完整文件摘要命中已有、**已完成且校验通过**的对象时，服务端可以创建当前租户对该对象的引用，省去再次上传；不应仅凭客户端的 `file_hash` 相信对象存在或内容正确。原稿的 `CheckInstantUpload` 用 `uploadDir/fileHash` 查对象，而合并却写到 `uploadDir/fileName`，两条路径逻辑根本不一致；更重要的是，客户端提供的哈希不能作为文件系统路径或可信身份。
- 跨租户/跨用户按哈希共享对象存在**哈希探测和未授权内容关联**风险：知道文件哈希的人可能借“秒传成功”获得内容引用或确认文件存在。高敏租户应按租户命名空间去重、加密对象，或仅对公共/同租户文件启用；命中后下载仍要经过对象级授权，返回的应是不透明对象 ID 而非内部路径。
- 需要引用计数/生命周期或持久化归属表，避免删除一个租户的引用把其他租户仍在用的对象删掉；后台 GC 只能删除引用计数为零且过期的数据。对象存储的最终一致性/版本语义、删除标记与并发上传也要纳入模型。
- **“首尾各 1MB + 文件大小”只能做候选指纹，不是完整哈希**：它不能证明中间字节一致，也可被构造碰撞；可用它做快速提示/分桶，但最终校验和去重提交必须使用全文件摘要。若出于性能考虑客户端延迟计算全哈希，可以让上传先进行、在合并时服务端校验全哈希，但这会失去基于完整哈希的前置秒传，不能把采样指纹当正确性依据。

### 四、分片大小、并发与云厂商约束

大小选择是请求数、单片失败重传成本、内存/IO、代理超时和存储系统限制之间的折中。没有适用于所有系统的固定表；下表是基于 5 MiB 下限的方案（自建存储按 S3 兼容约束时较保守）：

| 文件大小 | 初始分片大小（示意） | 说明 |
|---|---:|---|
| < 100 MiB | 5–8 MiB，或直接小文件上传 | 片数少，失败重传成本低；小于 5 MiB 的单片不适用于 S3 multipart（最后一片除外） |
| 100 MiB–1 GiB | 8 MiB | 128 片左右，兼顾请求数与重试 |
| 1–10 GiB | 16–32 MiB | 10 GiB 在 16 MiB 下约 640 片 |
| 10–100 GiB | 64 MiB | 100 GiB 在 64 MiB 下约 1600 片，网络/内存按并发数估算 |
| 更大对象 | 必选计算，不能一刀切 | 至少满足 `ceil(total / 10000)`，并受厂商单片上限与可用带宽约束 |

**截至 2026-12 核对，Amazon S3 的 multipart 限制**（以其最新表为准）：最大对象 48.8 TiB；每次上传最多 10,000 片，片号 1–10,000；单片 5 MiB–5 GiB；最后一片没有最小尺寸限制。亚马逊建议对象达到约 100 MB 时考虑分片上传。S3 还允许显式 Abort 未完成的分片上传；multipart 上传本身没有自动过期，需通过显式 Abort 或生命周期规则（如 `AbortIncompleteMultipartUpload`）清理未完成上传，否则临时分片可能长期计费。其他对象存储的限额、生命周期支持和默认清理策略不同，部署前逐项查当前文档。

**S3 直传要点**：通常由服务端调用 CreateMultipartUpload，为客户端签发短时效的分片上传 URL（或通过 OIDC/IAM 控制），客户端按 ETag 记录每片并最终提交有序 `(PartNumber, ETag)` 列表；服务端会话表保存上传 ID 和权限。`CompleteMultipartUpload` 可能较慢、需要重试；完成响应丢失后可查询对象或重试完成列表，并处理幂等。ETag 在 multipart、SSE-KMS 等场景下不等同于整文件 MD5，不能拿它当内容指纹；使用 S3 返回的校验字段/额外校验和并在业务层验证需要的整文件摘要。预签名 URL 是短期能力凭证，泄露后在有效期内可被使用，限制权限、对象前缀、有效期并监控异常。

### 五、过期、清理、崩溃恢复与可观测性

- 初始化时设置服务端绝对过期时间（例如 24 小时，视业务调整）并返回给客户端；上传分片不无限续期，否则恶意客户端可用心跳永久占用空间。续期要有配额与审计，进度查询可展示 `expires_at`。过期与会话完成并发时只能有一个状态转换成功：完成赢得 `COMPLETING/COMPLETED` 后清理任务不能删其数据；过期任务赢得状态后，迟到的分片上传必须失败并清理。
- 清理任务按租约分批删除未被引用的临时分片、失败输出和过期会话；删除前再次确认引用和活跃租约。磁盘水位、单租户配额、对象数上限和入站速率都应限流；否则任意大文件/无限新会话可耗尽磁盘或 inode。
- 崩溃恢复覆盖：上传成功但响应丢失、数据库提交前崩溃、分片写入后崩溃、合并中崩溃、发布前崩溃、清理中崩溃。正确状态机配合不可变分片与原子发布使每一步可重试；不要靠“进程里的锁保证只有一个合并”。监控至少包含初始化数、上传字节、每片 P50/P95/P99、重试/4xx/5xx、校验失败、完成时延、重启恢复、过期会话和临时存储水位、秒传命中率，以及移除被删除对象后的引用核对。
- 对上传内容做恶意软件扫描、内容类型检测和配额属于独立安全层；不要把“哈希一致”当成内容安全，也不要因扫描失败丢失已上传数据。

### 六、验证清单与常见故障

1. **协议边界**：`total_size=0`、负数、超大值、非整数、片号越界/重复、最后一片长度错误、额外字节、并发刷新/完成/取消/过期；所有错误都应是明确的 4xx/409/过期状态，不产生最终对象或孤儿临时文件。
2. **完整性**：每片篡改一字节、整文件篡改、错误 SHA-256 头、缺片、重复上传同片相同字节与不同字节；确认不同内容冲突返回 409，最终失败不会覆盖已存在对象。
3. **断点与并发**：在 10%/50%/90% 断网、客户端重启、服务端滚动重启、多实例并发上传同片、同一分片请求超时但服务端已完成；恢复后查询只返回已验证片，重传幂等，最终对象字节与服务端独立计算的 SHA-256 完全一致。
4. **秒传/授权**：不同租户同文件、猜测哈希、已过期/未完成对象、删除一个引用后另一个租户下载；确认不会跨租户越权或误删共享对象。首尾采样哈希相同但中间不同的文件必须重新上传/校验失败。
5. **资源与清理**：慢速上传、超大请求体、许多小会话、临时目录满、清理任务与合并并发、`fsync`/rename 注入失败；确认内存不随文件大小增长、磁盘水位有告警、过期数据有回收且无活跃引用被删。

相关阅读：[对象池模式](/posts/reading/note/quesiton/object-pool-pattern/)、[分布式事务与 Outbox](/posts/reading/note/quesiton/distributed-transaction-consistency/)。

### 参考

- [Amazon S3：Multipart upload limits](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html)
- [Amazon S3：Uploading and copying objects using multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [Amazon S3：Multipart upload overview / Abort and lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [NIST FIPS 180-4：Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)
- [Go `crypto/sha256`](https://pkg.go.dev/crypto/sha256)
- [Go `os.File.Sync`](https://pkg.go.dev/os#File.Sync)
- [Go `net/http.MaxBytesReader`](https://pkg.go.dev/net/http#MaxBytesReader)
- [tus：Resumable Upload Protocol](https://tus.io/protocols/resumable-upload)
