---
title: "Java SPI实践"
date: 2025-07-29T15:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: false
categories: ["技术/java/基础"]
tags: ["java"]
---

## Java SPI 实践：从 `ServiceLoader` 到模块化服务

> 版本基线（截至 2026-12 核对）：SPI 的核心 API 是 `java.util.ServiceLoader`，类路径发现机制自 Java 6 起提供；`stream()`、`findFirst()`、`reload()`、`ServiceLoader.Provider` 以及模块化的 `provides`/`uses` 自 Java 9 起可用。本文的 API 语义以 Java SE 25 官方 Javadoc 为准；完整示例已在本地 JDK 17.0.10 上用 classpath 和 module-path 两种方式编译运行。

Java SPI（Service Provider Interface，服务提供者接口）解决的是“调用方只依赖接口，运行时再发现具体实现”的问题。它不是依赖注入容器，也不是插件生命周期框架；它是一套由 JDK 提供的、基于服务接口和提供者配置的发现机制。理解它的边界，比记住 `META-INF/services` 这个路径更重要。

## 一、四个角色

1. **服务接口（Service）**：调用方和实现方共同依赖的接口或抽象类，例如 `java.sql.Driver`、`javax.xml.parsers.DocumentBuilderFactory`，或者业务中的 `PaymentService`。
2. **服务提供者（Provider）**：实现服务接口的具体类，例如 `com.example.alipay.AlipayService`。
3. **提供者配置（Provider Configuration）**：类路径下的 `META-INF/services/<服务接口二进制名>` 文件，或者模块描述符中的 `provides ... with ...` 指令。
4. **服务加载器（ServiceLoader）**：按服务类型查找、实例化并缓存提供者的工具。

一句话概括：**服务接口定义契约，提供者实现契约，配置声明“谁提供这个契约”，`ServiceLoader` 在运行时完成发现和实例化。**

### 运行时序

```mermaid
sequenceDiagram
    autonumber
    participant App as 调用方
    participant SL as ServiceLoader
    participant CP as 类路径或模块层
    participant P as 提供者

    App->>SL: ServiceLoader.load(PaymentService.class)
    Note over SL: 此时只创建加载器，不实例化提供者
    App->>SL: stream() / iterator() / findFirst()
    SL->>CP: 查找 META-INF/services 或模块 provides
    CP-->>SL: 返回提供者类名或模块描述
    SL->>P: 调用 public 无参构造器或 static provider() 工厂
    P-->>SL: 返回实例
    SL-->>App: 返回 PaymentService（并缓存）
```

关键点是“懒发现、懒实例化”：`ServiceLoader.load(...)` 本身不会把实现类都创建出来；只有迭代、调用 `findFirst()`，或者调用 `Provider.get()` 时才会触发相应提供者的加载和实例化。

## 二、类路径方式：最小可运行示例

下面三个项目可以放在同一个目录下，用 `javac` 直接编译；不需要 Maven 也能验证 SPI 的完整链路。为了贴近真实工程，接口、实现和调用方分别放在不同的包中。

### 1. 定义服务接口

`src/com/example/payment/PaymentService.java`：

```java
package com.example.payment;

import java.math.BigDecimal;

public interface PaymentService {
    boolean pay(BigDecimal amount);
    String getProviderName();
}
```

接口只放业务契约，不依赖任何具体支付实现。实际项目中通常把它放进独立的 `payment-api` 构件，调用方只编译依赖这个构件。

### 2. 实现支付宝提供者

`src/com/example/alipay/AlipayService.java`：

```java
package com.example.alipay;

import com.example.payment.PaymentService;
import java.math.BigDecimal;

public class AlipayService implements PaymentService {
    @Override
    public boolean pay(BigDecimal amount) {
        System.out.println("使用支付宝支付了 " + amount + " 元。");
        return true;
    }

    @Override
    public String getProviderName() {
        return "Alipay";
    }
}
```

提供者类必须是 `public`，不能是非静态内部类；类路径方式下需要可访问的 `public` 无参构造器。这里没有显式写构造器，编译器会生成默认的 public 无参构造器。

### 3. 创建提供者配置文件

配置文件必须位于提供者 JAR（或输出目录）的 `META-INF/services/` 下，文件名是服务接口的全限定二进制名：

```text
META-INF/services/com.example.payment.PaymentService
```

文件内容每行一个提供者类名：

```text
com.example.alipay.AlipayService
```

文件使用 UTF-8 编码；空行、名称两侧的空白以及 `#` 后面的注释会被忽略。同一个提供者被重复列出时只保留一次。

### 4. 编写调用方

`src/com/example/app/MainApplication.java`：

```java
package com.example.app;

import com.example.payment.PaymentService;
import java.math.BigDecimal;
import java.util.List;
import java.util.ServiceLoader;

public class MainApplication {
    public static void main(String[] args) {
        ServiceLoader<PaymentService> loader = ServiceLoader.load(PaymentService.class);
        List<PaymentService> services = loader.stream()
                .map(ServiceLoader.Provider::get)
                .toList();

        System.out.println("在Classpath中发现以下支付服务:");
        for (PaymentService service : services) {
            System.out.println("- " + service.getProviderName());
        }

        System.out.println("\n尝试使用支付宝支付...");
        PaymentService alipay = services.stream()
                .filter(s -> "Alipay".equals(s.getProviderName()))
                .findFirst()
                .orElseThrow(() -> new IllegalStateException("未找到支付宝支付服务"));
        alipay.pay(new BigDecimal("199.99"));
    }
}
```

调用方只导入 `PaymentService`，编译时不需要知道 `AlipayService` 的存在。`stream().map(Provider::get).toList()` 会把当前发现的提供者全部实例化一次；如果提供者初始化很重，应先按 `Provider.type()` 或元数据筛选，再调用 `get()`。

### 5. 编译并运行

Linux/macOS：

```bash
mkdir -p out/api out/alipay/META-INF/services out/app
javac -encoding UTF-8 -d out/api src/com/example/payment/PaymentService.java
javac -encoding UTF-8 -cp out/api -d out/alipay src/com/example/alipay/AlipayService.java
printf '%s\n' com.example.alipay.AlipayService \
  > out/alipay/META-INF/services/com.example.payment.PaymentService
javac -encoding UTF-8 -cp out/api -d out/app src/com/example/app/MainApplication.java
java -cp "out/app:out/api:out/alipay" com.example.app.MainApplication
```

Windows PowerShell 的类路径分隔符是 `;`，写入配置时也要避免 UTF-8 BOM：

```powershell
javac -encoding UTF-8 -d out/api src/com/example/payment/PaymentService.java
javac -encoding UTF-8 -cp out/api -d out/alipay src/com/example/alipay/AlipayService.java
New-Item -ItemType Directory -Force out/alipay/META-INF/services | Out-Null
Set-Content -Encoding ascii out/alipay/META-INF/services/com.example.payment.PaymentService "com.example.alipay.AlipayService"
javac -encoding UTF-8 -cp out/api -d out/app src/com/example/app/MainApplication.java
java -cp "out/app;out/api;out/alipay" com.example.app.MainApplication
```

预期输出：

```text
在Classpath中发现以下支付服务:
- Alipay

尝试使用支付宝支付...
使用支付宝支付了 199.99 元。
```

### 6. 增加微信支付，不修改调用方

再增加一个 `WeChatPayService`，并放入独立的 `out/wechat` 输出目录：

```java
package com.example.wechat;

import com.example.payment.PaymentService;
import java.math.BigDecimal;

public class WeChatPayService implements PaymentService {
    @Override
    public boolean pay(BigDecimal amount) {
        System.out.println("使用微信支付了 " + amount + " 元。");
        return true;
    }

    @Override
    public String getProviderName() {
        return "WeChat Pay";
    }
}
```

配置文件 `out/wechat/META-INF/services/com.example.payment.PaymentService`：

```text
com.example.wechat.WeChatPayService
```

编译并把它加入运行时类路径：

```bash
javac -encoding UTF-8 -cp out/api -d out/wechat src/com/example/wechat/WeChatPayService.java
java -cp "out/app:out/api:out/alipay:out/wechat" com.example.app.MainApplication
```

预期输出：

```text
在Classpath中发现以下支付服务:
- Alipay
- WeChat Pay

尝试使用支付宝支付...
使用支付宝支付了 199.99 元。
```

调用方和接口的源码都没有改动，变化只发生在运行时类路径和提供者配置。这就是 SPI 的可插拔性，但要注意：**可插拔的是“发现和绑定”，不是“业务语义”**。如果新增实现需要新的排序规则、配置项或健康检查，仍应在接口或调用方设计明确的策略。

### 7. Maven 坐标与依赖范围

用 Maven 组织时，推荐拆成三个模块：

```text
payment-parent/
├── payment-api/          # 只含接口和 DTO
├── alipay-provider/      # 依赖 payment-api，提供实现和 META-INF/services
└── main-app/             # 编译依赖 payment-api，runtime 依赖 alipay-provider
```

`alipay-provider/pom.xml` 的依赖部分：

```xml
<dependency>
  <groupId>com.example</groupId>
  <artifactId>payment-api</artifactId>
  <version>1.0.0</version>
</dependency>
```

`main-app/pom.xml` 中把实现放到 `runtime` 范围：

```xml
<dependency>
  <groupId>com.example</groupId>
  <artifactId>payment-api</artifactId>
  <version>1.0.0</version>
</dependency>
<dependency>
  <groupId>com.example</groupId>
  <artifactId>alipay-provider</artifactId>
  <version>1.0.0</version>
  <scope>runtime</scope>
</dependency>
```

`runtime` 范围让调用方在编译期只能看到接口，减少误用具体实现类的机会；运行时 Maven 会把提供者 JAR 放进类路径，`ServiceLoader` 才能读到 `META-INF/services`。如果使用 Spring Boot 的可执行 JAR，需要确认提供者资源被正确打包进 `BOOT-INF/lib` 或 `BOOT-INF/classes`，而不是在打包插件中被过滤掉。

## 三、模块路径方式：`provides` 与 `uses`

Java 9 之后，SPI 可以不依赖 `META-INF/services`，而是由模块描述符声明。模块化方式把“提供什么服务”和“使用什么服务”写进模块系统，适合强封装的应用。

目录结构（`--module-source-path` 要求目录名与模块名一致）：

```text
src/
├── com.example.payment.api/
│   ├── module-info.java
│   └── com/example/payment/PaymentService.java
├── com.example.alipay/
│   ├── module-info.java
│   └── com/example/alipay/AlipayService.java
├── com.example.wechat/
│   ├── module-info.java
│   └── com/example/wechat/WeChatPayService.java
└── com.example.app/
    ├── module-info.java
    └── com/example/app/MainApplication.java
```

接口模块 `com.example.payment.api/module-info.java`：

```java
module com.example.payment.api {
    exports com.example.payment;
}
```

提供者模块 `com.example.alipay/module-info.java`：

```java
module com.example.alipay {
    requires com.example.payment.api;
    provides com.example.payment.PaymentService
        with com.example.alipay.AlipayService;
}
```

调用方模块 `com.example.app/module-info.java`：

```java
module com.example.app {
    requires com.example.payment.api;
    uses com.example.payment.PaymentService;
}
```

调用方代码与前面的 `MainApplication` 相同，只是模块路径运行时不需要 `META-INF/services`。编译和运行：

```bash
javac -encoding UTF-8 -d out \
  --module-source-path src \
  -m com.example.payment.api,com.example.alipay,com.example.wechat,com.example.app
java --module-path out -m com.example.app/com.example.app.MainApplication
```

在 JDK 17 上实测，`ServiceLoader` 能发现两个模块提供的实现；模块在同一层中的发现顺序没有规范保证，本次输出顺序可能与类路径示例不同，因此业务代码不要依赖“第一个就是默认实现”，而应按 `getProviderName()` 或专门的选择策略显式挑选。

模块化方式有几个容易忽略的约束：

- 调用方模块必须声明 `uses <服务接口>`；否则 `ServiceLoader.load(...)` 会抛出 `ServiceConfigurationError`。只写 `requires` 不够。
- 提供者模块必须声明 `provides <服务接口> with <提供者>`；服务接口所在的模块必须被提供者模块 `requires`。
- 提供者类本身必须是 `public`，且不能是非静态内部类；模块提供者可以使用 `public static provider()` 工厂方法，工厂返回类型必须可赋值给服务类型。
- 模块方式下，提供者包不需要 `exports`，模块系统可以保持实现包封装；这也是模块化 SPI 相比类路径方式的一个优势。
- `ServiceLoader.load(ModuleLayer.boot(), PaymentService.class)` 只从指定模块层及其祖先查找，不会扫描类路径；`ServiceLoader.load(PaymentService.class)` 使用当前线程上下文类加载器，可能同时看到命名模块和未命名模块。

## 四、懒加载、缓存、线程安全与错误处理

### 1. 懒加载的真实含义

```java
ServiceLoader<PaymentService> loader = ServiceLoader.load(PaymentService.class);
// 到这里通常还没有实例化任何提供者

loader.stream()
      .filter(p -> p.type().getName().contains("Alipay"))
      .map(ServiceLoader.Provider::get)
      .findFirst();
```

`Provider.type()` 只暴露提供者类型，不需要实例化；`Provider.get()` 才会创建实例。`findFirst()` 会加载并实例化第一个提供者，找不到时返回 `Optional.empty()`，不会抛“没有实现”的业务异常。`iterator()` 和增强 `for` 循环则会在遍历过程中逐个实例化。

同一个 `ServiceLoader` 实例会缓存已经加载的提供者：再次迭代时先返回缓存实例，再继续发现剩余提供者。因此，**同一个 loader 迭代两次通常拿到的是同一批对象**，不是每次都新建。需要重新发现时调用 `loader.reload()`，但要丢弃旧迭代器，并注意 `reload()` 后旧迭代器可能抛 `ConcurrentModificationException`。

### 2. 线程安全

`ServiceLoader` 的官方文档明确说明：**实例本身不是线程安全的**。不要让多个线程共享同一个 loader 并同时迭代；可以在启动阶段单线程完成发现并把实例放入不可变列表，或让每个线程使用自己的 loader。还要避免把 loader 作为 VM 级全局缓存：不同线程上下文类加载器可能看到不同的提供者，长期持有还可能造成类加载器泄漏。

旧文把发现过程写成 `Class.forName().newInstance()`；`Class.newInstance()` 自 Java 9 起已经弃用，现代 JDK 由 `ServiceLoader` 内部完成类加载、构造器调用或 `provider()` 工厂调用。业务代码应依赖 `ServiceLoader`/`Provider.get()`，不要自己用已弃用的反射 API 复制这套逻辑。

### 3. 错误模型

- 没有任何提供者：`iterator()` 为空，`findFirst()` 返回 `Optional.empty()`。调用方应给出明确的“未安装提供者”提示。
- 配置格式错误、类不存在、类不是服务接口的实现、缺少 public 无参构造器、构造器抛异常：通常抛出 `ServiceConfigurationError`。这个错误可能在 `hasNext()`、`next()`、`stream()` 的终端操作或 `Provider.get()` 时发生，不保证在 `load()` 时立即暴露。
- 提供者内部抛出的运行时异常会从 `Provider.get()` 或迭代过程中传播出来。若希望“坏插件不影响其他插件”，需要逐个提供者做隔离并记录失败，而不是假设 `ServiceLoader` 会替你跳过坏实现。

## 五、典型应用与边界

### JDBC

`java.sql.Driver` 是经典 SPI：驱动 JAR 通过 `META-INF/services/java.sql.Driver` 声明驱动类，`DriverManager` 在初始化时使用服务发现加载驱动。JDBC 4.0 之后，只要驱动 JAR 在类路径上，通常不需要再写 `Class.forName("com.mysql.cj.jdbc.Driver")`。模块化驱动则通过 `provides java.sql.Driver with ...` 声明。

### 日志、序列化和插件系统

SLF4J 的绑定、JAXP 的 `DocumentBuilderFactory`、Servlet 容器初始化器、部分序列化框架都使用 SPI 思想。但要注意：**很多框架有自己的扩展机制**。例如 Dubbo 的扩展点带有名称、优先级和激活条件，Spring 的 Bean 管理支持作用域、依赖注入和生命周期回调；它们并不是简单地对 `ServiceLoader` 的封装。学习 SPI 有助于理解这些框架的“按接口发现实现”部分，但不能把 SPI 当成完整的插件容器。

### SPI 与依赖注入的分工

- SPI：适合“一个接口、多个实现、运行时按类路径或模块发现”的场景，例如数据库驱动、日志门面、文件格式解析器。
- 依赖注入：适合需要构造器参数、配置、作用域、拦截器、生命周期和测试替换的对象图。
- 两者可以组合：用 SPI 发现提供者工厂，再由 DI 容器把工厂产出的对象纳入容器管理。不要让提供者自己读取全局配置或创建重量级连接，否则可测试性和生命周期管理都会变差。

## 六、最佳实践清单

1. **接口保持窄而稳定**：只暴露调用方真正需要的能力；需要工厂时，把 `Service` 设计成工厂接口，而不是让每个实现都在构造阶段完成昂贵初始化。
2. **提供者保持无状态或明确生命周期**：SPI 可能返回单例缓存实例，也可能被多次创建；需要 `close()` 的资源要在接口中定义生命周期，并由调用方统一管理。
3. **实现选择显式化**：有多个提供者时，按名称、版本、能力或优先级选择；不要依赖类路径顺序。`ServiceLoader` 不提供“默认实现”语义。
4. **懒加载用于筛选，不要用来隐藏初始化失败**：先用 `Provider.type()` 筛选，再 `get()`；对 `ServiceConfigurationError` 给出可定位的错误信息，包括服务接口名和配置文件位置。
5. **运行时依赖放 `runtime` 范围**：调用方编译期只依赖 API；打包后验证 `META-INF/services` 确实存在，尤其是 shaded/uber JAR。
6. **模块化项目写全 `uses`/`provides`**：并在集成测试中从模块路径启动一次，避免只在 IDE 的类路径模式下通过。
7. **测试“没有提供者”和“坏提供者”**：这两条路径比正常路径更容易在升级或打包后出问题。

## 七、排查清单

| 现象 | 优先检查 |
| --- | --- |
| `findFirst()` 为空 | 服务接口全限定名是否与文件名完全一致；提供者 JAR 是否在运行时类路径；资源是否被 Maven shade/Spring Boot 打包过滤 |
| `ServiceConfigurationError: ... not a subtype` | 配置里写的是接口名、内部类名，或提供者没有实现服务接口 |
| `ServiceConfigurationError: ... no public no-arg constructor` | 提供者缺少 public 无参构造器，或类本身不是 public |
| 模块路径下找不到实现 | 调用方模块是否 `uses`；提供者模块是否 `provides`；提供者模块是否被加入 `--module-path` 或 `--add-modules` |
| 第二次迭代拿到旧对象 | 这是 `ServiceLoader` 的缓存语义；需要重新发现时调用 `reload()`，或创建新的 loader |
| 类加载器泄漏 | 是否把 loader 缓存在静态字段；是否在容器热部署后仍持有旧应用的类加载器 |

## 八、参考

- [Java SE 25 `ServiceLoader` Javadoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ServiceLoader.html)
- [`ServiceLoader.Provider` Javadoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ServiceLoader.Provider.html)
- [Java SE 25 `java` 命令文档（模块路径与启动）](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
- [Oracle Java Tutorials: Service Providers](https://docs.oracle.com/javase/tutorial/ext/basics/spi.html)
- [JDK `java.sql.Driver` Javadoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/Driver.html)

> 验证记录：2026-12 在 Windows + JDK 17.0.10 上分别执行了类路径示例（先只放 Alipay，再加入 WeChat）和 module-path 示例，均编译运行成功；模块示例的输出顺序在不同 JVM 上可能变化。示例刻意不依赖具体数据库或支付网络服务。
