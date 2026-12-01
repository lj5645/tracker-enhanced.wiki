# Getting Started

## 1. Download

From [Releases](https://github.com/lj5645/tracker-enhanced/releases):

| Platform | File | Protocols |
|---|---|---|
| Linux x86_64 | `aquatic-linux-x86_64` | UDP + HTTP + WebSocket |
| Windows x86_64 | `aquatic-windows-x86_64.exe` | UDP only |

> If GitHub is slow, prefix the URL with a mirror such as
> `https://ghfast.top/https://github.com/...`.

## 2. Runtime requirements (Linux)

| Requirement | Notes |
|---|---|
| **glibc ≥ 2.34** | Debian 12+, Ubuntu 22.04+, RHEL 9. Ubuntu 20.04 / Debian 11 (2.31) are too old |
| **kernel ≥ 5.8** (HTTP/WS) | glommio needs io_uring; UDP does not |
| **No extra shared libraries** | Official builds exclude CPU pinning, so no hwloc needed |
| Containers | Requires `--security-opt seccomp=unconfined` (io_uring is blocked by default seccomp) |

## 3. First run

```bash
# Generate a default config
./aquatic-linux-x86_64 -p

# Start one process per protocol (they can run side by side)
./aquatic-linux-x86_64 udp  -c config.toml
./aquatic-linux-x86_64 http -c config.toml
./aquatic-linux-x86_64 ws   -c config.toml

# Which protocols does this binary include?
./aquatic-linux-x86_64 --help
```

One `config.toml` holds `[udp]` / `[http]` / `[ws]` sections; the protocol is
selected on the command line, not in the config.

## 4. Verify

```bash
curl -s localhost:9001/metrics | head

curl -s "http://127.0.0.1:6969/announce?info_hash=%C0%C1%C2%C3%C4%C5%C6%C7%C8%C9%CA%CB%CC%CD%CE%CF%D0%D1%D2%D3&peer_id=-qB5240-test0000000000&port=6881&uploaded=0&downloaded=0&left=0&compact=1"
```

## Full install (systemd, from scratch)

```bash
# 1. Binary
sudo mkdir -p /home/tracker && cd /home/tracker
curl -4 -L --retry 3 -o aquatic \
  https://github.com/lj5645/tracker-enhanced/releases/latest/download/aquatic-linux-x86_64
chmod +x aquatic && ./aquatic --version

# 2. Config and ban lists
./aquatic -p > config.toml
cp /path/to/ip-ban-list.txt /path/to/client-ban-list.txt .

# 3. Kernel tuning (optional, recommended; multi-distro script)
sudo cp /path/to/tracker-tune.sh /usr/local/sbin/
sudo tracker-tune.sh check && sudo tracker-tune.sh apply

# 4. systemd unit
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

# 5. Firewall (announce port only)
sudo firewall-cmd --permanent --add-port=6969/tcp --add-port=6969/udp 2>/dev/null || \
  sudo ufw allow 6969/tcp && sudo ufw allow 6969/udp

# 6. Verify
systemctl status aquatic@udp aquatic@http aquatic@ws
curl -s 127.0.0.1:9002/metrics | grep aquatic_peers
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `GLIBC_2.38 not found` | Old binary; since v1.5.20 requires glibc >= 2.34 |
| `libhwloc.so.15: cannot open shared object file` | Old binary (<= v1.5.20); since v1.5.21 official builds drop that dependency |
| HTTP start fails with `io_uring` / `ENOSYS` | Kernel < 5.8, or container seccomp (`--security-opt seccomp=unconfined`) |
| Client sees `Request filtered` | A filter matched — see Configuration section 10 |
| Client sees `IP banned` | Listed in a ban file; remove and send `SIGUSR2` |
| Metrics endpoint unreachable | Binds `127.0.0.1` by default; change the address and restrict with a firewall |
| Service not back after reboot | Unit not enabled, or started with `nohup` (no auto-start) |

## 5. Next

- [Configuration](Configuration)
- [Performance Tuning](Performance-Tuning)
- [Deployment](Deployment)
