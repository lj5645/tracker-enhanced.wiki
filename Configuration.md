# Configuration

## Layout

TOML with one top-level section per protocol:

```toml
[udp]
[http]
[ws]
```

The protocol is chosen on the command line (`udp` / `http` / `ws`).
Generate a fully commented template with:

```bash
./aquatic-linux-x86_64 -p > config.toml
```

## Common options

### Listener and workers

```toml
[udp]
address = "0.0.0.0:6969"
workers = 4                 # socket workers, roughly physical cores
[udp.metrics]
address = "0.0.0.0:9002"
```

### IP ban list

```toml
[ip_ban]
mode = "on"
path = "./ip-ban-list.txt"
```

```
192.168.1.100
10.0.0.0/8
2001:db8::/32
203.0.113.9  # scanner
```

### Client ban (vampire clients)

```toml
[client_ban]
mode = "on"
path = "./client-ban-list.txt"
ban_vampire_clients = true      # built-in -xl/-sd/-qd/-bn/-bc prefixes
peer_id_strictness = "warn"     # off | warn | enforce
peer_id_user_agent_mismatch = "warn"
peer_id_allowlist_path = ""     # one prefix per line, skips both checks
```

### Request filter

```toml
[http.request_filter]
filter_sql_injection = true
filter_path_traversal = true
filter_crawlers = true
filter_private_ips = false      # keep false for LAN clients
filter_missing_user_agent = true
```

> Raw `info_hash` / `peer_id` values are excluded from injection/traversal
> checks: they are 20 random bytes where `--` or `%2e%2e` is legitimate.

### Auto-ban

```toml
[http.auto_ban]
enabled = true
threshold = 20
window_secs = 60
ban_duration_secs = 0           # 0 = permanent (written to ip-ban-list.txt)
immediate_ban_secs = 0          # high-severity reasons ban on first hit
escalation_enabled = true
escalation_steps = "300,3600,86400"
client_ban_duration_secs = 86400
client_ban_list_path = "./client-ban-ips.txt"
ban_private_ips = false         # never ban private sources (recommended)
```

### Hot reload

| Signal | Effect |
|---|---|
| `SIGUSR1` | Reload config and ban lists |
| `SIGUSR2` | Reload the IP ban list only |

```bash
kill -USR1 $(pgrep -f 'aquatic-linux.*http')
```

See the repository `config.toml` for a complete example.
