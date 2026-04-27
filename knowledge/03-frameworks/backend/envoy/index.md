# Envoy 专题

## 一句话说明

这个目录用于集中沉淀 Envoy 相关知识，优先围绕资源模型、请求路径、路由机制、上游选择和控制面下发来组织。

## 当前内容

- [01. Envoy 最小资源闭环：listener、filter chain、route、cluster](./01-minimal-resource-loop.md)
- [02. Envoy 路由匹配最小范围：VirtualHost 与 Route](./02-route-matching-basics.md)
- [03. Envoy 上游最小范围：Cluster、Endpoint 与负载均衡](./03-cluster-and-endpoint-basics.md)
- [04. Envoy 动态发现最小范围：CDS、EDS 与 xDS 心智模型](./04-xds-cds-and-eds-basics.md)
- [05. Envoy EDS Cluster 实战入门：路由命中后会发生什么，配置该怎么写](./05-eds-cluster-runtime-and-config.md)
- [06. Envoy xDS 第一轮总览：LDS、RDS、CDS、EDS 如何串起来](./06-xds-resource-map.md)
- [07. Envoy xDS 更新模型入门：ADS、SotW、Delta 到底是什么](./07-ads-sotw-delta-basics.md)
- [08. Envoy 运行时怎么看动态配置：config_dump 与 xDS 资源观察](./08-config-dump-and-xds-runtime-view.md)
- [09. Envoy 当前学习范围内各类资源的完整配置例子](./09-resource-config-examples.md)

## 推荐阅读顺序

1. [01. Envoy 最小资源闭环：listener、filter chain、route、cluster](./01-minimal-resource-loop.md)
2. [02. Envoy 路由匹配最小范围：VirtualHost 与 Route](./02-route-matching-basics.md)
3. [03. Envoy 上游最小范围：Cluster、Endpoint 与负载均衡](./03-cluster-and-endpoint-basics.md)
4. [04. Envoy 动态发现最小范围：CDS、EDS 与 xDS 心智模型](./04-xds-cds-and-eds-basics.md)
5. [05. Envoy EDS Cluster 实战入门：路由命中后会发生什么，配置该怎么写](./05-eds-cluster-runtime-and-config.md)
6. [06. Envoy xDS 第一轮总览：LDS、RDS、CDS、EDS 如何串起来](./06-xds-resource-map.md)
7. [07. Envoy xDS 更新模型入门：ADS、SotW、Delta 到底是什么](./07-ads-sotw-delta-basics.md)
8. [08. Envoy 运行时怎么看动态配置：config_dump 与 xDS 资源观察](./08-config-dump-and-xds-runtime-view.md)
9. [09. Envoy 当前学习范围内各类资源的完整配置例子](./09-resource-config-examples.md)

## 第一阶段收口

当前前 8 篇主线内容已经覆盖 Envoy 第一阶段的最小闭环，第 09 篇则作为真实配置例子补充。重点包括：

- 请求路径主干：`listener -> route -> cluster -> endpoint`
- xDS 资源主干：`LDS -> listener`、`RDS -> route`、`CDS -> cluster`、`EDS -> endpoint`
- `type: EDS` 的 cluster 如何在运行时拿到 endpoints
- `ADS / SotW / Delta` 这类更新模型的最小心智模型
- 如何通过 `config_dump` 从运行时视角验证动态配置是否真的进入 Envoy

如果后续上下文丢失，重新进入 Envoy 学习时，可以先从这一页确认当前已经学完的边界，再决定下一阶段往哪条线继续。

## 下一阶段建议

当前最推荐的下一阶段不是继续深挖 xDS 协议细节，而是先转向数据面能力，优先顺序建议如下：

1. `http_filters`
2. TLS、SNI 与 filter chain 匹配
3. timeout、retry、circuit breaking
4. health check、outlier detection
5. access log、stats、tracing

原因是：

- 第一阶段已经把资源骨架和运行时视图串完了
- 下一步更适合学习“请求在 Envoy 里还能被做什么处理”
- 这样可以把“资源模型”过渡到“流量行为模型”

如果未来要回到控制面继续深挖，再建议进入这条线：

1. ACK / NACK
2. `version_info` 与 `nonce`
3. warming 与资源依赖顺序
4. ADS 在复杂控制面里的资源编排

## 后续可扩展主题

- HTTP filters 与 network filters
- TLS、SNI 与 filter chain 匹配
- 超时、重试、熔断、outlier detection
- Service Mesh / Istio 中的 Envoy 流量模型
