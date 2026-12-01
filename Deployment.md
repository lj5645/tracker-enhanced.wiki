# Deployment

## Layout (production example)

```
/home/tracker/
├── aquatic-linux-x86_64
├── aquatic-config.toml
├── ip-ban-list.txt
├── client-ban-list.txt
├── client-ban-ips.txt        # auto-ban records (runtime)
├── aquatic-http.log
├── aquatic-udp.log
└── start.sh / stop.sh / restart.sh / status.sh
```

## systemd (recommended)

```bash
sudo cp deploy/aquatic-tracker-*.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now aquatic-tracker-http aquatic-tracker-udp
```

| Unit | Notes |
|---|---|
| `aquatic-tracker-http.service` | `Restart=always` (3 s), `LimitNOFILE=65535`, appends to `aquatic-http.log` |
| `aquatic-tracker-udp.service` | Same, for UDP |

```bash
systemctl status aquatic-tracker-http aquatic-tracker-udp
systemctl restart aquatic-tracker-http
journalctl -u aquatic-tracker-udp -n 100
```

## Shell scripts

| Script | Purpose |
|---|---|
| `./start.sh` | Start both protocols (skips if already running) |
| `./stop.sh` | Stop with SIGTERM, waits up to 10 s |
| `./restart.sh` | stop + start |
| `./status.sh` | processes / ports / metrics / version / peers / bans |

> Do not mix `start.sh` with the systemd units: make sure the services are
> inactive before using the scripts, or two instances will fight for 6969.
> A plain `nohup` start does not survive a host reboot.

## Upgrade

```bash
cd /home/tracker
./stop.sh                                   # or systemctl stop ...
cp -a aquatic-linux-x86_64 aquatic-linux-x86_64.bak.$(date +%F)
curl -4 -L --retry 3 -o aquatic-new \
  https://github.com/lj5645/tracker-enhanced/releases/download/vX.Y.Z/aquatic-linux-x86_64
mv aquatic-new aquatic-linux-x86_64 && chmod +x aquatic-linux-x86_64
./aquatic-linux-x86_64 --version
./start.sh
```

An upgrade clears in-memory peers and completed-download counters.

## Log rotation

```bash
cat > /etc/logrotate.d/aquatic <<'EOF'
/home/tracker/aquatic-http.log /home/tracker/aquatic-udp.log {
    daily
    size 100M
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
EOF
```

## Ports

| Port | Protocol | Purpose |
|---|---|---|
| 6969 | TCP + UDP | tracker announce/scrape |
| 9001 / 9002 | TCP | Prometheus metrics (keep on localhost/LAN) |

Expose only 6969 publicly; restrict the metrics endpoints.
