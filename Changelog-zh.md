# 更新日志

完整历史见仓库 [CHANGELOG.md](https://github.com/lj5645/tracker-enhanced/blob/master/CHANGELOG.md)。
本页列出主要版本。

## v1.5.21
- 官方 Release **不再编译 CPU 绑定**（cpu-pinning）：消除 `libhwloc.so.15`
  运行时依赖，二进制除 glibc 外无额外动态库

## v1.5.20
- Linux 构建基线改为 glibc 2.34（Debian 12+ / Ubuntu 22.04+ / RHEL 9 可用）

## v1.5.19
- 修复：私网封禁在重启恢复时复活（恢复路径也过滤私网地址）

## v1.5.18
- 修复：**自动封禁不再封禁私网 / 回环 / 链路本地地址**
  （hairpin NAT 下路由器地址被封导致全内网不可用的生产事故）
- 新增配置 `auto_ban.ban_private_ips`（默认 false，仅测试开启）

## v1.5.17
- 修复：SQL 注入 / 路径遍历过滤误伤正常客户端（`peer_id` 随机含 `--`、
  `%2e%2e` 被判注入）——检查时跳过 `info_hash` / `peer_id` 原始值

## v1.5.16
- 新增：WebSocket 协议完成下载计数，scrape 返回真实 `downloaded`

## v1.5.15
- 修复：HTTP scrape 响应的 `downloaded` 字段写死为 0，改为真实计数

## v1.5.14
- 自动封禁记录表自动扩容（10 万 → 200 万上限）

## v1.5.13
- 新增：`aquatic_bytes_received_total` / `aquatic_bytes_sent_total` 流量指标
- Grafana 面板增加流量面板

## v1.5.12
- 修复：socket 缓冲区配置未生效

## v1.5.11
- 修复：IP 封禁列表解析拒绝行尾注释 / CRLF / BOM

## v1.5.10
- 修复：WebSocket 握手阶段未检查封禁

## v1.5.9
- HTTP：单连接支持 100-continue
- WS：TLS 运行时拒绝非 TLS 握手
- UDP：日志内存暴涨修复
- TCP Keepalive、连接数上限、请求过滤（SQL/路径/爬虫/缺 UA/私网）
- 自动封禁（窗口计数、累进、即时档、客户端封禁 1 天）
- 可信代理、热重载（SIGUSR1/USR2）、Prometheus 指标与 Grafana 面板
