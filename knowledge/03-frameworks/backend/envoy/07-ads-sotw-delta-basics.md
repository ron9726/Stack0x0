# Envoy xDS 更新模型入门：ADS、SotW、Delta 到底是什么

## 一句话结论

学到这一步，最容易混淆的其实不是 `LDS/RDS/CDS/EDS`，而是：

- 这些资源是分开下发还是走一条聚合流
- 更新时是发“全量世界状态”还是只发“变化量”

最小结论可以先记成：

- `ADS`：把多种 xDS 资源复用到一条 gRPC 流上
- `SotW`：每次更新发当前完整状态
- `Delta`：每次更新只发新增、变更、删除的差量

## 为什么这一篇应该放在 xDS 总览后面

你前面已经知道了资源地图：

- `LDS -> Listener`
- `RDS -> Route`
- `CDS -> Cluster`
- `EDS -> Endpoint`

但只知道“资源是什么”还不够，还要知道：

- Envoy 跟控制面之间开几条流
- 每次更新发的是整份资源，还是只发改动部分

这就是 `ADS`、`SotW`、`Delta` 在回答的问题。

## 先把两个维度分开

官方文档实际上把 xDS 传输协议拆成两个正交维度：

1. `SotW` vs `Incremental/Delta`
2. 分类型独立流 vs `ADS` 聚合流

你可以先把它们理解成两个问题：

### 维度一：更新内容怎么发

- `SotW`：发完整状态
- `Delta`：发变化量

### 维度二：资源类型怎么走

- 独立流：LDS 一条、RDS 一条、CDS 一条、EDS 一条
- `ADS`：多种资源复用到同一条 gRPC 流上

## 官方定义下的四种组合

根据 Envoy 官方 xDS protocol 文档，这两个维度组合起来，一共有四种主变体：

1. Basic xDS：`SotW + 分类型独立流`
2. Incremental xDS：`Delta + 分类型独立流`
3. ADS：`SotW + 聚合流`
4. Incremental ADS：`Delta + 聚合流`

也就是说，`ADS` 不等于 `Delta`，它们不是同一维度的概念。

## ADS 到底是什么

`ADS` 是 Aggregated Discovery Service。

它的重点不是“资源内容变了什么”，而是：

“把不同资源类型都放到同一条 gRPC 流里传。”

也就是说：

- 不用给 `LDS`、`RDS`、`CDS`、`EDS` 分别开不同 gRPC 流
- 它们都可以通过同一个 ADS 流来 multiplex

官方文档强调，ADS 的价值之一是：

- 当你需要显式控制不同资源类型到达 Envoy 的顺序时，单一 gRPC 流更方便

这在需要 carefully sequence updates 避免流量抖动时很有价值。

## SotW 到底是什么

`SotW` 是 State of the World。

你可以把它理解成：

- 每次更新表达“当前完整世界长什么样”
- 某个资源没出现在更新里，通常就意味着它已经不存在了

比如官方文档对 `LDS` 和 `CDS` 特别指出：

- 在 SotW 里，服务端需要返回客户端所需的完整资源集合
- 不是只发变化的那几个对象

最适合入门的理解就是：

`SotW` 传的是“当前全量快照”。

## Delta 到底是什么

`Delta` 也就是官方常说的 Incremental xDS。

它的重点是：

- 客户端和服务端都只表达相对于前一状态的变化
- 服务端只需要发新增、更新、删除的资源

官方文档给出的核心价值有两个：

1. 提升大规模资源场景下的可扩展性
2. 支持按需 / 惰性地请求额外资源

最容易记的一句话是：

`Delta` 传的是“差量”，不是“全量快照”。

## 一个最简单的类比

假设有 1000 个 cluster。

### 如果用 SotW

当其中 1 个 cluster 变化时，服务端在很多情况下仍然要把这一类资源的完整状态重新发给客户端。

### 如果用 Delta

当其中 1 个 cluster 变化时，服务端只需要发这 1 个变化的 cluster，再加上必要的删除信息。

所以：

- `SotW` 更像“我把最新整张表再给你一遍”
- `Delta` 更像“第 237 行改了，第 421 行删了”

## 为什么 ADS 和 Delta 很容易被混淆

因为很多人在脑子里只保留了一个“动态下发”的模糊印象。

但其实它们回答的是完全不同的问题：

- `ADS` 回答：资源类型是分流还是合流
- `Delta` 回答：更新内容是全量还是差量

所以这两句要分开记：

- `ADS` 是“单流聚合”
- `Delta` 是“差量更新”

## 这些资源到底从哪里拿

学到这里，一个很自然的问题是：

`LDS`、`RDS`、`CDS`、`EDS` 这些资源，Envoy 到底是从哪里拿到的？

Envoy 在配置层专门有一层抽象来回答这个问题，这层抽象就叫 `ConfigSource`。

它不是 `listener`、`route`、`cluster`、`endpoint` 这些资源本身，而是“这类资源从哪里来、怎么拿”的来源配置。

你可以先把几个概念分开：

- `RouteConfiguration` / `ClusterLoadAssignment`：具体资源对象
- `RDS` / `EDS`：发现这类资源的服务类型
- `ConfigSource`：告诉 Envoy 去哪里拿这类资源、通过什么通道拿

所以最短的记法是：

`ConfigSource = 资源来源说明书`

## 它是全局配置文件，还是某个对象里的配置块

这也是初学时非常容易误解的一点。

`ConfigSource` 不是一份独立的全局配置文件，也不是只属于 `cluster` 或只属于 `route` 的专用概念。

更准确地说，它是一个可复用的通用配置结构，会嵌在那些“需要说明资源来源”的位置上。

你可以先这样理解：

- 它不是顶层资源对象
- 它不是单独的一份配置文件
- 它是嵌在具体配置里的“来源描述块”

典型真实位置例如：

- `HttpConnectionManager.rds.config_source`
  - 说明路由配置从哪里拿
- `Cluster.eds_cluster_config.eds_config`
  - 说明 endpoint 配置从哪里拿

所以如果你问：

“`ConfigSource` 是不是一个全局配置文件？”

答案是否定的。

如果你问：

“它是不是出现在 `cluster` 或 `route` 这种具体配置内部？”

这个方向就更接近真实情况。它通常是作为嵌套配置结构，出现在动态资源引用点附近。

典型真实位置例如：

- `HttpConnectionManager.rds.config_source`
  - 说明路由配置从哪里来
- `Cluster.eds_cluster_config.eds_config`
  - 说明 endpoint 配置从哪里来

官方 `ConfigSource` proto 说明，这类来源可以是文件系统，也可以是 xDS API 源。对同一个 `ConfigSource` 来说，这几种来源是互斥的，不是同时都配。来源：[ConfigSource proto](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/core/v3/config_source.proto)

## 在 `ConfigSource` 下面常见会看到什么

理解了“资源来源”这个问题之后，再看 `ConfigSource` 下面常出现的字段就比较顺了。

最容易混的两个就是：

- `api_config_source`
- `ads`

`ConfigSource` 是外层总结构，里面会选择一种具体来源方式。初学时你只要先认识这几种：

- `path_config_source`
  - 从本地文件读
- `api_config_source`
  - 从独立的 gRPC / REST xDS API 源获取
- `ads`
  - 从 ADS 获取

所以：

- `ConfigSource` 是“总概念”
- `api_config_source` 和 `ads` 是它里面的两种具体选项

不要把它们理解成平级替代整个资源体系的概念。

## 把它放回你前面学过的例子里看

这里不是伪概念，但上一版写得太扁了，容易让人误以为 `rds` 是直接写在 `route` 里、`eds_config` 是随便挂在某个地方。

更准确地说，它们都出现在真实配置树的特定位置：

- `rds.config_source`
  - 挂在 `HttpConnectionManager` 里
- `eds_cluster_config.eds_config`
  - 挂在 `Cluster` 里

也就是说：

- `RDS` 相关来源配置不是写在单条 `Route` 对象里
- `EDS` 相关来源配置是写在某个 `Cluster` 的 `eds_cluster_config` 里

### `RDS` 的真实嵌套位置

如果你沿着配置树往下读，典型路径是：

```text
listener
  -> filter_chains
  -> filters
  -> HttpConnectionManager
  -> rds
  -> config_source
```

最小示例：

```yaml
static_resources:
  listeners:
    - name: listener_http
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                rds:
                  route_config_name: local_route
                  config_source:
                    ads: {}
```

这里的含义是：

- 当前这个 `HttpConnectionManager` 不内联写 `route_config`
- 而是通过 `RDS` 动态拿一份 `RouteConfiguration`
- 这份 `RouteConfiguration` 的来源由 `config_source` 指定

所以要非常注意：

`rds.config_source` 不是 `route` 对象内部字段，而是 `HttpConnectionManager` 选择“路由表来源”的配置。

### `EDS` 的真实嵌套位置

如果沿着 cluster 配置树往下读，典型路径是：

```text
cluster
  -> eds_cluster_config
  -> eds_config
```

最小示例：

```yaml
static_resources:
  clusters:
    - name: some_service
      type: EDS
      eds_cluster_config:
        eds_config:
          api_config_source:
            api_type: GRPC
            grpc_services:
              - envoy_grpc:
                  cluster_name: xds_cluster
```

这里的含义是：

- 这个 `Cluster` 的 discovery type 是 `EDS`
- 它的 endpoint 列表不内联写在 `load_assignment`
- 而是通过 `eds_config` 指定的来源去拿

所以：

`eds_cluster_config.eds_config` 是 `Cluster` 的子配置，不是 `Route` 的子配置。

如果是 `RDS`，真实结构更接近这样：

```yaml
static_resources:
  listeners:
    - name: listener_http
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                rds:
                  route_config_name: local_route
                  config_source:
                    ads: {}
```

这表示：

- 路由资源类型还是 `RDS`
- 只是它的 `ConfigSource` 选成了 `ADS`

如果是 `EDS`，真实结构更接近这样：

```yaml
static_resources:
  clusters:
    - name: some_service
      type: EDS
      eds_cluster_config:
        eds_config:
          api_config_source:
            api_type: GRPC
```

这表示：

- endpoint 资源类型还是 `EDS`
- 只是它的 `ConfigSource` 选成了独立 API 源
- 并且传输模型是 gRPC SotW

所以再压缩一句：

- `RDS/EDS/CDS/LDS` 回答“拿什么资源”
- `ConfigSource` 回答“从哪拿、怎么拿”

## 配置上怎么表达“用 ADS”

官方 `ConfigSource` proto 里说明得很直接：

- 如果 `ConfigSource` 里放的是 `ApiConfigSource`，表示用普通 gRPC / REST 配置源
- 如果 `ConfigSource` 里放的是 `AggregatedConfigSource`，表示使用 ADS

你可以看两个真实挂载位置：

```yaml
static_resources:
  listeners:
    - name: listener_http
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                rds:
                  route_config_name: local_route
                  config_source:
                    ads: {}
```

```yaml
static_resources:
  clusters:
    - name: some_service
      type: EDS
      eds_cluster_config:
        eds_config:
          ads: {}
```

这表示：

- 这类资源不再自己单独配置一个独立管理源
- 而是统一走 bootstrap 里定义好的 ADS 连接

## 配置上怎么表达“用 SotW 还是 Delta”

这点不是通过 `ads: {}` 决定的，而是由 `ApiConfigSource.api_type` 决定。

官方 `ConfigSource` proto 明确列出了：

- `GRPC`：SotW gRPC
- `DELTA_GRPC`：Delta gRPC

所以你可以看 `EDS` 里的真实挂载位置：

```yaml
static_resources:
  clusters:
    - name: some_service
      type: EDS
      eds_cluster_config:
        eds_config:
          api_config_source:
            api_type: GRPC
```

表示：

- 普通 gRPC
- 使用 SotW 风格的 `DiscoveryRequest/DiscoveryResponse`

而如果改成 Delta，则真实位置还是这里，只是 `api_type` 变了：

```yaml
static_resources:
  clusters:
    - name: some_service
      type: EDS
      eds_cluster_config:
        eds_config:
          api_config_source:
            api_type: DELTA_GRPC
```

表示：

- 使用 Delta xDS
- 走 `DeltaDiscoveryRequest/DeltaDiscoveryResponse`

## 一个完整心智模型

你可以把 xDS 传输选择理解成下面这张二维表：

| 资源流组织方式 | 更新方式 | 可以怎么理解 |
| --- | --- | --- |
| 独立流 | SotW | 每类资源各走各的，全量更新 |
| 独立流 | Delta | 每类资源各走各的，差量更新 |
| ADS | SotW | 所有资源共用一条流，全量更新 |
| ADS | Delta | 所有资源共用一条流，差量更新 |

所以讨论一个系统“用的是哪种 xDS”时，最好一次说清这两个维度，而不是只说一句“我们用 ADS”。

## 为什么 ADS 常出现在 Service Mesh

官方动态配置文档提到，ADS 适合那些希望控制不同资源类型到达顺序的用户。

在 Service Mesh 或复杂控制面里，这很重要，因为：

- route 可能依赖 cluster
- listener 可能依赖 route
- 错误顺序可能导致短暂流量丢失或 warming 问题

用 ADS 后，控制面可以在单一流中更明确地组织这些资源的下发节奏。

## 为什么 Delta 常出现在大规模场景

官方协议文档强调，Delta 的价值在于可扩展性。

原因很直接：

- 资源量很大时，全量快照会很重
- 实例 churn 很频繁时，反复下发全量状态成本很高

所以资源规模一大，Delta 的优势会更明显。

## 常见误区

### 误区一：ADS 就是 Delta

不是。

`ADS` 是聚合流，`Delta` 是差量更新。它们是两个维度。

### 误区二：用了 ADS 就一定只有一种更新模型

不是。

`ADS` 可以和 `SotW` 组合，也可以和 `Delta` 组合。

### 误区三：SotW 就一定很落后

也不能这么说。

在很多中小规模场景里，SotW 更直观，控制面实现也更简单。只是资源规模和 churn 上来之后，Delta 的优势会更明显。

### 误区四：只要用了 Delta，顺序问题就自动解决了

不是。

`Delta` 主要解决的是更新粒度和扩展性问题，不等于自动解决不同资源类型之间的依赖顺序问题。

## 实战建议

- 读控制面或 Envoy bootstrap 配置时，先问两个问题：资源是走 ADS 还是独立流？传输是 SotW 还是 Delta？
- 如果看到 `ads: {}`，脑子里立刻联想到“资源类型聚合到单一 gRPC 流”。
- 如果看到 `api_type: DELTA_GRPC`，脑子里立刻联想到“差量协议，不是全量快照协议”。
- 第一轮不要陷入协议字段细节，先把这两个维度的坐标系建立起来。

## 下一步该学什么

学完这一篇之后，控制面方向最自然的下一步是：

1. ACK / NACK、`version_info`、`nonce` 是怎么工作的
2. warming、资源依赖顺序和流量切换为什么会出问题

如果你想回到数据面能力本身，另一个自然分叉就是去学 `http_filters`。

## 相关主题

- [04. Envoy 动态发现最小范围：CDS、EDS 与 xDS 心智模型](./04-xds-cds-and-eds-basics.md)
- [05. Envoy EDS Cluster 实战入门：路由命中后会发生什么，配置该怎么写](./05-eds-cluster-runtime-and-config.md)
- [06. Envoy xDS 第一轮总览：LDS、RDS、CDS、EDS 如何串起来](./06-xds-resource-map.md)
- [08. Envoy 运行时怎么看动态配置：config_dump 与 xDS 资源观察](./08-config-dump-and-xds-runtime-view.md)
