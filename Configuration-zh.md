# 配置说明（完整参考）

本文列出**全部配置项**、默认值、校验规则与常见用法。所有字段未写时取默认值；
完整模板用 `./aquatic -p` 生成（三段全量、带注释）。

## 1. 配置文件与协议选择

一份 `config.toml` 可同时描述三个协议，每个协议一张顶层表：

```toml
[udp.network]
address = "0.0.0.0:6969"

[http.network]
address_ipv4 = "0.0.0.0:8080"

[ws.network]
address = "0.0.0.0:8081"
```

**协议由启动命令决定，配置只提供参数**（没有 `enabled` 开关）：

| 命令 | 配置 | 结果 |
|---|---|---|
| `aquatic udp -c config.toml` | 有 `[udp]` 段 | 用该段启动 UDP |
| `aquatic udp -c config.toml` | 无 `[udp]` 段 | 报错：文件里没有该段 |
| `aquatic http -c config.toml` | 构建不含 HTTP | 报错：列出本构建支持的协议 |
| `aquatic -c config.toml` | — | 报错：要求写明协议 |
| `aquatic udp -c 旧单协议配置.toml` | 旧格式 | 按旧路径加载，行为不变 |

要点：

- 未被选中的协议表**不会被解析**——同一份文件可同时给 Linux（三协议）与
  Windows（仅 UDP）使用。
- **HTTP 与 WebSocket 同为 TCP，不能共用端口**；UDP 与 TCP 端口空间独立，可重号。
  示例按 UDP 6969 / HTTP 8080 / WS 8081 错开。
- 单协议模板：`aquatic udp -p`、`aquatic http -p`、`aquatic ws -p`。

生产建议用 systemd 模板单元（一份配置管三个进程）：

```ini
# /etc/systemd/system/aquatic@.service
[Unit]
Description=aquatic %i tracker
After=network.target

[Service]
ExecStart=/usr/local/bin/aquatic %i -c /etc/aquatic/config.toml
Restart=always
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

```bash
systemctl enable --now aquatic@udp aquatic@http aquatic@ws
```

## 2. 顶层字段（各协议段共用）

| 字段 | 默认 | 说明 |
|---|---|---|
| `socket_workers` | 1 | socket worker 线程数，建议 = 物理核数 |
| `swarm_workers` | 1 | swarm 状态线程数，通常 1 足够 |
| `log_level` | `"warn"` | `error` / `warn` / `info` / `debug` / `trace` |

## 3. `[network]`

### HTTP / WebSocket

| 字段 | 默认 | 说明 |
|---|---|---|
| `use_ipv4` | `true` | 启用 IPv4 监听 |
| `use_ipv6` | `true` | 启用 IPv6 监听 |
| `address_ipv4` | `"0.0.0.0:3000"` | IPv4 监听地址（HTTP）/ WS 用 `address` |
| `address_ipv6` | `"[::]:3000"` | IPv6 监听地址 |
| `tcp_backlog` | `1024` | TCP 半连接队列 |
| `enable_tls` | `false` | 启用 TLS |
| `tls_certificate_path` | `""` | 证书（DER 编码 X.509） |
| `tls_private_key_path` | `""` | 私钥（DER，PKCS#8 / PKCS#1） |
| `keep_alive` | `true` | 响应后保持连接 |
| `runs_behind_reverse_proxy` | `false` | 位于反向代理之后 |
| `reverse_proxy_ip_header_name` | `"X-Forwarded-For"` | 取真实 IP 的头部 |
| `reverse_proxy_ip_header_format` | `"last_address"` | 取值方式（`last_address` / `first_address`） |
| `set_only_ipv6` | `true` | IPv6 socket 仅收 IPv6 流量（false = 双栈） |
| `max_connections_per_worker` | `100000` | 每 worker 并发连接上限（0 不限，仅 HTTP/WS） |
| `socket_recv_buffer_size` | 系统默认 | Socket 接收缓冲（字节，仅 HTTP） |
| `socket_send_buffer_size` | 系统默认 | Socket 发送缓冲（仅 HTTP） |
| `tcp_keepalive` | `true` | TCP Keepalive（仅 HTTP） |
| `tcp_keepalive_idle_secs` | `60` | 空闲多久开始探测 |
| `tcp_keepalive_interval_secs` | `10` | 探测间隔 |
| `tcp_keepalive_probes` | `3` | 探测次数 |
| `websocket_max_message_size` | `65536` | WS 单消息上限（字节） |
| `websocket_max_frame_size` | `65536` | WS 单帧上限 |
| `websocket_write_buffer_size` | `65536` | WS 写缓冲 |
| `use_io_uring` | `true` | WS 是否使用 io_uring |
| `ring_size` | `512` | io_uring ring 大小 |

### UDP

| 字段 | 默认 | 说明 |
|---|---|---|
| `address` | `"0.0.0.0:6969"` | 监听地址（UDP 单栈 v4 + 可选 v6） |
| `socket_recv_buffer_size` | 系统默认 | 接收缓冲，高负载必调（见性能调优） |
| `socket_send_buffer_size` | 系统默认 | 发送缓冲 |
| `poll_timeout_ms` | `1` | 事件轮询超时 |
| `resend_buffer_max_len` | `64` | 待重发响应缓冲条目上限 |

## 4. `[protocol]`

| 字段 | HTTP 默认 | UDP 默认 | WS 默认 | 说明 |
|---|---|---|---|---|
| `max_scrape_torrents` | 100 | 100 | 100 | 单次 scrape 接受的 torrent 数 |
| `max_peers` | 50 | — | — | announce 返回 peers 上限（UDP 用 numwant） |
| `max_offers` | — | — | 10 | WS 单次 announce 的 WebRTC offer 上限 |
| `peer_announce_interval` | 120 | 120 | 120 | 建议客户端 announce 间隔（秒） |

## 5. `[cleaning]`

| 字段 | 默认 | 说明 |
|---|---|---|
| `torrent_cleaning_interval` | `30` | 清理 torrent 的间隔（秒） |
| `connection_cleaning_interval` | `60` | 清理连接的间隔（秒，TCP） |
| `max_peer_age` | `1800` | peer 多久未 announce 视为过期（秒） |
| `max_connection_idle` | `180` | 连接空闲多久关闭（秒，TCP） |
| `max_offer_age` | `60` | WS offer 过期时间（秒） |

## 6. `[privileges]`

| 字段 | 默认 | 说明 |
|---|---|---|
| `drop_privileges` | `false` | 绑定端口后降权 |
| `user` | `"nobody"` | 降权目标用户 |
| `group` | `"nogroup"` | 降权目标用户组 |

## 7. `[access_list]`（info hash 允许列表）

| 字段 | 默认 | 说明 |
|---|---|---|
| `mode` | `"off"` | `on` / `off`；开启后只服务列表内的 info hash |
| `path` | `""` | 列表文件路径（每行一个 info hash） |

## 8. `[ip_ban]`

| 字段 | 默认 | 说明 |
|---|---|---|
| `mode` | `"off"` | `on` / `off` |
| `path` | `"./ip-ban-list.txt"` | 列表文件 |

列表格式（单 IP、CIDR、IPv6、行尾注释、空行、CRLF、BOM 均支持）：

```
192.168.1.100
10.0.0.0/8
2001:db8::/32
203.0.113.9  # scanner
```

- 双栈监听下 IPv4 客户端（`::ffff:a.b.c.d`）自动按 IPv4 匹配
- WebSocket 在握手阶段即拒绝被封禁 IP
- 格式错误的行跳过并告警

## 9. `[client_ban]`

| 字段 | 默认 | 说明 |
|---|---|---|
| `mode` | `"off"` | `on` / `off`（关掉后仅影响前缀列表，不影响下面两项检测） |
| `path` | `"./client-ban-list.txt"` | peer_id 前缀列表 |
| `ban_vampire_clients` | `true` | 同时启用内置吸血客户端前缀（`-xl`/`-sd`/`-qd`/`-bn`/`-bc` 等） |
| `peer_id_strictness` | `"off"` | peer_id 格式校验：`off` / `warn` / `enforce` |
| `peer_id_user_agent_mismatch` | `"off"` | peer_id 与 UA 家族一致性：`off` / `warn` / `enforce` |
| `peer_id_allowlist_path` | `""` | 豁免名单（每行一个前缀），命中则跳过上述两项检测 |

> `peer_id_strictness` 识别不可能的版本号（如 `-UT9999-`）与非法格式；
> 未知客户端代码只做格式检查。建议先 `warn` 观察日志与
> `aquatic_client_identity_checks_total` 指标，确认无误判再切 `enforce`。

## 10. `[request_filter]`

| 字段 | 默认 | 说明 |
|---|---|---|
| `filter_sql_injection` | `false` | SQL 关键字（按词边界；跳过 `info_hash`/`peer_id` 原始值） |
| `filter_path_traversal` | `false` | `../` 及编码变体 |
| `filter_crawlers` | `false` | 爬虫 UA（bot/crawler/spider/scraper/python-requests/curl/wget 等） |
| `filter_private_ips` | `false` | 拒绝私网源 IP（公网部署可开；有内网客户端时保持 false） |
| `filter_missing_user_agent` | `false` | 拒绝无 UA 请求（空 UA 可绕过，粗筛） |

> 开启 `filter_crawlers` 后，newTrackon 等检测站点会显示 "Request filtered"
> （它们用 python-requests）。需要被收录时把 `filter_crawlers` 与
> `filter_missing_user_agent` 都设为 `false`。

## 11. `[auto_ban]`

| 字段 | 默认 | 说明 |
|---|---|---|
| `enabled` | `false` | 启用自动封禁（依赖已启用的过滤器） |
| `threshold` | `10` | 可疑/启发式档的窗口计数阈值 |
| `window_secs` | `60` | 统计窗口（秒） |
| `ban_duration_secs` | `0` | 可疑档封禁时长，0 = 永久 |
| `immediate_ban_secs` | `0` | 高危档首次封禁时长，0 = 沿用 `ban_duration_secs` |
| `ban_list_path` | `"./ip-ban-list.txt"` | 永久封禁立刻写入此文件 |
| `flush_interval_secs` | `60` | 重试写入 / 热重载间隔（秒） |
| `escalation_enabled` | `false` | 累进封禁 |
| `escalation_steps` | `"300,3600,86400"` | 第 1/2/3 次时长，用完转永久 |
| `offense_decay_secs` | `86400` | 多久无新违规清空前科（累进时必须 > 0） |
| `client_ban_duration_secs` | `86400` | 吸血客户端固定封禁时长（0 = 沿用旧行为） |
| `client_ban_jitter_secs` | `1800` | 到期时间 ±抖动（秒），分散解封 |
| `client_ban_list_path` | `"./client-ban-ips.txt"` | 临时封禁持久化文件（`<ip> <expire>`） |
| `ban_private_ips` | `false` | 是否允许封禁私网/回环/链路本地地址（生产保持 false） |

**分档规则**：

| 档位 | 触发原因 | 处置 |
|---|---|---|
| 高危 | SQL 注入、路径遍历、爬虫、缺 UA | 首次即封（`immediate_ban_secs`） |
| 客户端 | peer_id 命中封禁列表 | 首次即封，固定 1 天，永不升级 |
| 可疑 | 私网 IP | 达到 `threshold` 后封 |
| 启发式 | 非标 peer_id、UA 不一致（仅 enforce） | 达到阈值后按阶梯升级 |

**启动校验（会拒绝启动）**：

- 可能产生永久封禁时（`ban_duration_secs = 0` 或 `escalation_enabled = true`）：
  `ban_list_path` 必须非空、`[ip_ban].mode = "on"`、且两者指向同一文件
- `escalation_steps` 必须是合法逗号分隔秒数
- `runs_behind_reverse_proxy = true` 时 `[trusted_proxies].enabled` 必须为 true 且列表非空

> 默认 `enabled = false`：自动封禁依赖过滤器计数，误判会批量封禁正常用户。
> 建议先观察日志再开启。

## 12. `[trusted_proxies]`

| 字段 | 默认 | 说明 |
|---|---|---|
| `enabled` | `false` | 启用可信代理 |
| `path` | `""` | 代理 IP/CIDR 列表（每行一个） |

- 只有连接来自列表内代理时才读取 `X-Forwarded-For`，防止伪造
- 多级代理取"从右往左第一个不在列表中的地址"
- WebSocket 握手阶段同样适用

## 13. `[metrics]`

| 字段 | 默认 | 说明 |
|---|---|---|
| `run_prometheus_endpoint` | `false` | 启用 Prometheus 端点 |
| `prometheus_endpoint_address` | `"127.0.0.1:9002"` | 监听地址（UDP 9001 / HTTP 9002 / WS 9003） |
| `torrent_count_update_interval` | `300` | torrent 计数刷新间隔（秒） |

> 指标端点**没有认证**，默认只监听本机；远程抓取请用防火墙或反向代理限制来源。

## 14. `[cpu_pinning]`

| 字段 | 默认 | 说明 |
|---|---|---|
| `active` | `false` | 启用 CPU 绑定 |
| `direction` | `"ascending"` | 绑核方向（`ascending` / `descending`） |
| `core_offset` | `0` | 起始核心偏移 |

> **官方 Release 未编译此功能**（需要 hwloc，会造成动态库依赖）。自行编译时加
> `--features cpu-pinning` 并安装 `libhwloc-dev`。仅在高 PPS 场景有 5-15% 收益。

## 15. 完整生产示例

```toml
socket_workers = 4
swarm_workers = 1
log_level = "warn"

[http.network]
address_ipv4 = "0.0.0.0:8080"
address_ipv6 = "[::]:8080"
tcp_backlog = 4096
socket_recv_buffer_size = 2097152
socket_send_buffer_size = 2097152
max_connections_per_worker = 100000
tcp_keepalive = true
tcp_keepalive_idle_secs = 60
tcp_keepalive_interval_secs = 10
tcp_keepalive_probes = 3

[http.protocol]
max_scrape_torrents = 100
max_peers = 50
peer_announce_interval = 120

[http.cleaning]
torrent_cleaning_interval = 30
connection_cleaning_interval = 60
max_peer_age = 1800
max_connection_idle = 180

[http.access_list]
mode = "off"
path = ""

[http.ip_ban]
mode = "on"
path = "./ip-ban-list.txt"

[http.client_ban]
mode = "on"
path = "./client-ban-list.txt"
ban_vampire_clients = true
peer_id_strictness = "warn"
peer_id_user_agent_mismatch = "warn"
peer_id_allowlist_path = ""

[http.request_filter]
filter_sql_injection = true
filter_path_traversal = true
filter_crawlers = true
filter_private_ips = false
filter_missing_user_agent = true

[http.auto_ban]
enabled = true
threshold = 20
window_secs = 60
ban_duration_secs = 0
immediate_ban_secs = 0
ban_list_path = "./ip-ban-list.txt"
flush_interval_secs = 60
escalation_enabled = true
escalation_steps = "300,3600,86400"
offense_decay_secs = 86400
client_ban_duration_secs = 86400
client_ban_jitter_secs = 1800
client_ban_list_path = "./client-ban-ips.txt"
ban_private_ips = false

[http.metrics]
run_prometheus_endpoint = true
prometheus_endpoint_address = "127.0.0.1:9002"
torrent_count_update_interval = 300
```

## 16. 使用方法（详细）

### 启动

```bash
# 单进程跑一个协议
./aquatic-linux-x86_64 udp  -c config.toml &
./aquatic-linux-x86_64 http -c config.toml &
./aquatic-linux-x86_64 ws   -c config.toml &

# 或 systemd（推荐）
systemctl enable --now aquatic@udp aquatic@http aquatic@ws
```

### 热重载

| 信号 | 作用 |
|---|---|
| `SIGUSR1` | 重载访问列表与 TLS 证书 |
| `SIGUSR2` | 重载 IP 封禁、客户端封禁、可信代理列表 |

```bash
kill -USR2 $(pgrep -f 'aquatic.*http')    # 改完封禁列表后
```

### 验证

```bash
# 配置是否被正确解析（启动日志无报错、监听生效）
ss -lntup | grep -E '6969|8080|8081'

# 指标
curl -s 127.0.0.1:9002/metrics | grep -E 'aquatic_(peers|torrents)'

# announce 自测（info_hash/peer_id 各 20 字节）
curl -s "http://127.0.0.1:8080/announce?info_hash=%C0%C1%C2%C3%C4%C5%C6%C7%C8%C9%CA%CB%CC%CD%CE%CF%D0%D1%D2%D3&peer_id=-qB5240-test0000000000&port=6881&uploaded=0&downloaded=0&left=0&compact=1"
```

### 故障排查

| 现象 | 原因与处理 |
|---|---|
| 启动报 `no [udp] section` | 命令行的协议与配置文件里缺少对应段 |
| HTTP 启动报 `io_uring` / `ENOSYS` | 内核 < 5.8 或容器 seccomp 拦截（加 `--security-opt seccomp=unconfined`） |
| HTTP 启动报 `EPERM`/`not permitted` | 同上；或非 root 绑定 < 1024 端口 |
| 启动报 `ban_list_path must equal ip_ban.path` | 永久封禁三条件不满足（见 11 节） |
| 客户端报 `Request filtered` | 命中过滤规则；检查 `filter_crawlers` / `filter_missing_user_agent` / 私网 |
| 客户端报 `IP banned` / `IP auto-banned` | 在 `ip-ban-list.txt` / `client-ban-ips.txt` 中；删除条目后 `SIGUSR2` |
| 指标端点 404 / 拒绝连接 | `run_prometheus_endpoint` 未开、地址错、或只绑了 127.0.0.1 |
| `newTrackon` 显示不工作 | `filter_crawlers` 与 `filter_missing_user_agent` 需为 false |

### PC 端抓包确认协议

HTTP announce 正常返回 bencode（`d8:completei...`）；失败返回
`d14:failure reason...`。UDP 用 connect/announce 二进制协议，抓包见
`udp dpt:6969`。
