Running your own TURN/STUN server helps the entire community: the more servers are available in different regions, the higher the chance that players can establish a direct connection with minimal latency.

This is especially useful for users behind strict NATs, mobile networks, or ISPs that do not work well with WebRTC. A local server closer to players reduces ping, speeds up ICE negotiation, and makes relay connections more stable.

A distributed TURN/STUN network also makes the infrastructure less dependent on a single point of failure. If one node becomes unavailable, users can automatically switch to another one. This helps keep multiplayer available even during overloads or regional outages.

**We have prepared a set of Docker containers that will help you easily deploy your own TURN server node.**

# Coturn Docker — STUN / TURN / TURNS with Let's Encrypt

Dockerized [coturn](https://github.com/coturn/coturn) server with automatic TLS certificate management via Let's Encrypt, and a browser-based latency test page.

## What's included


| Service     | Purpose                                                      |
| ----------- | ------------------------------------------------------------ |
| **coturn**  | STUN, TURN (UDP/TCP), and TURNS (TLS) server                 |
| **nginx**   | HTTP ping API with CORS, ACME challenge responder, test page |
| **certbot** | Automatic Let's Encrypt certificate issuance and renewal     |


### Ports


| Port        | Protocol  | Service                              |
| ----------- | --------- | ------------------------------------ |
| 80          | TCP       | ACME challenges only (Let's Encrypt) |
| 3478        | TCP + UDP | STUN and TURN                        |
| 5349        | TCP       | TURNS — TLS relay                    |
| 8000        | TCP       | HTTPS — ping API + test page         |
| 49152–65535 | UDP       | Media relay range (configurable)     |


## VPS requirements

### Recommended OS

- **Ubuntu 22.04 LTS** or **24.04 LTS** (best Docker support, widely tested)
- Debian 12 also works well
- Avoid Alpine or minimal images as the host OS — they can lack kernel modules needed for advanced networking

### Prerequisites

- A VPS with a public IP (e.g. Digital Ocean droplet)
- A domain name with an **A record** pointing to the VPS IP
- Docker and Docker Compose installed

### Install Docker (if needed)

```bash
curl -fsSL https://get.docker.com | sh
```

## Linux kernel tuning

TURN relays large volumes of UDP traffic. The default kernel settings are too conservative for production. Apply these tunings on the **host** (not inside the container).

### Apply tunings (run as root)

Load conntrack before applying its settings, and arrange for it to load at boot before systemd applies sysctl files:

```bash
modprobe nf_conntrack
printf 'nf_conntrack\n' > /etc/modules-load.d/coturn-conntrack.conf
```

```bash
cat >> /etc/sysctl.d/99-coturn.conf << 'EOF'
# ── UDP buffer sizes ──────────────────────────────────────────────
# Default rmem/wmem are 208 KB — far too small for bursty media relay.
# Set receive and send buffers to 4 MB default, 16 MB max.
net.core.rmem_default = 4194304
net.core.rmem_max     = 16777216
net.core.wmem_default = 4194304
net.core.wmem_max     = 16777216

# ── Network backlog ───────────────────────────────────────────────
# How many packets can queue before the kernel starts dropping.
# Default is 1000; raise for high-throughput relay.
net.core.netdev_budget     = 600
net.core.netdev_max_backlog = 8192

# ── Conntrack ─────────────────────────────────────────────────────
# The kernel default varies by host. This limit is separate from TURN quota.
net.netfilter.nf_conntrack_max = 262144

# ── Ephemeral port range ──────────────────────────────────────────
# Widen the local port range so the kernel doesn't run out when
# coturn opens many relay sockets.
net.ipv4.ip_local_port_range = 1024 65535

# ── TIME_WAIT ─────────────────────────────────────────────────────
# Recycle TIME_WAIT sockets faster for TCP-based TURN/TURNS.
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15

# ── File descriptors ──────────────────────────────────────────────
# Each relay session needs multiple file descriptors.
fs.file-max = 1048576
EOF

sysctl --system
```

### Verify conntrack capacity

Conntrack tracks network flows for the host firewall and NAT, including UDP and local connections. Its entries are not TURN allocations: an allocation can involve several flows, and entries can remain after traffic stops. `TOTAL_QUOTA` does not set this kernel limit.

Verify the running values, even if `/etc/sysctl.d/99-coturn.conf` already contains the setting:

```bash
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
```

The effective maximum should be `262144` after applying the configuration above. This is a starting ceiling, not a measured safe TURN capacity. Raising it does not allocate the whole table immediately, but occupied entries consume kernel memory. Monitor the count and available memory under normal traffic, and adjust the limit for the host.

If the count reaches the maximum, the kernel can drop packets for new flows. Check for this message:

```bash
dmesg | grep 'nf_conntrack: table full'
```

Exhaustion can cause TURN/STUN failures, timeouts on local `127.0.0.1:9641/metrics`, and failed publisher requests. A fresh capacity report may appear briefly and then become `null` when its 15-second validity expires or an unknown update arrives. Do not fix this by deleting capacity state or extending its validity.

If the running limit is still lower than the configured value, load the module and apply only this setting without restarting coturn:

```bash
modprobe nf_conntrack
sysctl -w net.netfilter.nf_conntrack_max=262144
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
```

Do not lower a higher limit already configured for the host. Keep both the module loading file and the sysctl setting for persistence, and verify the running value again after the next planned reboot. Flushing conntrack or restarting Docker is not required for this change and can interrupt active connections.

### Raise file descriptor limits

```bash
cat >> /etc/security/limits.d/99-coturn.conf << 'EOF'
*    soft    nofile    1048576
*    hard    nofile    1048576
root soft    nofile    1048576
root hard    nofile    1048576
EOF
```

Also set the Docker daemon default (create or edit `/etc/docker/daemon.json`):

```json
{
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Hard": 1048576, "Soft": 1048576 }
  }
}
```

Then restart Docker:

```bash
systemctl restart docker
```

### Verify tunings

```bash
sysctl net.core.rmem_max net.core.wmem_max net.core.netdev_max_backlog
ulimit -n
```

## Quick start

### 1. Download our [dzcoturn](https://github.com/caiiiycuk/WebRTC-NET/releases/download/v1.1.2/dzcoturn.10.zip) and unpack it

### 2. Open firewall ports

```bash
ufw allow 80/tcp       # ACME challenges (Let's Encrypt)
ufw allow 3478/tcp     # STUN/TURN
ufw allow 3478/udp     # STUN/TURN
ufw allow 5349/tcp     # TURNS
ufw allow 8000/tcp     # HTTPS ping API + test page
ufw allow 49152:65535/udp  # Media relay
```

If you use Digital Ocean's cloud firewall, create equivalent inbound rules there as well.

### 3. Run the init script

****PUBLISH_URL must be https://cloud.dos.zone/gulp to work properly****

**For testing** (uses Let's Encrypt staging server, no rate limits):

```bash
./init.sh --staging
```

**For production** (real trusted certificate):

```bash
./init.sh
```

The script will:

1. Check that Docker is installed, daemon is running, and ports are free
2. Verify DNS resolves your domain
3. Ask for your **domain**, **email**, **TURN username**, and **password**
4. Save configuration to `.env`
5. Build the coturn Docker image
6. Obtain a Let's Encrypt TLS certificate (port 80 must be reachable)
7. Start all services

> **Let's Encrypt rate limits:** Production certificates are limited to 5 duplicate certs per domain per week and 50 certs per registered domain per week. Always use `--staging` first to make sure everything works, then switch as described in step 5 below. Never delete `.env` or the volumes for that switch: they hold the server identity and the capacity history.

### 4. Verify it's running

```bash
docker compose ps
docker compose logs coturn --tail 50
```

Visit `https://your-domain:8000/` in a browser to open the latency test page.

### 5. Switch from staging to production certificates

Keep `.env` and all volumes: the switch only replaces the certificate lineage. nginx keeps port 80, so request the production certificate through its ACME webroot instead of certbot's standalone listener (port 80 is taken, standalone would fail):

```bash
docker compose run --rm --no-deps --entrypoint "" certbot \
  certbot certonly --webroot -w /var/www/certbot --force-renewal \
  --email "$(sed -n 's/^EMAIL=//p' .env)" --agree-tos --no-eff-email \
  -d "$(sed -n 's/^DOMAIN=//p' .env)"
docker compose restart nginx coturn
```

Without `--staging` certbot talks to the production ACME server; `--force-renewal` replaces the staging certificate of the same domain in place, so `/etc/letsencrypt/live/<domain>/` keeps its path and the certbot renewal service keeps working. Only nginx and coturn, the certificate consumers, are restarted. `TURN_SECRET`, the publisher state in `coturn-data` and the capacity history are untouched. Do not use `docker compose down -v`, do not delete `.env` and do not run `--initialize-new-identity` for this: that destroys the capacity history and the server identity.

### 6. Enable capacity publication (new servers only)

The server also reports how many TURN allocations it uses, so DOS.Zone can avoid sending players to a full server. This report stays disabled until you initialize the capacity state once. Run it only for a server that has never published capacity before (a new install, or an upgrade from dzcoturn.7 or older):

```bash
docker compose stop coturn
docker compose run --rm --no-deps --entrypoint python3 coturn \
  /usr/local/bin/publisher.py --initialize-new-identity
docker compose up -d
```

The command refuses to run if the state file already exists. Do not delete the `coturn-data` volume or the state file to "reset" it: if the state is lost, ICE servers and traffic are still published, but capacity stays disabled.

## Manual setup (without init.sh)

```bash
cp .env.example .env
# Edit .env with your values
nano .env

# Get certificate
docker compose run --rm --entrypoint "" -p 80:80 certbot \
  certbot certonly --standalone --preferred-challenges http \
  --email you@example.com --agree-tos --no-eff-email -d turn.example.com

# Start services
docker compose up -d
```

## Configuration

**Only for advanced user, the `.env.example` is already configured properly! In any case PUBLISH_URL must be https://cloud.dos.zone/gulp to work properly**

All settings are in the `.env` file:


| Variable           | Description                                                                                                                          | Default      |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------ |
| `DOMAIN`           | Domain name pointing to your VPS                                                                                                     | *(required)* |
| `EMAIL`            | Email for Let's Encrypt notifications                                                                                                | *(required)* |
| `TURN_SECRET`      | Shared secret for TURN REST API authentication. Your backend generates ephemeral credentials from this. Auto-generated by `init.sh`. | *(required)* |
| `ACME_PORT`        | Host port for ACME challenges. Set to a non-standard port (e.g. `9080`) when proxying through a host nginx.                          | `80`         |
| `RELAY_PORT_MIN`   | Start of UDP relay port range                                                                                                        | `49152`      |
| `RELAY_PORT_MAX`   | End of UDP relay port range                                                                                                          | `65535`      |
| `TOTAL_QUOTA`      | Maximum concurrent TURN allocations across the server                                                                                | `9000`        |
| `USER_QUOTA`       | Maximum concurrent TURN allocations for one REST username                                                                            | `128`        |
| `PUBLIC_IP`        | VPS public IP (auto-detected if empty)                                                                                               | *(auto)*     |
| `PUBLISH_URL`      | HTTPS URL to POST iceServers, traffic, and capacity JSON to (empty = disabled)                                                        | *(empty)*    |
| `PUBLISH_INTERVAL` | Legacy setting, ignored. JSON is published every 5 seconds.                                                                          | `5`          |
| `ADMISSION_LIMIT`  | Optional. Allocations at which the server is reported as full. Must not exceed `TOTAL_QUOTA`. Default is 90% of `TOTAL_QUOTA`.       | *(unset)*    |
| `PUBLISH_LABEL`    | Optional label added to published JSON for backend-side identification                                                               | *(empty)*    |
| `PUBLISH_FLAG`     | Optional flag added to published JSON                                                                                                | *(empty)*    |
| `PUBLISH_MAX_TRAFFIC_GB` | Optional maximum traffic value in GB added to published JSON                                                                    | *(empty)*    |




### Published JSON format

When `PUBLISH_URL` is set, the container POSTs the following JSON every 5 seconds:

```json
{
  "iceServers": [
    { "urls": ["stun:turn.example.com:3478"] },
    {
      "urls": ["turn:turn.example.com:3478", "turns:turn.example.com:5349"],
      "username": "1740000000:session-id",
      "credential": "base64-hmac..."
    }
  ],
  "traffic": {
    "dailyBytes": 123456789,
    "monthlyBytes": 9876543210
  }
}
```

The `traffic` object reports total bytes relayed by coturn (received + sent), tracked via coturn's built-in prometheus metrics. Counters reset at midnight (daily) and on the 1st of each month. Stats persist across container restarts via the `coturn-data` volume.

After the capacity state is initialized (see Quick start step 6), the JSON also has a `capacity` object, for example `{"version":1,"state":"known","realm":"turn.example.com","observedAtMs":1792584000000,"used":7,"totalLimit":9000,"admissionLimit":8100}`. When fresh metrics are not available, it is `{"version":1,"state":"unknown","realm":"turn.example.com","blockedThroughMs":...}`. Without initialized state the field is omitted. The values come from coturn metrics on port 9641. Since dzcoturn.10 the shipped template binds that endpoint to `0.0.0.0` so an external Prometheus can scrape it (see Monitoring → Metrics for the exposure and firewall notes); the publisher itself reads it through `127.0.0.1`.

The published `turnSecret` is intended for a trusted backend. Do not cache and serve the same generated `username`/`credential` pair to all browsers unless `USER_QUOTA` is sized for all concurrent allocations using that shared username. The safer production pattern is to mint a fresh REST username per client/session request.

### Proxying ACME through host nginx

If port 80 is already used by a host nginx, you can proxy the ACME challenges through it to the coturn-docker nginx on a non-standard port.

#### 1. Set `ACME_PORT` in `.env`

```
ACME_PORT=9080
```

#### 2. Add a host nginx config

Create `/etc/nginx/sites-available/turn.example.com`:

```nginx
# ACME proxy + reverse proxy to coturn HTTPS ping
server {
    listen 80;
    server_name turn.example.com;

    # Proxy ACME challenges to coturn-docker nginx
    location /.well-known/acme-challenge/ {
        proxy_pass http://127.0.0.1:9080;
        proxy_set_header Host $host;
    }

    # Redirect everything else to HTTPS
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl http2;
    server_name turn.example.com;

    # After init.sh generates the cert, point to it:
    ssl_certificate /etc/letsencrypt/live/turn.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/turn.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    # Reverse proxy the ping API and test page
    location / {
        proxy_pass https://127.0.0.1:8000;
        proxy_ssl_verify off;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Enable it:

```bash
ln -s /etc/nginx/sites-available/turn.example.com /etc/nginx/sites-enabled/
nginx -t && systemctl reload nginx
```

#### 3. Run init

```bash
./init.sh
```

`init.sh` detects `ACME_PORT != 80` and switches to webroot mode automatically — it starts the coturn-docker nginx, then runs certbot through your host proxy chain.

#### 4. Share certificates with host nginx (optional)

If you want the host nginx `443` block to use the same Let's Encrypt cert, copy it out of the Docker volume:

```bash
# Find the volume path
docker volume inspect coturn-docker_certbot-certs --format '{{ .Mountpoint }}'

# Symlink or copy to /etc/letsencrypt (if not already there)
# Alternatively, mount the volume path directly in the host nginx config
```

Or mount the Docker volume path in your host nginx config:

```nginx
ssl_certificate /var/lib/docker/volumes/coturn-docker_certbot-certs/_data/live/turn.example.com/fullchain.pem;
ssl_certificate_key /var/lib/docker/volumes/coturn-docker_certbot-certs/_data/live/turn.example.com/privkey.pem;
```

> **Note:** Renewals work through the same proxy — the certbot service uses webroot mode, and your host nginx forwards the challenge to the coturn-docker nginx on `ACME_PORT`.

### Test page

Open `https://your-domain:8000/` in a browser for an interactive test that measures HTTPS, STUN, and TURN relay latency with a visual UI.

## Certificate renewal

Certificates renew automatically every 12 hours via the certbot service. On successful renewal, coturn is restarted to pick up the new certificates.

To trigger a manual renewal:

```bash
./renew-certs.sh
```

That script runs `certbot renew`, reloads nginx so it serves the new TLS certificates, then restarts the coturn container so it reloads certs as well (same outcome as the automatic certbot renewal hook).

## Changing configuration

### Rotate the TURN secret

```bash
NEW_SECRET=$(openssl rand -hex 32)
sed -i "s|TURN_SECRET=.*|TURN_SECRET=$NEW_SECRET|" .env
docker compose up -d --force-recreate coturn
echo "New secret: $NEW_SECRET"
# Update your backend with the new secret
```

### Change relay ports

Edit `.env`, then restart coturn:

```bash
nano .env
docker compose up -d --force-recreate coturn
```

### Change domain name

A new domain requires a new certificate:

```bash
docker compose down
nano .env   # update DOMAIN and EMAIL

# Remove old certificates
docker volume rm coturn-docker_certbot-certs

# Re-generate
docker compose run --rm --entrypoint "" -p 80:80 certbot \
  certbot certonly --standalone --preferred-challenges http \
  --email you@example.com --agree-tos --no-eff-email -d new.example.com

docker compose up -d
```

### Expand relay port range

Edit `RELAY_PORT_MIN` / `RELAY_PORT_MAX` in `.env`, update the firewall rule, then restart:

```bash
ufw allow 49152:65535/udp
docker compose up -d --force-recreate coturn
```

## Security notes

### What's already hardened

- **TURN REST API auth**: No static passwords. Ephemeral credentials expire automatically (default 24h). The shared secret never leaves the server.
- **TLS**: TLSv1.0 and TLSv1.1 are disabled; only TLSv1.2+ with strong cipher suites
- **Relay lockdown**: All RFC 1918 private ranges, loopback, link-local, and reserved IP blocks are denied as relay peers (prevents SSRF)
- **Rate limiting**: The `/ping` endpoint is rate-limited to 10 req/s per IP with a burst of 20
- **HSTS**: Strict-Transport-Security header is set on the HTTPS ping endpoint
- **No CLI**: The coturn admin CLI is disabled
- **Session limits**: `USER_QUOTA` concurrent allocations per user (default 128), `TOTAL_QUOTA` in total (default 9000)
- **Metrics**: The coturn Prometheus endpoint (`0.0.0.0:9641`, plain HTTP, no authentication) is bound to all host interfaces for external scraping; restrict port 9641 to monitoring hosts in the firewall or set `prometheus-address=127.0.0.1` (see Monitoring → Metrics)

### Additional recommendations

**Protect your TURN_SECRET.** This is the only authentication credential. If compromised, rotate it immediately: generate a new one with `openssl rand -hex 32`, update `.env`, and restart coturn.

**Restrict the ping test page in production.** If you don't need the browser test page publicly, block port 8000 in your firewall.

**Keep images updated.** Periodically pull new base images:

```bash
docker compose pull
docker compose build --pull --no-cache
docker compose up -d
```

**Consider fail2ban.** If you see brute-force authentication attempts in coturn logs, install fail2ban on the host and add a coturn jail. See the monitoring section below for log inspection commands.

## Monitoring

### Health checks

Health checks are built into docker-compose. View status with:

```bash
docker compose ps
```

A healthy output looks like:

```
NAME              STATUS                  PORTS
coturn-server     running (healthy)
coturn-nginx      running (healthy)       0.0.0.0:80->80/tcp, 0.0.0.0:8000->8000/tcp
coturn-certbot    running
```

### Metrics

coturn serves Prometheus metrics over plain HTTP on TCP port 9641. The shipped `turnserver.conf.template` binds the endpoint to `0.0.0.0`, that is every IPv4 interface of the host (coturn runs with `network_mode: host`), so an external Prometheus can scrape `http://<server-ip>:9641/metrics`. The publisher keeps reading the same endpoint through `http://127.0.0.1:9641/metrics`.

> **Exposure.** The endpoint has no authentication and no TLS: whoever can reach port 9641 reads allocation counts, quota usage and traffic totals. Changing the template does not touch any firewall, so the port stays closed until you open it. Open it only for the monitoring hosts, never for any source:
>
> ```bash
> ufw allow from 203.0.113.10 to any port 9641 proto tcp     # one Prometheus host
> ufw allow from 203.0.113.0/24 to any port 9641 proto tcp   # or a monitoring subnet
> ```
>
> Add the same source-restricted rule to your provider's cloud firewall if you use one.

Local scrape on the host (what the publisher uses; `turn_quota_used` is the number of active allocations):

```bash
curl -s http://127.0.0.1:9641/metrics | grep '^turn_quota_used'
```

Remote scrape from an allowed monitoring host:

```bash
curl -s http://turn.example.com:9641/metrics | grep -E '^turn_(quota_used|total_traffic_rcvb|total_traffic_sentb)'
```

Prometheus job:

```yaml
scrape_configs:
  - job_name: coturn
    static_configs:
      - targets: ["turn.example.com:9641"]
```

To keep the endpoint local only, set the address back to loopback in the template and recreate coturn. The publisher and the local commands keep working; remote connections are refused at the socket:

```bash
sed -i 's/^prometheus-address=.*/prometheus-address=127.0.0.1/' turnserver.conf.template
docker compose up -d --force-recreate coturn
```

### Bandwidth monitoring

Use `vnstat` on the host for real-time traffic stats:

```bash
apt install -y vnstat
vnstat -l -i eth0
```

Or check per-container stats with Docker:

```bash
docker stats --no-stream
```

### Testing STUN from the command line

The coturn image includes `turnutils_stunclient`:

```bash
docker compose exec coturn turnutils_stunclient your-domain
```

### Testing TURN from the command line

A TURN check must relay payload end to end: a STUN binding, a successful allocation or a TLS handshake alone only proves that a port answers. Run the checks from a **separate machine**, not from the TURN host, with the tester from the image this deployment pins (`FROM` in `Dockerfile`). Distribution packages of `turnutils_uclient` are often older and incompatible, see "Older testers" below.

On the TURN host, mint temporary credentials without printing the shared secret:

```bash
# On the TURN host. The credentials expire after 1 hour; the secret stays in .env.
SECRET=$(sed -n 's/^TURN_SECRET=//p' .env)
USERNAME="$(( $(date +%s) + 3600 )):relay-check"
CREDENTIAL=$(printf %s "$USERNAME" | openssl dgst -sha1 -hmac "$SECRET" -binary | base64)
unset SECRET
printf 'USERNAME=%s\nCREDENTIAL=%s\n' "$USERNAME" "$CREDENTIAL" > relay-check.env
chmod 600 relay-check.env
```

Copy `relay-check.env` to the test machine over a trusted channel (`scp`); never copy `.env` or the secret. The tester receives the credentials as command-line arguments, which other local users of the test machine can read with `ps`, so use a machine you trust and delete the file when done.

On the test machine (Docker required):

```bash
TURN_HOST=turn.example.com
IMAGE=ghcr.io/caiiiycuk/coturn:4.18.0-4   # the tag from FROM in Dockerfile
set -a; . ./relay-check.env; set +a

# UDP relay: two paired clients exchange 200 payload messages each through the relay
timeout 120 docker run --rm --network host --entrypoint turnutils_uclient "$IMAGE" -y -n 200 -l 100 \
  -u "$USERNAME" -w "$CREDENTIAL" -p 3478 "$TURN_HOST"

# TLS relay (TURNS): the same exchange over TLS at the default 20 ms send interval
timeout 120 docker run --rm --network host --entrypoint turnutils_uclient "$IMAGE" -t -S -y -n 200 -l 100 \
  -u "$USERNAME" -w "$CREDENTIAL" -p 5349 "$TURN_HOST"
```

`--entrypoint turnutils_uclient` is required: the image's default entrypoint passes every argument through `echo`, which swallows `-n` and silently runs the default 5 messages per client.

Each check passes only if all of the following hold in the summary printed at the end:

- `tot_send_msgs` and `tot_recv_msgs` are equal and greater than zero;
- `Total lost packets 0 (0.000000%)`;
- the command finished on its own, not by `timeout`.

Anything else is a failure, even when the allocation succeeded. `tot_recv_msgs` below `tot_send_msgs` means payload was lost between the two clients; do not lower `-n` or raise the interval to make the numbers match.

**Older testers.** Two unrelated failures look similar, and neither means the server is broken:

- `Bad channel number` right after the allocation from a distribution package (for example Ubuntu's coturn 4.6.1): an incompatible old client. Use the pinned image.
- On TLS only, with UDP clean, `tot_recv_msgs` below `tot_send_msgs` from image `4.18.0-3` or older: that tester counted several TLS frames returned by one read as one message. Image `4.18.0-4` and newer contain the fixed `turnutils_uclient`; use the pinned image. If you must run an older image, add `-z 1000` (one message per second) to the TLS command as a temporary workaround: the slower pace hides the counting bug, so it verifies the server's relay, not the tester, and it must not be used to measure capacity.

## Log management

Docker logs are capped at **3 files x 10 MB** per container (configured in `docker-compose.yml`). This prevents disk exhaustion.

View logs:

```bash
docker compose logs coturn --tail 100
docker compose logs nginx --tail 100
docker compose logs certbot --tail 100

# Follow all logs live
docker compose logs -f
```

To keep coturn less verbose in production, remove the `verbose` line from `turnserver.conf.template` and restart:

```bash
docker compose up -d --force-recreate coturn
```

## Backup and restore

Three things carry state: `.env` (secret, domain, publish settings), the `certbot-certs` volume (certificates) and the `coturn-data` volume (publisher state: `capacity_state.json` with the identity and the capacity barrier, `traffic_stats`, `publisher.lock`). Back up all three together. The `coturn-data` volume is what lets a restored server keep its capacity history instead of starting as a new identity.

Volume names depend on the Compose project name (the directory name by default, or `COMPOSE_PROJECT_NAME`), so the commands below resolve it instead of assuming `coturn-docker_*`.

### Back up

Stop coturn first so the publisher is not writing while the volume is copied; nginx and certbot keep running.

```bash
PROJECT=$(docker compose config --format json | python3 -c 'import json, sys; print(json.load(sys.stdin)["name"])')
docker compose stop coturn
cp .env .env.backup && chmod 600 .env.backup
docker run --rm -v "${PROJECT}_certbot-certs:/certs:ro" -v "$PWD:/backup" alpine \
  tar czf /backup/certs-backup.tar.gz -C /certs .
docker run --rm -v "${PROJECT}_coturn-data:/data:ro" -v "$PWD:/backup" alpine \
  tar czf /backup/coturn-data-backup.tar.gz -C /data .
docker compose start coturn
```

`.env.backup` contains `TURN_SECRET`; keep it and both archives private.

### Restore

Restore into the project you actually run, before coturn starts, so the publisher reads the restored history on its first start:

```bash
PROJECT=$(docker compose config --format json | python3 -c 'import json, sys; print(json.load(sys.stdin)["name"])')
cp .env.backup .env && chmod 600 .env
docker compose stop coturn
docker compose create coturn
docker run --rm -v "${PROJECT}_certbot-certs:/certs" -v "$PWD:/backup:ro" alpine \
  sh -c 'cd /certs && tar xzf /backup/certs-backup.tar.gz'
docker run --rm -v "${PROJECT}_coturn-data:/data" -v "$PWD:/backup:ro" alpine \
  sh -c 'cd /data && tar xzf /backup/coturn-data-backup.tar.gz'
docker compose up -d
```

`docker compose create` creates the volumes and the container without starting them; `tar` preserves ownership and the private `0600` mode of the state files. After the start, `docker compose logs coturn | grep ice-publisher` must not show `capacity history unavailable`; capacity starts as `unknown` with the restored barrier until a newer snapshot, as after any restart. Do not merge state files by hand and do not run `--initialize-new-identity` for a restored server: a missing or invalid `capacity_state.json` after a restore means the backup is incomplete, not that the server is a new identity (see "Capacity publication and recovery").

If only the certificates are lost, re-run `./init.sh`: certbot issues new ones while `.env` and `coturn-data` stay in place.

## Updating

### Upgrade from an older dzcoturn

Download the new [dzcoturn](https://github.com/caiiiycuk/WebRTC-NET/releases/download/v1.1.2/dzcoturn.10.zip) and unpack it over the existing directory. Your `.env` is kept (it is not in the archive); local edits to other files, for example `turnserver.conf.template`, are overwritten. Make sure `.env` has exactly `PUBLISH_URL=https://cloud.dos.zone/gulp`, then rebuild and restart:

```bash
grep PUBLISH_URL .env
docker compose build --pull
docker compose up -d
```

If the server was running dzcoturn.7 or older, enable capacity publication once as described in Quick start step 6. Upgrading from dzcoturn.8 needs no initialization, even if `PUBLISH_URL` changed from `cloud.js-dos.com` to `cloud.dos.zone`: since dzcoturn.9 the capacity history belongs to the domain, not to the publish URL. Do not delete the `coturn-data` volume or the state file.

Since dzcoturn.9 the publisher is supervised by the container: if it exits, the log shows `publisher exited with status N; restarting in 5 seconds` and it starts again without restarting `turnserver`. Verify after the upgrade:

```bash
docker compose logs --since 1m coturn | grep -E 'ice-publisher|publisher exited'
```

Expect about 12 `ice-publisher: HTTP 200` lines per minute and no `publisher exited` lines.

Since dzcoturn.10 the Prometheus endpoint is bound to `0.0.0.0:9641` instead of loopback (see Monitoring → Metrics). The upgrade does not change the firewall, so the port stays closed until you allow a monitoring host; set `prometheus-address=127.0.0.1` in `turnserver.conf.template` to keep it local. The pinned image `4.18.0-4` fixes `turnutils_uclient` TLS framing, so the TLS check in "Testing TURN from the command line" passes at the default interval without `-z 1000`. After the upgrade, `ss -ltnp | grep 9641` must show `turnserver` on `0.0.0.0:9641`.

### Update coturn and nginx images

```bash
docker compose pull
docker compose build --pull --no-cache
docker compose up -d
```

### Update certbot

```bash
docker compose pull certbot
docker compose up -d certbot
```

## Stopping and restarting

```bash
# Stop all services
docker compose down

# Start again
docker compose up -d

# Restart a single service
docker compose restart coturn

# View logs
docker compose logs -f
```

## Troubleshooting

**Certificate generation fails**

- Ensure port 80 is open and reachable from the internet
- Verify the domain A record resolves to your VPS IP: `dig +short your-domain`
- Check certbot logs: `docker compose logs certbot`

**nginx fails to start (certificate not found)**

- This happens if you run `docker compose up` before generating certificates
- Run `./init.sh` for first-time setup, or generate certs manually (see "Manual setup" above)

**TURNS not working**

- Verify certificates exist: `docker compose exec coturn ls /etc/letsencrypt/live/your-domain/`
- Check coturn logs: `docker compose logs coturn`
- Ensure port 5349/tcp is open: TURNS uses 5349, not 443 (`8000/tcp` is only the HTTPS ping page, and 443 is used only if you proxy ACME through a host nginx)
- Test with: `openssl s_client -connect your-domain:5349`

**Prometheus cannot scrape port 9641**

- `ss -ltnp | grep 9641` on the host must show `0.0.0.0:9641`; `127.0.0.1:9641` means the template was switched to loopback only, and remote scrapes are refused by design
- Allow the monitoring host's address on port 9641 in `ufw` and in the provider firewall (see Monitoring → Metrics); the default template change opens no firewall port by itself

**No relay candidates in browser**

- Verify your backend is generating credentials with the correct `TURN_SECRET`
- Check if credentials have expired (default TTL is 24h)
- Ensure UDP ports 49152–65535 are open on both host firewall and cloud firewall
- Test with the built-in test page at `https://your-domain:8000/` (enter your TURN_SECRET)
- Test from CLI using the ephemeral credential generation commands in the Monitoring section above

**Firefox says "ICE failed, your TURN server appears to be broken"**

- In `about:webrtc`, check the TURN allocation errors. A first `401` response is normal REST auth challenge.
- If the retry fails with STUN error `486`, coturn is rejecting allocation because the quota for that REST username is exhausted.
- This usually means many clients are sharing the same generated `username`/`credential` pair. Generate credentials per client/session, or raise `USER_QUOTA` and `TOTAL_QUOTA` in `.env`, then restart coturn with `docker compose up -d --force-recreate coturn`.

**Coturn fails to start**

- Check if ports 3478 or 5349 are already in use by another service
- Check if the public IP was detected correctly: `docker compose logs coturn | grep "public IP"`

**High packet loss or poor quality**

- Apply the kernel tunings from the "Linux kernel tuning" section above
- Check if UDP buffers are sufficient: `sysctl net.core.rmem_max`
- Monitor with `docker stats` — if CPU is consistently above 80%, upgrade the VPS

**Health check failing**

- `docker compose ps` shows "unhealthy"
- For coturn: check if port 3478 is reachable — `docker compose exec coturn turnutils_stunclient localhost`
- For nginx: check config — `docker compose exec nginx nginx -t`

**Capacity alternates between an object and `null`**

- Check `docker compose logs --since 2m coturn` for `ice-publisher: cycle failed`.
- Check local metrics with `curl --max-time 2 -fsS http://127.0.0.1:9641/metrics`.
- Compare `nf_conntrack_count` with `nf_conntrack_max` and inspect kernel logs as described in "Verify conntrack capacity". A full table can prevent even local metrics requests from connecting.
- If conntrack has spare capacity, investigate metrics freshness and publisher connectivity separately. HTTP 200 alone does not prove that a fresh known capacity snapshot was accepted.
