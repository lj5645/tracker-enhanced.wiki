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

## 5. 下一步

- [配置说明](Configuration-zh)：封禁列表、过滤规则、自动封禁
- [性能调优](Performance-Tuning-zh)：内核参数与 conntrack
- [部署](Deployment-zh)：systemd 托管与日志
