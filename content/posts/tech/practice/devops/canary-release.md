---
title: "灰度发布实践"
date: 2025-09-18T13:50:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/实践/研发效能"]
tags: ["研发效能"]
---

## 灰度发布实践

灰度发布通常用来渐进式地将流量从旧版本切换到新版本，以验证新版本的稳定性和性能。

我们来详细讲解在Kubernetes（K8s）中实施灰度发布的完整流程。这篇解答将覆盖**核心概念、不同实现方式、研发层面的具体实操、以及如何通过自研CD程序调用K8s API来自动化灰度发布和验证**。

> **审校提示（截至 2026-12 核对）**：Kubernetes 社区的 **Ingress-NGINX 已于 2026 年 3 月退役**，之后不再有功能发布或安全修复；下面保留其注解示例，只用于理解灰度概念和迁移旧配置，不应作为新集群的选型。新设计应优先使用 **Gateway API** 加受支持的实现，并配合 Argo Rollouts/Flagger 等渐进式交付控制器。原文开头“Service 同时选中 v1/v2”的示例不能精确分流，后文虽已修正，落地时仍必须用独立 Service；详见文末“2026 审校：从退役注解迁移到 Gateway API 与可验证的渐进式交付”。

-----

### 第一部分：核心概念理解

#### 什么是灰度发布（Canary Release）？

灰度发布是一种**风险极低**的线上发布策略。它不是一次性将所有流量都切换到新版本，而是先引入一小部分流量（比如1%、5%）到新版本上。新版本和旧版本（稳定版）会同时在线运行。然后，通过观察新版本在真实流量下的核心业务指标（如错误率、延迟、CPU/内存使用率等），来判断其是否稳定。

如果指标正常，则逐步增大切到新版本的流量比例（如10% -\> 50% -\> 100%）。如果指标出现异常，可以立刻将所有流量切回旧版本，从而将风险和影响范围控制在最小。

#### K8s中灰度发布的核心机制

在K8s中，实现灰度发布的核心是**流量切分（Traffic Splitting）**。我们需要一个机制，能够精确地控制到达新、旧两个版本应用的请求流量比例。

与K8s自身的`RollingUpdate`（滚动更新）策略不同：

  * **滚动更新**：是Pod级别的实例替换。它会逐个停止旧的Pod，启动新的Pod。在更新过程中，流量是随机打到新旧Pod上的，你**无法精确控制流量比例**（只能通过新旧Pod数量的比例来近似控制），且回滚较慢。
  * **灰度发布**：是应用级别的流量调度。新旧两个版本的应用（通常是两组独立的Pod）**同时稳定运行**，通过上层的流量治理工具来精确分配流量。它将**应用部署**和**流量发布**这两个过程解耦，提供了更大的灵活性和安全性。

-----

### 第二部分：研发层面的具体实操

在K8s中，单纯使用原生的`Deployment`和`Service`资源很难做到精细的流量控制。因此，业界主流的实现方式是借助**Ingress Controller**或**服务网格（Service Mesh）**。

为了理解注解式流量的历史用法，这里以 **Ingress-NGINX**（已退役，详见文末）为例；新集群不要把这段当作首选方案。

#### 准备工作

1.  **一个K8s集群**，并已安装 **Ingress-NGINX Controller**。
2.  **一个应用**，打包成两个不同版本的Docker镜像，例如 `myapp:v1` (稳定版) 和 `myapp:v2` (灰度版)。
3.  `kubectl` 命令行工具。

#### 实操步骤

假设我们有一个稳定运行的应用v1。

**第1步：部署稳定版应用 (v1)**

我们需要一个`Deployment`来管理v1的Pod，和一个`Service`将这些Pod暴露出来。

`stable-deployment-v1.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-v1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: v1
  template:
    metadata:
      labels:
        app: myapp
        version: v1
    spec:
      containers:
      - name: myapp
        image: myapp:v1
        ports:
        - containerPort: 80
```

`service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
  selector:
    # 这个Selector非常关键，它同时选中了v1和后续的v2
    app: myapp
```

  * **注意**：`Service`的`selector`只选择了`app: myapp`，这是一个**通用标签**，目的是让这个Service能同时发现v1和v2的Pod。版本的区分将交由Ingress来处理。

**第2步：部署灰度版应用 (v2)**

现在，我们部署新版本v2。它是一个独立的`Deployment`，但使用与v1相同的`app: myapp`标签，以便被同一个`Service`发现。

`canary-deployment-v2.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-v2
spec:
  replicas: 1 # 灰度版本通常初始副本数较少
  selector:
    matchLabels:
      app: myapp
      version: v2
  template:
    metadata:
      labels:
        app: myapp
        version: v2
    spec:
      containers:
      - name: myapp
        image: myapp:v2
        ports:
        - containerPort: 80
```

执行`kubectl apply`部署v1和v2后，`myapp-service`现在会同时代理到v1和v2的Pod。

**第3步：通过Ingress实现流量切分（核心步骤）**

这是实现灰度的关键。我们需要创建两个`Ingress`资源：一个用于主流量，一个用于灰度流量。

`ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress-stable
  annotations:
    # 这是标准的Ingress配置，指向我们的主Service
    kubernetes.io/ingress.class: "nginx"
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: myapp-service
            port:
              number: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress-canary
  annotations:
    kubernetes.io/ingress.class: "nginx"
    # 关键的Canary注解
    nginx.ingress.kubernetes.io/canary: "true"
    # 按权重切分10%的流量到灰度版本
    nginx.ingress.kubernetes.io/canary-weight: "10" 
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            # 注意：这里的service和stable用的是同一个
            # Ingress Controller会根据注解将流量路由到不同版本的Pod
            name: myapp-service 
            port:
              number: 80
```

**注解解释：**

  * `nginx.ingress.kubernetes.io/canary: "true"`：告诉Ingress-NGINX这是一个灰度规则。
  * `nginx.ingress.kubernetes.io/canary-weight: "10"`：将10%的流量发送到这个Ingress规则所定义的后端。由于这个Ingress我们后续会关联到v2版本，所以相当于10%的流量会到v2。

**但是，上面的配置还有一个问题**：两个Ingress都指向同一个`Service`，而`Service`会随机负载均衡到v1和v2的Pod。我们如何让灰度Ingress的流量**只**到达v2的Pod呢？

**答案是：我们需要为v1和v2创建独立的Service。**

**修正后的最佳实践：**

1.  **为v1和v2创建各自的Service**

      * `myapp-service-v1` -\> `selector: {app: myapp, version: v1}`
      * `myapp-service-v2` -\> `selector: {app: myapp, version: v2}`

2.  **修改Ingress配置**

      * `myapp-ingress-stable` 的 `backend.service.name` 指向 `myapp-service-v1`。
      * `myapp-ingress-canary` 的 `backend.service.name` 指向 `myapp-service-v2`。

这样，流量路径就非常清晰了：

  * 90%的流量 -\> `myapp-ingress-stable` -\> `myapp-service-v1` -\> `v1 Pods`
  * 10%的流量 -\> `myapp-ingress-canary` -\> `myapp-service-v2` -\> `v2 Pods`

**灰度发布流程：**

1.  **初始状态**: 只有`stable`的`Deployment`, `Service`和`Ingress`。
2.  **开始灰度**: 部署`canary`的`Deployment(v2)`和`Service(v2)`。然后部署`canary`的`Ingress`，并将`canary-weight`设置为一个较小的值（如5）。
3.  **监控验证**: 观察v2版本的日志、监控指标。
4.  **增加流量**: 如果一切正常，通过`kubectl edit ingress myapp-ingress-canary`或`kubectl patch`命令，逐步调大`canary-weight`的值（如20 -\> 50）。在每个阶段都留出足够的观察时间。
5.  **全量发布**: 将`canary-weight`调整为`100`。此时所有流量都进入v2。观察一段时间确认稳定。
6.  **清理旧版**: 将`stable`的`Ingress`的`backend`指向`myapp-service-v2`，然后删除`canary`的`Ingress`。最后，安全地删除v1的`Deployment`和`Service`。v2正式成为新的v1。

-----

### 第三部分：自研CD程序调用K8s API实现自动化

现在，我们把上述手动流程，用一个自己编写的CD程序（例如用Go或Python）来自动化。

这个程序的核心是与K8s API Server进行交互。你需要使用相应的K8s客户端库（如Go的`client-go`，Python的`kubernetes`）。

#### 自动化灰度流程设计

```
CD程序启动 ->
  1. 部署新版本(v2)的Deployment和Service ->
  2. 创建灰度Ingress，设置初始权重(weight=5) ->
  3. 进入监控循环 (Loop):
     a. 等待一个观察周期 (如5分钟)
     b. [验证环节] 调用监控系统API (如Prometheus) 获取v2版本的核心指标
     c. 判断指标是否健康:
        - 如果健康:
            - 增加灰度权重 (weight += 10)
            - 调用K8s API更新灰度Ingress的annotations
            - 如果权重已达100，跳出循环，进入全量步骤
        - 如果不健康:
            - [回滚] 调用K8s API将灰度Ingress权重设为0
            - 发送告警
            - 退出程序
  4. [全量发布] 更新主Ingress指向v2的Service ->
  5. [清理] 删除灰度Ingress和旧版本(v1)的Deployment/Service ->
  6. 发布成功
```

#### 调用K8s API的关键操作

假设使用Python客户端库：

```python
from kubernetes import client, config

# 加载K8s配置 (in-cluster or from kubeconfig)
config.load_kube_config()
networking_v1_api = client.NetworkingV1Api()
apps_v1_api = client.AppsV1Api()

# 示例：更新灰度Ingress的权重
def update_canary_weight(ingress_name, namespace, new_weight):
    try:
        # 1. 获取当前的Ingress对象
        ingress = networking_v1_api.read_namespaced_ingress(name=ingress_name, namespace=namespace)
        
        # 2. 修改annotations
        ingress.metadata.annotations["nginx.ingress.kubernetes.io/canary-weight"] = str(new_weight)
        
        # 3. 使用patch或replace方法更新对象
        api_response = networking_v1_api.patch_namespaced_ingress(
            name=ingress_name,
            namespace=namespace,
            body=ingress
        )
        print(f"Ingress {ingress_name} weight updated to {new_weight}")
    except client.ApiException as e:
        print(f"Error updating ingress: {e}")
        # 触发回滚逻辑
```

其他操作类似：

  * **部署Deployment**: 使用`apps_v1_api.create_namespaced_deployment(...)`
  * **删除Deployment**: 使用`apps_v1_api.delete_namespaced_deployment(...)`
  * **创建/删除Service**: 使用`client.CoreV1Api()`对应的方法。

#### 如何自动化验证？

这是灰度发布成败的关键。你的CD程序必须能够量化地判断新版本是否“健康”。

1.  **数据源**: 最常用的是**Prometheus**。你需要确保你的应用和Ingress Controller都暴露了Prometheus格式的指标。
2.  **关键指标 (Golden Signals)**:
      * **延迟 (Latency)**: v2版本的P95/P99请求延迟是否在可接受范围内。
      * **错误率 (Errors)**: v2版本的HTTP 5xx错误率是否急剧上升。
      * **流量 (Traffic)**: v2版本的QPS是否符合预期权重。
      * **饱和度 (Saturation)**: v2 Pod的CPU和内存使用率是否过高。
3.  **验证逻辑**:
      * **定义基线**: 在灰度开始前，获取v1稳定版本的对应指标作为基线。
      * **设定阈值**: 定义一个可接受的偏离范围。例如，“v2的错误率不能超过v1的1.5倍”或“P99延迟不能超过200ms”。
      * **API查询**: CD程序在每个观察周期，通过HTTP请求查询Prometheus的API（PromQL）。
          * 查询v2错误率: `sum(rate(nginx_ingress_controller_requests{service="myapp-service-v2", status=~"5.*"}[1m])) / sum(rate(nginx_ingress_controller_requests{service="myapp-service-v2"}[1m]))`
          * 查询v2延迟: `histogram_quantile(0.99, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{service="myapp-service-v2"}[5m])) by (le))`
      * **程序化决策**: CD程序比较查询结果和阈值，如果超出阈值，则自动执行回滚操作（将`canary-weight`设为0）。

### 总结与高级实践

  * **核心思想**: 将\*\*部署（上线代码）**与**发布（切换流量）\*\*解耦，通过精细化的流量控制来管理风险。
  * **自动化是关键**: 手动执行灰度发布容易出错且效率低下。一个集成了K8s API调用和监控系统API查询的自动化CD平台是实现可靠灰度发布的必要条件。
  * **更高级的工具**:
      * **服务网格 (Service Mesh)**: 如Istio, Linkerd。它们在7层提供了更强大的流量治理能力，可以实现基于用户请求头（如`user-agent`, `cookie`）、用户ID等更复杂的灰度策略，而不仅仅是权重。
      * **渐进式交付工具**: 如**Argo Rollouts**, **Flagger**。这些工具是K8s上的开源项目，它们封装了上面我们讨论的所有自动化逻辑（部署新版、修改Ingress/Service Mesh、查询监控、自动决策），你只需要通过声明式的YAML来定义灰度策略即可，无需自己编写复杂的CD程序。**对于大多数团队来说，直接使用这类工具是更推荐的最佳实践。**

## 2026 审校：从退役注解迁移到 Gateway API 与可验证的渐进式交付

### 1. 先更新工具事实，再谈灰度

截至 2026-12 核对：Kubernetes 官方在 2025-11-11 宣布 Ingress-NGINX 进入退役流程，2026 年 3 月后不再提供后续发布、缺陷修复或新的安全修复；既有安装和镜像仍可继续运行，但既有部署不会因此自动获得维护。官方建议迁移到 [Gateway API](https://gateway-api.sigs.k8s.io/) 或其他受维护的入口实现；官方的 [Ingress-NGINX 退役说明](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) 以及 [2026-02 的迁移注意事项](https://kubernetes.io/blog/2026/02/27/ingress-nginx-before-you-migrate/) 是核对此事实的入口。**Ingress API 本身没有被宣布退役**；退役的是社区维护的 `kubernetes/ingress-nginx` 控制器。如果暂时保留旧配置，至少盘点所有 `nginx.ingress.kubernetes.io/*` 注解、snippet、lua、TCP/UDP ConfigMap 和自定义模板，评估替换实现是否等价，不要只做 YAML 字段改名。

Gateway API 在 2026 年继续演进：v1.5 把 ListenerSet、TLSRoute、HTTPRoute CORS 等推进到 Standard，v1.6.0（2026-06-30）让 TCPRoute/UDPRoute 进入 Standard；部署前请查所选实现支持的 Gateway API 版本、conformance profile 与 CRD 安装情况，而不是假设 v1.6 的所有字段在每个控制器上都已可用。迁移可先用官方 `ingress2gateway`，例如 `ingress2gateway print --providers=ingress-nginx --input-file ingress.yaml`，得到候选 Gateway/HTTPRoute；工具会尽量转换支持的行为并报告无法自动翻译的注解，仍需人工核对路由、TLS、默认后端和外部流量入口。参考 [Ingress2Gateway 1.0 发布说明](https://kubernetes.io/zh-cn/blog/2026/03/20/ingress2gateway-1-0-release/) 与 [项目 Usage](https://github.com/kubernetes-sigs/ingress2gateway)。

旧 Ingress-NGINX 还有几个容易在迁移中变成事故的语义差异：启用 regex 后路径可能按前缀且不区分大小写匹配，`use-regex` 和 `rewrite-target` 的影响范围可能扩散到同一 host 的其它 Ingress，缺末尾斜杠会自动 301，URL 的点段/重复斜杠归一化也不同。迁移测试必须用真实 URL 样例对这些边界做差分，而不是只看 `kubectl get` 显示 Ready。

### 2. 用 Gateway API 精确分流

核心对象只有三类：`Gateway` 定义入口监听器，`HTTPRoute` 定义匹配和权重，两个独立 `Service` 分别选择 v1/v2 Pod。下面所有 YAML 都是结构示意；部署时替换 `gatewayClassName`、镜像、端口和域名，并确认所选 Gateway 实现支持 `weight`。

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: myapp-gateway
spec:
  gatewayClassName: REPLACE_WITH_INSTALLED_CLASS
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      hostname: myapp.example.com
      allowedRoutes:
        namespaces:
          from: Same
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: myapp-route
spec:
  parentRefs:
    - name: myapp-gateway
  hostnames:
    - myapp.example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: myapp-service-v1
          port: 80
          weight: 90
        - name: myapp-service-v2
          port: 80
          weight: 10
```

`weight` 是相对权重，不是“每个用户固定分组”：不同请求可能落到不同版本，同一连接的 keep-alive/HTTP2/WebSocket 流不会因为后来调权重而被逐条重新分流，长连接会继续停在旧版本直到断开。缓存、移动端长轮询、重试和未带版本标签的异步任务也不受这个比例控制。因此：

- 做用户/租户级体验验证时，用请求头或 Cookie 选路，并确保边缘层清理客户端伪造的内部灰度头；不要把仅靠权重得到的“10% 用户”当作受控灰度人群。
- 做业务指标比较时，服务端在指标上同时带上 `version`、`route`、`status`、依赖错误等标签；只有入口 controller 的聚合 QPS 不够，因为它不告诉你 v2 内部哪条依赖失败，也无法覆盖不经过入口的后台任务。
- 数据库迁移采用 expand/contract：先加兼容字段/双写，再切读，最后清理旧字段。应用代码可回滚不等于数据库变更可回滚；缓存键、消息 schema、外部回调也保持新旧版本双向兼容。
- 后台消费者、定时任务、长连接、批处理和搜索重建不会因 HTTP 权重自动灰度，需独立的版本化队列、消费者灰度开关或影子执行，并在发布计划里单列。

### 3. 用声明式控制器替代手写“改注解循环”

原文第三部分的 Python 循环抓住了“观测—判断—推进/回退”的本质，但自己操作 Ingress annotation 会遇到控制器版本差异、并发写覆盖、状态丢失、重启后不知道灰度进行到哪一步等问题。原代码还把整个 Ingress 对象传给 `patch_namespaced_ingress`，这不是最小更新，也不适合并发调权；生产上应使用服务端 PATCH、检查 `resourceVersion`/冲突或改用声明式控制器。

[Argo Rollouts](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/) 用 `Rollout` 代替 `Deployment`，通过 `steps` 控制权重和暂停，通过 `AnalysisTemplate` 查询 Prometheus，失败时自动中止并回退流量；Flagger 则通过 Canary CRD 与流量提供者协作。无论选哪个，都应先确认它是否原生支持你的 Gateway 实现/版本、安装对应 CRD，再把 `stableService`、`canaryService`、路由资源和指标地址接好；不要把某版本的 `trafficRouting` 插件字段直接抄进所有集群。

一个只表达分析策略的 `AnalysisTemplate` 骨架如下（不包含控制器特定的流量路由配置，因此不能单独完成流量切换）：

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: canary-http-health
spec:
  metrics:
    - name: success-rate
      interval: 60s
      count: 5
      failureLimit: 2
      successCondition: result[0] >= 0.99
      provider:
        prometheus:
          address: http://prometheus.monitoring.svc:9090
          query: |
            sum(rate(http_requests_total{version="v2",code!~"5.."}[2m]))
            /
            clamp_min(sum(rate(http_requests_total{version="v2"}[2m])), 1e-9)
```

上面的查询把“没有请求量”算成 0 并判失败；低流量服务更好的做法是单独设置最小样本量，没有足够样本时进入人工确认或 inconclusive，而不是自动放量。金丝雀分析应以错误率、延迟分位、饱和度及关键业务成功率为主，和同一时间段的 v1 基线比较；只设“5xx < 1%”在低流量或依赖局部故障时会漏报，只看平均值会掩盖尾延迟。Argo Rollouts 文档也说明了空结果、NaN/Infinity、连续成功/失败次数和失败上限的处理需显式配置，不能默认它们符合业务预期。

### 4. 推进、回滚与收尾的正确顺序

建议的起点流程（数值是示例，不是通用标准）：

1. 发布 v2 的 Deployment/ReplicaSet 与独立 Service，先确认镜像摘要、配置、Secret、迁移兼容、探针、`minReadySeconds`、PodDisruptionBudget 和优雅退出都正确。
2. 控制器创建 v2 副本，初始可设为 0 或只给内部测试流量；通过就绪探针后，将入口权重设到 1%–5%，至少观察一个业务高峰周期或达到最小样本量。
3. 逐级增大到 25%、50%、100%；每级先看入口与服务的成功率、p95/p99、资源饱和度、队列积压和核心业务指标，再核对实际流量分布与预期一致。控制器没观测到期望流量时不能“继续按计划放量”。
4. 任一硬门禁失败即 `abort`/回退权重到 0，同时确认 v1 仍有足够容量并已恢复流量；不要立即删除任何对象。涉及持久化的改动先走禁止回滚检查点。
5. 全量后保持旧版本一段时间，确认新版本稳定、无长事务/积压；再将稳定 Service 指向新版本，观察就绪与流量，最后才缩容和清理旧版本。若先删旧版再切稳定流量，会把一次可回滚的发布变成容量事故。

关键验证清单：错误率上升自动回滚；无样本不会误放量；调权重时新请求比例合理且长连接不被误判；旧版本缩容后 Pod 进入 Terminating 时不再接新流量且完成优雅退出；回滚不需要回滚数据库；队列/异步消费者有独立版本门禁；告警能关联到发布单；出现指标缺失、发布锁过期或控制器故障时可人工暂停并保持服务。以上是设计验收项，本文没有在真实集群执行这些演练。

入口资源迁移、自定义控制器生产差距与 Gateway API 的更多细节，见同站 [k8s ingress 开发](/posts/tech/practice/devops/k8s-ingress-dev/)。

### 5. 参考资料

- [Kubernetes：Ingress NGINX Retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
- [Kubernetes：Before You Migrate 的五个 Ingress-NGINX 行为](https://kubernetes.io/blog/2026/02/27/ingress-nginx-before-you-migrate/)
- [Gateway API：HTTP traffic splitting](https://gateway-api.sigs.k8s.io/guides/user-guides/traffic-splitting/)
- [Ingress2Gateway：项目 Usage](https://github.com/kubernetes-sigs/ingress2gateway)
- [Argo Rollouts：Analysis & Progressive Delivery](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/)
- [Flagger：How it works](https://docs.flagger.app/usage/how-it-works)
