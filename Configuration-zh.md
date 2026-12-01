# 配置说明

## 文件结构

配置为 TOML，三个协议各一个顶层段：

```toml
[udp]
# UDP tracker 配置

[http]
# HTTP tracker 配置

[ws]
# WebSocket tracker 配置
```

启动哪个协议由命令行决定（`udp` / `http` / `ws`），配置里不需要开关。
生成带全部默认字段的完整模板：

```bash
./aquatic-linux-x86_64 -p > config.toml
```

## 常用配置项

### 监听与线程

```toml
[udp]
address = "0.0.0.0:6969"
workers = 4                 # socket worker 数，建议 = 物理核数
[udp.metrics]
address = "0.0.0.0:9002"    # Prometheus 指标端点
```

### IP 封禁

```toml
[ip_ban]
mode = "on"                 # on | off
path = "./ip-ban-list.txt"
```

列表文件支持单 IP、CIDR、IPv6、行尾注释与 BOM：

```
192.168.1.100
10.0.0.0/8
2001:db8::/32
203.0.113.9  # 扫描器
```

### 客户端封禁（吸血客户端）

```toml
[client_ban]
mode = "on"
path = "./client-ban-list.txt"
ban_vampire_clients = true          # 内置 -xl/-sd/-qd/-bn/-bc 等前缀
peer_id_strictness = "warn"         # off | warn | enforce
peer_id_user_agent_mismatch = "warn"
peer_id_allowlist_path = ""         # 误判豁免名单（每行一个前缀）
```

### 请求过滤

```toml
[http.request_filter]
filter_sql_injection = true
filter_path_traversal = true
filter_crawlers = true
filter_private_ips = false          # 内网客户端需要 false
filter_missing_user_agent = true
```

> `info_hash` 与 `peer_id` 的原始值不参与注入/遍历检查（它们是随机的 20 字节
> 二进制数据，含 `--`、`%2e%2e` 属正常）。

### 自动封禁

```toml
[http.auto_ban]
enabled = true
threshold = 20              # 窗口内违规次数
window_secs = 60
ban_duration_secs = 0       # 0 = 永久（写入 ip-ban-list.txt）
immediate_ban_secs = 0      # 高危原因首犯即封
escalation_enabled = true
escalation_steps = "300,3600,86400"
client_ban_duration_secs = 86400
client_ban_list_path = "./client-ban-ips.txt"
ban_private_ips = false     # 私网地址永不封禁（推荐）
```

### 热重载

| 信号 | 作用 |
|---|---|
| `SIGUSR1` | 重载配置与封禁列表 |
| `SIGUSR2` | 仅重载 IP 封禁列表 |

```bash
kill -USR1 $(pgrep -f 'aquatic-linux.*http')
```

## 完整示例

仓库根目录的 `config.toml` 是可直接使用的完整示例；
`docs/performance-tuning.md` 说明与内核相关的配合项。
