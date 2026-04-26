# Envoy xDS 第一轮总览：LDS、RDS、CDS、EDS 如何串起来

## 一句话结论

第一轮学习 xDS，最重要的不是背缩写，而是建立这张映射表：

- `LDS -> Listener`
- `RDS -> Route`
- `CDS -> Cluster`
- `EDS -> Endpoint`

再把它放回请求路径里理解：

`listener -> route -> cluster -> endpoint`

这样你就能同时看懂“数据面请求怎么走”和“控制面资源怎么下发”。

## 为什么这一篇现在学最合适

你前面已经分开学过四件事：

1. 请求怎么进 Envoy
2. HTTP 路由怎么命中
3. 上游服务组和实例怎么选
4. `CDS` 和 `EDS` 如何把动态上游信息下发给 Envoy

到这里最自然的下一步，就是把它们合并成一张总图。

否则你会出现一种典型状态：

- 每个名词都认识
- 但不知道这些资源在整体链路里分别处于哪一层

## 先把两条链分开

理解 Envoy 最容易混淆的一点，是把“请求处理链”跟“配置下发链”混在一起。

所以第一步先强行分开。

### 数据面：请求处理链

这是请求真正流经的数据路径：

```text
client request
  -> listener
  -> filter chain / HCM
  -> route
  -> cluster
  -> endpoint
```

这条链回答的是：

“一个真实请求进来后，Envoy 怎么处理并把它转发出去？”

### 控制面：资源下发链

这是控制面把配置告诉 Envoy 的资源路径：

```text
LDS -> listener
RDS -> route configuration
CDS -> cluster
EDS -> endpoint
```

这条链回答的是：

“Envoy 处理请求时依赖的这些对象，分别由谁来下发？”

## 最核心的对应关系

可以先把它压缩成一张表：

| xDS 资源 | 下发的对象 | 你前面学过的哪一层 |
| --- | --- | --- |
| `LDS` | `Listener` | 请求入口 |
| `RDS` | `RouteConfiguration` | HTTP 路由匹配 |
| `CDS` | `Cluster` | 逻辑上游服务组 |
| `EDS` | `Endpoint` | 具体上游实例 |

这张表就是第一轮最关键的记忆目标。

## 把它放回完整闭环里看

现在把数据面和控制面叠在一起：

```text
control plane:
  LDS -> listener
  RDS -> route
  CDS -> cluster
  EDS -> endpoint

data plane request path:
  request -> listener -> route -> cluster -> endpoint
```

你会发现一个非常重要的事实：

数据面上的每个关键资源，控制面基本都有对应的发现服务。

也就是说：

- 请求是按 `listener -> route -> cluster -> endpoint` 在走
- 配置是按 `LDS/RDS/CDS/EDS` 被提供给 Envoy

## 分别看每一层在回答什么问题

### `LDS -> Listener`

回答的问题是：

- Envoy 在哪里接收请求
- 监听哪些地址和端口
- 连接进来后先进入哪些 filter chains

如果没有这一层，Envoy 连“入口”都没有。

### `RDS -> Route`

回答的问题是：

- 请求命中哪个 `VirtualHost`
- 命中哪条 `Route`
- 这条 `Route` 指向哪个 `cluster`

如果没有这一层，Envoy 虽然能收请求，但不知道该把它发给谁。

### `CDS -> Cluster`

回答的问题是：

- 有哪些逻辑上的上游服务组
- 它们叫什么名字
- 使用什么负载均衡策略
- 它们的实例来自静态配置、DNS 还是 EDS

如果没有这一层，`route` 里引用的 `cluster` 只是一个空名字。

### `EDS -> Endpoint`

回答的问题是：

- 某个 `cluster` 当前具体有哪些实例
- 每个实例的地址和端口是什么
- 实例列表是否发生变化

如果没有这一层，动态 `cluster` 可能存在，但没有真实可连的上游实例。

## 一个最小动态场景

假设有一条请求：

```text
Host: api.example.com
Path: /users/123
```

它可以被理解成下面这个过程：

1. Envoy 通过 `LDS` 知道自己有一个 `listener` 在 `0.0.0.0:10000`
2. 请求进入这个 `listener`
3. Envoy 通过 `RDS` 知道当前使用的路由表里，`api.example.com + /users` 应该去 `user_service`
4. Envoy 通过 `CDS` 知道 `user_service` 是一个存在的 `cluster`
5. Envoy 通过 `EDS` 知道 `user_service` 目前有三个可用实例
6. Envoy 在这些实例中做负载均衡，选一个 `endpoint` 发起转发

这个例子真正想让你记住的是：

请求路径和资源下发路径不是两套毫无关系的系统，它们是一一对应的。

## 为什么要拆成四种资源

因为这四层的变化频率和职责边界不同。

通常来说：

- `listener` 不会像实例列表那样频繁变化
- 路由规则变化频率和 endpoint 上下线变化频率也不同
- `cluster` 定义和实例列表也不是同一种变化

拆分后的好处是：

- 能按层更新配置
- 资源边界更清晰
- 控制面可以只更新真正变化的那一层

这也是为什么 Envoy 没把所有配置都塞成一个巨大的单体对象。

## 常见误区

### 误区一：`RDS` 直接下发 cluster

不是。

`RDS` 的路由规则里可以引用 `cluster` 名字，但 `cluster` 本身通常属于 `CDS`。

### 误区二：`EDS` 可以独立存在，不依赖 cluster

不是。

`EDS` 一般是为某个已经存在的 `cluster` 提供 endpoint 列表。脱离 `cluster` 单独理解 `EDS` 会很怪。

### 误区三：学 xDS 就等于学协议细节

不对。

第一轮更重要的是搞清：

- 每种发现服务对应哪类资源
- 它们在请求路径里各自处于哪一层

协议层面的 `SotW`、`Delta xDS`、`nonce`、`version_info` 可以后面再补。

### 误区四：所有场景都必须用完整 xDS

不是。

本地实验、小型场景完全可以用静态配置。xDS 的价值主要在动态、大规模、集中治理场景里体现得更明显。

## 与相近概念的区别

### 数据面 vs 控制面

- 数据面关心请求怎么走
- 控制面关心这些资源从哪里来

### `Route` vs `RDS`

- `Route` 是被使用的配置对象
- `RDS` 是下发这类对象的发现服务

### `Cluster` vs `CDS`

- `Cluster` 是被 Envoy 使用的上游服务组对象
- `CDS` 是下发 `cluster` 的发现服务

### `Endpoint` vs `EDS`

- `Endpoint` 是具体实例
- `EDS` 是提供这些实例列表的发现服务

## 实战建议

- 看到一个 Envoy 配置对象时，先问自己两件事：它属于请求路径的哪一层？它通常由哪种 xDS 资源提供？
- 排错时按层拆分：是入口没下发、路由没下发、cluster 没下发，还是 endpoints 没下发。
- 学 Istio 或其他控制面时，不要只背 CRD 名字，优先把它们映射回 `LDS/RDS/CDS/EDS`。
- 第一轮建立的是“资源地图”，不是协议细节地图。先求结构清楚，再求细节完整。

## 下一步该学什么

到这里，第一轮资源主干已经基本闭环。后面最自然的分叉有两个：

1. 继续学更完整的控制面细节，例如 `ADS`、`SotW`、`Delta xDS`
2. 回到数据面，学 `http_filters`、TLS、超时、重试、熔断这些请求处理能力

如果你的目标是先看懂 Istio 或动态控制面，建议下一步继续学 `ADS` 和 xDS 更新模型。  
如果你的目标是先看懂业务代理配置，建议下一步学 `http_filters`。

## 相关主题

- [01. Envoy 最小资源闭环：listener、filter chain、route、cluster](./01-minimal-resource-loop.md)
- [02. Envoy 路由匹配最小范围：VirtualHost 与 Route](./02-route-matching-basics.md)
- [03. Envoy 上游最小范围：Cluster、Endpoint 与负载均衡](./03-cluster-and-endpoint-basics.md)
- [04. Envoy 动态发现最小范围：CDS、EDS 与 xDS 心智模型](./04-xds-cds-and-eds-basics.md)
- [05. Envoy EDS Cluster 实战入门：路由命中后会发生什么，配置该怎么写](./05-eds-cluster-runtime-and-config.md)
- [07. Envoy xDS 更新模型入门：ADS、SotW、Delta 到底是什么](./07-ads-sotw-delta-basics.md)
