# Envoy 上游最小范围：Cluster、Endpoint 与负载均衡

## 一句话结论

`route` 命中的通常不是某台具体机器，而是一个 `cluster`。`cluster` 是逻辑上的上游目标组，`endpoint` 是组内具体实例，Envoy 会在命中的 `cluster` 里再选一个 `endpoint` 去转发请求。

## 为什么下一步应该学这个

你前面已经学了：

1. 请求怎么进入 Envoy
2. HTTP 请求怎么命中 `VirtualHost` 和 `Route`

接下来最自然的问题就是：

“`route` 已经命中了一个 `cluster`，那请求接下来到底发给谁？”

这正是 `cluster` 这一层解决的问题。

## 这个概念是什么

### Cluster

`Cluster` 是 Envoy 里的上游服务抽象。

你可以先把它理解成：

- 一个逻辑上的目标服务组
- 一组可被负载均衡选择的上游实例集合
- route 转发动作通常引用的对象

它不是单机地址，也不是请求本身，而是“上游去哪一类服务”的抽象层。

### Endpoint

`Endpoint` 是 `cluster` 里的具体实例。

例如一个 `cluster` 叫 `user_service`，它后面可能挂了：

- `10.0.0.11:8080`
- `10.0.0.12:8080`
- `10.0.0.13:8080`

这几个具体地址就是这个 `cluster` 里的 `endpoints`。

## 为什么要做这一层抽象

因为路由规则关心的是“请求该去哪个服务”，而不是“请求这次一定打到哪台机器”。

把 `route` 和具体实例解耦之后，Envoy 才能更自然地支持：

- 多实例负载均衡
- 服务实例动态增减
- DNS 解析变化
- 控制面动态下发 endpoints

如果 `route` 直接绑定单机地址，扩容、故障切换和服务发现都会变得非常僵硬。

## 核心机制 / 工作原理

可以把路由命中后的过程先理解成下面这段伪代码：

```text
route = match_route(request)
cluster = route.action.cluster
endpoints = resolve_endpoints(cluster)
chosen_endpoint = load_balance(endpoints)
proxy_to(chosen_endpoint)
```

这一步最重要的心智模型是：

1. `route` 先决定去哪个 `cluster`
2. `cluster` 再提供一组候选 `endpoints`
3. Envoy 在这些候选里做一次负载均衡选择
4. 最后才真正连到某个具体实例

## 最小示例

下面是一个最小静态 `cluster`：

```yaml
clusters:
  - name: user_service
    connect_timeout: 2s
    type: STATIC
    lb_policy: ROUND_ROBIN
    load_assignment:
      cluster_name: user_service
      endpoints:
        - lb_endpoints:
            - endpoint:
                address:
                  socket_address:
                    address: 10.0.0.11
                    port_value: 8080
            - endpoint:
                address:
                  socket_address:
                    address: 10.0.0.12
                    port_value: 8080
            - endpoint:
                address:
                  socket_address:
                    address: 10.0.0.13
                    port_value: 8080
```

如果某条 `route` 指向：

```yaml
route:
  cluster: user_service
```

那它的意思不是“请求固定发给 `10.0.0.11:8080`”，而是：

“请求发往 `user_service` 这个逻辑组，再由 Envoy 在组内选一个实例。”

## 初学阶段最该先看懂的字段

### `name`

`cluster` 的名字。`route` 就是通过这个名字引用它。

### `type`

表示这个 `cluster` 的上游是怎么发现的。

第一轮只需要认识这 3 个：

- `STATIC`：地址写死在配置里
- `STRICT_DNS`：通过 DNS 解析获得地址
- `EDS`：通过 xDS 控制面动态下发 endpoints

### `lb_policy`

表示组内怎么选实例。

初学阶段先认识：

- `ROUND_ROBIN`
- `LEAST_REQUEST`
- `RANDOM`

只要你先知道“这是组内挑实例的规则”就够了。

### `load_assignment`

这里通常定义这个 `cluster` 的实例列表，也就是它有哪些 `endpoints`。

## 最小范围下的三种常见 cluster 类型

### `STATIC`

最容易理解。实例地址直接写在配置里。

适合：

- 本地实验
- 教学示例
- 上游地址非常稳定的简单场景

### `STRICT_DNS`

Envoy 通过 DNS 域名解析得到上游地址。

适合：

- 上游实例通过 DNS 暴露
- 地址会变化，但不想直接写死 IP

初学时你先把它理解成“endpoint 由 DNS 提供”即可。

### `EDS`

Endpoint Discovery Service。实例列表由控制面动态下发。

这通常出现在：

- Service Mesh
- 大规模动态服务治理
- Istio 之类的控制面场景

第一轮不用展开协议细节，只要知道：

`EDS` 的重点不是换一种路由语法，而是把 `cluster` 背后的实例列表变成可动态更新。

## 常见误区

### 误区一：`cluster` 就是一台机器

不是。

`cluster` 是逻辑组，组内可以有 1 台、几台甚至很多实例。真正被连接的是它里面的 `endpoint`。

### 误区二：`route` 直接做负载均衡

不是。

`route` 主要负责选择 `cluster`，组内负载均衡是 `cluster` 这一层的职责。

### 误区三：`cluster` 就等于 Kubernetes Service

不能完全画等号。

在很多 Kubernetes 场景下可以近似类比，但 Envoy 的 `cluster` 是自己的抽象。它也可以对接静态地址、DNS、EDS，不依赖 Kubernetes。

### 误区四：只要定义了 cluster，请求就一定能转发成功

不一定。

还要看：

- 有没有可用 endpoint
- DNS 或 EDS 是否下发成功
- 连接是否可达
- 超时、TLS、健康状态是否允许使用该实例

## 与相近概念的区别

### `Cluster` vs `Route`

- `Route` 决定请求去哪个逻辑上游
- `Cluster` 决定这个逻辑上游里有哪些实例，以及怎么选

### `Cluster` vs `Endpoint`

- `Cluster` 是逻辑服务组
- `Endpoint` 是组内具体实例地址

### `STATIC` vs `STRICT_DNS` vs `EDS`

- `STATIC`：实例写死
- `STRICT_DNS`：实例来自 DNS
- `EDS`：实例来自控制面动态下发

## 典型使用场景

- 一个服务有多个副本，Envoy 在组内做负载均衡
- 路由按业务语义命中服务，而不关心具体机器
- 通过 DNS 或控制面动态更新上游实例
- 同一个 `cluster` 被多条不同路由复用

## 实战建议

- 第一次读 Envoy 配置时，把 `route -> cluster -> endpoints` 画成一条链，不要停在 route。
- 如果请求没打到上游，不要只查路由，也要确认 `cluster` 里是否真的有可用实例。
- 第一轮学习先用 `STATIC + ROUND_ROBIN` 建立直觉，再去理解 `STRICT_DNS` 和 `EDS`。
- 排错时把问题拆成两段：是“没选对 cluster”，还是“cluster 选对了但没有可用 endpoint”。

## 下一步该学什么

学完这一层之后，最自然的下一步有两个：

1. `STRICT_DNS` 和 `EDS` 背后的动态发现机制
2. `http_filters` 在请求进入上游前后还能做哪些事情

如果你的目标是把 Envoy 资源模型先串完整，我建议下一步学 `xDS`，重点先学 `CDS` 和 `EDS`。

## 相关主题

- [Envoy 最小资源闭环：listener、filter chain、route、cluster](./01-minimal-resource-loop.md)
- [Envoy 路由匹配最小范围：VirtualHost 与 Route](./02-route-matching-basics.md)
- [Envoy 动态发现最小范围：CDS、EDS 与 xDS 心智模型](./04-xds-cds-and-eds-basics.md)
