# 性能调优

## 一、一键脚本（推荐）

`deploy/tracker-tune.sh`：多发行版自适应的内核/系统调优脚本。

```bash
sudo ./tracker-tune.sh check                 # 环境自检（只读）
sudo ./tracker-tune.sh apply                 # 内核参数 + ulimit + NOTRACK + 持久化
sudo ./tracker-tune.sh apply --with-ring     # 额外：网卡 ring 调满
sudo ./tracker-tune.sh apply --with-rps      # 额外：RPS/RFS 多核分流
sudo ./tracker-tune.sh status                # 状态总览
sudo ./tracker-tune.sh set net.core.somaxconn 32768
sudo ./tracker-tune.sh rollback              # 一键回滚
```

自动探测：发行版家族（Debian/Ubuntu、RHEL/CentOS/Rocky/Alma/Fedora、openSUSE、
Arch、Alpine）、包管理器（apt/dnf/yum/zypper/pacman/apk）、init
（systemd/OpenRC/sysvinit）、防火墙后端（iptables-legacy/nft、纯 nftables）。

## 二、参数取舍

| 参数 | 默认 | 调优 | 理由 |
|---|---|---|---|
| `nf_conntrack_max` | 262144 | 4194304 | 表满会静默丢包 |
| `nf_conntrack_tcp_timeout_established` | 432000 | **86400** | 调小：短连接无需保留 5 天 |
| `rmem_max` / `wmem_max` | 212992 | 16777216 | 高 PPS 防内核丢包 |
| `netdev_max_backlog` | 1000 | 65535 | 网卡收包队列 |
| `somaxconn` | 4096 | 65535 | accept 队列 |
| `tcp_max_syn_backlog` | 1024 | 65535 | 半开连接队列（公网扫描） |
| `tcp_max_tw_buckets` | 65536 | 262144 | TIME_WAIT 上限 |
| `tcp_fin_timeout` | 60 | 15 | 更快回收 |
| `ip_local_port_range` | 32768-60999 | 10240-65535 | 临时端口范围 |

**NOTRACK（关键）**：对 tracker 端口打 `NOTRACK`，让流量根本不进 conntrack 表。
实测累计豁免可达数十亿包、数百 GB，conntrack 使用率趋近 0。

```bash
sudo ./tracker-tune.sh notrack-add 6969
```

## 三、重要限制

1. **NOTRACK 与 DNAT/Docker 端口映射冲突**：端口映射依赖 conntrack，加了
   NOTRACK 会失效。tracker 直接监听宿主机端口时才可用。
2. **hashsize 只能升不能降**：`/sys/module/nf_conntrack/parameters/hashsize`。
3. **firewalld 会清 raw 表**：RHEL 系需配置 direct 规则或在 reload 后重跑。
4. **`/etc/sysctl.conf` 与 `/etc/sysctl.d/*.conf` 重复项会互相覆盖**，保持单一来源。

## 四、验证

```bash
tracker-tune.sh status          # 11 项参数应全部 OK
dmesg | grep -c 'table full'    # 应为 0
iptables -t raw -L PREROUTING -n -v | grep NOTRACK   # 命中数持续增长
netstat -su | grep 'receive buffer errors'           # 应为 0
```

## 五、CPU 绑定（可选）

源码支持 `cpu-pinning`（把 worker 钉在物理核，高 PPS 下约 5-15% 收益），但
需要动态链接 `libhwloc`，官方 Release **未编译**该功能。需要时自行编译：

```bash
cargo build --release -p aquatic --no-default-features \
  --features udp,http,ws,prometheus,mimalloc,cpu-pinning
```
