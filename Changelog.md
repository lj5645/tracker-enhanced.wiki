# Changelog

Full history: [CHANGELOG.md](https://github.com/lj5645/tracker-enhanced/blob/master/CHANGELOG.md)
(Chinese). Major releases:

## v1.5.21
- Official releases **no longer compile CPU pinning**: removes the
  `libhwloc.so.15` runtime dependency; the binary needs nothing beyond glibc

## v1.5.20
- Linux builds target glibc 2.34 (Debian 12+, Ubuntu 22.04+, RHEL 9)

## v1.5.19
- Fix: private-source bans came back after a restart (restore path now
  filters private addresses too)

## v1.5.18
- Fix: **auto-ban never bans private / loopback / link-local sources**
  (a hairpin-NAT router address got banned and took the whole LAN offline)
- New option `auto_ban.ban_private_ips` (default false, tests only)

## v1.5.17
- Fix: SQL-injection / traversal filters rejected legitimate clients
  (random `--` or `%2e%2e` inside `peer_id`); raw `info_hash` / `peer_id`
  values are now excluded from those checks

## v1.5.16
- WebSocket: count completed downloads, return a real `downloaded` in scrape

## v1.5.15
- Fix: HTTP scrape serialised `downloaded` as 0; now the real count

## v1.5.14
- Auto-ban record map grows automatically (100k → 2M ceiling)

## v1.5.13
- `aquatic_bytes_received_total` / `aquatic_bytes_sent_total` metrics
- Grafana dashboard gains traffic panels

## v1.5.12
- Fix: socket buffer sizes were not applied

## v1.5.11
- Fix: IP ban lists rejected inline comments / CRLF / BOM

## v1.5.10
- Fix: WebSocket handshake did not check bans

## v1.5.9
- HTTP: 100-continue support; WS: reject non-TLS handshakes on TLS sockets
- UDP: log memory growth fix
- TCP keepalive, connection cap, request filtering (SQL / traversal /
  crawler / missing UA / private IP)
- Auto-ban (window, escalation, immediate tier, 1-day client bans)
- Trusted proxies, hot reload (SIGUSR1/USR2), Prometheus metrics + Grafana
