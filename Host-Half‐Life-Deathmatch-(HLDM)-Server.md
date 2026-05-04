# Half-Life Dedicated Server (hldm) for dos.zone

[Docker image](https://hub.docker.com/r/gadelinokz/dos.zone-hldm) for hosting Half-Life Deathmatch (HLDM) server based on Xash3D engine.

Designed for easy deployment in the dos.zone project infrastructure or for self-hosted HLDM servers.

## Features

- Auto Let's Encrypt certificate generation (with fallback to self-signed)
- Auto certificate renewal using cron
- Fully automated entrypoint script
- Environment configuration for server parameters
- Embedded HLDM game files inside the image
- No host volume mounts required

## Environment Variables

| Variable        | Default Value  | Description                            |
|-----------------|----------------|----------------------------------------|
| HLDM_DOMAIN     | (required)     | Your public domain name for the server (for example, hldm.example.com) |
| HLDM_PORT       | 27021          | Game port (UDP/TCP)                   |
| HLDM_MAXPLAYERS | 32             | Max players count                      |
| HLDM_MAP        | stalkyard      | Default map name                       |

## Quick Start (docker run)

```bash
docker run -d --name hldm -p 27021:27021/udp -p 27021:27021/tcp -p 80:80/tcp -p 443:443/tcp -e HLDM_DOMAIN=hldm.example.com -e HLDM_PORT=27021 -e HLDM_MAXPLAYERS=32 -e HLDM_MAP=stalkyard -v hldm-data:/srv/hldm -v hldm-certs:/etc/letsencrypt gadelinokz/dos.zone-hldm:latest
```

## Recommended (docker-compose.yml)

```yaml
version: "3"

services:
  hldm:
    image: gadelinokz/dos.zone-hldm:latest
    container_name: hldm
    restart: unless-stopped
    ports:
      - "27021:27021/udp"
      - "27021:27021/tcp"
      - "80:80/tcp"
      - "443:443/tcp"
    environment:
      - HLDM_DOMAIN=hldm.example.com
      - HLDM_PORT=27021
      - HLDM_MAXPLAYERS=32
      - HLDM_MAP=stalkyard
    volumes:
      - hldm-data:/srv/hldm
      - hldm-certs:/etc/letsencrypt

volumes:
  hldm-data:
  hldm-certs:
```

Start:

```bash
docker compose up -d
```

## Let's Encrypt Certificates

- The image tries to obtain a valid Let's Encrypt certificate automatically on first start.
- If Let's Encrypt limit is exceeded or unavailable — a temporary self-signed certificate will be generated.
- Certificates auto-renew daily using cron inside the container.

## Ports Used

| Port  | Protocol | Purpose                  |
|-------|----------|--------------------------|
| 27021 | UDP/TCP  | Game HLDM server        |
| 80    | TCP      | Let's Encrypt HTTP ACME |
| 443   | TCP      | SSL/TLS (HLDM server)   |

## Notes

- Ensure that ports 80 and 443 are free on the host machine for Let's Encrypt verification. If the server is launched after a router with NAT, make sure that the necessary ports are redirected to a deployed server.
- HLDM server data is built into the image — no volumes or extra downloads are required.
- Server auto-restarts after successful certificate renewal.

## Mods

[Anfit mods](https://cdn.dos.zone/hldm/hldm_anfit_addons.2.rar) for HLDM Server: metatmod + latest bots + amxx

## Links

- Docker Hub: https://hub.docker.com/r/gadelinokz/dos.zone-hldm
- dos.zone project: https://dos.zone/hldm
