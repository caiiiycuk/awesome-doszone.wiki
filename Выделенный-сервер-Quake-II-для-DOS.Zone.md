[English](https://github.com/caiiiycuk/awesome-doszone/wiki/Quake-II-Dedicated-Server-for-DOS.Zone) | Русский

## Запуск

Сохраните этот пример как `compose.yaml`. Замените `yourname` уникальным именем: латинские буквы, цифры, `.`, `_` или `-`, без пробелов. **Префикс `room.q2ded.` оставьте.** Название для игроков задайте в `HOSTNAME`.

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

Из папки с файлом:

```bash
docker compose up -d
```

Браузер: откройте [лобби](https://dos.zone/mp/?lobby=q2) и подключитесь к своему серверу.

Клиент Quake II: введите в консоли `connect SERVER_PUBLIC_IP:27910`, заменив `SERVER_PUBLIC_IP` публичным IPv4-адресом сервера. Порт `27910/UDP` должен быть доступен извне.

<details>
<summary>Несколько серверов</summary>

Для каждого сервера задайте отдельный `NET_SERVER_NAME`, `container_name` и `PORT`. Если описываете их в одном `compose.yaml`, используйте разные имена сервисов вместо `q2-openffa`.

</details>

<details>
<summary>Альтернатива: docker run (Bash)</summary>

Здесь тоже замените `yourname`.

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

## Моды и режимы игры

Чтобы сменить мод или режим, возьмите образ, `MODE`, `MAP` и `MAPLIST` из одной строки таблицы. Перед именем образа добавьте `ghcr.io/doszoner/`, после — `:latest`.

| Образ | MODE | MAP | MAPLIST |
| --- | --- | --- | --- |
| `q2ded-zigock` | `ffa` | `q2dm1` | `classic_ffa_v1` |
| `q2ded-zigock` | `zigmode` | `q2dm1` | `zigmode_v1` |
| `q2ded-zigock` | `ctf` | `q2ctf1` | `ctf_classic_v1` |
| `q2ded-opentdm` | `tdm` | `q2dm1` | `classic_tdm_v1` |
| `q2ded-opentdm` | `duel` | `q2dm1` | `duel_v1` |
| `q2ded-openffa` | `ffa` | `q2dm1` | `openffa_v1` |
| `q2ded-yamagictf` | `ctf` | `q2ctf1` | `ctf_classic_v1` |

В дуэли играют двое, остальные могут наблюдать.

[Все настройки](#переменные-окружения) · [Списки карт](#списки-карт) · [DMFLAGS и маски голосования](#флаги)

## Удалённое управление (RCON)

В `RCON_PASSWORD` задайте длинный случайный пароль из латинских букв и цифр. В Compose примените его командой `docker compose up -d`; для `docker run` пересоздайте контейнер с новым паролем. Подключитесь и введите в игровой консоли, подставив свой пароль вместо `YOUR_PASSWORD`:

```text
rcon_password YOUR_PASSWORD
rcon status
```

## Остановка и обновление

Остановка:

```bash
docker stop q2-openffa
```

Обновление через Compose с созданием резервной копии данных. Для каждой копии выбирайте новую папку:

```bash
docker stop q2-openffa
docker cp q2-openffa:/data ./q2-openffa-backup
docker compose pull q2-openffa
docker compose up -d q2-openffa
```

В копии останутся ваши конфиги, карты и рекорды. Возвращайте из неё только собственные изменённые файлы: новый контейнер содержит обновлённые файлы игры.

После изменения `compose.yaml` выполните `docker compose up -d`, чтобы применить настройки. Для `docker run` остановите контейнер и сделайте копию, как выше, скачайте новый образ, удалите старый контейнер и повторите команду запуска.

## Если сервер не появился в лобби

```bash
docker ps -a --filter name=q2-openffa
docker logs --tail 100 q2-openffa
docker exec q2-openffa cat /data/status.json
```

Посмотрите ошибки в журнале. Проверьте, что `NET_SERVER_NAME` начинается с `room.q2ded.`, не занят другим сервером и `RUN_ROOM_AGENT` равен `1`.

## Поддержка

- [DOS.Zone Техническая поддержка](https://t.me/doszonemp/14247)
- [DOS.Zone Quake 2/3: Arena](https://t.me/doszonemp/14381)

Укажите образ и тег, мод и режим, `NET_SERVER_NAME`, описание проблемы и время её возникновения. Приложите фрагмент журнала без паролей и токенов. Если не удаётся подключиться, укажите браузер и ОС. Не публикуйте `rtc.json`.

## Переменные окружения

Задавайте значения в разделе `environment:` файла Compose или через `-e NAME=value` в команде `docker run`.

<details>
<summary>Переменные окружения и значения по умолчанию</summary>

| Переменная | По умолчанию | Описание |
| --- | --- | --- |
| `NET_SERVER_NAME` | `room.q2ded.q2dm1.spb` | Уникальный идентификатор сервера, не более 117 символов. Оставьте префикс `room.q2ded.`, остальную часть замените своей. |
| `HOSTNAME` | Имя хоста контейнера | Название сервера для игроков. |
| `RCON_PASSWORD` | Пусто | Пароль администратора для удалённых консольных команд; см. [RCON](#удалённое-управление-rcon). |
| `MODE` | Зависит от мода | Значения приведены в таблице выше. OpenTDM: `tdm`; OpenFFA: `ffa`; Yamagi: `ctf`; Zigock: FFA. |
| `MAP` | `q2dm1`; Yamagi: `q2ctf1` | Начальная карта без расширения `.bsp`. |
| `MAPLIST` | Зависит от мода | Список карт для автоматической смены; см. [списки карт](#списки-карт). |
| `MAXCLIENTS` | `20` | Максимальное число подключений, включая наблюдателей: 2–256. |
| `TIMELIMIT` | `12` | Длительность матча в минутах. Для OpenTDM задавайте положительное значение; в остальных модах `0` снимает ограничение. |
| `FRAGLIMIT` | `30` | Число фрагов для завершения матча; в Zigmode — очков. Только Zigock/OpenFFA; `0` снимает ограничение. |
| `CAPTURELIMIT` | `0` | Лимит захватов флага в CTF; `0` снимает ограничение. Используйте только с настройками CTF из таблицы выше. |
| `DMFLAGS` | `17408` | Только Zigock; десятичная битовая маска, включая 0. См. [флаги](#флаги). |
| `SKILL` | `9` | Сложность ботов Zigock: 0–4. Значение по умолчанию `9` соответствует уровню 4. |
| `NET_UDP` | `0` | `1`: включить прямые UDP-подключения из установленного клиента наряду с WebRTC. |
| `NET_UDP_BIND` | `127.0.0.1` | Локальный IPv4-адрес для приёма подключений; `0.0.0.0` — все IPv4-интерфейсы. Используется при `NET_UDP=1`. |
| `PORT` | `27910` | UDP-порт для установленного клиента при `NET_UDP=1` (1–65535); не порт подключения WebRTC. |
| `TIMEOUT` | `90` | Сколько секунд сервер ждёт ответа клиента перед отключением. |
| `RUN_ROOM_AGENT` | Zigock: `1`; остальные: `0` | `1`: показывать сервер в DOS.Zone и получать параметры подключения. `0`: использовать существующий непустой `rtc.json`. |
| `STATUS_EXTENDED` | `0` | `1`: подробные данные `q2` в `status.json`; `0`: только базовые данные. |
| `VPS_DEDICATED_COUNTRY` | Не задано | Код страны сервера строчными буквами, например `ru`, `de`, `us`. |

Числовые параметры запуска задаются целыми числами.

</details>

<details>
<summary>Дополнительные переменные окружения</summary>

| Переменная | По умолчанию | Описание |
| --- | --- | --- |
| `NOSTDIN` | `1` | `1`: отключить ввод команд в консоли; `0`: включить. Для `docker attach` добавьте `-it` в `docker run` или `stdin_open: true` и `tty: true` в Compose. |
| `NET_PEER_SERVER` | `wss://net.js-dos.com:444` | Адрес сервера согласования WebRTC-соединений. |
| `GAME` | Мод из образа | Оставьте без изменений. Zigock: `3zb2`; OpenTDM: `opentdm`; OpenFFA: `openffa`; Yamagi: `ctf`. |
| `VPS_DEDICATED_NAME` | Название сервера в движке | Заменяет название в статусе и лобби, но не в игре. |
| `VPS_DEDICATED_IMAGE` | Не задано | Ссылка на изображение для карт без встроенной миниатюры. |
| `VPS_DEDICATED_GAMETYPE` | Не задано | Категория для прежнего формата статуса: `1` Duel, `2` FFA, `3` TDM, `4` CTF. Расширенный статус определяет её автоматически; для Zigmode она не указывается. |
| `Q2_RUNTIME_DIR` | `/data` | Рабочий каталог; должен существовать и быть доступен для записи пользователю с UID 65532. |
| `BASEDIR` | `/data` | Корневой каталог ресурсов с `baseq2` и каталогом мода. |
| `LD_LIBRARY_PATH` | `/app` | Путь поиска библиотек; обычно менять не нужно. |

</details>

## Списки карт

`MAPLIST` выбирает список карт по имени. По умолчанию: Zigock `q2dmx`, OpenTDM TDM `classic_tdm_v1`, OpenTDM Duel `duel_v1`, OpenFFA `openffa_v1`, Yamagi `ctf_classic_v1`. Все моды, кроме Zigock, принимают только перечисленные для них списки.

В Zigock пустое значение `MAPLIST` позволяет игре выбрать список из профиля режима. Переход на CTF не меняет `MAP` и `MAPLIST` автоматически; используйте строку CTF из таблицы выше.

<details>
<summary>Списки и карты Zigock</summary>

Списки из `3zb2/3zbmaps.lst`. Для первого запуска выберите список из таблицы режимов. Старые и пользовательские списки могут потребовать дополнительных файлов карт.

| Список | Карты |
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
<summary>Карты OpenTDM и Yamagi</summary>

| Мод / список | Карты |
| --- | --- |
| OpenTDM `classic_tdm_v1` | q2dm1 q2dm2 q2dm3 q2dm4 q2dm5 q2dm6 q2dm7 q2dm8 |
| OpenTDM `duel_v1` | q2dm1 q2dm2 q2dm3 ztn2dm2 ztn2dm3 q2rdm2 q2rdm5 q2duel5 q2duel1 |
| Yamagi `ctf_classic_v1` | q2ctf1 q2ctf2 q2ctf3 q2ctf4 q2ctf5 |

</details>

<details>
<summary>Карты OpenFFA</summary>

Файл: `openffa/mapcfg/openffa_v1.txt`. Столбцы: `map min_players max_players flags` — карта, минимум и максимум игроков, флаги. Порядок карт перемешивается; выбор учитывает число игроков.

Флаги: `0` — без ограничений, `1` — исключить из автоматической ротации, `2` — исключить из голосования, `3` — оба ограничения. Необязательное пятое поле — вероятность включения карты в очередь от `0` до `1` (по умолчанию `1`). `@` задаёт резервную карту: она пропускается, если у последней карты, добавленной в очередь, явно указано число в пятом поле.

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

## Флаги

<details>
<summary>DMFLAGS в Zigock</summary>

Сложите значения нужных флагов и укажите сумму в `DMFLAGS`. По умолчанию: `17408 = 1024 + 16384` — принудительное возрождение и выпадение Quad. Значение `0` обнуляет маску.

| Значение | Константа | Действие |
| --- | --- | --- |
| 1 | DF_NO_HEALTH | Убрать предметы восстановления здоровья |
| 2 | DF_NO_ITEMS | Убрать усиления |
| 4 | DF_WEAPONS_STAY | Оружие остаётся после подбора |
| 8 | DF_NO_FALLING | Отключить урон от падения |
| 16 | DF_INSTANT_ITEMS | Применять усиления сразу при подборе |
| 32 | DF_SAME_LEVEL | Оставаться на текущей карте вместо обычной ротации |
| 64 | DF_SKINTEAMS | Команды по скинам; флаг сбрасывается при запуске режима |
| 128 | DF_MODELTEAMS | Команды по моделям; флаг сбрасывается при запуске режима |
| 256 | DF_NO_FRIENDLY_FIRE | Отключить урон союзникам в командах по скинам или моделям; текущие режимы такие команды отключают. В CTF урон союзникам отключён независимо от этого флага |
| 512 | DF_SPAWN_FARTHEST | Предпочитать самую дальнюю точку возрождения |
| 1024 | DF_FORCE_RESPAWN | Принудительное возрождение |
| 2048 | DF_NO_ARMOR | Убрать броню |
| 4096 | DF_ALLOW_EXIT | Разрешить переход на следующую карту через выход |
| 8192 | DF_INFINITE_AMMO | Бесконечные боеприпасы |
| 16384 | DF_QUAD_DROP | При смерти выбрасывать Quad с оставшимся временем |
| 32768 | DF_FIXED_FOV | Фиксированный угол обзора |
| 65536 | DF_QUADFIRE_DROP | При смерти выбрасывать Quad Fire с оставшимся временем |
| 131072 | DF_NO_MINES | Не действует в Zigock |
| 262144 | DF_NO_STACK_DOUBLE | Не действует в Zigock |
| 524288 | DF_NO_NUKES | Не действует в Zigock |
| 1048576 | DF_NO_SPHERES | Не действует в Zigock |

</details>

<details>
<summary>Флаги голосования OpenTDM и OpenFFA</summary>

Сложите значения нужных голосований и задайте сумму в `g_vote_mask` через [RCON](#удалённое-управление-rcon). Например, карта и лимит времени: `rcon g_vote_mask 3` для OpenTDM, `rcon g_vote_mask 33` для OpenFFA. Изменение действует до перезапуска сервера.

По умолчанию: OpenTDM `-1`, OpenFFA `511`. `0` отключает голосования обычных игроков.

Для ввода команд через консоль контейнера задайте `NOSTDIN=0` и добавьте `-it` в `docker run` либо `stdin_open: true` и `tty: true` в Compose. Подключение: `docker attach --sig-proxy=false q2-openffa`. Чтобы выйти, оставив сервер работать, нажмите Ctrl-P, затем Ctrl-Q.

### OpenTDM

| Значение | Флаг | Что меняет голосование |
| --- | --- | --- |
| 1 | `VOTE_TIMELIMIT` | Лимит времени матча |
| 2 | `VOTE_MAP` | Смена карты |
| 4 | `VOTE_KICK` | Исключение игрока с сервера |
| 8 | `VOTE_WEAPONS` | Набор разрешённого оружия |
| 16 | `VOTE_POWERUPS` | Набор разрешённых усилений |
| 32 | `VOTE_GAMEMODE` | Режим игры |
| 128 | `VOTE_TELEMODE` | Задержка или сохранение скорости после телепорта |
| 256 | `VOTE_TIEMODE` | При равном счёте: завершить матч вничью, добавить время или играть до первого преимущества в счёте |
| 512 | `VOTE_SWITCHMODE` | Скорость переключения оружия |
| 1024 | `VOTE_OVERTIME` | Длительность дополнительного времени |
| 2048 | `VOTE_CONFIG` | Локальный конфиг из `opentdm/configs`; нужен `g_allow_vote_config=1` |
| 4096 | `VOTE_WEBCONFIG` | Загрузка настроек по ссылке; в этой сборке недоступна |
| 8192 | `VOTE_CHAT` | Общий чат или отдельный чат наблюдателей во время матча |
| 16384 | `VOTE_RESTART` | Перезапуск матча |
| 32768 | `VOTE_BUGS` | Совместимость с ошибками оригинального Quake II |
| 65536 | `VOTE_TDM_SPAWNMODE` | Точки возрождения TDM; отдельной команды голосования нет |
| 131072 | `VOTE_1V1_SPAWNMODE` | Точки возрождения дуэли; отдельной команды голосования нет |
| 262144 | `VOTE_ABORT` | Прерывание матча |
| 524288 | `VOTE_SHUFFLE` | Перемешивание составов команд |
| 1048576 | `VOTE_ARMOR_TIMER` | Включение таймера брони |
| 2097152 | `VOTE_WEAPON_TIMER` | Включение таймера оружия |
| 4194304 | `VOTE_TIMEOUT_LIMIT` | Число пауз на игрока |
| 8388608 | `VOTE_TIMEOUT_CAPTAIN` | Право ставить матч на паузу: все игроки или только капитаны |
| 16777216 | `VOTE_SWAPPLAYERS` | Обмен местами двух игроков из разных команд |

### OpenFFA

| Значение | Флаг | Что меняет голосование |
| --- | --- | --- |
| 1 | `VOTE_TIMELIMIT` | Лимит времени |
| 2 | `VOTE_FRAGLIMIT` | Лимит фрагов |
| 4 | `VOTE_ITEMS` | Набор запрещённых предметов |
| 8 | `VOTE_KICK` | Исключение игрока с сервера |
| 16 | `VOTE_MUTE` | Запрет игроку писать в чат |
| 32 | `VOTE_MAP` | Смена карты |
| 64 | `VOTE_WEAPONSTAY` | Оружие остаётся после подбора |
| 128 | `VOTE_PROTECTION` | Защита после возрождения |
| 256 | `VOTE_TELEMODE` | Задержка после телепорта |

</details>
