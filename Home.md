# Aquatic Tracker (Enhanced)

A high-performance BitTorrent tracker supporting **UDP / HTTP / WebSocket**,
built on [aquatic](https://github.com/greatest-ape/aquatic) with the
production features we kept needing: IP/client banning, request filtering,
auto-ban, Prometheus metrics and systemd packaging.

## Language

- **English** (current)
- [中文](Home-zh)

## Pages

| Page | Contents |
|---|---|
| [Getting Started](Getting-Started) | Download, requirements, full systemd install, FAQ |
| [Configuration](Configuration) | **Every option** with defaults, startup validations, full example, usage and troubleshooting |
| [Features](Features) | Banning, client checks, request filtering, auto-ban |
| [Monitoring](Monitoring) | Prometheus metrics and Grafana dashboard |
| [Performance Tuning](Performance-Tuning) | Kernel tuning, NOTRACK, multi-distro script |
| [Deployment](Deployment) | systemd units, upgrades, log rotation |
| [Changelog](Changelog) | Release history |

## Highlights

- **Protocols**: UDP, HTTP, WebSocket (WebTorrent) in one binary
- **Scale**: millions of peers per host, UDP at ~1M QPS class hardware
- **Banning**: IP/CIDR, vampire clients, non-standard peer_id, auto-ban
- **Filtering**: SQL injection, path traversal, crawler UA, missing UA, private IPs
- **Ops**: config hot reload, multi-distro kernel tuner, systemd units

## Upstream

Fork of [greatest-ape/aquatic](https://github.com/greatest-ape/aquatic) (Apache-2.0).
See the [changelog](Changelog) for what this fork adds.
