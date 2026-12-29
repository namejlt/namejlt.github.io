---
title: "rust笔记基础篇-01"
date: 2025-08-01T16:30:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: false
categories: ["技术/rust/学习"]
tags: ["rust"]
---

> 版本基线（截至 2026-12 核对）：Rust 2024 Edition，官方《The Rust Programming Language》当前以 Rust 1.99.1（2026-10-15 发布）为基线；Rust 2024 自 Rust 1.85.0 起稳定。本文所有完整示例使用 `edition = "2024"`，不依赖第三方 crate。

这篇笔记的目标不是罗列语法，而是把“能编译、能解释为什么这样写、能自己验证”串成一条线：先安装工具链，再用 Cargo 建一个项目，然后理解变量、所有权、借用、结构体、枚举和错误处理，最后完成一个可运行、可测试的词频统计小工具。

## 1. 安装工具链与确认版本

推荐通过 rustup 安装，而不是单独下载 `rustc`。rustup 同时管理编译器、Cargo、标准库文档和工具链切换。

```bash
# macOS / Linux
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Windows：从 https://rustup.rs 下载 rustup-init.exe 后运行
rustup default stable
rustup update stable
```

安装后新开一个终端确认：

```bash
rustc --version
cargo --version
rustup show active-toolchain
```

截至 2026-12，稳定版输出形如 `rustc 1.99.1 (...)`；具体日期和提交哈希会随更新变化。只要版本不低于 1.85，就能使用 `edition = "2024"`。Windows 上若出现链接器错误，通常需要安装 Visual Studio Build Tools 的“使用 C++ 的桌面开发”工作负载；也可以运行 `rustup default stable-x86_64-pc-windows-gnu` 切换到 GNU 工具链，但需要同时准备 MinGW 链接器。

## 2. Cargo：项目、构建、运行与测试

创建一个二进制项目：

```bash
cargo new ownership_lab --bin --edition 2024
cd ownership_lab
cargo run
```

初始 `Cargo.toml` 的关键部分是：

```toml
[package]
name = "ownership_lab"
version = "0.1.0"
edition = "2024"
```

Cargo 的常用命令：

```bash
cargo check          # 只做类型检查，不生成可执行文件，反馈最快
cargo build          # 调试构建，产物在 target/debug/
cargo run -- args    # 构建并运行；-- 后面的参数传给程序
cargo test           # 编译并运行单元测试、集成测试和文档测试
cargo fmt            # 按 rustfmt 规则格式化
cargo clippy         # 静态检查，发现常见可改进写法
```

`Cargo.toml` 负责声明包和依赖，`Cargo.lock` 锁定实际解析出的版本；二进制项目通常提交 `Cargo.lock`，库项目是否提交按团队约定处理。`target/` 是构建缓存，不应提交到版本库。

## 3. 变量、类型与控制流

### 3.1 可变性、遮蔽和基本类型

```rust
fn main() {
    let answer = 42;              // 默认不可变
    // answer = 43;               // error[E0384]: cannot assign twice to immutable variable

    let mut counter = 0;
    counter += 1;                 // 可变绑定

    let spaces = "   ";
    let spaces = spaces.len();    // 遮蔽（shadowing）：新绑定可以改变类型
    println!("counter={counter}, spaces={spaces}");

    let tuple = (1, "rust", true);
    let (n, name, ok) = tuple;
    let array: [i32; 3] = [1, 2, 3];
    println!("{n} {name} {ok} {} {}", array[0], tuple.1);
}
```

常见标量类型包括 `i32`、`u64`、`f64`、`bool`、`char`；复合类型包括元组 `(T, U)`、数组 `[T; N]`、切片 `&[T]`。整数默认推断为 `i32`，浮点默认推断为 `f64`。整数溢出在调试构建会 panic，在发布构建默认按二进制补码回绕；需要明确回绕时使用 `wrapping_add`，需要失败时使用 `checked_add`。

### 3.2 函数、表达式和流程控制

Rust 的函数体是表达式块，最后一个没有分号的表达式就是返回值：

```rust
fn classify(n: i64) -> &'static str {
    if n < 0 {
        "negative"
    } else if n == 0 {
        "zero"
    } else {
        "positive"
    }
}

fn main() {
    for i in 0..3 {
        println!("{} -> {}", i, classify(i - 1));
    }

    let mut n = 3;
    while n > 0 {
        n -= 1;
    }
    let value = loop {
        break 7;
    };
    println!("{value}");
}
```

`0..3` 是左闭右开区间；`0..=3` 包含右端点。`if`、`match`、`loop` 都可以作为表达式产生值。注意 `if` 各分支必须返回同一类型。

## 4. 所有权、移动与借用

Rust 不靠垃圾回收器管理内存，也不要求手动 `free`。它用所有权规则在编译期决定何时释放值：

1. 每个值都有一个所有者（owner）。
2. 同一时刻只能有一个所有者。
3. 所有者离开作用域时，值被自动释放（drop）。

### 4.1 移动、复制与克隆

```rust
fn main() {
    let s1 = String::from("raft");
    let s2 = s1;                    // 所有权从 s1 移动到 s2
    // println!("{s1}");            // error[E0382]: borrow of moved value: `s1`
    println!("{s2}");

    let n = 42;
    let m = n;                      // i32 实现了 Copy，按位复制
    println!("{n} {m}");

    let s3 = s2.clone();            // 显式深拷贝堆上的字符串内容
    println!("{s2} {s3}");
}
```

`String` 的所有权包含一个指向堆缓冲区的指针、长度和容量；移动时只复制这三项，旧变量随即失效，因此不会出现双重释放。`i32`、`bool`、`char`、`f64` 以及由它们组成的元组/数组实现了 `Copy`，赋值时会复制。`Clone` 是显式复制，可能分配内存。

### 4.2 借用：共享读与独占写

把引用传给函数不会转移所有权。借用检查器在任意时刻只允许以下两种模式之一：

- 任意多个不可变借用 `&T`；
- 一个可变借用 `&mut T`，且此时不能再有不可变借用。

```rust
fn word_count(text: &str) -> usize {
    text.split_whitespace().count()
}

fn append_bang(text: &mut String) {
    text.push('!');
}

fn main() {
    let mut sentence = String::from("Rust makes ownership explicit");
    println!("words={}", word_count(&sentence));
    append_bang(&mut sentence);
    println!("{sentence}");
}
```

`&str` 是字符串切片，通常借用自 `String` 或字面量；参数写成 `&str` 比 `&String` 更通用。`&mut String` 允许被调函数修改原字符串。若同时写 `let a = &sentence; let b = &mut sentence; println!("{a} {b}");`，会得到 E0502（不可变借用期间不能可变借用）。非词法生命周期（NLL）让编译器在最后一次使用引用后立即结束借用，因此不必像早期 Rust 那样手工加作用域。

### 4.3 切片与悬垂引用

```rust
fn first_word(text: &str) -> &str {
    text.split_whitespace().next().unwrap_or("")
}

fn main() {
    let owned = String::from("ownership and borrowing");
    let first = first_word(&owned);
    println!("{first}");
}
```

函数返回的 `&str` 生命周期与输入 `&str` 绑定，编译器会拒绝返回局部 `String` 的引用。`String` 的切片是 `&str`，`Vec<T>` 的切片是 `&[T]`；切片包含指针和长度，不拥有底层数据。不能把切片借用的生命周期延长到原数据被释放之后。

## 5. 结构体、枚举与模式匹配

### 5.1 结构体和方法

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
enum Status {
    Todo,
    Doing,
    Done,
}

#[derive(Debug)]
struct Task {
    title: String,
    status: Status,
}

impl Task {
    fn new(title: &str) -> Self {
        Self {
            title: title.to_owned(),
            status: Status::Todo,
        }
    }

    fn finish(&mut self) {
        self.status = Status::Done;
    }

    fn is_done(&self) -> bool {
        self.status == Status::Done
    }
}

fn main() {
    let mut task = Task::new("写完 Rust 笔记");
    println!("{:?}", task);
    task.finish();
    println!("done={}", task.is_done());
}
```

`#[derive(...)]` 自动实现常用 trait；`Debug` 支持 `{:?}` 输出，`PartialEq` 支持 `==`。`Self` 指当前类型。`&mut self` 表示方法可以修改实例，`&self` 表示只读借用。

### 5.2 枚举、Option 和 match

```rust
fn first_word(text: &str) -> Option<&str> {
    text.split_whitespace().next()
}

fn describe(status: Status) -> &'static str {
    match status {
        Status::Todo => "待办",
        Status::Doing => "进行中",
        Status::Done => "已完成",
    }
}

fn main() {
    if let Some(word) = first_word("Rust 2024") {
        println!("first={word}");
    }
    println!("{}", describe(Status::Doing));
}
```

`Option<T>` 用 `Some(T)` 和 `None` 表达“可能有值”，避免用 `null`。`match` 必须穷尽所有分支；`_` 可以匹配剩余情况，但不要用它掩盖业务上必须处理的分支。`if let` 适合只关心一个分支的场景。Rust 2024 调整了 `if let` 临时值的析构作用域，迁移旧代码时应留意 `if let` 链和临时锁守卫的生命周期。

## 6. 错误处理：Result 与 `?`

可恢复错误用 `Result<T, E>`，不可恢复的编程错误才用 `panic!`。库代码通常返回具体错误类型；应用入口可以把错误装箱为 `Box<dyn std::error::Error>`。

```rust
use std::num::ParseIntError;

fn parse_port(text: &str) -> Result<u16, String> {
    let port: u16 = text
        .trim()
        .parse()
        .map_err(|e: ParseIntError| format!("端口不是有效数字: {e}"))?;
    if port == 0 {
        return Err("端口不能为 0".to_owned());
    }
    Ok(port)
}

fn main() {
    for input in ["8080", "  ", "70000", "0"] {
        match parse_port(input) {
            Ok(port) => println!("{input:?} -> {port}"),
            Err(err) => println!("{input:?} -> {err}"),
        }
    }
}
```

`?` 在错误时提前返回，并用 `From` 把底层错误转换成当前函数返回类型的错误；`map_err` 适合在转换时补充上下文。不要在生产代码里对用户输入调用 `unwrap()`；测试或已证明不可能失败的场景可以使用 `expect("说明不变量")`。自定义错误类型时，实现 `std::fmt::Display` 和 `std::error::Error` 即可参与 `?` 和错误链。

## 7. 常用集合与迭代器

```rust
use std::collections::HashMap;

fn main() {
    let mut scores: Vec<u32> = vec![70, 85, 92];
    scores.push(100);
    scores.retain(|score| *score >= 80);
    let total: u32 = scores.iter().sum();
    println!("scores={scores:?}, total={total}");

    let mut counts: HashMap<String, usize> = HashMap::new();
    for word in "rust cargo rust".split_whitespace() {
        *counts.entry(word.to_lowercase()).or_insert(0) += 1;
    }
    println!("{counts:?}");
}
```

`Vec<T>` 是连续存储的可增长数组；`HashMap<K, V>` 适合按键查找。`entry(...).or_insert(0)` 避免“先查再插”的重复哈希。迭代器是惰性的，`map`、`filter` 只有在 `collect`、`sum`、`for` 等消费操作发生时才执行。借用规则同样适用于集合：不能在持有某元素引用时修改容器长度。

## 8. 测试：把不变量写成代码

Rust 把测试当作普通代码。单元测试通常放在同一文件的 `#[cfg(test)] mod tests` 中，测试函数标记 `#[test]`。下面的片段假设 `word_counts` 与 `parse_port` 已在同一模块中定义（完整可运行的版本见下一节）；实际项目里把测试放在对应函数所在文件即可。

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn counts_words_case_insensitively() {
        let counts = word_counts("Rust, rust; Cargo!");
        assert_eq!(counts.get("rust"), Some(&2));
        assert_eq!(counts.get("cargo"), Some(&1));
        assert_eq!(counts.len(), 2);
    }

    #[test]
    fn rejects_zero_port() {
        assert_eq!(parse_port("0"), Err("端口不能为 0".to_owned()));
    }
}
```

运行 `cargo test` 会显示每个测试的通过/失败状态；失败时加 `-- --nocapture` 可以看到测试中的标准输出。测试应覆盖边界和失败路径，而不仅是“正常输入能跑”。

## 9. 小实战：可运行的词频统计器

把下面的内容保存为 `src/main.rs`。它从命令行接收文件路径，按 Unicode 字母/数字切分单词，忽略大小写，按“次数降序、单词字典序升序”输出前 5 名。

```rust
use std::collections::HashMap;
use std::env;
use std::error::Error;
use std::fs;

fn word_counts(text: &str) -> HashMap<String, usize> {
    let mut counts = HashMap::new();
    for word in text.split(|c: char| !c.is_alphanumeric()) {
        if word.is_empty() {
            continue;
        }
        let key = word.to_lowercase();
        *counts.entry(key).or_insert(0) += 1;
    }
    counts
}

fn top_words(counts: &HashMap<String, usize>, limit: usize) -> Vec<(String, usize)> {
    let mut pairs: Vec<_> = counts.iter().map(|(w, c)| (w.clone(), *c)).collect();
    pairs.sort_by(|a, b| b.1.cmp(&a.1).then_with(|| a.0.cmp(&b.0)));
    pairs.truncate(limit);
    pairs
}

fn main() -> Result<(), Box<dyn Error>> {
    let path = env::args()
        .nth(1)
        .ok_or_else(|| "用法: word_count <文件路径>".to_owned())?;
    let text = fs::read_to_string(&path)?;
    let counts = word_counts(&text);
    for (word, count) in top_words(&counts, 5) {
        println!("{word:>12} {count}");
    }
    Ok(())
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn counts_ignores_case_and_punctuation() {
        let counts = word_counts("Rust, rust; cargo!");
        assert_eq!(counts.get("rust"), Some(&2));
        assert_eq!(counts.get("cargo"), Some(&1));
        assert_eq!(counts.len(), 2);
    }

    #[test]
    fn top_words_sorts_by_count_then_word() {
        let counts = word_counts("b a b c");
        assert_eq!(
            top_words(&counts, 2),
            vec![("b".to_owned(), 2), ("a".to_owned(), 1)]
        );
    }
}
```

准备一个 `sample.txt`：

```text
Rust makes ownership explicit. Rust makes borrowing explicit.
Cargo builds Rust programs.
```

运行并验证：

```bash
cargo run --quiet -- sample.txt
cargo test
```

预期输出：

```text
        rust 3
    explicit 2
       makes 2
   borrowing 1
      builds 1
```

测试应显示 2 个单元测试通过。若 `cargo run` 提示找不到文件，检查命令是否在项目根目录执行、`sample.txt` 是否位于当前目录；若 `cargo test` 报 E0382/E0502，优先回看所有权移动和借用范围，而不是急着加 `clone()`。

## 10. 常见编译错误与排查顺序

| 错误 | 典型原因 | 处理方式 |
| --- | --- | --- |
| E0382 use of moved value | 把拥有堆资源的变量赋给另一个变量后又使用原变量 | 调整调用顺序、传引用，或显式 `clone()` 并说明成本 |
| E0499 cannot borrow as mutable more than once | 同时存在两个可变借用 | 缩小借用作用域，分阶段修改，或使用内部可变性并说明并发约束 |
| E0502 cannot borrow as mutable because also borrowed as immutable | 不可变借用仍在使用时尝试可变借用 | 先结束读借用，或先复制所需值 |
| E0277 trait bound not satisfied | 类型没有实现所需 trait，例如对非 `Copy` 类型按值重复使用 | 查看编译器建议，补 `Clone`/`Copy` 或改传引用 |
| E0106 missing lifetime specifier | 返回引用但输入有多个引用，生命周期关系不明确 | 显式标注同一生命周期，或返回拥有所有权的值 |

排查顺序建议：先读第一个错误的完整信息，再用 `rustc --explain E0382` 查看解释；`cargo check` 比 `cargo build` 快；一次只修一类错误，避免被后续级联错误干扰。Rust 的错误信息通常会给出具体行号、借用起点和修复建议。

## 11. Rust 2024 迁移时需要知道的点

- `gen` 成为保留关键字；旧代码中的同名标识符需要改用 `r#gen` 或重命名。
- `unsafe extern "C" { ... }` 块需要显式 `unsafe`；`unsafe` 属性语法也有调整。
- 对 `static mut` 的引用受到更严格限制，优先使用 `Atomic*`、`Mutex` 或明确的 unsafe 封装。
- `std::env::set_var` 和 `remove_var` 在 2024 Edition 中标记为 unsafe，因为修改进程环境变量与其他线程并发读取可能产生未定义行为；测试中尽量通过参数或配置注入。
- `if let` 临时值的析构时机调整，涉及锁守卫、`RefCell` 借用守卫时要检查作用域。
- 返回位置 `impl Trait` 默认捕获所有输入生命周期；需要精确控制时使用 `+ use<...>` 语法。

这些规则的共同目标是让并发、FFI 和生命周期行为更明确。新项目直接使用 2024 Edition；迁移旧项目时先让 `cargo check` 通过，再逐项处理行为变化。

## 12. 参考与继续阅读

- [The Rust Programming Language（官方 Book）](https://doc.rust-lang.org/book/)
- [Rust 2024 Edition Guide](https://doc.rust-lang.org/edition-guide/rust-2024/index.html)
- [The Cargo Book](https://doc.rust-lang.org/cargo/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [std::error::Error](https://doc.rust-lang.org/std/error/trait.Error.html)

截至 2026-12 核对，以上链接指向 Rust 官方文档；完整示例已在本地 Rust 1.99.1 工具链上用 `cargo test` 和 `cargo run` 验证。升级工具链后，建议重新运行 `cargo test` 和 `cargo clippy -- -D warnings`。
