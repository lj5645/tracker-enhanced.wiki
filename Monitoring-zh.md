# 监控

## Prometheus 指标

各协议独立暴露（默认地址见配置）：

```toml
[udp.metrics]
address = "0.0.0.0:9002"

[http.metrics]
address = "0.0.0.0:9001"

[ws.metrics]
address = "0.0.0.0:9003"
```

常用指标：

| 指标 | 含义 |
|---|---|
| `aquatic_torrents` | torrent 数量（按 IP 版本） |
| `aquatic_peers` | peer 数量 |
| `aquatic_requests_total` | 请求数（按协议/类型） |
| `aquatic_responses_total` | 响应数（按类型，含 error） |
| `aquatic_auto_bans_total` | 自动封禁计数（按原因/档位） |
| `aquatic_auto_ban_active` | 当前生效封禁数 |
| `aquatic_auto_ban_records` | 记录表条目数 |
| `aquatic_bytes_received_total` / `aquatic_bytes_sent_total` | 流量（按 IP 版本） |
| `aquatic_client_identity_checks_total` | 身份检测结果（按检查项/结果） |

抓取配置示例：

```yaml
scrape_configs:
  - job_name: aquatic-http
    static_configs:
      - targets: ["127.0.0.1:9001"]
  - job_name: aquatic-udp
    static_configs:
      - targets: ["127.0.0.1:9002"]
```

## Grafana 面板

仓库提供面板 JSON（`config/grafana/`，通过 provisioning 加载）：
流量、请求/响应速率、peers/torrents 规模、封禁趋势、身份检测命中。

部署方式（Prometheus + Grafana，host 网络便于抓取 127.0.0.1 指标）：

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    network_mode: host
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
  grafana:
    image: grafana/grafana:latest
    ports:
      - "192.168.66.99:3000:3000"
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
```

> 用 `docker compose restart` 管理容器；不要用第三方面板重启 compose 容器
> （重启后网络端点可能丢失，导致端口映射失效）。
