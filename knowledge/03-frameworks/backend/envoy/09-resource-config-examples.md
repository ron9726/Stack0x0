# Envoy 当前学习范围内各类资源的完整配置例子

## 一句话结论

这一篇不是在讲新概念，而是把当前已经学过的关键资源都落成真实结构示例，避免看概念时能懂、看配置时还要自己脑补父级对象。

## 这篇的范围

这里的“各类资源”只按当前专题已经学过的范围收敛，不扩成 Envoy 全量配置参考。覆盖对象包括：

- `admin`
- `listener`
- `filter_chain`
- `HttpConnectionManager`
- `RouteConfiguration`
- `Cluster`
- `ClusterLoadAssignment`
- `dynamic_resources`
- `RDS / CDS / EDS` 在真实配置树中的挂载位置

如果后面继续学 `http_filters`、TLS、超时、重试、熔断，再单独补对应专题例子。

## 例子一：最小可运行静态配置

这是最适合建立整体直觉的第一份完整配置。它包含：

- `admin`
- `listener`
- `filter_chain`
- `HttpConnectionManager`
- 内联 `route_config`
- 静态 `cluster`

```yaml
admin:
  address:
    socket_address:
      protocol: TCP
      address: 127.0.0.1
      port_value: 9901

static_resources:
  listeners:
    - name: listener_0
      address:
        socket_address:
          address: 0.0.0.0
          port_value: 10000
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                stat_prefix: ingress_http
                http_filters:
                  - name: envoy.filters.http.router
                    typed_config:
                      "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
                route_config:
                  name: local_route
                  virtual_hosts:
                    - name: local_service
                      domains: ["*"]
                      routes:
                        - match:
                            prefix: "/"
                          route:
                            cluster: service_envoyproxy_io
                            host_rewrite_literal: www.envoyproxy.io

  clusters:
    - name: service_envoyproxy_io
      type: LOGICAL_DNS
      dns_lookup_family: V4_ONLY
      load_assignment:
        cluster_name: service_envoyproxy_io
        endpoints:
          - lb_endpoints:
              - endpoint:
                  address:
                    socket_address:
                      address: www.envoyproxy.io
                      port_value: 443
      transport_socket:
        name: envoy.transport_sockets.tls
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.transport_sockets.tls.v3.UpstreamTlsContext
          sni: www.envoyproxy.io
```

## 怎么读例子一

按结构读，不要按 YAML 上下死背：

1. `admin`
   开启管理接口，后面可用 `config_dump` 看运行时配置。
2. `listeners`
   请求从 `0.0.0.0:10000` 进入。
3. `filter_chains`
   当前只有一个 filter chain。
4. `HttpConnectionManager`
   负责 HTTP 解析和路由。
5. `route_config`
   把所有请求都路由到 `service_envoyproxy_io`。
6. `clusters`
   定义上游服务组。
7. `load_assignment`
   给出这个 cluster 的成员地址。

## 例子二：动态文件系统 bootstrap

如果你要把 `LDS` 和 `CDS` 变成动态资源，一个最容易理解的完整入口是动态文件系统方式。

这个 bootstrap 自己不直接写 `listeners` 和 `clusters`，而是告诉 Envoy 去哪里拿 `lds.yaml` 和 `cds.yaml`：

```yaml
node:
  cluster: test-cluster
  id: test-id

dynamic_resources:
  lds_config:
    path: /var/lib/envoy/lds.yaml
  cds_config:
    path: /var/lib/envoy/cds.yaml

admin:
  address:
    socket_address:
      protocol: TCP
      address: 127.0.0.1
      port_value: 9901
```

## 例子三：`Listener` 资源文件

下面是一份真实结构的 `lds.yaml`。这里给的是一个动态 `Listener` 资源对象。

这个版本继续用内联 `route_config`，方便你先专注 `LDS -> Listener` 这层：

```yaml
resources:
  - "@type": type.googleapis.com/envoy.config.listener.v3.Listener
    name: listener_0
    address:
      socket_address:
        address: 0.0.0.0
        port_value: 10000
    filter_chains:
      - filters:
          - name: envoy.filters.network.http_connection_manager
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
              stat_prefix: ingress_http
              http_filters:
                - name: envoy.filters.http.router
                  typed_config:
                    "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
              route_config:
                name: local_route
                virtual_hosts:
                  - name: local_service
                    domains: ["*"]
                    routes:
                      - match:
                          prefix: "/"
                        route:
                          cluster: example_proxy_cluster
                          host_rewrite_literal: www.envoyproxy.io
```

## 例子四：`HttpConnectionManager` 通过 `RDS` 拿路由

如果要把内联 `route_config` 改成 `RDS`，真实挂载位置在：

`Listener -> filter_chains -> filters -> HttpConnectionManager -> rds`

完整示例：

```yaml
resources:
  - "@type": type.googleapis.com/envoy.config.listener.v3.Listener
    name: listener_0
    address:
      socket_address:
        address: 0.0.0.0
        port_value: 10000
    filter_chains:
      - filters:
          - name: envoy.filters.network.http_connection_manager
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
              stat_prefix: ingress_http
              rds:
                route_config_name: local_route
                config_source:
                  path_config_source:
                    path: /var/lib/envoy/rds.yaml
              http_filters:
                - name: envoy.filters.http.router
                  typed_config:
                    "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
```

这里要注意：

- `rds` 不是写在 `Route` 对象里
- 它是 `HttpConnectionManager` 的子配置
- `config_source` 用来说明这份 `RouteConfiguration` 从哪里拿

## 例子五：`RouteConfiguration` 资源文件

如果 `HttpConnectionManager` 通过 `RDS` 取路由表，那 `rds.yaml` 里给出的就应该是 `RouteConfiguration` 资源对象：

```yaml
version_info: "1"
resources:
  - "@type": type.googleapis.com/envoy.config.route.v3.RouteConfiguration
    name: local_route
    virtual_hosts:
      - name: local_service
        domains: ["*"]
        routes:
          - match:
              prefix: "/"
            route:
              cluster: some_service
```

这里对应关系非常直接：

- `HttpConnectionManager.rds.route_config_name = local_route`
- `RouteConfiguration.name = local_route`

## 例子六：`Cluster` 资源文件，静态成员

如果 `CDS` 下发的是静态成员 cluster，真实结构示例如下：

```yaml
version_info: "1"
resources:
  - "@type": type.googleapis.com/envoy.config.cluster.v3.Cluster
    name: some_service
    connect_timeout: 0.25s
    type: STATIC
    lb_policy: ROUND_ROBIN
    load_assignment:
      cluster_name: some_service
      endpoints:
        - lb_endpoints:
            - endpoint:
                address:
                  socket_address:
                    address: 127.0.0.1
                    port_value: 8080
            - endpoint:
                address:
                  socket_address:
                    address: 127.0.0.2
                    port_value: 8080
```

这里要注意：

- `Cluster` 自己是 `CDS` 资源
- `load_assignment` 在这里是静态内联成员定义

## 例子七：`Cluster` 资源文件，`type: EDS`

如果 `Cluster` 的实例不静态内联，而是通过 `EDS` 提供，那么真实结构会变成这样：

```yaml
version_info: "1"
resources:
  - "@type": type.googleapis.com/envoy.config.cluster.v3.Cluster
    name: some_service
    connect_timeout: 0.25s
    type: EDS
    lb_policy: ROUND_ROBIN
    eds_cluster_config:
      eds_config:
        path_config_source:
          path: /var/lib/envoy/eds.yaml
```

这里要注意：

- `type: EDS` 时，业务 endpoint 列表通常不再写在这个 cluster 的 `load_assignment` 里
- `eds_cluster_config.eds_config` 才是 endpoint 来源说明

## 例子八：`ClusterLoadAssignment` 资源文件

如果上一个 `Cluster` 用 `EDS`，那么 `eds.yaml` 里给出的应该是 `ClusterLoadAssignment`：

```yaml
version_info: "1"
resources:
  - "@type": type.googleapis.com/envoy.config.endpoint.v3.ClusterLoadAssignment
    cluster_name: some_service
    endpoints:
      - lb_endpoints:
          - endpoint:
              address:
                socket_address:
                  address: 127.0.0.1
                  port_value: 8080
          - endpoint:
              address:
                socket_address:
                  address: 127.0.0.2
                  port_value: 8080
```

这里对应关系是：

- `Cluster.name = some_service`
- `ClusterLoadAssignment.cluster_name = some_service`

## 例子九：`admin` 与 `config_dump`

如果你希望运行时能验证资源是否真的进入 Envoy，最小 `admin` 配置长这样：

```yaml
admin:
  address:
    socket_address:
      protocol: TCP
      address: 127.0.0.1
      port_value: 9901
```

启动后可以直接看：

```bash
curl -s http://127.0.0.1:9901/config_dump
```

或者按资源类型看：

```bash
curl -s 'http://127.0.0.1:9901/config_dump?resource=dynamic_listeners'
curl -s 'http://127.0.0.1:9901/config_dump?resource=dynamic_route_configs'
curl -s 'http://127.0.0.1:9901/config_dump?resource=dynamic_active_clusters'
curl -s 'http://127.0.0.1:9901/config_dump?resource=dynamic_endpoint_configs'
```

## 最小对照表

如果你想把这些例子一眼串起来，可以先看这个表：

| 你关心的对象 | 在哪里配置 | 典型文件 / 位置 |
| --- | --- | --- |
| `admin` | bootstrap 顶层 | `admin:` |
| `listener` | `static_resources` 或 `lds.yaml` | `listeners:` / `resources:` |
| `filter_chain` | `Listener` 内部 | `listener.filter_chains` |
| `HttpConnectionManager` | `filter_chains.filters` | `typed_config` |
| 内联 `route_config` | `HttpConnectionManager` 内部 | `route_config:` |
| `RDS` | `HttpConnectionManager.rds` | `rds:` |
| `RouteConfiguration` | `RDS` 资源文件 | `rds.yaml` |
| 静态 `Cluster` | `clusters:` 或 `cds.yaml` | `Cluster` |
| `EDS` cluster | `Cluster.eds_cluster_config` | `cds.yaml` |
| `ClusterLoadAssignment` | `EDS` 资源文件 | `eds.yaml` |

## 常见误区

### 误区一：看例子时只看字段，不看挂载位置

这会导致你知道某个字段名，但不知道它到底属于 `Listener`、`HttpConnectionManager` 还是 `Cluster`。

### 误区二：`RDS` 和 `RouteConfiguration` 是同一个东西

不是。

- `RDS` 是发现服务 / 获取方式
- `RouteConfiguration` 是被获取的路由资源对象

### 误区三：`EDS` cluster 里还要继续写业务 `load_assignment`

一般不是这样。

当 `type: EDS` 时，更常见的做法是把 endpoint 列表写到 `ClusterLoadAssignment` 里。

## 实战建议

- 先从“最小静态配置”建立骨架，再看“动态文件系统 bootstrap”。
- 看到 `rds` 时，先去 `HttpConnectionManager` 里找。
- 看到 `eds_config` 时，先去 `Cluster.eds_cluster_config` 里找。
- 对配置类问题，优先确认“真实挂载位置”，再谈字段语义。

## 参考来源

这些例子主要基于 Envoy 官方文档中的真实结构整理，并按当前学习范围裁剪：

- [Configuration: Static](https://www.envoyproxy.io/docs/envoy/latest/start/quick-start/configuration-static)
- [Configuration: Dynamic from filesystem](https://www.envoyproxy.io/docs/envoy/latest/start/quick-start/configuration-dynamic-filesystem.html)
- [Envoy admin interface](https://www.envoyproxy.io/docs/envoy/latest/start/quick-start/admin.html)
- [xDS configuration API overview](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/operations/dynamic_configuration)

## 相关主题

- [01. Envoy 最小资源闭环：listener、filter chain、route、cluster](./01-minimal-resource-loop.md)
- [05. Envoy EDS Cluster 实战入门：路由命中后会发生什么，配置该怎么写](./05-eds-cluster-runtime-and-config.md)
- [06. Envoy xDS 第一轮总览：LDS、RDS、CDS、EDS 如何串起来](./06-xds-resource-map.md)
- [08. Envoy 运行时怎么看动态配置：config_dump 与 xDS 资源观察](./08-config-dump-and-xds-runtime-view.md)
