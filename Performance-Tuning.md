# Performance Tuning

## 1. One-shot script (recommended)

`deploy/tracker-tune.sh` — multi-distro kernel/system tuner:

```bash
sudo ./tracker-tune.sh check                 # read-only self check
sudo ./tracker-tune.sh apply                 # sysctl + ulimit + NOTRACK + persistence
sudo ./tracker-tune.sh apply --with-ring     # also max NIC ring buffers
sudo ./tracker-tune.sh apply --with-rps      # also enable RPS/RFS
sudo ./tracker-tune.sh status
sudo ./tracker-tune.sh set net.core.somaxconn 32768
sudo ./tracker-tune.sh rollback
```

Detects distro family (Debian/Ubuntu, RHEL/CentOS/Rocky/Alma/Fedora,
openSUSE, Arch, Alpine), package manager, init system (systemd / OpenRC /
sysvinit) and firewall backend (iptables-legacy, iptables-nft, pure nftables).

## 2. Parameter choices

| Parameter | Default | Tuned | Why |
|---|---|---|---|
| `nf_conntrack_max` | 262144 | 4194304 | Table-full silently drops packets |
| `nf_conntrack_tcp_timeout_established` | 432000 | **86400** | Lower: short-lived connections do not need 5 days |
| `rmem_max` / `wmem_max` | 212992 | 16777216 | Avoid kernel drops at high PPS |
| `netdev_max_backlog` | 1000 | 65535 | NIC receive queue |
| `somaxconn` | 4096 | 65535 | accept queue |
| `tcp_max_syn_backlog` | 1024 | 65535 | half-open queue (public scanning) |
| `tcp_max_tw_buckets` | 65536 | 262144 | TIME_WAIT ceiling |
| `tcp_fin_timeout` | 60 | 15 | Faster reclamation |
| `ip_local_port_range` | 32768-60999 | 10240-65535 | Ephemeral ports |

**NOTRACK (the important one)**: mark tracker ports as `NOTRACK` so their
traffic never enters the conntrack table. Production measurements: billions
of packets / hundreds of GB exempted, conntrack utilisation near 0%.

```bash
sudo ./tracker-tune.sh notrack-add 6969
```

## 3. Caveats

1. **NOTRACK breaks DNAT / Docker port mappings** (they rely on conntrack).
   Only use it when the tracker listens directly on host ports.
2. **hashsize can only be raised online**, never lowered.
3. **firewalld clears the raw table** on reload; configure direct rules or
   re-run the notrack script.
4. `/etc/sysctl.conf` and `/etc/sysctl.d/*.conf` conflicts override each
   other — keep a single source of truth.

## 4. Verification

```bash
tracker-tune.sh status                                 # 11 params should be OK
dmesg | grep -c 'table full'                           # expect 0
iptables -t raw -L PREROUTING -n -v | grep NOTRACK     # counters keep growing
netstat -su | grep 'receive buffer errors'             # expect 0
```

## 5. CPU pinning (optional, build from source)

`cpu-pinning` pins workers to physical cores (~5-15% at very high PPS) but
links `libhwloc` dynamically, so official releases **exclude** it:

```bash
cargo build --release -p aquatic --no-default-features \
  --features udp,http,ws,prometheus,mimalloc,cpu-pinning
```
