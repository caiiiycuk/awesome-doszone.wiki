English | [Русский](https://github.com/caiiiycuk/awesome-doszone/wiki/%D0%92%D1%8B%D0%B4%D0%B5%D0%BB%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80-Quake-III-%D0%B4%D0%BB%D1%8F-DOS.Zone.md)

## Start

Save this example as `compose.yaml`. Replace `yourserver` with a unique name using Latin letters, digits, `.`, `_` or `-`, without spaces. **Keep the `room.q3ded.` prefix.** Set the displayed name in `HOSTNAME`.

```yaml
services:
  q3ded:
    image: ghcr.io/doszoner/q3ded:20260920-29517a4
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
docker compose up -d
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
  ghcr.io/doszoner/q3ded:20260920-29517a4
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

For CTF, also set `FRAGLIMIT: "0"` and `CAPTURELIMIT: "8"`. Bots are disabled.

[All settings](#environment-variables) · [Maps](#maps)

## Stop and Update

Stop:

```bash
docker stop -t 20 q3ded-ffa
```

To update, choose a tag from the [image page](https://github.com/users/doszoner/packages/container/package/q3ded) and change `image:` in `compose.yaml`. Use a new backup folder each time:

```bash
docker stop -t 20 q3ded-ffa
docker cp q3ded-ffa:/data/home ./q3ded-home-backup
docker compose pull
docker compose up -d
```

The `home` volume preserves configs and logs. `docker compose down -v` deletes the volumes.

After editing `compose.yaml`, run `docker compose up -d` to apply the settings.

For a server started with `docker run`, stop and back up as above, pull the chosen image, remove the stopped container with `docker rm q3ded-ffa`, then repeat the launch command with the new tag and the same volumes.

## If the Server Does Not Appear in the Lobby

```bash
docker ps -a --filter name=q3ded-ffa
docker logs --tail 100 q3ded-ffa
docker exec q3ded-ffa cat /data/run/status.json
```

Check the log for errors. Make sure `NET_SERVER_NAME` starts with `room.q3ded.`, is unique and does not end in `p` (a private-room marker). Keep `RUN_ROOM_AGENT=1`.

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
| `MAP`             | `q3dm17`; CTF: `q3ctf1` | A packaged map name, without an extension. Case-sensitive.                       |
| `MAXCLIENTS`      | `8`; Duel: `2`          | Maximum connections, including spectators: 2–26.                                 |
| `TIMELIMIT`       | `15`                    | Minutes from round start, even when the server is empty. `0` disables the limit. |
| `FRAGLIMIT`       | `30`                    | Frags needed to end the match. `0` disables the limit.                           |
| `CAPTURELIMIT`    | `8`                     | CTF capture limit. `0` disables it.                                              |
| `PORT`            | `27960`                 | Use a different free port for each server on the same host.                      |
| `RUN_ROOM_AGENT`  | `1`                     | Keep `1` to publish the server in DOS.Zone and obtain connection settings.       |

Numeric parameters take whole numbers.

</details>

## Maps

Set `MAP` to a name from the table, preserving its case. CTF requires a CTF map.

To change maps, edit `MAP` and run `docker compose up -d`; players need to reconnect. Automatic map rotation and voting are not included.

<details>
<summary>All 34 packaged maps</summary>

| Group           | Maps                                                                                                                                                                                                                                                                                                                     |
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Other maps (26) | `aim_map`, `crossfire`, `estatica`, `hub3aeroq3`, `lsdm1`, `lun3dm4`, `lun3dm5`, `morpheusx`, `oxodm1`, `oxodm6`, `pom_bots`, `pro-q3tourney7`, `q3_q2dm1`, `q3dm1`, `q3dm6`, `q3dm7`, `q3dm13`, `q3dm17`, `q3pong2`, `q3tourney2`, `q3tourney3`, `q3tourney6`, `reqapartament`, `rustgrad`, `ts_q3dm13`, `ztn3tourney1` |
| CTF maps (8)    | `13vast`, `Facer2d`, `q3ctf1`, `q3ctf2`, `q3ctf3`, `q3ctf4`, `simple-ctf1`, `simpsons_q3`                                                                                                                                                                                                                                |

FFA, Duel and TDM accept maps from either row.

</details>
