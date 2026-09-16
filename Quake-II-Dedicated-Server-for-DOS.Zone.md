English | [Русский](https://github.com/caiiiycuk/awesome-doszone/wiki/%D0%92%D1%8B%D0%B4%D0%B5%D0%BB%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80-Quake-II-%D0%B4%D0%BB%D1%8F-DOS.Zone)

Docker images for hosting Zigock, OpenTDM, OpenFFA and Yamagi CTF servers in the [DOS.Zone lobby](https://dos.zone/mp/?lobby=q2).

Requires a Linux x86-64 server and Docker Engine. The Compose example also requires the Docker Compose plugin (`docker compose version`). Game files are included; no domain, certificate or volume setup is needed.

## Quick Start (docker run)

**Keep the `room.q2ded.` prefix in `NET_SERVER_NAME`.** Replace only `yourname` in `room.q2ded.yourname.openffa`, for example `room.q2ded.alice.openffa`. The full identifier must be unique across DOS.Zone servers; give each server instance its own identifier. The `q2ded` part tells the lobby which game to use.

Use only English letters, digits, dots, underscores and hyphens; at most 117 characters in total. No spaces or Cyrillic. Set the name players see separately with `HOSTNAME`.

For remote administration, generate a password with `openssl rand -hex 24` and put it in the empty `RCON_PASSWORD` value in your chosen example. Leave it empty to keep RCON disabled. This is an administrator password, not a password for players joining the server.

```bash
docker run -d --name q2-openffa \
  --network host --restart unless-stopped \
  --cap-drop ALL --security-opt no-new-privileges:true \
  --log-opt max-size=10m --log-opt max-file=3 \
  -e NET_SERVER_NAME=room.q2ded.yourname.openffa \
  -e 'HOSTNAME=My OpenFFA Server' \
  -e 'RCON_PASSWORD=' \
  -e RUN_ROOM_AGENT=1 \
  -e STATUS_EXTENDED=1 \
  -e MODE=ffa -e MAP=q2dm1 -e MAPLIST=openffa_v1 \
  -e MAXCLIENTS=12 -e TIMELIMIT=15 -e FRAGLIMIT=30 \
  ghcr.io/doszoner/q2ded-openffa:latest
```

Open the [Quake II lobby](https://dos.zone/mp/?lobby=q2), find your server and join.

## Recommended: Docker Compose

Use a separate directory for this server:

```bash
mkdir -p q2-openffa
cd q2-openffa
```

Save the following as `compose.yaml` in that directory. Run subsequent `docker compose` commands from the same directory. This is an alternative to the `docker run` example; choose one.

```yaml
services:
  q2-openffa:
    image: ghcr.io/doszoner/q2ded-openffa:latest
    container_name: q2-openffa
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
      NET_SERVER_NAME: room.q2ded.yourname.openffa
      HOSTNAME: My OpenFFA Server
      RCON_PASSWORD: ""
      RUN_ROOM_AGENT: "1"
      STATUS_EXTENDED: "1"
      MODE: ffa
      MAP: q2dm1
      MAPLIST: openffa_v1
      MAXCLIENTS: "12"
      TIMELIMIT: "15"
      FRAGLIMIT: "30"
```

Start:

```bash
docker compose up -d
```

## Mods and Game Modes

Choose an image for the mod and `MODE` for its game rules. Replace the image, `MODE`, `MAP` and `MAPLIST` in the example together.

All images below use the prefix `ghcr.io/doszoner/` and tag `:latest`.

| Image | MODE | MAP | MAPLIST |
| --- | --- | --- | --- |
| `q2ded-zigock` | `ffa` | `q2dm1` | `classic_ffa_v1` |
| `q2ded-zigock` | `zigmode` | `q2dm1` | `zigmode_v1` |
| `q2ded-zigock` | `ctf` | `q2ctf1` | `ctf_classic_v1` |
| `q2ded-opentdm` | `tdm` | `q2dm1` | `classic_tdm_v1` |
| `q2ded-opentdm` | `duel` | `q2dm1` | `duel_v1` |
| `q2ded-openffa` | `ffa` | `q2dm1` | `openffa_v1` |
| `q2ded-yamagictf` | `ctf` | `q2ctf1` | `ctf_classic_v1` |

Duel has two playing slots; extra connections can spectate. For multiple servers, use different `NET_SERVER_NAME` values and container names (and different service names if they share a Compose file).

## Network

The server uses WebRTC. Allow outbound HTTPS to `cloud.js-dos.com`, signaling to `net.js-dos.com:444`, and STUN/TURN traffic to endpoints supplied in `rtc.json`. Direct connections also depend on the host firewall and NAT; TURN provides a relay fallback.

Use host networking as shown; opening only UDP 27910 is not sufficient for browser connections.

## Logs and Status

```bash
docker ps -a --filter name=q2-openffa
docker logs --tail 100 q2-openffa
docker exec q2-openffa cat /data/status.json
```

If the server does not appear:

- **Container exits or keeps restarting:** check the log for invalid settings. Spaces or Cyrillic in `NET_SERVER_NAME` are rejected at startup.
- **Startup waits for `rtc.json`:** check the room-agent messages in the same log and outbound connectivity.
- **Server runs but is missing from the lobby:** check that `NET_SERVER_NAME` starts with `room.q2ded.`, is unique, and `RUN_ROOM_AGENT=1`. Check logs for publication or alias-registration errors. A local `status.json` alone does not prove that publication succeeded.

After correcting environment variables, recreate the container as described below; `docker restart` does not apply edited Compose settings.

Before inviting players, join through the lobby, enter the map and send a chat message with another player connected. A running container and a visible card are only the first checks.

## Remote Administration (RCON)

Set `RCON_PASSWORD` before starting the container. Once connected to your server, open the Quake II console and enter:

```text
rcon_password YOUR_GENERATED_PASSWORD
rcon status
```

Replace `YOUR_GENERATED_PASSWORD` with the server's password. `rcon status` lists connected clients. Use a password without spaces; the hexadecimal password generated above also avoids shell, YAML and console quoting problems. Keep it out of screenshots, shared configs and logs.

## Stop and Update

Stop either deployment:

```bash
docker stop q2-openffa
```

Back up custom maps, configs, saves and highscores before replacing the container: files in its writable layer are lost on recreation. Restored game files must be writable by UID/GID `65532:65532`. An empty host directory bind-mounted over `/data` hides the bundled game files.

Update a Compose deployment:

```bash
docker compose pull q2-openffa
docker compose up -d q2-openffa
```

For `docker run`, pull the image, remove the stopped container after backing up its data, and repeat Quick Start.

`latest` follows the current release. Use a version tag or image digest to pin a release. Recreate the container after changing environment variables.

## Environment Variables

Set with `-e NAME=value` in Docker or under `environment:` in Compose. Defaults below are image defaults, not the example's chosen values.

| Variable | Default | Description |
| --- | --- | --- |
| `NET_SERVER_NAME` | `room.q2ded.q2dm1.spb` | Unique server identifier. Keep `room.q2ded.` and change the suffix; see Quick Start. Do not use the shared default. |
| `HOSTNAME` | Container hostname | Display name; set explicitly. Does not need to be unique. |
| `RCON_PASSWORD` | Empty (disabled) | Administrator password for remote console commands; see [RCON](#remote-administration-rcon). |
| `MODE` | Mod-dependent | Values in the table above. OpenTDM: `tdm`; OpenFFA: `ffa`; Yamagi: `ctf`; Zigock: normally FFA. |
| `MAP` | `q2dm1`; Yamagi: `q2ctf1` | Initial map name, without `.bsp`. |
| `MAPLIST` | Mod-dependent | Rotation preset; see [map lists](#map-lists). |
| `MAXCLIENTS` | `20` | Maximum connections, including spectators: 2–256. |
| `TIMELIMIT` | `12` | Match duration in minutes. Use a positive value for OpenTDM; `0` means unlimited in the other mods. |
| `FRAGLIMIT` | `30` | Zigock/OpenFFA only; 0 disables. Zigmode counts points. |
| `CAPTURELIMIT` | `0` | CTF capture limit; `0` disables. Use only with the CTF settings above. |
| `DMFLAGS` | `17408` | Zigock only; decimal bitmask, including 0. See [flags](#flags). |
| `SKILL` | `9` | Zigock difficulty: 0–4. The default uses level 4. |
| `PORT` | `27910` | Leave unchanged; WebRTC does not use this as a listening port. |
| `TIMEOUT` | `90` | Client timeout in seconds. |
| `RUN_ROOM_AGENT` | Zigock: `1`; others: `0` | `1`: publish to DOS.Zone and obtain RTC settings. `0`: requires an existing non-empty `rtc.json`. |
| `STATUS_EXTENDED` | `0` | `1`: include detailed `q2` data in `status.json`; `0`: basic status only. Keep `1` as in the examples. |
| `VPS_DEDICATED_COUNTRY` | Unset | Server country code in lowercase, e.g. `ru`, `de`, `us`. |

Use `0` or `1` for boolean options.

<details>
<summary>Advanced environment variables</summary>

| Variable | Default | Description |
| --- | --- | --- |
| `NOSTDIN` | `1` | `1`: disable console input; `0`: enable. For attach/detach, use Docker `-it` or Compose `stdin_open: true` and `tty: true`. |
| `NET_PEER_SERVER` | `wss://net.js-dos.com:444` | Signaling URL. Use a compatible `wss://` endpoint; `ws://` is unencrypted. |
| `GAME` | Packaged mod | Leave unchanged. Zigock: `3zb2`; OpenTDM: `opentdm`; OpenFFA: `openffa`; Yamagi: `ctf`. |
| `VPS_DEDICATED_NAME` | Engine hostname | Override the status/lobby name, not the in-game name. |
| `VPS_DEDICATED_IMAGE` | Unset | Fallback image URL for unmapped maps; known maps use their own levelshots. |
| `VPS_DEDICATED_GAMETYPE` | Unset | Legacy category: `1` Duel, `2` FFA, `3` TDM, `4` CTF. Extended status sets this automatically; Zigmode omits it. |
| `Q2_RUNTIME_DIR` | `/data` | Runtime directory; must exist and be writable by UID 65532. |
| `BASEDIR` | `/data` | Resource root with `baseq2` and the mod directory. |
| `LD_LIBRARY_PATH` | `/app` | Library search path; normally leave unchanged. |

Keep RTC files and passwords out of shared logs.

</details>

## Links

- [DOS.Zone Quake II lobby](https://dos.zone/mp/?lobby=q2)
- [Docker images](https://github.com/doszoner?tab=packages)

## Support

- [DOS.Zone Technical Support](https://t.me/doszonemp/14247)
- [DOS.Zone Quake 2/3: Arena](https://t.me/doszonemp/14381)

When reporting a problem, include:

- The Docker image and tag (or digest), mod and game mode.
- Your server's `NET_SERVER_NAME`, what happens and how to reproduce it.
- The time of the problem and your time zone; browser and OS if it concerns connecting or playing.
- A relevant excerpt from the container log.

## Map Lists

`MAPLIST` accepts preset names, not paths. Defaults: Zigock `q2dmx`, OpenTDM TDM `classic_tdm_v1`, OpenTDM Duel `duel_v1`, OpenFFA `openffa_v1`, Yamagi `ctf_classic_v1`. Non-Zigock targets accept only their listed preset.

For Zigock, empty `MAPLIST` lets the game choose its mode profile's preset. Changing to CTF does not change `MAP` or `MAPLIST` automatically; use the CTF row above.

<details>
<summary>Zigock presets and maps</summary>

Sections in `3zb2/3zbmaps.lst`. Legacy/custom entries may require additional map files; use the versioned presets above for a standard setup.

| Preset | Maps |
| --- | --- |
| `base` | base1 base2 base3 |
| `q2dmx`, `classic_ffa`, `classic_ffa_v1`, `zigmode_v1` | q2dm1 q2dm2 q2dm3 q2dm4 q2dm5 q2dm6 q2dm7 q2dm8 |
| `community_ffa` | q2dm1 q2rdm2 ztn2dm3 q2rdm6 pro-q3dm6 q2ps4bb q2rdm13 q2rdm1 ztn2dm2 catodm1 q2rdm4 q2_q3dm17 ztn2dm4 ztn2dm5 ztn2dm1 q2ztn3dm1 q2duel1 q2rdm3 pro_q2t4 q2ps9bb q2dm2 q2rdm9 q2dm7 q2ps5bb q2rdm7 q2dm5 q2dm3 q2dm6 q2dm8 q2rdm11 q2dm4 q2rdm5 q2rdm10 |
| `rdm_ffa` | q2rdm1 q2rdm2 q2rdm3 q2rdm5 q2rdm6 q2rdm7 q2rdm9 q2rdm10 q2rdm11 q2rdm12 q2rdm13 |
| `ztn_ffa`, `ztn_ffa_v1` | ztn2dm1 ztn2dm2 ztn2dm3 ztn2dm4 ztn2dm5 |
| `ware` | ware1 ware2 |
| `small_ffa`, `ffa_small_v1` | q2dm1 pro-q3dm6 q2rdm2 q2ps4bb catodm1 ztn2dm2 q2dm2 q2rdm1 q2dm3 q2dm5 ztn2dm3 q2duel1 q2dm6 q2ps2bb q2rdm13 q2ztn3dm1 pro_q2t4 q2dm7 ztn2dm1 q2rdm10 q2duel5 |
| `large_ffa` | q2dm8 q2rdm3 q2rdm7 pro-q3dm6 leray23 q2rdm9 q2rdm11 ztn2dm5 q2rdm13 q2ps9bb q2dm4 q2rdm12 |
| `ctf_classic`, `ctf_classic_v1` | q2ctf1 q2ctf2 q2ctf3 q2ctf4 q2ctf5 |
| `duel`, `duel_v1` | q2dm1 q2dm2 q2dm3 ztn2dm2 ztn2dm3 q2rdm2 q2rdm5 q2duel5 q2duel1 |
| `community_ffa_v1` | q2dm1 q2dm2 q2dm3 q2dm4 q2dm5 q2dm6 q2dm7 q2dm8 catodm1 pro-q3dm6 q2campgrnds q2rdm1 q2rdm2 q2rdm3 q2rdm5 q2rdm6 q2rdm7 q2rdm9 q2rdm10 q2rdm11 q2rdm13 rcdm17 ztn2dm1 ztn2dm2 ztn2dm3 ztn2dm4 ztn2dm5 |
| `rdm_ffa_v1` | q2rdm1 q2rdm2 q2rdm3 q2rdm5 q2rdm6 q2rdm7 q2rdm9 q2rdm10 q2rdm11 q2rdm13 |
| `ffa_large_v1` | q2dm8 q2rdm3 q2rdm7 pro-q3dm6 leray23 q2rdm9 q2rdm11 ztn2dm5 q2rdm13 q2ps9bb q2dm4 |
| `rdm_tourney_v1` | q2rdm1 q2rdm2 q2rdm3 q2rdm6 q2rdm7 q2rdm9 q2rdm10 q2rdm11 q2rdm13 |

</details>

<details>
<summary>OpenTDM and Yamagi maps</summary>

| Mod / preset | Maps |
| --- | --- |
| OpenTDM `classic_tdm_v1` | q2dm1 q2dm2 q2dm3 q2dm4 q2dm5 q2dm6 q2dm7 q2dm8 |
| OpenTDM `duel_v1` | q2dm1 q2dm2 q2dm3 ztn2dm2 ztn2dm3 q2rdm2 q2rdm5 q2duel5 q2duel1 |
| Yamagi `ctf_classic_v1` | q2ctf1 q2ctf2 q2ctf3 q2ctf4 q2ctf5 |

</details>

<details>
<summary>OpenFFA maps</summary>

File: `openffa/mapcfg/openffa_v1.txt`. Columns: `map min_players max_players flags`. Selection uses player count and shuffling, not file order.

Flags: `0` normal, `1` exclude from automatic rotation, `2` exclude from voting, `3` both. Optional fifth field: selection weight (default 1), or `@` for an exclusive map.

```text
q2dm1 1 12 0
q2rdm2 2 10 0
ztn2dm3 2 6 0
q2rdm6 2 6 0
pro-q3dm6 2 12 0
q2ps4bb 2 6 0
q2rdm13 2 12 0
q2rdm1 2 6 0
ztn2dm2 2 6 0
catodm1 2 12 0
q2rdm4 2 6 0
q2_q3dm17 2 10 0
ztn2dm4 2 6 0
ztn2dm5 2 6 0
ztn2dm1 2 6 0
q2ztn3dm1 2 6 0
q2duel1 2 5 0
q2rdm3 2 6 0
pro_q2t4 2 8 0
q2ps9bb 4 10 0
q2dm2 2 6 0
q2rdm9 2 6 0
q2ps5bb 2 5 0
q2rdm7 2 6 0
q2dm5 2 8 0
q2dm3 2 6 0
q2dm8 5 16 0
q2rdm11 2 8 0
q2rdm5 2 8 0
q2rdm10 4 16 0
q2rdm12 4 16 0
leray23 4 16 0
```

</details>

## Flags

<details>
<summary>Zigock DMFLAGS</summary>

Add decimal values together. Default: `17408 = 1024 + 16384` (force respawn + quad drop). `0` clears the mask.

| Decimal bit | Constant | Meaning / qualification |
| --- | --- | --- |
| 1 | DF_NO_HEALTH | Remove health pickups |
| 2 | DF_NO_ITEMS | Remove powerup pickups |
| 4 | DF_WEAPONS_STAY | Weapons stay |
| 8 | DF_NO_FALLING | Disable falling damage |
| 16 | DF_INSTANT_ITEMS | Use powerups immediately on pickup |
| 32 | DF_SAME_LEVEL | Stay on the current level; overrides ordinary rotation |
| 64 | DF_SKINTEAMS | Skin teams; cleared by current mode initialization |
| 128 | DF_MODELTEAMS | Model teams; cleared by current mode initialization |
| 256 | DF_NO_FRIENDLY_FIRE | Suppress friendly damage where team logic applies |
| 512 | DF_SPAWN_FARTHEST | Prefer farthest spawn |
| 1024 | DF_FORCE_RESPAWN | Force respawn |
| 2048 | DF_NO_ARMOR | Remove armor pickups |
| 4096 | DF_ALLOW_EXIT | Allow exits where the game/map checks this bit |
| 8192 | DF_INFINITE_AMMO | Infinite ammo rules |
| 16384 | DF_QUAD_DROP | Drop remaining quad on death |
| 32768 | DF_FIXED_FOV | Fixed field of view |
| 65536 | DF_QUADFIRE_DROP | Drop remaining Quad Fire on death |
| 131072 | DF_NO_MINES | No effect in Zigock |
| 262144 | DF_NO_STACK_DOUBLE | No effect in Zigock |
| 524288 | DF_NO_NUKES | No effect in Zigock |
| 1048576 | DF_NO_SPHERES | No effect in Zigock |

</details>

<details>
<summary>OpenTDM and OpenFFA voting flags</summary>

Voting uses the console cvar `g_vote_mask`, not an environment variable. Defaults: OpenTDM `-1`, OpenFFA `511`; `0` disables ordinary voting. Add bits for the chosen mod; command/admin restrictions still apply.

For console access, set `NOSTDIN=0` and Docker `-it`, or both `stdin_open: true` and `tty: true` in Compose. Attach with `docker attach --sig-proxy=false q2-openffa`; detach with **Ctrl-P, Ctrl-Q**. Startup settings such as `g_vote_mask` are reapplied on every server start; console changes are not persistent.

### OpenTDM

| Decimal | Defined bit |
| --- | --- |
| 1 | `VOTE_TIMELIMIT` |
| 2 | `VOTE_MAP` |
| 4 | `VOTE_KICK` |
| 8 | `VOTE_WEAPONS` |
| 16 | `VOTE_POWERUPS` |
| 32 | `VOTE_GAMEMODE` |
| 128 | `VOTE_TELEMODE` |
| 256 | `VOTE_TIEMODE` |
| 512 | `VOTE_SWITCHMODE` |
| 1024 | `VOTE_OVERTIME` |
| 2048 | `VOTE_CONFIG` |
| 4096 | `VOTE_WEBCONFIG` |
| 8192 | `VOTE_CHAT` |
| 16384 | `VOTE_RESTART` |
| 32768 | `VOTE_BUGS` |
| 65536 | `VOTE_TDM_SPAWNMODE` |
| 131072 | `VOTE_1V1_SPAWNMODE` |
| 262144 | `VOTE_ABORT` |
| 524288 | `VOTE_SHUFFLE` |
| 1048576 | `VOTE_ARMOR_TIMER` |
| 2097152 | `VOTE_WEAPON_TIMER` |
| 4194304 | `VOTE_TIMEOUT_LIMIT` |
| 8388608 | `VOTE_TIMEOUT_CAPTAIN` |
| 16777216 | `VOTE_SWAPPLAYERS` |

### OpenFFA

| Decimal | Defined bit |
| --- | --- |
| 1 | `VOTE_TIMELIMIT` |
| 2 | `VOTE_FRAGLIMIT` |
| 4 | `VOTE_ITEMS` |
| 8 | `VOTE_KICK` |
| 16 | `VOTE_MUTE` |
| 32 | `VOTE_MAP` |
| 64 | `VOTE_WEAPONSTAY` |
| 128 | `VOTE_PROTECTION` |
| 256 | `VOTE_TELEMODE` |

</details>
