# Monitoring

## Prometheus metrics

Each protocol exposes its own endpoint:

```toml
[udp.metrics]
address = "0.0.0.0:9002"
[http.metrics]
address = "0.0.0.0:9001"
[ws.metrics]
address = "0.0.0.0:9003"
```

Key metrics:

| Metric | Meaning |
|---|---|
| `aquatic_torrents` | torrents (by IP version) |
| `aquatic_peers` | peers |
| `aquatic_requests_total` | requests by protocol/type |
| `aquatic_responses_total` | responses by type (incl. errors) |
| `aquatic_auto_bans_total` | auto-bans by reason/tier |
| `aquatic_auto_ban_active` | currently active bans |
| `aquatic_auto_ban_records` | record-map size |
| `aquatic_bytes_received_total` / `aquatic_bytes_sent_total` | traffic |
| `aquatic_client_identity_checks_total` | identity-check outcomes |

```yaml
scrape_configs:
  - job_name: aquatic-http
    static_configs:
      - targets: ["127.0.0.1:9001"]
  - job_name: aquatic-udp
    static_configs:
      - targets: ["127.0.0.1:9002"]
```

## Grafana

A dashboard JSON ships in `config/grafana/` and is loaded via provisioning:
traffic, request/response rates, peers/torrents, ban trends, identity checks.

`prometheus` uses host networking so it can scrape `127.0.0.1`; `grafana`
publishes 3000 on the LAN address.

> Manage these containers with `docker compose restart`. Restarting a compose
> container from a third-party panel (e.g. dpanel) can drop its network
> endpoint and break the port mapping.
