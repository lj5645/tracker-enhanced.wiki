# 增强功能

本分支在上游 aquatic 基础上增加的能力。上游行为见
[greatest-ape/aquatic](https://github.com/greatest-ape/aquatic)。

## IP 封禁

- 单 IP 与 CIDR（IPv4/IPv6）混合列表，支持行尾注释、空行、CRLF、BOM
- 双栈监听下 IPv4 客户端（`::ffff:a.b.c.d`）按 IPv4 匹配
- WebSocket 在**握手阶段**拒绝被封禁 IP，不会先建连接
- 格式错误的行跳过并告警，不影响其他条目

## 客户端封禁

按 peer_id 前缀封禁吸血客户端（迅雷 `-xl`、QQ 旋风 `-qd`、BitComet `-bc` 等）。
`ban_vampire_clients = true` 时同时启用内置前缀表。

**注意**：不要用 `-ut0`~`-ut9` 这类前缀封"伪造版本号"——Azureus peer_id 的
第 4 个字符是版本首位，列出 0-9 等于封禁全部 uTorrent。伪造版本交给下面的
`peer_id_strictness`。

## 非标准 / 伪装客户端检测

| 配置 | 作用 |
|---|---|
| `peer_id_strictness` | 检查 peer_id 是否为合法 Azureus / Mainline 格式，识别不可能存在的版本号（如 `-UT9999-`） |
| `peer_id_user_agent_mismatch` | peer_id 声明的客户端家族与 UA 不一致（如 `-TR4050-` 配 qBittorrent UA）；UA 无法识别时跳过，避免误判浏览器 WebTorrent |
| `peer_id_allowlist_path` | 误判豁免名单，命中的 peer_id 同时跳过上述两项 |

两种检测都支持 `off` / `warn`（仅日志 + 指标）/ `enforce`（拒绝并计违规）。
建议先 `warn` 观察，确认无误判再切 `enforce`。

## 请求过滤

| 过滤项 | 触发示例 | 说明 |
|---|---|---|
| SQL 注入 | `?id=1 union select` | 按词边界匹配，避免误伤十六进制参数 |
| 路径遍历 | `/../../etc/passwd` | 检查路径与参数，跳过 `info_hash`/`peer_id` |
| 爬虫 UA | `python-requests`、`curl`、`wget` | 仅 HTTP/WS |
| 缺 UA | 无 User-Agent 头 | 可用空 UA 绕过，仅粗筛 |
| 私网地址 | 源 IP 为 10/8、192.168/16 等 | 默认关闭（内网部署需要关闭） |

## 自动封禁

窗口计数 + 分档处罚：

- **高危原因**（SQL 注入、爬虫、client_banned）：首犯即封（`immediate_ban_secs`）
- **可疑原因**（缺 UA、私网、非标 peer_id）：达到 `threshold` 才封
- **累进升级**：同一 IP 反复违规按 `escalation_steps`（如 5 分钟→1 小时→1 天→永久）
- **客户端封禁固定 1 天**，不参与升级（避免误伤 NAT 用户）
- **私网地址永不封禁**：hairpin NAT 下内网客户端共享路由器源 IP，封禁会拖垮整个局域网
- 记录上限自动扩容（10 万 → 200 万），无需手工调参
- 永久封禁立即写入 `ip-ban-list.txt`，重启不丢

## 连接与资源保护

| 功能 | 配置 | 作用 |
|---|---|---|
| TCP Keepalive | `[http] tcp_keepalive_secs` | 快速清理死连接 |
| 连接数上限 | `[http] max_connections` | 防连接风暴耗尽内存 |
| Socket 缓冲 | `[udp] socket_recv_buffer_size` 等 | 高负载防丢包 |
| 私网保护 | `[auto_ban] ban_private_ips = false` | 私网/回环/链路本地永不封禁 |

## 热重载

`SIGUSR1` 重载配置与封禁列表，`SIGUSR2` 只重载 IP 封禁列表，无需重启进程。
