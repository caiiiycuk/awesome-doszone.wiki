English | [Русский](https://github.com/caiiiycuk/awesome-doszone/wiki/%D0%92%D1%8B%D0%B4%D0%B5%D0%BB%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80-Quake-II-%D0%B4%D0%BB%D1%8F-DOS.Zone)

## Start

Save this example as `compose.yaml`. Replace `yourname` with a unique name using Latin letters, digits, `.`, `_` or `-`, without spaces. **Keep the `room.q2ded.` prefix.** Set the displayed name in `HOSTNAME`.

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
      NET_UDP: "1"
      NET_UDP_BIND: "0.0.0.0"
      PORT: "27910"
      MODE: ffa
      MAP: q2dm1
      MAPLIST: openffa_v1
      MAXCLIENTS: "12"
      TIMELIMIT: "15"
      FRAGLIMIT: "30"
```

From the folder containing the file:

```bash
docker compose up -d
```

Browser: open the [lobby](https://dos.zone/mp/?lobby=q2) and join your server.

Quake II client: enter `connect SERVER_PUBLIC_IP:27910` in the console, replacing `SERVER_PUBLIC_IP` with the server's public IPv4 address. Port `27910/UDP` must be reachable from the internet.

<details>
<summary>Multiple servers</summary>

Give each server a separate `NET_SERVER_NAME`, `container_name` and `PORT`. If they share one `compose.yaml`, use different service names instead of `q2-openffa`.

</details>

<details>
<summary>Alternative: docker run (Bash)</summary>

Replace `yourname` here too.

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
  -e NET_UDP=1 -e NET_UDP_BIND=0.0.0.0 -e PORT=27910 \
  -e MODE=ffa -e MAP=q2dm1 -e MAPLIST=openffa_v1 \
  -e MAXCLIENTS=12 -e TIMELIMIT=15 -e FRAGLIMIT=30 \
  ghcr.io/doszoner/q2ded-openffa:latest
```

</details>

## Mods and Game Modes

To change the mod or game mode, take the image, `MODE`, `MAP` and `MAPLIST` from one row below. Add `ghcr.io/doszoner/` before the image name and `:latest` after it.

| Image | MODE | MAP | MAPLIST |
| --- | --- | --- | --- |
| `q2ded-zigock` | `ffa` | `q2dm1` | `classic_ffa_v1` |
| `q2ded-zigock` | `zigmode` | `q2dm1` | `zigmode_v1` |
| `q2ded-zigock` | `ctf` | `q2ctf1` | `ctf_classic_v1` |
| `q2ded-opentdm` | `tdm` | `q2dm1` | `classic_tdm_v1` |
| `q2ded-opentdm` | `duel` | `q2dm1` | `duel_v1` |
| `q2ded-openffa` | `ffa` | `q2dm1` | `openffa_v1` |
| `q2ded-yamagictf` | `ctf` | `q2ctf1` | `ctf_classic_v1` |

Duel has two players; others can spectate.

[All settings](#environment-variables) · [Map lists](#map-lists) · [DMFLAGS and voting masks](#flags)

## Remote Administration (RCON)

Set a long random password using Latin letters and digits in `RCON_PASSWORD`. For Compose, apply it with `docker compose up -d`; for `docker run`, recreate the container with the new password. Connect and enter in the game console, replacing `YOUR_PASSWORD` with your password:

```text
rcon_password YOUR_PASSWORD
rcon status
```

## Stop and Update

Stop:

```bash
docker stop q2-openffa
```

Update through Compose with a backup of the old data. Use a new backup folder each time:

```bash
docker stop q2-openffa
docker cp q2-openffa:/data ./q2-openffa-backup
docker compose pull q2-openffa
docker compose up -d q2-openffa
```

The backup contains your configs, maps and highscores. Restore only your own changed files from it; the new container has the updated game files.

After editing `compose.yaml`, run `docker compose up -d` to apply the settings. For `docker run`, stop and back up the container as above, pull the new image, remove the old container and repeat the launch command.

## If the Server Does Not Appear in the Lobby

```bash
docker ps -a --filter name=q2-openffa
docker logs --tail 100 q2-openffa
docker exec q2-openffa cat /data/status.json
```

Check the log for errors. Make sure `NET_SERVER_NAME` starts with `room.q2ded.`, is not used by another server, and `RUN_ROOM_AGENT` is `1`.

## Support

- [DOS.Zone Technical Support](https://t.me/doszonemp/14247)
- [DOS.Zone Quake 2/3: Arena](https://t.me/doszonemp/14381)

Include the image and tag, mod and mode, `NET_SERVER_NAME`, problem description and the time it occurred. Attach a log excerpt with passwords and tokens removed. For connection problems, add the browser and OS. Do not share `rtc.json`.

## Environment Variables

Set values under `environment:` in the Compose file or with `-e NAME=value` in `docker run`.

<details>
<summary>Environment variables and defaults</summary>

| Variable | Default | Description |
| --- | --- | --- |
| `NET_SERVER_NAME` | `room.q2ded.q2dm1.spb` | Unique server identifier, at most 117 characters. Keep `room.q2ded.` and replace the rest with your own name. |
| `HOSTNAME` | Container hostname | Server name shown to players. |
| `RCON_PASSWORD` | Empty | Administrator password for remote console commands; see [RCON](#remote-administration-rcon). |
| `MODE` | Mod-dependent | Values in the table above. OpenTDM: `tdm`; OpenFFA: `ffa`; Yamagi: `ctf`; Zigock: FFA. |
| `MAP` | `q2dm1`; Yamagi: `q2ctf1` | Initial map name, without `.bsp`. |
| `MAPLIST` | Mod-dependent | Map rotation preset; see [map lists](#map-lists). |
| `MAXCLIENTS` | `20` | Maximum connections, including spectators: 2–256. |
| `TIMELIMIT` | `12` | Match duration in minutes. Use a positive value for OpenTDM; `0` means unlimited in the other mods. |
| `FRAGLIMIT` | `30` | Frags needed to end the match; points in Zigmode. Zigock/OpenFFA only; `0` disables the limit. |
| `CAPTURELIMIT` | `0` | CTF capture limit; `0` disables. Use only with the CTF settings above. |
| `DMFLAGS` | `17408` | Zigock only; decimal bitmask, including 0. See [flags](#flags). |
| `SKILL` | `9` | Zigock bot difficulty: 0–4. The default `9` uses level 4. |
| `NET_UDP` | `0` | `1`: enable direct native UDP connections alongside WebRTC. |
| `NET_UDP_BIND` | `127.0.0.1` | Local IPv4 bind address; `0.0.0.0` listens on all IPv4 interfaces. Used when `NET_UDP=1`. |
| `PORT` | `27910` | Native UDP port when `NET_UDP=1` (1–65535); not the WebRTC connection port. |
| `TIMEOUT` | `90` | Seconds without a client response before disconnecting it. |
| `RUN_ROOM_AGENT` | Zigock: `1`; others: `0` | `1`: publish the server in DOS.Zone and obtain connection settings. `0`: use an existing non-empty `rtc.json`. |
| `STATUS_EXTENDED` | `0` | `1`: include detailed `q2` data in `status.json`; `0`: basic status only. |
| `VPS_DEDICATED_COUNTRY` | Unset | Server country code in lowercase, e.g. `ru`, `de`, `us`. |

Numeric launch parameters take whole numbers.

</details>

<details>
<summary>Advanced environment variables</summary>

| Variable | Default | Description |
| --- | --- | --- |
| `NOSTDIN` | `1` | `1`: disable console input; `0`: enable it. For `docker attach`, add `-it` to `docker run`, or `stdin_open: true` and `tty: true` in Compose. |
| `NET_PEER_SERVER` | `wss://net.js-dos.com:444` | WebRTC signaling server URL. |
| `GAME` | Packaged mod | Leave unchanged. Zigock: `3zb2`; OpenTDM: `opentdm`; OpenFFA: `openffa`; Yamagi: `ctf`. |
| `VPS_DEDICATED_NAME` | Engine hostname | Override the status/lobby name, not the in-game name. |
| `VPS_DEDICATED_IMAGE` | Unset | Image URL for maps without a built-in thumbnail. |
| `VPS_DEDICATED_GAMETYPE` | Unset | Legacy category: `1` Duel, `2` FFA, `3` TDM, `4` CTF. Extended status sets this automatically; Zigmode omits it. |
| `Q2_RUNTIME_DIR` | `/data` | Runtime directory; must exist and be writable by the user with UID 65532. |
| `BASEDIR` | `/data` | Resource root with `baseq2` and the mod directory. |
| `LD_LIBRARY_PATH` | `/app` | Library search path; normally leave unchanged. |

</details>

## Map Lists

`MAPLIST` selects a preset by name. Defaults: Zigock `q2dmx`, OpenTDM TDM `classic_tdm_v1`, OpenTDM Duel `duel_v1`, OpenFFA `openffa_v1`, Yamagi `ctf_classic_v1`. All mods except Zigock accept only the presets listed for them.

For Zigock, empty `MAPLIST` lets the game choose its mode profile's preset. Changing to CTF does not change `MAP` or `MAPLIST` automatically; use the CTF row above.

<details>
<summary>Zigock presets and maps</summary>

Presets from `3zb2/3zbmaps.lst`. Start with a preset from the game-mode table. Older and custom presets may need additional map files.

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

File: `openffa/mapcfg/openffa_v1.txt`. Columns: `map min_players max_players flags` — map, minimum and maximum players, flags. The map order is shuffled; selection accounts for player count.

Flags: `0` normal, `1` exclude from automatic rotation, `2` exclude from voting, `3` both. Optional fifth field: probability of inclusion in the queue from `0` to `1` (default `1`). `@` marks a fallback map: it is skipped if the last map added to the queue has an explicit number in its fifth field.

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

Add the values of the flags you want and set `DMFLAGS` to the total. Default: `17408 = 1024 + 16384` (force respawn + quad drop). `0` clears the mask.

| Value | Constant | Effect |
| --- | --- | --- |
| 1 | DF_NO_HEALTH | Remove health pickups |
| 2 | DF_NO_ITEMS | Remove powerup pickups |
| 4 | DF_WEAPONS_STAY | Weapons stay |
| 8 | DF_NO_FALLING | Disable falling damage |
| 16 | DF_INSTANT_ITEMS | Use powerups immediately on pickup |
| 32 | DF_SAME_LEVEL | Stay on the current level; overrides ordinary rotation |
| 64 | DF_SKINTEAMS | Skin teams; the flag is cleared when a mode starts |
| 128 | DF_MODELTEAMS | Model teams; the flag is cleared when a mode starts |
| 256 | DF_NO_FRIENDLY_FIRE | Prevent friendly damage in skin/model teams, which current modes disable. CTF prevents friendly damage independently of this flag |
| 512 | DF_SPAWN_FARTHEST | Prefer farthest spawn |
| 1024 | DF_FORCE_RESPAWN | Force respawn |
| 2048 | DF_NO_ARMOR | Remove armor pickups |
| 4096 | DF_ALLOW_EXIT | Allow map exits to change the level |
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

Add the values for the votes you want and set `g_vote_mask` through [RCON](#remote-administration-rcon). For example, map and time-limit votes: `rcon g_vote_mask 3` for OpenTDM, `rcon g_vote_mask 33` for OpenFFA. The change lasts until the server restarts.

Defaults: OpenTDM `-1`, OpenFFA `511`. `0` disables voting for ordinary players.

To enter commands through the container console, set `NOSTDIN=0` and add `-it` to `docker run`, or `stdin_open: true` and `tty: true` in Compose. Attach with `docker attach --sig-proxy=false q2-openffa`. To detach and leave the server running, press Ctrl-P, then Ctrl-Q.

### OpenTDM

| Value | Flag | What the vote changes |
| --- | --- | --- |
| 1 | `VOTE_TIMELIMIT` | Match time limit |
| 2 | `VOTE_MAP` | Change map |
| 4 | `VOTE_KICK` | Kick a player |
| 8 | `VOTE_WEAPONS` | Allowed weapons |
| 16 | `VOTE_POWERUPS` | Allowed powerups |
| 32 | `VOTE_GAMEMODE` | Game mode |
| 128 | `VOTE_TELEMODE` | Teleport exit freeze or retained velocity |
| 256 | `VOTE_TIEMODE` | At equal scores: draw, overtime or sudden death |
| 512 | `VOTE_SWITCHMODE` | Weapon switching speed |
| 1024 | `VOTE_OVERTIME` | Overtime duration |
| 2048 | `VOTE_CONFIG` | Local config from `opentdm/configs`; requires `g_allow_vote_config=1` |
| 4096 | `VOTE_WEBCONFIG` | Load settings from a URL; unavailable in this build |
| 8192 | `VOTE_CHAT` | Public chat or spectators-only chat during a match |
| 16384 | `VOTE_RESTART` | Restart the match |
| 32768 | `VOTE_BUGS` | Compatibility with original Quake II bugs |
| 65536 | `VOTE_TDM_SPAWNMODE` | TDM spawn selection; no standalone vote command |
| 131072 | `VOTE_1V1_SPAWNMODE` | Duel spawn selection; no standalone vote command |
| 262144 | `VOTE_ABORT` | Abort the match |
| 524288 | `VOTE_SHUFFLE` | Shuffle teams |
| 1048576 | `VOTE_ARMOR_TIMER` | Enable armor timer |
| 2097152 | `VOTE_WEAPON_TIMER` | Enable weapon timer |
| 4194304 | `VOTE_TIMEOUT_LIMIT` | Timeouts per player |
| 8388608 | `VOTE_TIMEOUT_CAPTAIN` | Who can pause the match: all players or captains only |
| 16777216 | `VOTE_SWAPPLAYERS` | Swap two players between teams |

### OpenFFA

| Value | Flag | What the vote changes |
| --- | --- | --- |
| 1 | `VOTE_TIMELIMIT` | Time limit |
| 2 | `VOTE_FRAGLIMIT` | Frag limit |
| 4 | `VOTE_ITEMS` | Banned items |
| 8 | `VOTE_KICK` | Kick a player |
| 16 | `VOTE_MUTE` | Mute a player |
| 32 | `VOTE_MAP` | Change map |
| 64 | `VOTE_WEAPONSTAY` | Weapons stay after pickup |
| 128 | `VOTE_PROTECTION` | Spawn protection |
| 256 | `VOTE_TELEMODE` | Teleport exit freeze |

</details>
