# Features

Enhancements over upstream aquatic.

## IP banning

- Single IPs and CIDR (IPv4/IPv6), inline comments, blank lines, CRLF, BOM
- Dual-stack listeners match IPv4 clients (`::ffff:a.b.c.d`) against IPv4 entries
- WebSocket rejects banned IPs **during the handshake**
- Malformed lines are skipped with a warning

## Client banning

Peer-id prefix list for vampire clients (Thunder `-xl`, QQ `-qd`,
BitComet `-bc`, ...). `ban_vampire_clients = true` also enables the built-in
prefix table.

**Do not** ban "fake version" prefixes like `-ut0`..`-ut9`: the 4th character
of an Azureus peer id is the major version, so that would ban all uTorrent.
Use `peer_id_strictness` instead.

## Non-standard / spoofed client checks

| Option | Purpose |
|---|---|
| `peer_id_strictness` | Validate Azureus / Mainline peer-id format, reject impossible versions (e.g. `-UT9999-`) |
| `peer_id_user_agent_mismatch` | Reject when the peer-id family and the User-Agent disagree (`-TR4050-` with a qBittorrent UA); unknown UAs are skipped so browser WebTorrent is not flagged |
| `peer_id_allowlist_path` | Exemption list; matching peer ids skip both checks |

Modes: `off` / `warn` (log + metric) / `enforce` (reject, and count as a
violation when auto-ban is on). Start with `warn`.

## Request filtering

| Filter | Example | Notes |
|---|---|---|
| SQL injection | `?id=1 union select` | Word-boundary matching to avoid hex false positives |
| Path traversal | `/../../etc/passwd` | Skips `info_hash` / `peer_id` values |
| Crawler UA | `python-requests`, `curl`, `wget` | HTTP/WS only |
| Missing UA | no User-Agent header | Coarse check; an empty UA bypasses it |
| Private IP | source in 10/8, 192.168/16, ... | Default off (needed for LAN deployments) |

## Auto-ban

- **Immediate tier** (SQL injection, crawler, client_banned): ban on first hit
- **Suspicious tier** (missing UA, private IP, non-standard peer_id): after `threshold`
- **Escalation**: `escalation_steps` (e.g. 5 min → 1 h → 1 day → permanent)
- **Client bans stay at 1 day** and never escalate (avoids NAT collateral)
- **Private sources are never banned** — behind hairpin NAT every LAN client
  shares the router's address, so one ban takes the whole network offline
- Record map auto-grows 100k → 2M, no manual tuning
- Permanent bans are written to `ip-ban-list.txt` immediately

## Connection protection

| Feature | Option | Effect |
|---|---|---|
| TCP keepalive | `[http] tcp_keepalive_secs` | Reap dead connections |
| Connection cap | `[http] max_connections` | Survive connection storms |
| Socket buffers | `[udp] socket_recv_buffer_size` | Avoid drops under load |
| Private-source guard | `[auto_ban] ban_private_ips = false` | Never ban private/loopback/link-local |

## Hot reload

`SIGUSR1` reloads config and ban lists, `SIGUSR2` reloads the IP ban list only.
