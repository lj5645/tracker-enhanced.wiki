# 部署

## 目录结构（生产示例）

```
/home/tracker/
├── aquatic-linux-x86_64      # 二进制
├── aquatic-config.toml       # 配置
├── ip-ban-list.txt           # IP 封禁列表
├── client-ban-list.txt       # 客户端封禁列表
├── client-ban-ips.txt        # 自动封禁记录（运行时生成）
├── aquatic-http.log          # HTTP 日志
├── aquatic-udp.log           # UDP 日志
└── start.sh / stop.sh / restart.sh / status.sh
```

## systemd 托管（推荐）

仓库 `deploy/` 提供两个单元：

```bash
sudo cp deploy/aquatic-tracker-*.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now aquatic-tracker-http aquatic-tracker-udp
```

| 单元 | 说明 |
|---|---|
| `aquatic-tracker-http.service` | `Restart=always`（崩溃 3 秒拉起）、`LimitNOFILE=65535`、日志 append 到 `aquatic-http.log` |
| `aquatic-tracker-udp.service` | 同上，UDP |

```bash
systemctl status aquatic-tracker-http aquatic-tracker-udp
systemctl restart aquatic-tracker-http       # 单协议重启
journalctl -u aquatic-tracker-udp -n 100
```

## 手动脚本

| 脚本 | 用途 |
|---|---|
| `./start.sh` | 启动两个协议（自带重复运行检测） |
| `./stop.sh` | 停止（SIGTERM，最多等 10 秒） |
| `./restart.sh` | 先停后起 |
| `./status.sh` | 进程 / 端口 / 指标 / 版本 / 规模 / 封禁统计 |

> `start.sh` 与 systemd 单元**不要混用**：用脚本启动前确认 systemd 服务为
> `inactive`，否则双实例抢 6969 端口。裸 `nohup` 方式在主机重启后不会自恢复。

## 升级流程

```bash
cd /home/tracker
./stop.sh                                   # 或 systemctl stop ...
cp -a aquatic-linux-x86_64 aquatic-linux-x86_64.bak.$(date +%F)
curl -4 -L --retry 3 -o aquatic-new \
  https://github.com/lj5645/tracker-enhanced/releases/download/vX.Y.Z/aquatic-linux-x86_64
mv aquatic-new aquatic-linux-x86_64 && chmod +x aquatic-linux-x86_64
./aquatic-linux-x86_64 --version
./start.sh                                  # 或 systemctl start ...
```

升级会清空内存中的 peers 与完成计数（重新积累）。

## 日志

```bash
# logrotate（每天或 100MB 轮转，保留 7 份，copytruncate 适配 nohup/append）
cat > /etc/logrotate.d/aquatic <<'EOF'
/home/tracker/aquatic-http.log /home/tracker/aquatic-udp.log {
    daily
    size 100M
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
EOF
```

## 防火墙 / 端口

| 端口 | 协议 | 用途 |
|---|---|---|
| 6969 | TCP + UDP | tracker announce/scrape |
| 9001 / 9002 | TCP | Prometheus 指标（仅本机或内网） |

> 公网暴露时只开放 6969；指标端点建议只监听 127.0.0.1 或用防火墙限制。
