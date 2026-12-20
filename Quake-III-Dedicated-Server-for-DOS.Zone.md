English | [Русский](https://github.com/caiiiycuk/awesome-doszone/wiki/%D0%92%D1%8B%D0%B4%D0%B5%D0%BB%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80-Quake-III-%D0%B4%D0%BB%D1%8F-DOS.Zone)

The commands below start a **stock** Quake III server. All three images report how many people are connected. Use the versioned tag shown below. An untagged pull or `:latest` can select a different stock version later.

| Server | Published image | Setup |
|---|---|---|
| Stock | `ghcr.io/doszoner/q3ded:20261220-map-bots-stock` | [Start](#start) |
| [CPMA](https://github.com/doszoner/q3-dedicated-handbook/blob/main/cpma/README.md) | `ghcr.io/doszoner/q3ded:20261220-human-count-cpma` | The CPMA configuration requires `NET_PEER_SERVER`. |
| [OSP](https://github.com/doszoner/q3-dedicated-handbook/blob/main/osp/README.md) | `ghcr.io/doszoner/q3ded:20261220-human-count-osp` | Use the OSP configuration. Native UDP was tested. The v38 browser client was unavailable on 20 December 2026. |

## Start

Save this example as `compose.yaml`. Replace `yourserver` with a unique name using Latin letters, digits, `.`, `_` or `-`, without spaces. **Keep the `room.q3ded.` prefix.** Set the displayed name in `HOSTNAME`.

```yaml
services:
  q3ded:
    image: ghcr.io/doszoner/q3ded:20261220-map-bots-stock
    container_name: q3ded-ffa
    network_mode: host
    restart: unless-stopped
    stop_grace_period: 20s
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
    logging:
      driver: json-file
      options:
        max-size: 10m
        max-file: "3"
    environment:
      NET_SERVER_NAME: room.q3ded.yourserver.ffa
      HOSTNAME: Q3 FFA Server
      RUN_ROOM_AGENT: "1"
      MODE: ffa
      MAP: q3dm17
      MAXCLIENTS: "6"
      TIMELIMIT: "20"
      FRAGLIMIT: "30"
    volumes:
      - run:/data/run
      - home:/data/home
volumes:
  run: {}
  home: {}
```

From the folder containing the file:

```bash
docker compose up -d --no-deps q3ded
```

Open the [lobby](https://dos.zone/mp/?lobby=q3) and join your server.

<details>
<summary>Multiple servers</summary>

Give each server its own `NET_SERVER_NAME`, `container_name`, volumes and `PORT` (e.g. `27961` for the second server). In one Compose file, use different service names; for separate files, use different Compose project names.

</details>

<details>
<summary>Alternative: docker run (Bash)</summary>

Replace `yourserver` here too.

```bash
docker run -d --name q3ded-ffa \
  --network host --restart unless-stopped --stop-timeout 20 \
  --cap-drop ALL --security-opt no-new-privileges:true \
  --log-opt max-size=10m --log-opt max-file=3 \
  -e NET_SERVER_NAME=room.q3ded.yourserver.ffa \
  -e 'HOSTNAME=Q3 FFA Server' \
  -e RUN_ROOM_AGENT=1 \
  -e MODE=ffa -e MAP=q3dm17 \
  -e MAXCLIENTS=6 -e TIMELIMIT=20 -e FRAGLIMIT=30 \
  -v q3run:/data/run -v q3home:/data/home \
  ghcr.io/doszoner/q3ded:20261220-map-bots-stock
```

</details>

## Game Modes

To switch modes, take `MODE`, `MAP` and `MAXCLIENTS` from one row below and edit `compose.yaml`.

| Mode             | MODE   | MAP example  | MAXCLIENTS example |
|------------------|--------|--------------|--------------------|
| Free for all     | `ffa`  | `q3dm17`     | `6`                |
| Duel             | `duel` | `q3tourney3` | `2`                |
| Team deathmatch  | `tdm`  | `q3dm6`      | `6`                |
| Capture the flag | `ctf`  | `q3ctf1`     | `6`                |

For CTF, also set `FRAGLIMIT: "0"` and `CAPTURELIMIT: "8"`. Bots are off by default. See [bots by map](#bots-by-map) to enable them on stock.

[All settings](#environment-variables) · [Maps](#maps)

## Stop and Update

To stop this server without updating it, run `docker stop -t 20 q3ded-ffa`.

**These update steps are for stock only.** Keep CPMA and OSP on their own images. Use your actual container and service names. Save your original Compose file or launch command.

Before pulling, check both mounts and save the image ID and registry references of the running container.

```bash
docker inspect q3ded-ffa --format '{{.Config.Image}} {{range .Mounts}}{{.Name}}={{.Destination}} {{end}}' &&
  old=$(docker inspect --type container -f '{{.Image}}' q3ded-ffa) &&
  saved=$(mktemp -d ./q3ded-rollback.XXXXXXXX) &&
  docker image inspect "$old" --format '{{.Id}}{{println}}{{range .RepoDigests}}{{println .}}{{end}}' > "$saved/image.txt" &&
  echo "$saved/image.txt" && cat "$saved/image.txt"
```

The first line of `image.txt` is the local ID. For rollback, use the whole line starting with `ghcr.io/doszoner/q3ded@sha256:`. If there is no such line, save the local image **before updating** with `docker image save -o "$saved/stock.tar" "$old"`. Check that the command succeeded.

Keep the original `run` and `home` volumes. The two examples use different volume names. If a command fails, stop and check the error. **Never run `docker compose down -v`** during an update. It deletes volumes. Keep stock, CPMA and OSP volumes separate.

**Upgrading from September stock `20260920-29517a4`?** Without `MAP` or a map list, Duel now starts on `ztn3tourney1` and TDM on `q3dm6`. Set `MAP` to `q3dm17` to keep the September default for either mode.

### Compose

In the original project, change only `image:` to the stock image above. Use the same Compose file and project name. The commands verify that the service matches the container, download the image, stop only `q3ded`, back up its home directory in a new folder and recreate the service.

```bash
cid=$(docker inspect --type container -f '{{.Id}}' q3ded-ffa) &&
  test "$cid" = "$(docker compose ps -aq q3ded)" &&
  docker compose pull q3ded &&
  backup=$(mktemp -d ./q3ded-home.XXXXXXXX) &&
  docker compose stop -t 20 q3ded &&
  docker cp "$cid:/data/home/." "$backup/" &&
  docker compose up -d --no-deps --pull never q3ded
```

### docker run

Prepare your original `docker run` command with the new stock tag and the same two named volumes. Download the image and make a backup.

```bash
docker pull ghcr.io/doszoner/q3ded:20261220-map-bots-stock &&
  backup=$(mktemp -d ./q3ded-home.XXXXXXXX) &&
  docker stop -t 20 q3ded-ffa &&
  docker cp q3ded-ffa:/data/home/. "$backup/"
```

Check the copy in `$backup`. Only after it succeeds, remove the stopped container with `docker rm q3ded-ffa` and run your prepared command. If the backup fails, keep the old container. You can restart it with `docker start q3ded-ffa`.

### Roll back

The September image can contact public Quake III master servers by default. It ignores `PUBLISH_Q3_MASTER=0`. If that traffic is unacceptable, do not start it on a connected network.

Restore the original settings and volume names. Replace the image in `image:` or your launch command with the saved `ghcr.io/doszoner/q3ded@sha256:…` reference. Pull that exact reference before stopping the current server. A pull of `latest` or an untagged name cannot reliably restore the old version.

For a local archive, set `saved` to the backup directory and `old` to the ID in `image.txt`. Run `docker image load -i "$saved/stock.tar"`, then `docker image tag "$old" "q3ded-rollback:${old#sha256:}"`. Use that local tag and skip the pull.

Recreate only this service with `docker compose up -d --no-deps --pull never q3ded`. For `docker run`, stop and remove only the replacement container, then repeat your original command with the restored image and `--pull=never`. Verify the running image ID matches the saved ID.

## Check the Running Server

```bash
docker inspect q3ded-ffa --format '{{.Config.Image}} {{.Image}} {{.State.StartedAt}}'
docker logs --tail 100 q3ded-ffa
docker exec q3ded-ffa grep -E '^(profile|browser_version)=' /app/runtime-manifest.txt
docker exec q3ded-ffa stat -c %y /data/run/status.json
docker exec q3ded-ffa cat /data/run/status.json
```

Wait for the map to load. Check that the status file is newer than the container start time and names the right map. The stock manifest shows `profile=stock` and `browser_version=37`. The browser may load a newer client.

- `onlineUsers` counts occupied slots, including bots.
- `humanPlayers` counts people, including native UDP players. A numeric `0` means no people are connected. A missing field means the count is unknown. On an empty server both fields should be zero.

The game server decides admission. Hub updates separately. A Hub that supports the new field shows `—` for an unknown count and `6+` when at least six people are known and some rooms have no count.

If the server is missing from the lobby, check the logs, keep `RUN_ROOM_AGENT=1` and verify that `NET_SERVER_NAME` is unique, starts with `room.q3ded.` and does not end in `p` (private room).

## Support

- [DOS.Zone Technical Support](https://t.me/doszonemp/14247)
- [DOS.Zone Quake 2/3: Arena](https://t.me/doszonemp/14381)

Include the image and tag, `MODE`, `MAP`, `NET_SERVER_NAME` and a description of the problem. Attach a log excerpt with passwords and tokens removed. For connection problems, add the browser and OS. Do not share `rtc.json`.

## Environment Variables

Set values under `environment:` in Compose or with `-e NAME=value` in `docker run`.

<details>
<summary>Environment variables and defaults</summary>

| Variable          | Default                 | Description                                                                      |
|-------------------|-------------------------|----------------------------------------------------------------------------------|
| `NET_SERVER_NAME` | Required                | Unique server identifier, up to 117 characters. Keep the `room.q3ded.` prefix.   |
| `HOSTNAME`        | `NET_SERVER_NAME`       | Server name shown to players.                                                    |
| `MODE`            | `ffa`                   | `ffa`, `duel`, `tdm`, `ctf`.                                                     |
| `MAP`             | FFA: `q3dm17`, Duel: `ztn3tourney1`, TDM: `q3dm6`, CTF: `q3ctf1` | A packaged map name, without an extension. Case-sensitive.                       |
| `Q3_BOTS` | `0` | `1` requires [assignments by map](#bots-by-map) in `/data/map-bots.txt`. |
| `MAXCLIENTS`      | `8`, Duel: `2`          | Maximum connections, including spectators: 2–26.                                 |
| `TIMELIMIT`       | `15`                    | Minutes from round start, even when the server is empty. `0` disables the limit. |
| `FRAGLIMIT`       | `30`                    | Frags needed to end the match. `0` disables the limit.                           |
| `CAPTURELIMIT`    | `8`                     | CTF capture limit. `0` disables it.                                              |
| `PORT`            | `27960`                 | Use a different free port for each server on the same host.                      |
| `NATIVE_UDP`      | `0`                     | Set `1` for direct native UDP. `PORT` alone does not enable it. Open the selected UDP port in the firewall. |
| `RUN_ROOM_AGENT`  | `1`                     | Keep `1` to publish the server in DOS.Zone and obtain connection settings.       |

Numeric parameters take whole numbers.

</details>

## Maps

List packaged maps with `docker exec q3ded-ffa cat /app/maps.txt`. Map names are case-sensitive. For CTF use a CTF map. With no map list the server starts on `MAP` or the mode default and repeats that map. The default list path is `/data/maplist.txt`, configurable with `Q3_MAPLIST`. When mounting a map list, remove `MAP` or set it to the first map. A mismatch prevents startup. A list with one map repeats that map. A list with two or more maps enables rotation. The server starts with the first map and returns to it after a container restart. See the [rotation recipe](https://github.com/doszoner/q3-dedicated-handbook/blob/main/recipes/rotation.md).

## Bots by map

The previous `20261220-human-count-stock` image ignores `Q3_BOTS`. The [stock recipe and Compose example](https://github.com/doszoner/q3-dedicated-handbook/blob/main/recipes/stock-bots.md) use the stock image shown above. Keep your Compose project and volumes. The example above lacks an interactive console. Enable `stdin_open: true` and `tty: true` on service `q3ded` before recreating it if you want to use `docker attach q3ded-ffa`.

Set `Q3_BOTS: "1"`, mount `./map-bots.txt:/data/map-bots.txt:ro` and add a line such as `q3dm17 Sarge Visor` for FFA. Rotation still uses `maplist.txt`. A map without a line gets no bots. In Duel, reserve at least three public slots and assign one bot. A second human takes priority even while loading or spectating. Recreate the container for changes to mode, capacity, reserved slots or assignments. Check the actual image ID, then run `mapbots` and `status` in the server console. Detach with Ctrl-P then Ctrl-Q.

For Chronic, use the image’s `prepare-bots.py` and the assignment `chronic eminem dre`. Keep the original archive outside the maps directory. If a compatible map is already installed, mount only the prepared public and private bot directories. Built-in bots need no new browser downloads. For custom models the site owner still needs to release a compatible web client. Older clients may reject the model package. Check permission to process and distribute the assets. The image includes no third-party bot pack. To disable, set `Q3_BOTS: "0"`, remove bot mounts and recreate with the same volumes.
