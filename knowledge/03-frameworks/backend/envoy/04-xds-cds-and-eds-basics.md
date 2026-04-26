# Envoy 动态发现最小范围：CDS、EDS 与 xDS 心智模型

## 一句话结论

如果说 `route` 负责把请求指向某个 `cluster`，那 `CDS` 和 `EDS` 负责回答两个后续问题：

1. 这个 `cluster` 本身长什么样
2. 这个 `cluster` 里面现在有哪些 `endpoints`

也就是说，`CDS` 管 `cluster`，`EDS` 管 `endpoint`。

## 为什么这一篇应该接在 cluster 后面

你前一篇已经知道：

- `route` 通常命中的是 `cluster`
- `cluster` 里有一组 `endpoints`
- Envoy 会在组内做负载均衡

接下来最自然的问题就是：

“如果这些上游信息不是静态写死在本地配置里，那是谁把它们告诉 Envoy 的？”

这就是 `xDS` 控制面动态发现要解决的问题。

## 这个概念是什么

### xDS

`xDS` 不是单个资源，而是一组发现服务（discovery services）的统称。

你可以先把它理解成：

- 控制面把配置动态下发给 Envoy 的机制
- 多种资源类型的总称
- Envoy 和控制面之间的一套配置同步模型

第一轮先知道名字里常见的几种就够了：

- `LDS`：Listener Discovery Service
- `RDS`：Route Discovery Service
- `CDS`：Cluster Discovery Service
- `EDS`：Endpoint Discovery Service

### CDS

`CDS` 负责下发 `cluster` 定义。

也就是告诉 Envoy：

- 有哪些 `cluster`
- 它们叫什么名字
- 使用什么连接和负载均衡策略
- 哪些 `cluster` 需要进一步通过 `EDS` 获取 endpoint

### EDS

`EDS` 负责下发某个 `cluster` 对应的 `endpoints`。

也就是告诉 Envoy：

- `user_service` 这个 `cluster` 当前有哪些实例
- 每个实例的地址和端口是什么
- 实例列表是否有变化

## 为什么要拆成 CDS 和 EDS

因为 `cluster` 定义和 `endpoint` 列表的变化频率通常不同。

通常情况下：

- `cluster` 的结构变化没那么频繁
- `endpoint` 的增减变化很频繁

如果把这两件事绑死在一起，每次实例增减都要整块重下发 `cluster`，控制面和数据面都会变得更笨重。

拆开之后更自然：

- `CDS` 管“服务组是什么”
- `EDS` 管“服务组里现在有谁”

## 核心机制 / 工作原理

可以先把动态发现理解成下面这条链：

```text
route -> cluster name
cluster definition comes from CDS
endpoint list comes from EDS
Envoy load balances among endpoints
```

换成更具体的过程：

1. 请求命中某条 `route`
2. `route` 指向 `cluster: user_service`
3. Envoy 通过 `CDS` 知道 `user_service` 这个 `cluster` 存在，并且它的发现方式是 `EDS`
4. Envoy 再通过 `EDS` 拿到 `user_service` 当前的 endpoint 列表
5. Envoy 在这些 endpoints 里做负载均衡，选一个实例发请求

最该记住的判断句是：

`CDS` 解决“有没有这个 cluster”，`EDS` 解决“这个 cluster 里现在有哪些实例”。

## 最小心智模型

你可以先把静态配置和动态配置做一个最小对照：

### 静态方式

```yaml
clusters:
  - name: user_service
    type: STATIC
    load_assignment:
      ...
```

这里 `cluster` 和 `endpoints` 都写在本地配置里。

### 动态方式

```text
route -> user_service
CDS -> defines user_service cluster
EDS -> supplies endpoints for user_service
```

这里本地不一定完整写死 `cluster` 和实例，而是由控制面持续下发。

## 一个最小例子怎么理解

假设有这样一条路由：

```yaml
route:
  cluster: user_service
```

此时可以把控制面下发的信息理解成两段：

### 第一段：CDS 告诉 Envoy

```text
存在一个 cluster 叫 user_service
它使用 ROUND_ROBIN
它的 endpoints 由 EDS 提供
```

### 第二段：EDS 告诉 Envoy

```text
user_service 当前有三个 endpoints
- 10.0.0.11:8080
- 10.0.0.12:8080
- 10.0.0.13:8080
```

如果稍后 `10.0.0.12` 下线、`10.0.0.14` 上线，很多时候只需要更新 `EDS`，不需要重建整套路由和 `cluster` 结构。

## 初学阶段最容易混淆的地方

### `CDS` 不是路由发现

`CDS` 不负责决定请求命中哪条路由。

它负责的是上游服务组定义，也就是 `cluster` 层。

路由本身通常对应的是 `RDS`。

### `EDS` 不是另一种负载均衡算法

`EDS` 只是在提供 endpoint 列表。

负载均衡策略还是定义在 `cluster` 上，例如：

- `ROUND_ROBIN`
- `LEAST_REQUEST`

### `xDS` 不是只等于 `EDS`

很多人一提动态发现就只记得 `EDS`，这是不够的。

更准确的理解是：

- `xDS` 是总称
- `CDS`、`EDS`、`LDS`、`RDS` 都是它下面的不同资源发现服务

## 与相近概念的区别

### `CDS` vs `EDS`

- `CDS` 管 `cluster` 定义
- `EDS` 管 `endpoint` 列表

### `RDS` vs `CDS`

- `RDS` 管路由规则
- `CDS` 管上游服务组

也就是：

- `RDS` 回答“请求应该去哪个 cluster”
- `CDS` 回答“这个 cluster 是什么样”

### `EDS` vs `STRICT_DNS`

- `STRICT_DNS` 是 Envoy 自己通过 DNS 解析地址
- `EDS` 是控制面主动把 endpoint 列表下发给 Envoy

前者更像“Envoy 去问 DNS”，后者更像“控制面直接告诉 Envoy 现在有哪些实例”。

## 为什么这套模型对 Service Mesh 很重要

因为在 Service Mesh 里：

- 服务实例经常变化
- sidecar 数量很多
- 不能要求每个 Envoy 都手工维护静态上游列表

所以更常见的模式是：

- 控制面统一维护服务拓扑
- Envoy 通过 `xDS` 动态接收资源
- endpoint 变化时，Envoy 不需要重启就能更新转发目标

这也是你后面学 Istio 时绕不过去的一层。

## 常见误区

### 误区一：学 xDS 就要一次把所有缩写背完

不需要。

第一轮只要先抓住两条映射关系：

- `CDS -> cluster`
- `EDS -> endpoint`

等这两条固定了，再去补 `LDS` 和 `RDS` 会容易很多。

### 误区二：用了 EDS 就不需要 cluster

不是。

`EDS` 是为某个 `cluster` 提供实例列表，不是替代 `cluster` 这个抽象。

### 误区三：endpoint 变化等于 route 变化

不是一回事。

实例增减通常是 `EDS` 层面的变化，不一定涉及 `route` 规则变化。

## 实战建议

- 看到 `route: cluster: xxx` 时，脑子里继续追一层：这个 `cluster` 是静态定义的，还是通过 `CDS` 下发的。
- 如果是动态环境，再继续追一层：它的实例列表来自 `EDS` 还是 DNS。
- 第一轮排错时，把问题拆开：是没拿到 `cluster`，还是拿到了 `cluster` 但没拿到 `endpoints`。
- 学 xDS 时不要先陷进协议细节，先把“资源归属关系”理清。

## 下一步该学什么

学完这一篇后，最自然的下一步有两层：

1. 先看 `type: EDS` 的 cluster 在实际配置里怎么写，路由命中之后到底会发生什么
2. 再把前面几篇串起来，补一张完整资源图

## 相关主题

- [01. Envoy 最小资源闭环：listener、filter chain、route、cluster](./01-minimal-resource-loop.md)
- [02. Envoy 路由匹配最小范围：VirtualHost 与 Route](./02-route-matching-basics.md)
- [03. Envoy 上游最小范围：Cluster、Endpoint 与负载均衡](./03-cluster-and-endpoint-basics.md)
- [05. Envoy EDS Cluster 实战入门：路由命中后会发生什么，配置该怎么写](./05-eds-cluster-runtime-and-config.md)
- [06. Envoy xDS 第一轮总览：LDS、RDS、CDS、EDS 如何串起来](./06-xds-resource-map.md)
