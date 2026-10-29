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

### 1. Download our [dzcoturn](https://github.com/caiiiycuk/WebRTC-NET/releases/download/v1.1.2/dzcoturn.9.zip) and unpack it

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

> **Let's Encrypt rate limits:** Production certificates are limited to 5 duplicate certs per domain per week and 50 certs per registered domain per week. Always use `--staging` first to make sure everything works, then re-run without it. To switch from staging to production: `rm .env && docker compose down -v && ./init.sh`

### 4. Verify it's running

```bash
docker compose ps
docker compose logs coturn --tail 50
```

Visit `https://your-domain:8000/` in a browser to open the latency test page.

### 5. Enable capacity publication (new servers only)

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

After the capacity state is initialized (see Quick start step 5), the JSON also has a `capacity` object, for example `{"version":1,"state":"known","realm":"turn.example.com","observedAtMs":1792584000000,"used":7,"totalLimit":9000,"admissionLimit":8100}`. When fresh metrics are not available, it is `{"version":1,"state":"unknown","realm":"turn.example.com","blockedThroughMs":...}`. Without initialized state the field is omitted. The values come from coturn metrics on `127.0.0.1:9641`, which are not reachable from outside.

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
- **Metrics**: The coturn Prometheus endpoint listens only on `127.0.0.1:9641`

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

### Live session count

Coturn exports the number of active TURN allocations as a metric on the host:

```bash
curl -s http://127.0.0.1:9641/metrics | grep '^turn_quota_used'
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

Generate ephemeral credentials, then test:

```bash
# Generate credentials (valid for 24h)
SECRET=$(grep TURN_SECRET .env | cut -d= -f2)
TIMESTAMP=$(($(date +%s) + 86400))
USERNAME="$TIMESTAMP:cli-test-$(date +%s)"
CREDENTIAL=$(echo -n "$USERNAME" | openssl dgst -sha1 -hmac "$SECRET" -binary | base64)

echo "Username: $USERNAME"
echo "Credential: $CREDENTIAL"

# Test TURN allocation
docker compose exec coturn turnutils_uclient -u "$USERNAME" -w "$CREDENTIAL" your-domain
```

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

Only two things need backing up:


| What             | Where                         | Command               |
| ---------------- | ----------------------------- | --------------------- |
| Configuration    | `.env`                        | `cp .env .env.backup` |
| TLS certificates | Docker volume `certbot-certs` | See below             |


### Back up certificates

```bash
docker run --rm -v coturn-docker_certbot-certs:/certs -v $(pwd):/backup \
  alpine tar czf /backup/certs-backup.tar.gz -C /certs .
```

### Restore certificates

```bash
docker run --rm -v coturn-docker_certbot-certs:/certs -v $(pwd):/backup \
  alpine sh -c "cd /certs && tar xzf /backup/certs-backup.tar.gz"
```

If you lose the certificates, simply re-run `./init.sh` — certbot will issue new ones.

## Updating

### Upgrade from an older dzcoturn

Download the new [dzcoturn](https://github.com/caiiiycuk/WebRTC-NET/releases/download/v1.1.2/dzcoturn.9.zip) and unpack it over the existing directory. Your `.env` is kept (it is not in the archive); local edits to other files, for example `turnserver.conf.template`, are overwritten. Make sure `.env` has exactly `PUBLISH_URL=https://cloud.dos.zone/gulp`, then rebuild and restart:

```bash
grep PUBLISH_URL .env
docker compose build --pull
docker compose up -d
```

If the server was running dzcoturn.7 or older, enable capacity publication once as described in Quick start step 5. Upgrading from dzcoturn.8 needs no initialization, even if `PUBLISH_URL` changed from `cloud.js-dos.com` to `cloud.dos.zone`: since dzcoturn.9 the capacity history belongs to the domain, not to the publish URL. Do not delete the `coturn-data` volume or the state file.

Since dzcoturn.9 the publisher is supervised by the container: if it exits, the log shows `publisher exited with status N; restarting in 5 seconds` and it starts again without restarting `turnserver`. Verify after the upgrade:

```bash
docker compose logs --since 1m coturn | grep -E 'ice-publisher|publisher exited'
```

Expect about 12 `ice-publisher: HTTP 200` lines per minute and no `publisher exited` lines.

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
- Ensure ports 5349 and 443 are open
- Test with: `openssl s_client -connect your-domain:5349`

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
