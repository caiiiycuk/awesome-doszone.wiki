[English](https://github.com/caiiiycuk/awesome-doszone/wiki/Quake-II-Dedicated-Server-for-DOS.Zone) | Русский

Docker-образы для запуска серверов Zigock, OpenTDM, OpenFFA и Yamagi CTF в [лобби DOS.Zone](https://dos.zone/mp/?lobby=q2).

Нужны сервер с Linux x86-64 и Docker Engine. Для варианта с Compose нужен также плагин Docker Compose (`docker compose version`). Игровые файлы входят в образы; настраивать домен, сертификат или том для первого запуска не требуется.

## Быстрый запуск (docker run)

**Сохраняйте префикс `room.q2ded.` в `NET_SERVER_NAME`.** В примере `room.q2ded.yourname.openffa` замените только `yourname`, например на `room.q2ded.alice.openffa`. Полный идентификатор должен быть уникальным среди серверов DOS.Zone; каждому экземпляру сервера нужен свой. По части `q2ded` лобби определяет игру.

Используйте только латинские буквы, цифры, точки, подчёркивания и дефисы; не более 117 символов всего. Пробелы и кириллица недопустимы. Название, которое увидят игроки, задаётся отдельно в `HOSTNAME`.

Для удалённого управления сгенерируйте пароль командой `openssl rand -hex 24` и впишите его в пустое значение `RCON_PASSWORD` в выбранном примере. Пустое значение оставляет RCON выключенным. Это пароль администратора, а не пароль для входа игроков на сервер.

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

Откройте [лобби Quake II](https://dos.zone/mp/?lobby=q2), найдите свой сервер и подключитесь.

## Рекомендуемый вариант: Docker Compose

Создайте отдельный каталог для этого сервера:

```bash
mkdir -p q2-openffa
cd q2-openffa
```

Сохраните следующий текст в `compose.yaml` в этом каталоге. Последующие команды `docker compose` выполняйте из того же каталога. Это альтернатива примеру с `docker run`; выберите один способ.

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

Запустите сервер:

```bash
docker compose up -d
```

## Моды и режимы игры

Образ определяет мод, а `MODE` — его режим игры. Заменяйте образ, `MODE`, `MAP` и `MAPLIST` в примере вместе.

Для всех образов ниже используются префикс `ghcr.io/doszoner/` и тег `:latest`.

| Образ | MODE | MAP | MAPLIST |
| --- | --- | --- | --- |
| `q2ded-zigock` | `ffa` | `q2dm1` | `classic_ffa_v1` |
| `q2ded-zigock` | `zigmode` | `q2dm1` | `zigmode_v1` |
| `q2ded-zigock` | `ctf` | `q2ctf1` | `ctf_classic_v1` |
| `q2ded-opentdm` | `tdm` | `q2dm1` | `classic_tdm_v1` |
| `q2ded-opentdm` | `duel` | `q2dm1` | `duel_v1` |
| `q2ded-openffa` | `ffa` | `q2dm1` | `openffa_v1` |
| `q2ded-yamagictf` | `ctf` | `q2ctf1` | `ctf_classic_v1` |

В Duel два игровых места; остальные подключённые игроки могут наблюдать. Для нескольких серверов задавайте разные `NET_SERVER_NAME` и имена контейнеров, а при одном Compose-файле — также разные имена сервисов.

## Сеть

Сервер использует WebRTC. Разрешите исходящие HTTPS-соединения с `cloud.js-dos.com`, сигналинг с `net.js-dos.com:444` и STUN/TURN-трафик к адресам из `rtc.json`. Прямое соединение также зависит от брандмауэра и NAT; TURN служит запасным путём через ретранслятор.

Используйте сеть хоста, как в примерах. Одного открытия UDP-порта 27910 недостаточно для подключения из браузера.

## Логи и состояние

```bash
docker ps -a --filter name=q2-openffa
docker logs --tail 100 q2-openffa
docker exec q2-openffa cat /data/status.json
```

Если сервер не появляется:

- **Контейнер завершается или постоянно перезапускается:** проверьте ошибки параметров в логе. Пробелы и кириллица в `NET_SERVER_NAME` не допускаются при запуске.
- **Запуск ждёт `rtc.json`:** проверьте сообщения room-agent в том же логе и исходящие соединения.
- **Сервер работает, но в лобби его нет:** проверьте префикс `room.q2ded.`, уникальность `NET_SERVER_NAME` и значение `RUN_ROOM_AGENT=1`. Посмотрите ошибки публикации или регистрации alias в логе. Само наличие локального `status.json` не доказывает, что сервер опубликован.

После исправления переменных окружения пересоздайте контейнер, как описано ниже; `docker restart` не применяет изменения в Compose-файле.

Прежде чем приглашать игроков, подключитесь через лобби, войдите на карту и отправьте сообщение в игровой чат при подключённом втором игроке. Работающий контейнер и видимая карточка — только первые проверки.

## Удалённое управление (RCON)

Задайте `RCON_PASSWORD` до запуска контейнера. Подключитесь к своему серверу, откройте консоль Quake II и введите:

```text
rcon_password YOUR_GENERATED_PASSWORD
rcon status
```

Вместо `YOUR_GENERATED_PASSWORD` укажите пароль сервера. Команда `rcon status` выводит список подключённых клиентов. Используйте пароль без пробелов; шестнадцатеричный пароль из команды выше также позволяет избежать проблем с кавычками и специальными символами в shell, YAML и консоли. Не публикуйте его в скриншотах, конфигах и логах.

## Остановка и обновление

Остановить сервер, запущенный любым из двух способов:

```bash
docker stop q2-openffa
```

Перед заменой контейнера сохраните свои карты, конфиги, сохранения и таблицы рекордов: файлы в записываемом слое контейнера теряются при пересоздании. Восстановленные игровые файлы должны быть доступны на запись UID/GID `65532:65532`. Пустой каталог хоста, подключённый поверх `/data` через bind mount, скрывает игровые файлы из образа.

Обновить сервер, запущенный через Compose:

```bash
docker compose pull q2-openffa
docker compose up -d q2-openffa
```

Для варианта `docker run` скачайте новый образ, удалите остановленный контейнер после резервного копирования его данных и повторите быстрый запуск.

Тег `latest` указывает на текущий выпуск. Для фиксации версии используйте версионный тег или digest образа. После изменения переменных окружения пересоздайте контейнер.

## Переменные окружения

Задаются через `-e NAME=value` в Docker или в секции `environment:` в Compose. Ниже указаны значения по умолчанию в образах, а не выбранные значения из примеров.

| Переменная | По умолчанию | Описание |
| --- | --- | --- |
| `NET_SERVER_NAME` | `room.q2ded.q2dm1.spb` | Уникальный идентификатор сервера. Сохраняйте `room.q2ded.` и меняйте хвост; см. быстрый запуск. Не используйте общий идентификатор по умолчанию. |
| `HOSTNAME` | Имя хоста контейнера | Отображаемое название; задайте явно. Уникальность не требуется. |
| `RCON_PASSWORD` | Пусто (выключен) | Пароль администратора для удалённых консольных команд; см. [RCON](#удалённое-управление-rcon). |
| `MODE` | Зависит от мода | Значения приведены в таблице выше. OpenTDM: `tdm`; OpenFFA: `ffa`; Yamagi: `ctf`; Zigock: обычно FFA. |
| `MAP` | `q2dm1`; Yamagi: `q2ctf1` | Начальная карта без расширения `.bsp`. |
| `MAPLIST` | Зависит от мода | Готовый список ротации; см. [списки карт](#списки-карт). |
| `MAXCLIENTS` | `20` | Максимальное число подключений, включая наблюдателей: 2–256. |
| `TIMELIMIT` | `12` | Длительность матча в минутах. Для OpenTDM задавайте положительное значение; в остальных модах `0` снимает ограничение. |
| `FRAGLIMIT` | `30` | Только Zigock/OpenFFA; 0 снимает ограничение. В Zigmode считаются очки. |
| `CAPTURELIMIT` | `0` | Лимит захватов флага в CTF; `0` снимает ограничение. Используйте только с настройками CTF из таблицы выше. |
| `DMFLAGS` | `17408` | Только Zigock; десятичная битовая маска, включая 0. См. [флаги](#флаги). |
| `SKILL` | `9` | Сложность Zigock: 0–4. При значении по умолчанию используется уровень 4. |
| `PORT` | `27910` | Оставьте без изменений; WebRTC не использует его как слушающий порт. |
| `TIMEOUT` | `90` | Тайм-аут клиента в секундах. |
| `RUN_ROOM_AGENT` | Zigock: `1`; остальные: `0` | `1`: публикация в DOS.Zone и получение настроек RTC. `0`: нужен существующий непустой `rtc.json`. |
| `STATUS_EXTENDED` | `0` | `1`: подробные данные `q2` в `status.json`; `0`: только базовые данные. Оставьте `1`, как в примерах. |
| `VPS_DEDICATED_COUNTRY` | Не задано | Код страны сервера строчными буквами, например `ru`, `de`, `us`. |

Для логических параметров используйте `0` или `1`.

<details>
<summary>Дополнительные переменные окружения</summary>

| Переменная | По умолчанию | Описание |
| --- | --- | --- |
| `NOSTDIN` | `1` | `1`: отключить консольный ввод; `0`: включить. Для подключения и отключения через attach используйте Docker `-it` либо `stdin_open: true` вместе с `tty: true` в Compose. |
| `NET_PEER_SERVER` | `wss://net.js-dos.com:444` | Адрес сигналинга. Используйте совместимый адрес `wss://`; соединение `ws://` не шифруется. |
| `GAME` | Мод из образа | Оставьте без изменений. Zigock: `3zb2`; OpenTDM: `opentdm`; OpenFFA: `openffa`; Yamagi: `ctf`. |
| `VPS_DEDICATED_NAME` | hostname движка | Заменяет название в статусе и лобби, но не в игре. |
| `VPS_DEDICATED_IMAGE` | Не задано | Запасной URL изображения для карт без встроенного превью; известные карты используют собственные превью. |
| `VPS_DEDICATED_GAMETYPE` | Не задано | Категория для прежнего формата статуса: `1` Duel, `2` FFA, `3` TDM, `4` CTF. Расширенный статус определяет её автоматически; для Zigmode она не указывается. |
| `Q2_RUNTIME_DIR` | `/data` | Рабочий каталог; должен существовать и быть доступен на запись UID 65532. |
| `BASEDIR` | `/data` | Корневой каталог ресурсов с `baseq2` и каталогом мода. |
| `LD_LIBRARY_PATH` | `/app` | Путь поиска библиотек; обычно менять не нужно. |

Не публикуйте RTC-файлы и пароли вместе с логами.

</details>

## Ссылки

- [Лобби Quake II на DOS.Zone](https://dos.zone/mp/?lobby=q2)
- [Docker-образы](https://github.com/doszoner?tab=packages)

## Поддержка

- [DOS.Zone Техническая поддержка](https://t.me/doszonemp/14247)
- [DOS.Zone Quake 2/3: Arena](https://t.me/doszonemp/14381)

При обращении укажите:

- Docker-образ и тег или digest, мод и режим игры.
- `NET_SERVER_NAME` своего сервера, что происходит и как повторить проблему.
- Время проблемы и часовой пояс; браузер и ОС, если проблема связана с подключением или игрой.
- Фрагмент лога контейнера по теме обращения, предварительно удалив пароли и токены. Не прикладывайте `rtc.json` и полный конфиг с секретами.

## Списки карт

`MAPLIST` принимает имя готового списка, а не путь к файлу. По умолчанию: Zigock `q2dmx`, OpenTDM TDM `classic_tdm_v1`, OpenTDM Duel `duel_v1`, OpenFFA `openffa_v1`, Yamagi `ctf_classic_v1`. Кроме Zigock, моды принимают только указанные для них списки.

В Zigock пустое значение `MAPLIST` позволяет игре выбрать список из профиля режима. Переход на CTF не меняет `MAP` и `MAPLIST` автоматически; используйте строку CTF из таблицы выше.

<details>
<summary>Списки и карты Zigock</summary>

Секции файла `3zb2/3zbmaps.lst`. Старые и пользовательские списки могут требовать дополнительных файлов карт; для обычного запуска используйте списки с версией в имени из таблицы режимов выше.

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

Файл: `openffa/mapcfg/openffa_v1.txt`. Столбцы: `map min_players max_players flags`. Выбор зависит от числа игроков и перемешивания списка, а не от порядка строк.

Флаги: `0` — без ограничений, `1` — исключить из автоматической ротации, `2` — исключить из голосования, `3` — оба ограничения. Необязательное пятое поле: вес выбора (по умолчанию 1) либо `@` для эксклюзивной карты.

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

Складывайте десятичные значения. По умолчанию: `17408 = 1024 + 16384` — принудительное возрождение и выпадение Quad. Значение `0` обнуляет маску.

| Десятичный бит | Константа | Значение |
| --- | --- | --- |
| 1 | DF_NO_HEALTH | Убрать предметы восстановления здоровья |
| 2 | DF_NO_ITEMS | Убрать усиления |
| 4 | DF_WEAPONS_STAY | Оружие остаётся после подбора |
| 8 | DF_NO_FALLING | Отключить урон от падения |
| 16 | DF_INSTANT_ITEMS | Применять усиления сразу при подборе |
| 32 | DF_SAME_LEVEL | Оставаться на текущей карте вместо обычной ротации |
| 64 | DF_SKINTEAMS | Команды по скинам; сбрасывается при инициализации режима |
| 128 | DF_MODELTEAMS | Команды по моделям; сбрасывается при инициализации режима |
| 256 | DF_NO_FRIENDLY_FIRE | Отключить урон союзникам там, где действует командная логика |
| 512 | DF_SPAWN_FARTHEST | Предпочитать самую дальнюю точку возрождения |
| 1024 | DF_FORCE_RESPAWN | Принудительное возрождение |
| 2048 | DF_NO_ARMOR | Убрать броню |
| 4096 | DF_ALLOW_EXIT | Разрешить выходы там, где игра или карта проверяет этот бит |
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

Голосование настраивается консольной переменной `g_vote_mask`, а не переменной окружения. По умолчанию: OpenTDM `-1`, OpenFFA `511`; `0` отключает обычные голосования. Складывайте биты для выбранного мода; ограничения команд и прав администратора продолжают действовать.

Для доступа к консоли задайте `NOSTDIN=0` и Docker `-it` либо оба параметра `stdin_open: true` и `tty: true` в Compose. Подключитесь командой `docker attach --sig-proxy=false q2-openffa`; отключитесь сочетанием **Ctrl-P, Ctrl-Q**. Стартовые настройки, например `g_vote_mask`, применяются заново при каждом запуске сервера; изменения из консоли не сохраняются.

### OpenTDM

| Десятичное значение | Бит |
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

| Десятичное значение | Бит |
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
