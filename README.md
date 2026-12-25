
流程：
- **node_exporter**：
专门采集**主机本身**信息（CPU、内存、磁盘、网卡），暴露 `/metrics`。它只是众多 exporter 里的其中一个，不是万能采集器。

- **Prometheus**：
定时去拉 node_exporter（或者其他 exporter、已经埋点的业务服务）的 `/metrics`，解析、存到时序库，提供 PromQL 查询。

- **Grafana**：
连接 Prometheus 作为数据源，拿查询结果，做成图表、大盘、告警展示。


启动：

```
docker compose up -d
```

网络上：

- prometheus 通过服务名 `node-exporter:9100` 拉取指标
- grafana 数据源填 `http://prometheus:9090`



grafana操作：
初始密码，admin/admin


