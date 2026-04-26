# Envoy EDS Cluster 实战入门：路由命中后会发生什么，配置该怎么写

## 一句话结论

当 `route` 指向一个 `type: EDS` 的 `cluster` 时，Envoy 不是在每个请求到来时临时去“查一下 EDS”，而是为这个 `cluster` 建立 EDS 订阅，持续接收并缓存它的 endpoint 列表。请求真正到来时，Envoy 直接在本地已知的 endpoints 里做负载均衡。

## 先直接回答你的三个问题

### 问题一：当路由指向这个 cluster 时会发生什么

最小流程是：

1. `route` 命中 `cluster: some_service`
2. Envoy 需要知道 `some_service` 这个 cluster 的定义
3. 如果这个 cluster 的 `type` 是 `EDS`，Envoy 会通过该 cluster 的 `eds_cluster_config` 知道去哪里拿 endpoint 列表
4. Envoy 为这个 cluster 维护 EDS 订阅，并把拿到的 endpoints 缓存在本地
5. 真正转发请求时，Envoy 从本地当前可用 endpoints 里选一个实例，而不是每个请求都同步调用一次 EDS

更短的说法：

- `route` 只引用 cluster 名字
- `cluster` 告诉 Envoy endpoint 来源是 EDS
- EDS 持续提供 endpoint 列表
- 请求转发使用的是 Envoy 本地已接收的结果

### 问题二：是不是会去询问 EDS 获取 endpoint

会，但语义上更准确地说是：

- Envoy 会为该 `cluster` 建立 EDS 配置订阅
- 然后由 EDS 返回 `ClusterLoadAssignment`

不是“每个请求来了都同步发一次查询”。

官方文档写得很直接：对于每个 cluster，Envoy 都会从 discovery service 获取 endpoints。这里说的是按 cluster 维度维护发现，而不是按单次请求临时查询。这个结论来自 EDS 的架构描述和官方动态配置示例的组合推断。

### 问题三：cluster 配置里还要不要继续加 endpoint 数据

一般不要。

当 `type: EDS` 时，常规做法是：

- 在 `cluster` 里配置 `eds_cluster_config`
- endpoint 数据由 EDS 返回的 `ClusterLoadAssignment` 提供

也就是说：

- `STATIC` cluster 常见写法是 `load_assignment`
- `EDS` cluster 常见写法是 `eds_cluster_config`

endpoint 列表不再直接内嵌在这个业务 cluster 的 `load_assignment` 里。

## 为什么不能把 EDS 理解成“每次请求查一次”

因为 Envoy 的 xDS 模型本质上是“控制面持续下发，数据面本地使用”。

如果每个请求都去同步问一次 EDS，会带来几个明显问题：

- 请求路径会被控制面延迟拖慢
- 控制面会变成高频同步依赖
- 数据面和控制面耦合过紧

正确心智模型是：

- 控制面提前把资源推给 Envoy
- Envoy 本地维护这些资源的当前状态
- 请求来了直接用本地状态处理

这也是为什么 xDS 更像“动态配置同步”，而不是“在线查询接口”。

## 最小配置长什么样

下面这个例子来自 Envoy 官方 “Mostly static with dynamic EDS” 示例的同构写法，我只保留最关键部分：

```yaml
static_resources:
  listeners:
    - name: listener_0
      address:
        socket_address:
          address: 127.0.0.1
          port_value: 10000
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                stat_prefix: ingress_http
                route_config:
                  name: local_route
                  virtual_hosts:
                    - name: local_service
                      domains: ["*"]
                      routes:
                        - match: { prefix: "/" }
                          route:
                            cluster: some_service
                http_filters:
                  - name: envoy.filters.http.router
                    typed_config:
                      "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router

  clusters:
    - name: some_service
      connect_timeout: 0.25s
      lb_policy: ROUND_ROBIN
      type: EDS
      eds_cluster_config:
        eds_config:
          api_config_source:
            api_type: GRPC
            grpc_services:
              - envoy_grpc:
                  cluster_name: xds_cluster

    - name: xds_cluster
      connect_timeout: 0.25s
      type: STATIC
      lb_policy: ROUND_ROBIN
      load_assignment:
        cluster_name: xds_cluster
        endpoints:
          - lb_endpoints:
              - endpoint:
                  address:
                    socket_address:
                      address: 127.0.0.1
                      port_value: 5678
```

这个配置里有两个 cluster，但角色完全不同：

- `some_service`
  - 这是业务上游 cluster
  - 它的实例来源是 EDS

- `xds_cluster`
  - 这是管理面 cluster
  - Envoy 通过它去连 xDS / EDS 管理服务器

这里最容易忽略的一点是：

`xds_cluster` 自己通常还是静态配置的，因为 Envoy 总得先知道去哪里连接管理服务器。

## EDS 返回的 endpoint 数据长什么样

业务 cluster 的 endpoints 不再写在 `some_service` 下面，而是由管理服务器返回 `ClusterLoadAssignment`。

最小例子长这样：

```yaml
version_info: "0"
resources:
  - "@type": type.googleapis.com/envoy.config.endpoint.v3.ClusterLoadAssignment
    cluster_name: some_service
    endpoints:
      - lb_endpoints:
          - endpoint:
              address:
                socket_address:
                  address: 127.0.0.1
                  port_value: 1234
```

这段才是 “`some_service` 现在有哪些 endpoint” 的真正来源。

## 怎么把 cluster 配置和 EDS 返回对应起来

这里有两个关键字段关系：

### cluster 侧

```yaml
name: some_service
type: EDS
eds_cluster_config:
  eds_config: ...
```

这表示：

- cluster 叫 `some_service`
- 它的 endpoint 来源不是本地 `load_assignment`
- 而是 `eds_config` 指定的配置源

### EDS 返回侧

```yaml
cluster_name: some_service
endpoints:
  ...
```

这表示：

- 这份 `ClusterLoadAssignment` 属于 `some_service`
- Envoy 会把里面的 `endpoints` 挂到这个 cluster 上

如果你配置了 `service_name`，EDS 返回里的 `cluster_name` 应该对应 `service_name`，而不是一定等于 cluster 的 `name`。

## `service_name` 是干什么的

默认情况下，EDS 资源一般按 cluster 名字对应。

例如：

- cluster 叫 `some_service`
- EDS 返回的 `ClusterLoadAssignment.cluster_name` 也叫 `some_service`

但如果你在 `eds_cluster_config` 里配置了：

```yaml
eds_cluster_config:
  service_name: user-service-prod
  eds_config:
    ...
```

那 EDS 侧就应该返回：

```yaml
cluster_name: user-service-prod
```

也就是说：

- `name` 是 Envoy 内部引用这个 cluster 的名字
- `service_name` 是拿去向 EDS 标识资源的名字

大多数入门场景先不配 `service_name` 即可。

## 为什么 `load_assignment` 不该继续写在业务 EDS cluster 里

从 Envoy 的 cluster proto 可以直接看出来：

- `load_assignment` 是 `STATIC`、`STRICT_DNS`、`LOGICAL_DNS` cluster 指定成员时需要的字段
- `type: EDS` 时应该使用 `eds_cluster_config`

所以对于你这个问题，最实用的记法就是：

- `STATIC`：实例写在 cluster 里
- `EDS`：实例写在 EDS 响应里

当然，管理服务器本身对应的 `xds_cluster` 仍然常常是 `STATIC`，因为它需要一个固定地址去建立控制面连接。

## 一个完整的心智模型

你可以把它理解成下面这条链：

```text
request
  -> route says "go to some_service"
  -> Envoy looks at cluster some_service
  -> cluster says "my endpoints come from EDS"
  -> Envoy already has / maintains EDS subscription
  -> Envoy uses the latest local endpoint list
  -> load balances to one endpoint
```

这条链里最重要的是“already has / maintains”。

也就是：

不是请求驱动一次远程查表，而是 Envoy 平时就把表维护好了。

## 常见误区

### 误区一：route 指向 EDS cluster 时，请求会同步阻塞等待 EDS

不能这样理解。

更准确的理解是：

- EDS 是 cluster 的发现来源
- Envoy 平时通过订阅维护 endpoint 列表
- 请求处理直接使用当前本地可见状态

如果当前没有可用 endpoint，请求可能失败，但失败原因是“当前 cluster 没有可用上游”，不是“每次请求都在实时远程查 EDS”。

### 误区二：业务 EDS cluster 里还要继续写 `load_assignment`

一般不这么配。

业务 endpoint 数据应该来自 EDS 返回的 `ClusterLoadAssignment`。

### 误区三：`xds_cluster` 和业务 cluster 是一回事

不是。

- 业务 cluster：被路由命中的上游服务组
- `xds_cluster`：Envoy 用来连接管理服务器的 cluster

## 实战建议

- 看到 `type: EDS` 时，立刻去找 `eds_cluster_config`，不要再去这个业务 cluster 下面找本地 endpoint 列表。
- 再往下追一层：`eds_config` 是通过 `ads`、`api_config_source` 还是别的配置源拿资源。
- 如果请求路由命中了某个 EDS cluster 但转发失败，排查顺序通常是：
  1. route 有没有命中正确 cluster
  2. cluster 有没有成功建立
  3. EDS 有没有下发 `ClusterLoadAssignment`
  4. 当前 endpoints 是否可用

## 下一步该学什么

理解这篇之后，再去看 xDS 全景图会更稳，因为你已经知道：

- `RDS` 把请求指向 cluster
- `CDS` 定义 cluster
- `EDS` 提供 endpoint

所以下一步就是把它和 `LDS` 一起合成完整资源地图。

## 相关主题

- [03. Envoy 上游最小范围：Cluster、Endpoint 与负载均衡](./03-cluster-and-endpoint-basics.md)
- [04. Envoy 动态发现最小范围：CDS、EDS 与 xDS 心智模型](./04-xds-cds-and-eds-basics.md)
- [06. Envoy xDS 第一轮总览：LDS、RDS、CDS、EDS 如何串起来](./06-xds-resource-map.md)
