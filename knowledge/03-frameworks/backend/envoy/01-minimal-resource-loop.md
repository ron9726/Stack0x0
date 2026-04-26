# Envoy 最小资源闭环：listener、filter chain、route、cluster

## 一句话结论

理解 Envoy 最小可闭环的最好方式，不是分别背 `cluster`、`route`、`filter chain` 的定义，而是先把一条请求链串起来：

`listener -> filter chain -> http connection manager -> route -> cluster`

只要这条链看懂了，你就已经抓住了 Envoy 处理 HTTP 请求的最小主干。

## 这个范围为什么适合作为第一轮学习面

Envoy 的资源很多，完整展开很容易失控。第一轮如果同时学 `xDS`、`EDS`、`TLS`、`RBAC`、重试、熔断、限流，通常会只记住名词，记不住请求到底怎么走。

所以先收敛到下面这几个对象：

1. `Listener`
2. `FilterChain`
3. `HttpConnectionManager`
4. `RouteConfiguration / VirtualHost / Route`
5. `Cluster`

这个范围足够解释一个 HTTP 请求怎样从“进入 Envoy”走到“被转发给上游服务”。

## 这些资源分别是什么

### Listener

`Listener` 是 Envoy 对外监听的入口。

你可以先把它理解成：

- Envoy 在哪个 IP/端口接收请求
- 收到连接后，从这里开始决定后续怎么处理

如果没有 `Listener`，请求连 Envoy 的门都进不来。

### FilterChain

`FilterChain` 是连接级别的处理链选择结果。

它的职责不是“做具体业务路由”，而是回答：

- 这个连接应该按什么协议栈处理
- 应该挂哪一组 network filters
- 是否按 TLS、SNI、ALPN 等条件区分不同处理方式

在最小示例里，通常只有一个 `filter_chain`，所以你可以暂时把它理解成：

“请求进来后，先选中这条连接处理流水线。”

### HttpConnectionManager

`HttpConnectionManager`，简称 `HCM`，通常是 `filter_chain` 里最关键的 network filter。

它负责把底层连接上的字节流提升为 HTTP 语义，然后进入 HTTP 路由阶段。它主要做几件事：

- 识别 HTTP/1.1 或 HTTP/2
- 解析请求头、路径、Host
- 调用路由配置匹配请求
- 在请求进入上游前后执行 HTTP filters

如果没有 `HCM`，你就还停留在“连接处理”层，进不了 HTTP 路由层。

### RouteConfiguration / VirtualHost / Route

这部分负责回答一个问题：

“这个 HTTP 请求应该被转发到哪个逻辑上游？”

结构通常是三层：

1. `RouteConfiguration`
2. `VirtualHost`
3. `Route`

可以这样理解：

- `RouteConfiguration` 是一套路由表
- `VirtualHost` 先按域名或 Host 头做一层分组
- `Route` 再按路径、Header、方法等条件匹配

匹配成功后，路由动作通常会指向一个 `cluster`。

### Cluster

`Cluster` 代表一个逻辑上的上游服务集合。

它不是“单个实例”，而是 Envoy 眼中的一个转发目标组。这个组后面可以是：

- 静态 IP 列表
- DNS 解析结果
- 通过 xDS 动态发现的 endpoints

路由本身通常不直接选择某个具体实例，而是先选 `cluster`，再由 Envoy 在该 `cluster` 内做负载均衡。

## 核心机制 / 工作原理

下面是最小请求路径：

1. 客户端把请求打到 Envoy 暴露的 `listener` 端口。
2. Envoy 根据连接属性选中一个 `filter chain`。
3. `filter chain` 中的 `HttpConnectionManager` 把字节流按 HTTP 解析。
4. `HCM` 使用 `route configuration` 匹配 `Host`、路径等条件。
5. 匹配到某条 `route` 后，路由动作把请求指向目标 `cluster`。
6. Envoy 在这个 `cluster` 的可用上游里选一个 endpoint，发起转发。

如果你只记一句话，就记这个：

`filter chain` 决定“按什么协议栈处理连接”，`route` 决定“请求去哪个 cluster”。

## 最小示例

下面是一个最小 HTTP 转发配置，足够把请求从 `:10000` 转发到本地 `127.0.0.1:8080`：

```yaml
static_resources:
  listeners:
    - name: listener_http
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
                codec_type: AUTO
                route_config:
                  name: local_route
                  virtual_hosts:
                    - name: backend
                      domains: ["*"]
                      routes:
                        - match:
                            prefix: "/"
                          route:
                            cluster: local_service
                http_filters:
                  - name: envoy.filters.http.router
                    typed_config:
                      "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router

  clusters:
    - name: local_service
      connect_timeout: 2s
      type: STATIC
      lb_policy: ROUND_ROBIN
      load_assignment:
        cluster_name: local_service
        endpoints:
          - lb_endpoints:
              - endpoint:
                  address:
                    socket_address:
                      address: 127.0.0.1
                      port_value: 8080
```

## 怎么读这个示例

按请求路径读，不要按 YAML 从上到下死背：

1. 请求先到 `listener_http:10000`
2. 进入唯一的 `filter_chain`
3. `filter_chain` 里挂了 `HttpConnectionManager`
4. `route_config` 里所有域名都匹配 `*`
5. 所有路径前缀 `/` 都走 `local_service`
6. `local_service` 这个 `cluster` 里有一个上游 `127.0.0.1:8080`

这就是一个完整闭环。

## 典型使用场景

这个最小闭环是很多更复杂能力的底座，例如：

- API Gateway 的七层转发
- Kubernetes Ingress / Gateway 的底层代理逻辑
- Service Mesh sidecar 的入站和出站路由
- 灰度发布、按 Header 路由、按路径拆服务

复杂能力本质上大多是在这条主链上继续加条件和能力，而不是换了一套完全不同的模型。

## 常见误区

### 误区一：`filter chain` 就是 HTTP filter 链

不是。

- `filter chain` 是连接级别（network layer）的处理链
- `http_filters` 是 HTTP 请求级别的处理链

`HttpConnectionManager` 自己是一个 network filter，但它内部又管理一套 `http_filters`。

### 误区二：`route` 直接决定请求打到哪台机器

不是。

`route` 通常只决定去哪个 `cluster`，具体命中哪个实例，由 `cluster` 内的服务发现和负载均衡决定。

### 误区三：`cluster` 就等于 Kubernetes Service

不完全等于。

在很多场景里它们可以近似对应，但 `cluster` 是 Envoy 的抽象。它可以对接静态地址、DNS、EDS，不依赖某个特定平台。

### 误区四：只学 `route` 就够了

不够。

如果不理解 `listener` 和 `filter_chain`，你就不知道请求是如何进入 HTTP 路由阶段的，也很难理解 TLS、多协议、SNI 分流这些能力为什么挂在另一层。

## 与相近概念的区别

### `Listener` vs `Cluster`

- `Listener` 面向下游（downstream），负责接收请求
- `Cluster` 面向上游（upstream），负责转发目标

可以粗略记成：

- `Listener` 是入口
- `Cluster` 是出口目标组

### `FilterChain` vs `Route`

- `FilterChain` 决定连接按什么处理栈走
- `Route` 决定 HTTP 请求该转发到哪里

前者更靠前，后者发生在 HTTP 语义已经被解析之后。

### `Cluster` vs `Endpoint`

- `Cluster` 是逻辑组
- `Endpoint` 是组内具体实例

初学时可以先专注 `cluster`，先知道 Envoy 不会在路由阶段直接绑定单机实例。

## 示例后的第一层扩展建议

在这个最小闭环学会之后，再往外扩一层，顺序建议如下：

1. `VirtualHost` 和 `Route` 的匹配规则
2. `http_filters` 做了什么
3. `cluster` 的服务发现方式：`STATIC`、`STRICT_DNS`、`EDS`
4. `listener/filter_chain` 的 TLS 和 SNI 匹配
5. `LDS/RDS/CDS/EDS` 这些 xDS 资源如何分别下发

这个顺序比一开始就学全量资源更稳。

## 实战建议

- 第一次学习 Envoy，不要先背 xDS 缩写，先把请求链画出来。
- 看到配置文件时，优先问“这个对象处在请求路径的哪一段”，不要只看字段名。
- 排错时优先分层：请求没进 `listener`、没进正确 `filter_chain`、没命中 `route`、还是没连上 `cluster`。
- 如果你未来要学 Istio，先把这条主链吃透，会省很多力气。

## 相关主题

- [Envoy 路由匹配最小范围：VirtualHost 与 Route](./02-route-matching-basics.md)
- xDS：`LDS`、`RDS`、`CDS`、`EDS` 分别负责下发哪类资源
- HTTP filters 和 network filters 的分层关系
- TLS / SNI 为什么主要挂在 `listener` 和 `filter_chain` 层
- Service Mesh 中 sidecar 的入站和出站流量模型
