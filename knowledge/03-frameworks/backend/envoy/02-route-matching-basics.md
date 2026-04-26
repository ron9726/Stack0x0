# Envoy 路由匹配最小范围：VirtualHost 与 Route

## 一句话结论

Envoy 的 HTTP 路由匹配可以先粗暴记成两步：

1. 先用 `Host` 命中一个 `VirtualHost`
2. 再在这个 `VirtualHost` 里按顺序匹配 `Route`

如果你理解了这两步，大多数七层路由配置都能读懂。

## 这个概念是什么

在 `HttpConnectionManager` 进入 HTTP 语义之后，Envoy 不会立刻看 `cluster`，而是先查一套路由表。

这套路由表通常长这样：

`RouteConfiguration -> VirtualHost -> Route`

它们的职责分层很明确：

- `RouteConfiguration`：整套路由配置
- `VirtualHost`：先按域名或 `Host` 头做第一层分流
- `Route`：在命中的 `VirtualHost` 里继续按路径、Header、方法等条件做第二层分流

## 为什么会这样

因为 HTTP 请求的分流通常天然就是两层：

1. 先看这个请求是发给哪个站点或域名
2. 再看这个站点下的具体路径和规则

如果没有 `VirtualHost` 这一层，所有域名和路径规则都会堆在一个大列表里，配置会更乱，也更难维护。

## 核心机制 / 工作原理

可以把 Envoy 的 HTTP 路由匹配理解成下面这段伪代码：

```text
route_config = select_route_config()
virtual_host = match_by_host(request.host)
route = first_route_in_virtual_host_that_matches(request)
cluster = route.action.cluster
```

关键点有两个：

### 第一层：匹配 VirtualHost

Envoy 会先根据请求里的 `Host` 或 `:authority` 头，在 `virtual_hosts` 列表里找一个匹配项。

你可以先把 `domains` 理解成“这个 vhost 负责哪些域名请求”。

最常见的写法有：

- 精确域名：`api.example.com`
- 通配域名：`*.example.com`
- 兜底：`*`

如果第一层都没命中，请求通常就无法按预期找到后续路由。

### 第二层：匹配 Route

选中某个 `VirtualHost` 之后，Envoy 会在它的 `routes` 列表里按顺序查找第一条匹配规则。

这里初学最该记住的是：

- `routes` 通常是“顺序匹配”
- 经常是“第一条命中即停止”

所以更具体的规则应该放前面，更宽泛的兜底规则放后面。

## 最小示例

下面这个示例展示了最典型的两层匹配：

```yaml
route_config:
  name: local_route
  virtual_hosts:
    - name: api
      domains: ["api.example.com"]
      routes:
        - match:
            prefix: "/users"
          route:
            cluster: user_service
        - match:
            prefix: "/"
          route:
            cluster: api_default_service

    - name: web
      domains: ["www.example.com", "example.com"]
      routes:
        - match:
            prefix: "/"
          route:
            cluster: web_service

    - name: catch_all
      domains: ["*"]
      routes:
        - match:
            prefix: "/"
          route:
            cluster: fallback_service
```

## 怎么读这个示例

假设来了几个请求：

### 请求一

```text
Host: api.example.com
Path: /users/123
```

匹配过程是：

1. `Host` 命中 `api` 这个 `VirtualHost`
2. 在 `api.routes` 里继续匹配
3. `/users/123` 命中 `prefix: /users`
4. 请求转发到 `user_service`

### 请求二

```text
Host: api.example.com
Path: /orders/9
```

匹配过程是：

1. `Host` 仍然命中 `api`
2. 第一条 `/users` 不匹配
3. 第二条 `/` 命中
4. 请求转发到 `api_default_service`

### 请求三

```text
Host: www.example.com
Path: /index.html
```

匹配过程是：

1. `Host` 命中 `web`
2. `web` 里只有一条 `/`
3. 请求转发到 `web_service`

### 请求四

```text
Host: unknown.example.com
Path: /foo
```

匹配过程是：

1. 前两个 `VirtualHost` 都不命中
2. 命中 `domains: ["*"]` 的 `catch_all`
3. 最终走 `fallback_service`

## 初学阶段最值得掌握的 match 类型

第一轮只需要抓住 3 类路径匹配：

### `prefix`

最常见，也最适合入门。

```yaml
match:
  prefix: "/api"
```

表示路径以前缀 `/api` 开头即可匹配。

### `path`

精确路径匹配。

```yaml
match:
  path: "/healthz"
```

适合健康检查、固定回调地址这类精确入口。

### `safe_regex`

正则匹配，更灵活，但也更复杂。

初学阶段先知道它存在就够了，不建议一开始就把路由设计建立在复杂正则上。

## 常见误区

### 误区一：`domains: ["*"]` 可以随便放

不能随便放。

它是兜底 `VirtualHost`。如果你对它的语义和优先级没概念，就很容易让很多请求都提前掉进兜底规则里，导致以为后面的域名配置失效。

### 误区二：Route 是“最精确优先”

不能简单这么理解。

在很多配置里，更安全的心智模型是：

“按 `routes` 列表顺序查找第一条命中的规则。”

所以不要假设 Envoy 会自动替你做“最长前缀优先”的魔法排序。配置顺序本身就是路由语义的一部分。

### 误区三：只看路径，不看 Host

这会让你误读配置。

同样的 `/users`，在不同 `VirtualHost` 下可能被路由到完全不同的 `cluster`。路径匹配只在已经命中的 `VirtualHost` 内部才有意义。

### 误区四：`VirtualHost` 是真实主机实例

不是。

它只是路由分组概念，跟上游机器实例没有直接对应关系。

## 与相近概念的区别

### `VirtualHost` vs `Cluster`

- `VirtualHost` 是路由分组，按下游请求的 Host 分流
- `Cluster` 是上游目标组，表示请求最终要发往哪类后端

一个 `VirtualHost` 下可以路由到多个 `cluster`。

### `prefix` vs `path`

- `prefix` 是前缀匹配
- `path` 是精确匹配

`/healthz` 这种固定地址通常适合 `path`，`/api` 这种路径树通常适合 `prefix`。

### `VirtualHost` vs DNS vhost

Envoy 里的 `VirtualHost` 是 HTTP 路由概念，不是操作系统或 Nginx 语境里的“真的虚拟主机实例”。它更接近“按 Host 分组的一套路由规则”。

## 典型使用场景

- 同一个 Envoy 对外服务多个域名
- 同一域名下按路径拆分多个后端服务
- 给未知域名或未知路径做兜底路由
- 为 `/healthz`、`/metrics`、`/api` 分配不同上游

## 实战建议

- 第一轮读配置，先画两层表：`Host -> VirtualHost`，`Path -> Route -> Cluster`。
- 写路由时，把更具体的规则放前面，把 `/` 这种兜底规则放最后。
- 除非场景确实需要，否则不要一开始就大量使用正则路由。
- 排错时先确认是“没命中 VirtualHost”还是“命中了错误的 Route”，这两类问题根因完全不同。

## 下一步该学什么

学完这一层，最自然的下一步有两个方向：

1. `http_filters` 在路由前后还能做什么
2. `cluster` 背后的服务发现和负载均衡是怎么工作的

如果你的目标是先看懂大多数业务配置，建议下一步先学 `cluster`。

## 相关主题

- [Envoy 最小资源闭环：listener、filter chain、route、cluster](./01-minimal-resource-loop.md)
- [Envoy 上游最小范围：Cluster、Endpoint 与负载均衡](./03-cluster-and-endpoint-basics.md)
- HTTP filters 与 network filters 的职责边界
- `STRICT_DNS`、`STATIC`、`EDS` 对 `cluster` 的影响
