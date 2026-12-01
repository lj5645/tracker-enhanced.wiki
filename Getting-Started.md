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

## 5. Next

- [Configuration](Configuration)
- [Performance Tuning](Performance-Tuning)
- [Deployment](Deployment)
