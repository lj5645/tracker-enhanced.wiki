# 快速开始

## 1. 下载

从 [Releases](https://github.com/lj5645/tracker-enhanced/releases) 下载：

| 平台 | 文件 | 协议 |
|---|---|---|
| Linux x86_64 | `aquatic-linux-x86_64` | UDP + HTTP + WebSocket |
| Windows x86_64 | `aquatic-windows-x86_64.exe` | 仅 UDP |

> GitHub 直连不畅时可使用镜像前缀，例如
> `https://ghfast.top/https://github.com/...`。

## 2. 运行环境要求（Linux）

| 要求 | 说明 |
|---|---|
| **glibc ≥ 2.34** | Debian 12+、Ubuntu 22.04+、RHEL 9 满足；Ubuntu 20.04 / Debian 11（2.31）不满足 |
| **内核 ≥ 5.8**（HTTP/WS） | glommio 依赖 io_uring；UDP 无此要求 |
| **无额外动态库** | 官方 Release 未编译 CPU 绑定，不需要 hwloc |
| 容器内 | 需 `--security-opt seccomp=unconfined`（io_uring 被默认 seccomp 拦截） |

## 3. 首次启动

```bash
# 生成默认配置
./aquatic-linux-x86_64 -p

# 启动（按需选择协议，可同时运行多个进程）
./aquatic-linux-x86_64 udp  -c config.toml
./aquatic-linux-x86_64 http -c config.toml
./aquatic-linux-x86_64 ws   -c config.toml

# 查看二进制实际包含哪些协议
./aquatic-linux-x86_64 --help
```

一份 `config.toml` 同时包含 `[udp]` / `[http]` / `[ws]` 三段，启动哪个协议由
命令行参数决定，不需要在配置里开关。

## 4. 验证

```bash
# 指标端点（默认 9001/9002，取决于配置）
curl -s localhost:9001/metrics | head

# HTTP announce 自测
curl -s "http://127.0.0.1:6969/announce?info_hash=%C0%C1%C2%C3%C4%C5%C6%C7%C8%C9%CA%CB%CC%CD%CE%CF%D0%D1%D2%D3&peer_id=-qB5240-test0000000000&port=6881&uploaded=0&downloaded=0&left=0&compact=1"
```

## 完整安装流程（systemd，从零开始）

```bash
# 1. 目录与二进制
sudo mkdir -p /home/tracker && cd /home/tracker
curl -4 -L --retry 3 -o aquatic \
  https://github.com/lj5645/tracker-enhanced/releases/latest/download/aquatic-linux-x86_64
chmod +x aquatic && ./aquatic --version

# 2. 配置文件与封禁列表
./aquatic -p > config.toml
cp /path/to/ip-ban-list.txt /path/to/client-ban-list.txt .   # 可从仓库 config/ 获取模板

# 3. 内核调优（可选但推荐，多发行版脚本）
sudo cp /path/to/tracker-tune.sh /usr/local/sbin/
sudo tracker-tune.sh check && sudo tracker-tune.sh apply

# 4. systemd 单元
sudo tee /etc/systemd/system/aquatic@.service >/dev/null <<'UNIT'
[Unit]
Description=aquatic %i tracker
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/home/tracker
ExecStart=/home/tracker/aquatic %i -c /home/tracker/config.toml
Restart=always
RestartSec=3
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
UNIT
sudo systemctl daemon-reload
sudo systemctl enable --now aquatic@udp aquatic@http aquatic@ws

# 5. 防火墙（只开 announce 端口）
sudo firewall-cmd --permanent --add-port=6969/tcp --add-port=6969/udp 2>/dev/null || \
  sudo ufw allow 6969/tcp && sudo ufw allow 6969/udp

# 6. 验证
systemctl status aquatic@udp aquatic@http aquatic@ws
curl -s 127.0.0.1:9002/metrics | grep aquatic_peers
```

> 正式上线前把 `config.toml` 里的监听地址、`socket_workers`（= 物理核数）、
> 封禁列表路径按实际调整；完整字段见[配置说明](Configuration-zh)。

## 常见问题

| 问题 | 处理 |
|---|---|
| `GLIBC_2.38 not found` | 用了旧版本二进制；v1.5.20 起要求 glibc ≥ 2.34 |
| `libhwloc.so.15: cannot open shared object file` | 旧版本（≤ v1.5.20）的依赖；v1.5.21 起官方构建不含该依赖 |
| HTTP 启动报 `io_uring` / `ENOSYS` | 内核 < 5.8；或容器 seccomp 拦截（`--security-opt seccomp=unconfined`） |
| 客户端 `Request filtered` | 过滤规则命中，见[配置说明](Configuration-zh)第 10 节 |
| 客户端 `IP banned` | 在封禁列表中；删除条目后 `SIGUSR2` 热重载 |
| 指标端点连不上 | 默认只绑 `127.0.0.1`；远程抓取需改地址 + 防火墙限制 |
| 重启后服务没起来 | 未 enable systemd 单元；或用 `nohup` 手动启动（重启不恢复） |

## 5. 下一步

- [配置说明](Configuration-zh)：封禁列表、过滤规则、自动封禁
- [性能调优](Performance-Tuning-zh)：内核参数与 conntrack
- [部署](Deployment-zh)：systemd 托管与日志
