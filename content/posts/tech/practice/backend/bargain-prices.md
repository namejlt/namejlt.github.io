---
title: "如何设计一个砍价算法"
date: 2025-07-03T11:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: false
categories: ["技术/实践/后端"]
tags: ["营销工具"]
---

## 先明确：这是金额分配器，不是“随机降价”

“砍价”包含两个不同问题：一是把一个活动预算拆成 `N` 次金额（本文算法）；二是谁在什么时候有权领取、领取是否重复、失败是否释放、最终结算多少钱（业务与并发设计）。两者必须分开：客户端传来的“还差多少”“砍掉多少”都不可信，每次生效都应服务端用活动规则计算并落账。

本文输入统一用**整数分**，输出仍是分。浮点数 `0.1 + 0.2` 或 `int(1.15 * 100)` 会受到二进制表示与截断影响，金额计算不能先把用户输入转成 `float`。[Python Decimal 文档](https://docs.python.org/3/library/decimal.html)强调十进制浮点用于金额类计算；即便用 Decimal，也要显式决定舍入策略与输入位数。

## 预算分配算法

给定 `total_cents >= n > 0`：

1. 每次先保留 1 分，剩余可分配预算 `B = total_cents - n`。
2. 生成递减权重 `w[i] = n - i`（`i` 从 0 开始），权重和为 `D = n(n+1)/2`。
3. 对每次机会，按 `B * w[i] / D` 做整数除法得到保底部分 `q`；所有 `q` 之和不会超过 `B`，留下至多 `n-1` 分没有分完。这里全部是整数，无浮点误差，复杂度 `O(n)`，不随“元”的金额循环。
4. 把余下的零头随机撒到一个下标中，每个剩余分独立选择。收尾按金额降序排序，得到确定展示次序。
5. 生成时检查：和等于预算、长度为 `n`、每项至少 1 分、序列不递增。真实活动应把**最终序列与规则版本一次性写入数据库**，之后按顺序/资格领取，而不是每次展示重新生成。否则同一活动每次刷新都能看到不同结果，甚至重复领取。

随机性只能避免“一眼看穿公式”，不能防止攻击者拿到内部随机源或看到足够多输出后推断。金额具有真实价值时，用操作系统的密码学随机源生成最终顺序，并保存结果用于审计，不把时间戳或 `math/rand` 的全局种子当不可预测性。[Python secrets](https://docs.python.org/3/library/secrets.html)和 [Go crypto/rand](https://pkg.go.dev/crypto/rand)是生成安全随机值的依据。

### Python：可直接运行的分配器

```python
from decimal import Decimal, InvalidOperation
import random
import secrets


def yuan_to_cents(text: str) -> int:
    """只从十进制字符串转换；拒绝超过两位小数、NaN/Infinity 与负数。"""
    try:
        d = Decimal(text)
    except InvalidOperation as exc:
        raise ValueError("invalid amount") from exc
    if not d.is_finite() or d < 0 or d != d.quantize(Decimal("0.01")):
        raise ValueError("amount must be a non-negative value with at most 2 decimals")
    return int(d * 100)


def build_schedule(total_cents: int, n: int, rng=None) -> list[int]:
    if total_cents < n or n <= 0 or n > 10_000:
        raise ValueError("require 0 < n <= 10000 and total_cents >= n")
    if total_cents > 10**12:
        raise ValueError("total_cents exceeds supported range")

    # SystemRandom 在生产中取系统随机源。测试可传入 random.Random(seed) 以复现。
    rng = rng or secrets.SystemRandom()
    amounts = [1] * n
    budget = total_cents - n
    denominator = n * (n + 1) // 2
    allocated = 0

    for i in range(n):
        weight = n - i
        q, _ = divmod(budget * weight, denominator)
        amounts[i] += q
        allocated += q

    for _ in range(budget - allocated):
        amounts[rng.randrange(n)] += 1

    amounts.sort(reverse=True)
    assert len(amounts) == n
    assert sum(amounts) == total_cents
    assert all(x >= 1 for x in amounts)
    assert all(amounts[i] >= amounts[i + 1] for i in range(n - 1))
    return amounts
```

示例：`100.00` 元砍 `10` 次会得到 10 个以分为单位的正整数，和恰为 `10000`；`0.10` 元砍 `10` 次只能每项都是 1 分。排序把一个无序金额集合变成从高到低，但它也意味着**展示名次得到金额**：若要按“邀请第几位好友”绑定确定金额，必须先持久化排序后的序列，再按位置在事务中发放，不能先发再按当下排序。

### Go：整数版本

```go
package chops

import (
    "crypto/rand"
    "fmt"
    "math/big"
    "sort"
)

func Schedule(totalCents int64, n int) ([]int64, error) {
    if n <= 0 || n > 10000 || totalCents < int64(n) || totalCents > 1_000_000_000_000 {
        return nil, fmt.Errorf("invalid totalCents or n")
    }
    amounts := make([]int64, n)
    for i := range amounts {
        amounts[i] = 1
    }
    budget := totalCents - int64(n)
    denominator := int64(n) * int64(n+1) / 2
    var allocated int64
    for i := 0; i < n; i++ {
        q := budget * int64(n-i) / denominator
        amounts[i] += q
        allocated += q
    }
    for i := allocated; i < budget; i++ {
        idx, err := rand.Int(rand.Reader, big.NewInt(int64(n)))
        if err != nil {
            return nil, err
        }
        amounts[idx.Int64()]++
    }
    sort.Slice(amounts, func(i, j int) bool { return amounts[i] > amounts[j] })
    return amounts, nil
}
```

Go 示例应作为独立包放入项目，用 `go test` 至少覆盖：`total=n`、`n=1`、最小值 1 分、预算超大、随机源失败、总和不变、单调不增。当前输入上限使 `budget * n` 小于 `int64` 范围；若放宽预算，必须改用更宽整数或避免乘法溢出，而不是依赖无检查的转换。

原稿还出现过 `import randomimport random` 的语法错误、`int(total_amount * 100)` 截断误差以及用 `%f` 打印切片的问题。金额入口改为字符串转 `Decimal` 再转分后消失；Go 侧也应使用整数并把输出逐项格式化。

## 并发、幂等与活动落账

一个常见实现是“前端展示还差 20 元，用户点一下，后端 `GetSchedule()[progress]` 后加钱”。这有几个竞态：两个并发点击读到同一个 `progress`；请求已生效但响应超时，客户端重试；领取成功但订单服务失败；活动到期仍有未领取金额。正确做法是服务端保存活动、序列、进度和领取账本，并以事务和唯一键约束：

```sql
-- 示意：一个活动内一个助手只能领取一次；具体类型、索引与隔离级别按所选数据库核对
CREATE TABLE chop_events (
  activity_id BIGINT NOT NULL,
  helper_id   BIGINT NOT NULL,
  request_id  VARCHAR(64) NOT NULL,
  seq_no      INT NOT NULL,
  amount_cents BIGINT NOT NULL CHECK (amount_cents > 0),
  PRIMARY KEY (activity_id, seq_no),
  UNIQUE (activity_id, helper_id),
  UNIQUE (activity_id, request_id)
);
```

事务里先验证活动状态、有效期、用户资格和次数上限，再在同一事务里分配下一个 `seq_no`、插入领取账本与更新进度/优惠余额。并发失败时重试唯一冲突，重复请求返回已生效结果；不能用“先查有没有领取，再插入”作为唯一并发保护。自砍、同设备/账号批量领取、伪造邀请关系、绕过活动规则属于业务风控，不能只靠随机性阻挡。

优惠预算必须与订单结算对齐：所有已发金额加总不得超出预算；活动总额不能超过订单毛利/优惠上限；若优惠券与支付通道按分结算，明确税费、运费和最低支付额，保留整数押金或明确允许 0 元单的支付路径；活动过期后的处理、退款时优惠如何回收、对账差异都要有状态机。**“算法保证有序”不等于活动已经防作弊。**

## 参数与验收

* 权重是产品策略：现行等差权重让前几次多、后几次少；更陡可用平方权重，更平缓可让权重差值更小。先确定每次最低/最高金额与预算曲线，不要仅凭宣传文案宣称“随机”。
* 最大次数、最大金额展示上限、时区、活动起止时间由服务端校验。随机零头数量在 `[0, n-1]`，算法是 `O(n)` 内存与时间；不要为了视觉效果在百万级活动上无限增大 `n`，需要限制并分页/分批生成。
* 不得把未来完整序列返回给客户端用于“提前知道能砍多少”；接口只返回当前进度和已生效的领取结果。测试用固定 `random.Random` 时只用于离线单测，生产不使用可预测种子。
* 验收：随机生成 10 万组样本检查整数不变量；并发同一用户/同一请求；事务提交后进程中断再重试；总额为 0、1 分、与次数相等、超过上限；对账检查已发放 + 剩余 = 初始预算，每条领取都有唯一业务主体。

## 扩展：可运营的砍价状态机

把预算分配器和领取流程拆开后，推荐按以下状态推进，并让每一步都能幂等重放：

```text
DRAFT ──校验预算/次数/商品──> SCHEDULED ──开始时间──> ACTIVE
ACTIVE ──助手领取且未达上限──> 记 chop_events + 更新进度/优惠余额
ACTIVE ──达到总额/次数/结束时间──> COMPLETED 或 EXPIRED
任何已发放优惠 ──订单取消/超时退回──> REVERSED（写反向账，不删原账）
```

活动配置需固定：总优惠分、次数、每人可助次数、是否可自砍、参与门槛、助手是否必须新用户、是否允许同一设备多个账号、每人最低/最高砍价、有效期、过期是否清零、使用门槛和商品范围。配置一旦开始就带版本号，更新规则不得重新解释已发生的领取；客服补偿另记人工调整账，并与算法预算分离。金额保存为整数分，展示时才按币种/地区格式化，不使用客户端浮点回传作为入账依据。

领取幂等的关键是“请求身份 + 业务键 + 结果”同时落库：客户端请求带唯一 `request_id`，业务唯一键是 `(activity_id, helper_id)`；服务端先验证签名会话、活动状态和助手资格，再在事务中插入账本行并做余额条件更新。不要先给前端返回“砍成功”，后台稍后才发券；如果优惠只是展示，领取事实和进度应在同一事务提交。响应丢失时返回原领取结果即可。以下为业务错误分类，避免把可重试错误当永久失败：

| 分类 | 例子 | 响应和重试 |
| --- | --- | --- |
| 输入/资格永久拒绝 | 活动已结束、非新用户、自砍、超次数 | 明确业务码，不重试，不扣次数 |
| 已成功重复请求 | 同一 `request_id` 重放 | 返回原 `seq_no` 与金额，视为成功 |
| 并发冲突 | 助手同时两路点击、抢最后一个名额 | 唯一约束/行锁解决；有限重试后查询最终状态 |
| 临时依赖失败 | DB 超时、发券服务不可用 | 事务回滚；保存幂等键重试；不要让前端无限自动重试 |
| 不确定提交结果 | 提交后连接断开 | 按 `request_id` 或业务键查询；未找到时只能依赖服务端的幂等处理继续重试 |

对账报表：预算总额 = 已领取 + 未领取；已领取 = 已核销 + 未核销 + 已退回；核销订单金额需另行验证支付/退款。若“每砍一次都发一张券”会产生大量小额券，可能受支付通道最小金额、券合并、开票和对账规则影响；更稳妥的是把优惠记在活动账户，达到结算条件后一次性抵扣，或明确券的合并/拆分规则。任何情况下都要限制单用户总收益、设备/账户关联风险和活动预算，营销增长目标不能以绕过用户知情同意为代价。

## 性质验证：不只是“看起来随机”

用确定性 PRNG 做单元测试，但生产使用系统随机源；以下测试思路可直接改写为 pytest/unittest：

```python
from decimal import Decimal
import random

def test_invariants():
    rng = random.Random(20260703)  # 仅测试可复现
    for n in (1, 2, 10, 1000):
        for total in (n, n + 1, n * 100, 10**8):
            amounts = build_schedule(total, n, rng)
            assert len(amounts) == n and sum(amounts) == total
            assert min(amounts) >= 1
            assert amounts == sorted(amounts, reverse=True)

def test_cent_parsing():
    assert yuan_to_cents("88.88") == 8888
    assert yuan_to_cents("0.01") == 1
    for bad in ("1.001", "NaN", "-1", "Infinity"):
        try:
            yuan_to_cents(bad)
        except ValueError:
            pass
        else:
            raise AssertionError(bad)
```

`n=1000, total=10**8` 这类检查计算量远低于按金额逐分循环，适合放在纯函数测试。还应统计多次生成中一等奖落在前/中/后的频率、首批金额与最终金额分布、最高/最低金额和实际核销率；分布应随权重和随机零头变化，而不是断言“某次必须出现某个数字”。若产品要求严格单调且每次金额差异小，零头随机后再排序足够；若要求第 k 位金额不能超过人为上限，则在权重生成后追加约束或采用拒绝采样，并明确无法满足时的处理，不能先宣传上限再事后截断导致总额不守恒。

并发测试要求两个不同助手同时请求同一活动：最终 `chop_events` 的行数和 `SUM(amount_cents)` 必须与进度一致；同一请求并发十次只能有一条业务记录。用 `SELECT ... FOR UPDATE` 或条件更新时，要核对数据库隔离级别和“读己之写”，不要仅靠内存锁，因为多实例不共享。消息/MQ 重试时，唯一键 `(activity_id, request_id)` 应在业务事务内；返回结果需来自持久记录。压测还要验证过期领取、取消后的预算可重新释放还是永久作废，无论选哪种都写进活动规则并保证可对账。

## 相关阅读

* [高并发设计](/posts/tech/practice/backend/10k-system/)
* [登录流程的设计](/posts/tech/practice/backend/auth-login/)
