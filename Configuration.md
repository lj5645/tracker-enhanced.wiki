# Configuration (complete reference)

Every option, its default, startup validations and common recipes. Omitted
fields fall back to defaults; generate a full commented template with
`./aquatic -p`.

## 1. File layout and protocol selection

One `config.toml` can describe all three protocols, one top-level table each:

```toml
[udp.network]
address = "0.0.0.0:6969"

[http.network]
address_ipv4 = "0.0.0.0:8080"

[ws.network]
address = "0.0.0.0:8081"
```

**The protocol comes from the command line; the config only supplies values**
(there is no `enabled` switch):

| Command | Config | Result |
|---|---|---|
| `aquatic udp -c config.toml` | has `[udp]` | Starts UDP with that section |
| `aquatic udp -c config.toml` | no `[udp]` | Error: section missing |
| `aquatic http -c config.toml` | binary lacks HTTP | Error: lists supported protocols |
| `aquatic -c config.toml` | — | Error: protocol required |
| `aquatic udp -c old-single.toml` | legacy format | Loaded via the legacy path |

Notes:

- Unselected protocol tables are **not parsed**, so the same file works on
  Linux (three protocols) and Windows (UDP only).
- **HTTP and WebSocket are both TCP and cannot share a port.** UDP and TCP
  port spaces are independent. The shipped example uses 6969 / 8080 / 8081.
- Per-protocol templates: `aquatic udp -p`, `aquatic http -p`, `aquatic ws -p`.

Recommended production layout — one config, three systemd instances:

```ini
# /etc/systemd/system/aquatic@.service
[Unit]
Description=aquatic %i tracker
After=network.target

[Service]
ExecStart=/usr/local/bin/aquatic %i -c /etc/aquatic/config.toml
Restart=always
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

```bash
systemctl enable --now aquatic@udp aquatic@http aquatic@ws
```

## 2. Top-level fields (shared by every protocol section)

| Field | Default | Meaning |
|---|---|---|
| `socket_workers` | 1 | Socket worker threads; roughly one per physical core |
| `swarm_workers` | 1 | Swarm-state threads; one is usually enough |
| `log_level` | `"warn"` | `error` / `warn` / `info` / `debug` / `trace` |

## 3. `[network]`

### HTTP / WebSocket

| Field | Default | Meaning |
|---|---|---|
| `use_ipv4` | `true` | Listen on IPv4 |
| `use_ipv6` | `true` | Listen on IPv6 |
| `address_ipv4` | `"0.0.0.0:3000"` | IPv4 address (WS uses `address`) |
| `address_ipv6` | `"[::]:3000"` | IPv6 address |
| `tcp_backlog` | `1024` | TCP accept backlog |
| `enable_tls` | `false` | Enable TLS |
| `tls_certificate_path` | `""` | Certificate (DER-encoded X.509) |
| `tls_private_key_path` | `""` | Key (DER, PKCS#8 or PKCS#1) |
| `keep_alive` | `true` | Keep connections open after a response |
| `runs_behind_reverse_proxy` | `false` | Tracker sits behind a reverse proxy |
| `reverse_proxy_ip_header_name` | `"X-Forwarded-For"` | Header carrying the client IP |
| `reverse_proxy_ip_header_format` | `"last_address"` | `last_address` / `first_address` |
| `set_only_ipv6` | `true` | IPv6 socket accepts IPv6 only (false = dual-stack) |
| `max_connections_per_worker` | `100000` | Concurrent connections per worker (0 = unlimited) |
| `socket_recv_buffer_size` | OS default | Socket receive buffer in bytes (HTTP only) |
| `socket_send_buffer_size` | OS default | Socket send buffer (HTTP only) |
| `tcp_keepalive` | `true` | TCP keepalive (HTTP only) |
| `tcp_keepalive_idle_secs` | `60` | Idle time before probing |
| `tcp_keepalive_interval_secs` | `10` | Probe interval |
| `tcp_keepalive_probes` | `3` | Probe count |
| `websocket_max_message_size` | `65536` | Max WS message size |
| `websocket_max_frame_size` | `65536` | Max WS frame size |
| `websocket_write_buffer_size` | `65536` | WS write buffer |
| `use_io_uring` | `true` | Use io_uring for WS |
| `ring_size` | `512` | io_uring ring size |

### UDP

| Field | Default | Meaning |
|---|---|---|
| `address` | `"0.0.0.0:6969"` | Listen address |
| `socket_recv_buffer_size` | OS default | Receive buffer — raise it under load (see Performance Tuning) |
| `socket_send_buffer_size` | OS default | Send buffer |
| `poll_timeout_ms` | `1` | Event poll timeout |
| `resend_buffer_max_len` | `64` | Pending-response buffer entries |

## 4. `[protocol]`

| Field | HTTP | UDP | WS | Meaning |
|---|---|---|---|---|
| `max_scrape_torrents` | 100 | 100 | 100 | Torrents accepted per scrape |
| `max_peers` | 50 | — | — | Peers returned per announce (UDP uses numwant) |
| `max_offers` | — | — | 10 | WebRTC offers per announce |
| `peer_announce_interval` | 120 | 120 | 120 | Suggested announce interval (s) |

## 5. `[cleaning]`

| Field | Default | Meaning |
|---|---|---|
| `torrent_cleaning_interval` | `30` | Torrent cleanup interval (s) |
| `connection_cleaning_interval` | `60` | Connection cleanup interval (s, TCP) |
| `max_peer_age` | `1800` | Peer expiry without announce (s) |
| `max_connection_idle` | `180` | Idle connection timeout (s, TCP) |
| `max_offer_age` | `60` | WS offer expiry (s) |

## 6. `[privileges]`

| Field | Default | Meaning |
|---|---|---|
| `drop_privileges` | `false` | Drop privileges after binding |
| `user` | `"nobody"` | Target user |
| `group` | `"nogroup"` | Target group |

## 7. `[access_list]` (info-hash allow list)

| Field | Default | Meaning |
|---|---|---|
| `mode` | `"off"` | `on` / `off` |
| `path` | `""` | One info hash per line |

## 8. `[ip_ban]`

| Field | Default | Meaning |
|---|---|---|
| `mode` | `"off"` | `on` / `off` |
| `path` | `"./ip-ban-list.txt"` | Ban list file |

Format (single IPs, CIDR, IPv6, inline comments, blank lines, CRLF, BOM):

```
192.168.1.100
10.0.0.0/8
2001:db8::/32
203.0.113.9  # scanner
```

- Dual-stack listeners match IPv4 clients (`::ffff:a.b.c.d`) against IPv4 entries
- WebSocket rejects banned IPs during the handshake
- Malformed lines are skipped with a warning

## 9. `[client_ban]`

| Field | Default | Meaning |
|---|---|---|
| `mode` | `"off"` | `on` / `off` (only gates the prefix list, not the checks below) |
| `path` | `"./client-ban-list.txt"` | peer-id prefix list |
| `ban_vampire_clients` | `true` | Also enable built-in prefixes (`-xl`/`-sd`/`-qd`/`-bn`/`-bc` …) |
| `peer_id_strictness` | `"off"` | peer-id format check: `off` / `warn` / `enforce` |
| `peer_id_user_agent_mismatch` | `"off"` | peer-id vs UA family: `off` / `warn` / `enforce` |
| `peer_id_allowlist_path` | `""` | Exemption list (one prefix per line) |

> Start with `warn`, watch `aquatic_client_identity_checks_total`, then enforce.

## 10. `[request_filter]`

| Field | Default | Meaning |
|---|---|---|
| `filter_sql_injection` | `false` | SQL keywords (word-boundary; raw `info_hash`/`peer_id` skipped) |
| `filter_path_traversal` | `false` | `../` and encoded variants |
| `filter_crawlers` | `false` | Crawler UAs (bot/crawler/spider/scraper/python-requests/curl/wget …) |
| `filter_private_ips` | `false` | Reject private source IPs (keep false when LAN clients exist) |
| `filter_missing_user_agent` | `false` | Reject requests without a User-Agent |

> With `filter_crawlers` enabled, listing sites such as newTrackon report
> "Request filtered" (they use python-requests). Disable it and
> `filter_missing_user_agent` if you want to be listed.

## 11. `[auto_ban]`

| Field | Default | Meaning |
|---|---|---|
| `enabled` | `false` | Enable auto-ban (depends on enabled filters) |
| `threshold` | `10` | Violations within the window before banning |
| `window_secs` | `60` | Counting window (s) |
| `ban_duration_secs` | `0` | Suspicious tier duration; 0 = permanent |
| `immediate_ban_secs` | `0` | High-severity tier duration; 0 = inherit |
| `ban_list_path` | `"./ip-ban-list.txt"` | Permanent bans written here immediately |
| `flush_interval_secs` | `60` | Retry/reload interval (s) |
| `escalation_enabled` | `false` | Escalating bans |
| `escalation_steps` | `"300,3600,86400"` | 1st/2nd/3rd durations, then permanent |
| `offense_decay_secs` | `86400` | Clear offence history after this idle time |
| `client_ban_duration_secs` | `86400` | Fixed vampire-client ban duration (0 = legacy behaviour) |
| `client_ban_jitter_secs` | `1800` | Random expiry offset (s) |
| `client_ban_list_path` | `./client-ban-ips.txt` | Temporary bans persisted as `<ip> <expire>` |
| `ban_private_ips` | `false` | Allow banning private/loopback/link-local sources |

**Tiers**:

| Tier | Reasons | Action |
|---|---|---|
| High | SQL injection, traversal, crawler, missing UA | Ban on first hit |
| Client | peer-id hits a ban list | Ban on first hit, fixed 1 day, never escalates |
| Suspicious | Private IP | Ban after `threshold` |
| Heuristic | Non-standard peer-id, UA mismatch (enforce) | Ban after threshold, escalating |

**Startup validations (refusal to start)**:

- When a permanent ban is possible (`ban_duration_secs = 0` or
  `escalation_enabled = true`): `ban_list_path` non-empty, `[ip_ban].mode = "on"`,
  and both paths equal
- `escalation_steps` must be valid comma-separated seconds
- `runs_behind_reverse_proxy = true` requires `[trusted_proxies].enabled = true`
  with a non-empty list

> `enabled = false` by default: auto-ban relies on filter counts, and a
> misclassification can ban many legitimate users at once. Observe logs first.

## 12. `[trusted_proxies]`

| Field | Default | Meaning |
|---|---|---|
| `enabled` | `false` | Trust `X-Forwarded-For` from listed proxies |
| `path` | `""` | Proxy IP/CIDR list |

- The header is only honoured when the connection comes from a listed proxy
- Multi-hop: the first address from the right that is not in the list
- Also applies to the WebSocket handshake

## 13. `[metrics]`

| Field | Default | Meaning |
|---|---|---|
| `run_prometheus_endpoint` | `false` | Enable the endpoint |
| `prometheus_endpoint_address` | `"127.0.0.1:9002"` | Listen address (UDP 9001 / HTTP 9002 / WS 9003) |
| `torrent_count_update_interval` | `300` | Torrent gauge refresh (s) |

> The endpoint has **no authentication** and binds localhost by default.

## 14. `[cpu_pinning]`

| Field | Default | Meaning |
|---|---|---|
| `active` | `false` | Enable pinning |
| `direction` | `"ascending"` | `ascending` / `descending` |
| `core_offset` | `0` | First core offset |

> **Official releases do not compile this** (it links hwloc). Build from source
> with `--features cpu-pinning` and `libhwloc-dev`. Gains ~5-15% only at very
> high PPS.

## 15. Complete production example

```toml
socket_workers = 4
swarm_workers = 1
log_level = "warn"

[http.network]
address_ipv4 = "0.0.0.0:8080"
address_ipv6 = "[::]:8080"
tcp_backlog = 4096
socket_recv_buffer_size = 2097152
socket_send_buffer_size = 2097152
max_connections_per_worker = 100000
tcp_keepalive = true
tcp_keepalive_idle_secs = 60
tcp_keepalive_interval_secs = 10
tcp_keepalive_probes = 3

[http.protocol]
max_scrape_torrents = 100
max_peers = 50
peer_announce_interval = 120

[http.ip_ban]
mode = "on"
path = "./ip-ban-list.txt"

[http.client_ban]
mode = "on"
path = "./client-ban-list.txt"
ban_vampire_clients = true
peer_id_strictness = "warn"
peer_id_user_agent_mismatch = "warn"

[http.request_filter]
filter_sql_injection = true
filter_path_traversal = true
filter_crawlers = true
filter_private_ips = false
filter_missing_user_agent = true

[http.auto_ban]
enabled = true
threshold = 20
window_secs = 60
ban_duration_secs = 0
immediate_ban_secs = 0
ban_list_path = "./ip-ban-list.txt"
escalation_enabled = true
escalation_steps = "300,3600,86400"
offense_decay_secs = 86400
client_ban_duration_secs = 86400
client_ban_ips_path = "./client-ban-ips.txt"
ban_private_ips = false

[http.metrics]
run_prometheus_endpoint = true
prometheus_endpoint_address = "127.0.0.1:9002"
```

## 16. Usage

### Start

```bash
./aquatic-linux-x86_64 udp  -c config.toml &
./aquatic-linux-x86_64 http -c config.toml &
./aquatic-linux-x86_64 ws   -c config.toml &

# or
systemctl enable --now aquatic@udp aquatic@http aquatic@ws
```

### Hot reload

| Signal | Effect |
|---|---|
| `SIGUSR1` | Reload access list and TLS certificates |
| `SIGUSR2` | Reload IP/client ban lists and trusted proxies |

```bash
kill -USR2 $(pgrep -f 'aquatic.*http')
```

### Verify

```bash
ss -lntup | grep -E '6969|8080|8081'
curl -s 127.0.0.1:9002/metrics | grep -E 'aquatic_(peers|torrents)'

curl -s "http://127.0.0.1:8080/announce?info_hash=%C0%C1%C2%C3%C4%C5%C6%C7%C8%C9%CA%CB%CC%CD%CE%CF%D0%D1%D2%D3&peer_id=-qB5240-test0000000000&port=6881&uploaded=0&downloaded=0&left=0&compact=1"
```

### Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `no [udp] section` at start | Protocol on the command line has no matching section |
| HTTP start fails with `io_uring` / `ENOSYS` | Kernel < 5.8, or container seccomp blocks io_uring (`--security-opt seccomp=unconfined`) |
| `EPERM` / `not permitted` | Same as above, or binding a port < 1024 as non-root |
| `ban_list_path must equal ip_ban.path` | Permanent-ban prerequisites not met (section 11) |
| Client sees `Request filtered` | A filter matched; check crawler / missing-UA / private-IP options |
| Client sees `IP banned` / `IP auto-banned` | Listed in `ip-ban-list.txt` or `client-ban-ips.txt`; remove and send `SIGUSR2` |
| Metrics endpoint refused / 404 | `run_prometheus_endpoint` off, wrong address, or bound to 127.0.0.1 |
| newTrackon shows the tracker down | Set `filter_crawlers` and `filter_missing_user_agent` to false |
