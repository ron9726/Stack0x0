# Envoy 运行时怎么看动态配置：config_dump 与 xDS 资源观察

## 一句话结论

通过 xDS 获取到的配置，通常会出现在 Envoy 的 `admin /config_dump` 里，但前提是这些资源已经进入 Envoy 当前已知的运行时配置视图。

更实用地说：

- 已经被加载或已被 Envoy 当前持有的动态资源，会体现在 `config_dump`
- 你可以在不同的 dump 类型里看到 listener、route、cluster、endpoint、secret 等资源
- 对动态资源，`config_dump` 还能反映它们的状态，例如是否已 `ACKED`、是否仍在 `REQUESTED`

## 先直接回答问题

### 通过 xDS 获取的配置会出现在 `config_dump` 中吗

会，通常会。

Envoy 官方 admin 文档明确说明，开启 admin 接口配合动态配置时，可以使用 `config_dump` 查看 “Envoy 在某个时刻实际上是怎么配置的”。`/config_dump` 返回的是 Envoy 的运行时配置视图。来源：[Admin quick start](https://www.envoyproxy.io/docs/envoy/latest/start/quick-start/admin.html)

官方 `ConfigDump` proto 也明确列出了可 dump 的资源类型，包括：

- `clusters`
- `endpoints`
- `listeners`
- `routes`
- `scoped_routes`
- `secrets`
- `ecds_filter_*`

来源：[ConfigDump proto](https://www.envoyproxy.io/docs/envoy/latest/api-v3/admin/v3/config_dump.proto)

### 是不是所有“控制面上存在的资源”都会立刻出现

不能这么理解。

更准确的说法是：

- `config_dump` 展示的是 Envoy 当前视角下的配置状态
- 不是控制面数据库的全量镜像

如果某个资源还没被 Envoy 请求、还没收到、被拒绝、或者不在当前实例作用范围内，就不能简单认为你一定会在当前实例的 `config_dump` 里看到它的有效配置形态。

## `config_dump` 里通常能看到什么

Envoy 官方 admin quick start 给出的例子里，`/config_dump` 顶层通常会包含这些 dump 类型：

- `BootstrapConfigDump`
- `ClustersConfigDump`
- `ListenersConfigDump`
- `ScopedRoutesConfigDump`
- `RoutesConfigDump`
- `SecretsConfigDump`

而 `ConfigDump` proto 还列出了更完整集合，例如：

- `EndpointsConfigDump`
- `EcdsConfigDump`

来源：

- [Admin quick start](https://www.envoyproxy.io/docs/envoy/latest/start/quick-start/admin.html)
- [ConfigDump proto](https://www.envoyproxy.io/docs/envoy/latest/api-v3/admin/v3/config_dump.proto)

这意味着你可以用 `config_dump` 去分别观察：

- listener 是否真的下来了
- route 是否真的被当前 `HttpConnectionManager` 持有
- cluster 是否真的存在
- endpoint 是否真的进入当前 cluster 的运行时视图

## 对应到你前面学过的 xDS 资源

你可以把前面那张资源映射表继续接上 admin 视角：

| xDS 资源 | 运行时对象 | 常见观察位置 |
| --- | --- | --- |
| `LDS` | `Listener` | `ListenersConfigDump` |
| `RDS` | `RouteConfiguration` | `RoutesConfigDump` |
| `CDS` | `Cluster` | `ClustersConfigDump` |
| `EDS` | `ClusterLoadAssignment / endpoints` | `EndpointsConfigDump` |

所以如果你问：

“一个通过 `RDS` 下发的路由表，最终能不能在 `config_dump` 里看到？”

答案通常是：

可以，去 `RoutesConfigDump` 看。

如果你问：

“一个通过 `EDS` 下发的 endpoint 列表，最终能不能看到？”

答案通常是：

可以，去 `EndpointsConfigDump` 看。

## 最实用的判断：看的是“当前 Envoy 视图”

这里最重要的心智模型是：

`config_dump` 看的不是“控制面想发什么”，而是“Envoy 当前认为什么配置是自己的运行时状态”。

这两者经常接近，但不总是完全等价。

例如：

- 控制面已经准备好一个资源，但 Envoy 还没拉到
- Envoy 已经请求了一个资源，但控制面还没返回
- Envoy 收到了资源，但由于验证问题没有接受新版本

这些情况下，你看到的 `config_dump` 就是 Envoy 此刻自己的状态，而不是控制面的理想状态。

## 状态信息也能看出来

官方共享 proto 里定义了 `ClientResourceStatus`，包括：

- `REQUESTED`
- `DOES_NOT_EXIST`
- `ACKED`
- `NACKED`
- `RECEIVED_ERROR`
- `TIMEOUT`

这意味着在一些动态资源 dump 中，你不只能看到资源内容，还能看到它在 xDS 客户端视角下的同步状态。来源：[ConfigDump shared proto](https://www.envoyproxy.io/docs/envoy/latest/api-v3/admin/v3/config_dump_shared.proto)

这对排错很有用，因为它能帮助你区分：

- “资源根本没来”
- “资源来了但被拒绝”
- “资源已经被接受”

## 对 EDS cluster 来说，这个问题尤其关键

你前面问过：

- `route` 指向 `type: EDS` 的 cluster 时会发生什么
- endpoint 是不是还写在 cluster 里

这时 `config_dump` 正好能帮你验证：

1. `ClustersConfigDump` 里能不能看到这个 `type: EDS` 的 cluster
2. `EndpointsConfigDump` 里能不能看到这个 cluster 对应的 endpoint 数据

如果第一步有、第二步没有，通常就说明：

- cluster 已经存在
- 但 EDS 的 endpoint 数据还没成功进入当前 Envoy 视图

这正是运行时排错最常见的一刀切分法。

## 常见观察命令

官方 quick start 提供了 `resource` 参数的用法。你可以按资源类型看子集，例如：

```bash
curl -s http://localhost:9901/config_dump
```

看全部。

```bash
curl -s http://localhost:9901/config_dump?resource=dynamic_active_clusters
```

看当前已激活的动态 clusters。

```bash
curl -s http://localhost:9901/config_dump?resource=dynamic_listeners
```

看动态 listeners。

官方 admin 文档还说明可以结合：

- `mask`
- `resource`
- `name_regex`

来筛选字段和对象。来源：[Administration interface](https://www.envoyproxy.io/docs/envoy/latest/operations/admin.html)

## 常见误区

### 误区一：`config_dump` 等于控制面全量配置

不是。

它是当前这个 Envoy 实例的配置视图。

### 误区二：只要控制面下发了，`config_dump` 一定立刻有

不能这样想。

还要看：

- 当前实例是否订阅了该资源
- 资源是否已到达
- 资源是否被接受
- 是否还在 warming 或等待依赖资源

### 误区三：看不到 endpoint 就说明 route 有问题

不一定。

route、cluster、endpoint 是三层问题。你应该分开看：

1. route 有没有
2. cluster 有没有
3. endpoint 有没有

## 实战建议

- 排 xDS 问题时，优先把 `config_dump` 当作 “Envoy 当前运行时真相”。
- 按层排查，不要一上来只看一份大 JSON：
  - `RoutesConfigDump`
  - `ClustersConfigDump`
  - `EndpointsConfigDump`
- 对 `type: EDS` 的 cluster，重点看 cluster 是否存在、endpoint 是否已到位、资源状态是不是 `ACKED`。

## 相关主题

- [05. Envoy EDS Cluster 实战入门：路由命中后会发生什么，配置该怎么写](./05-eds-cluster-runtime-and-config.md)
- [06. Envoy xDS 第一轮总览：LDS、RDS、CDS、EDS 如何串起来](./06-xds-resource-map.md)
- [07. Envoy xDS 更新模型入门：ADS、SotW、Delta 到底是什么](./07-ads-sotw-delta-basics.md)
