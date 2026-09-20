[English](https://github.com/caiiiycuk/awesome-doszone/wiki/Quake-III-Dedicated-Server-for-DOS.Zone) | Русский

## Запуск

Сохраните пример как `compose.yaml`. Замените `yourserver` уникальным именем: латинские буквы, цифры, `.`, `_` или `-`, без пробелов. **Префикс `room.q3ded.` оставьте.** Название сервера задайте в `HOSTNAME`.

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

Из папки с файлом:

```bash
docker compose up -d
```

Откройте [лобби](https://dos.zone/mp/?lobby=q3) и подключитесь к своему серверу.

<details>
<summary>Несколько серверов</summary>

Каждому серверу нужны свои `NET_SERVER_NAME`, `container_name`, тома и `PORT` (например, `27961` для второго сервера). В одном Compose-файле используйте разные имена сервисов; для отдельных файлов — разные имена проектов Compose.

</details>

<details>
<summary>Альтернатива: docker run (Bash)</summary>

Здесь тоже замените `yourserver`.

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

## Режимы игры

Чтобы сменить режим, возьмите `MODE`, `MAP` и `MAXCLIENTS` из одной строки таблицы и измените `compose.yaml`.

| Режим          | MODE   | Пример MAP   | Пример MAXCLIENTS |
|----------------|--------|--------------|-------------------|
| Каждый за себя | `ffa`  | `q3dm17`     | `6`               |
| Дуэль          | `duel` | `q3tourney3` | `2`               |
| Командный бой  | `tdm`  | `q3dm6`      | `6`               |
| Захват флага   | `ctf`  | `q3ctf1`     | `6`               |

Для CTF также задайте `FRAGLIMIT: "0"` и `CAPTURELIMIT: "8"`. Боты отключены.

[Все настройки](#переменные-окружения) · [Карты](#карты)

## Остановка и обновление

Остановка:

```bash
docker stop -t 20 q3ded-ffa
```

Для обновления выберите тег на [странице образа](https://github.com/users/doszoner/packages/container/package/q3ded) и замените `image:` в `compose.yaml`. Для каждой резервной копии выбирайте новую папку:

```bash
docker stop -t 20 q3ded-ffa
docker cp q3ded-ffa:/data/home ./q3ded-home-backup
docker compose pull
docker compose up -d
```

Том `home` сохраняет конфиги и журналы. Команда `docker compose down -v` удаляет тома.

После изменения `compose.yaml` выполните `docker compose up -d`, чтобы применить настройки.

Если запускали через `docker run`, остановите сервер и сделайте копию теми же командами, скачайте выбранный образ, удалите остановленный контейнер командой `docker rm q3ded-ffa` и повторите запуск с новым тегом и прежними томами.

## Если сервер не появился в лобби

```bash
docker ps -a --filter name=q3ded-ffa
docker logs --tail 100 q3ded-ffa
docker exec q3ded-ffa cat /data/run/status.json
```

Посмотрите ошибки в журнале. Убедитесь, что `NET_SERVER_NAME` начинается с `room.q3ded.`, не занят другим сервером и не оканчивается на `p` — признак приватной комнаты. Оставьте `RUN_ROOM_AGENT=1`.

## Поддержка

- [DOS.Zone Техническая поддержка](https://t.me/doszonemp/14247)
- [DOS.Zone Quake 2/3: Arena](https://t.me/doszonemp/14381)

Укажите образ и тег, `MODE`, `MAP`, `NET_SERVER_NAME` и описание проблемы. Приложите фрагмент журнала без паролей и токенов. Если не удаётся подключиться, добавьте браузер и ОС. Не публикуйте `rtc.json`.

## Переменные окружения

Задавайте значения в разделе `environment:` файла Compose или через `-e NAME=value` в `docker run`.

<details>
<summary>Переменные окружения и значения по умолчанию</summary>

| Переменная        | По умолчанию            | Описание                                                                           |
|-------------------|-------------------------|------------------------------------------------------------------------------------|
| `NET_SERVER_NAME` | Обязательно             | Уникальный идентификатор сервера, до 117 символов. Префикс `room.q3ded.` оставьте. |
| `HOSTNAME`        | `NET_SERVER_NAME`       | Название сервера для игроков.                                                      |
| `MODE`            | `ffa`                   | `ffa`, `duel`, `tdm`, `ctf`.                                                       |
| `MAP`             | `q3dm17`; CTF: `q3ctf1` | Имя карты из образа, без расширения. Регистр важен.                                |
| `MAXCLIENTS`      | `8`; дуэль: `2`         | Максимум подключений, включая наблюдателей: 2–26.                                  |
| `TIMELIMIT`       | `15`                    | Минуты с начала раунда, даже на пустом сервере. `0` снимает ограничение.           |
| `FRAGLIMIT`       | `30`                    | Фраги для завершения матча. `0` снимает ограничение.                               |
| `CAPTURELIMIT`    | `8`                     | Лимит захватов флага в CTF. `0` снимает ограничение.                               |
| `PORT`            | `27960`                 | Отдельный свободный порт для каждого сервера на одной машине.                      |
| `RUN_ROOM_AGENT`  | `1`                     | Оставьте `1` для публикации сервера в DOS.Zone и получения настроек подключения.   |

Числовые параметры задаются целыми числами.

</details>

## Карты

Укажите в `MAP` имя из таблицы с учётом регистра. Для CTF нужна карта CTF.

Для смены карты измените `MAP` и выполните `docker compose up -d`; игрокам понадобится подключиться заново. Автоматической ротации карт и голосований нет.

<details>
<summary>Все 34 карты из образа</summary>

| Группа               | Карты                                                                                                                                                                                                                                                                                                                    |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Остальные карты (26) | `aim_map`, `crossfire`, `estatica`, `hub3aeroq3`, `lsdm1`, `lun3dm4`, `lun3dm5`, `morpheusx`, `oxodm1`, `oxodm6`, `pom_bots`, `pro-q3tourney7`, `q3_q2dm1`, `q3dm1`, `q3dm6`, `q3dm7`, `q3dm13`, `q3dm17`, `q3pong2`, `q3tourney2`, `q3tourney3`, `q3tourney6`, `reqapartament`, `rustgrad`, `ts_q3dm13`, `ztn3tourney1` |
| Карты CTF (8)        | `13vast`, `Facer2d`, `q3ctf1`, `q3ctf2`, `q3ctf3`, `q3ctf4`, `simple-ctf1`, `simpsons_q3`                                                                                                                                                                                                                                |

Для FFA, дуэли и TDM подходят карты из обеих строк.

</details>
