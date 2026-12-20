[English](https://github.com/caiiiycuk/awesome-doszone/wiki/Quake-III-Dedicated-Server-for-DOS.Zone) | Русский

Команды ниже запускают сервер Quake III без модов (**stock**). Все три образа сообщают число подключённых людей. Используйте тег из таблицы. Без тега или с `:latest` при следующей загрузке можно получить другую версию stock.

| Сервер | Опубликованный образ | Настройка |
|---|---|---|
| Stock | `ghcr.io/doszoner/q3ded:20261220-map-bots-stock` | [Запуск](#запуск) |
| [CPMA](https://github.com/doszoner/q3-dedicated-handbook/blob/main/cpma/README.md) | `ghcr.io/doszoner/q3ded:20261220-human-count-cpma` | В конфигурации CPMA обязателен `NET_PEER_SERVER`. |
| [OSP](https://github.com/doszoner/q3-dedicated-handbook/blob/main/osp/README.md) | `ghcr.io/doszoner/q3ded:20261220-human-count-osp` | Используйте конфигурацию OSP. Вход по UDP проверен. 20 декабря 2026 года браузерный клиент v38 был недоступен. |

## Запуск

Сохраните пример как `compose.yaml`. Замените `yourserver` уникальным именем: латинские буквы, цифры, `.`, `_` или `-`, без пробелов. **Префикс `room.q3ded.` оставьте.** Название сервера задайте в `HOSTNAME`.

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

Из папки с файлом:

```bash
docker compose up -d --no-deps q3ded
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
  ghcr.io/doszoner/q3ded:20261220-map-bots-stock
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

Для CTF также задайте `FRAGLIMIT: "0"` и `CAPTURELIMIT: "8"`. Боты по умолчанию выключены. В stock их можно [назначить по картам](#боты-по-картам).

[Все настройки](#переменные-окружения) · [Карты](#карты)

## Остановка и обновление

Чтобы просто остановить сервер, выполните `docker stop -t 20 q3ded-ffa`.

**Далее описано обновление только для stock.** Для CPMA и OSP используйте образы соответствующего мода. Подставьте имена своего контейнера и сервиса. Сохраните прежний файл Compose или команду запуска.

До загрузки образа проверьте оба тома и сохраните ID образа работающего контейнера и его ссылки в реестре.

```bash
docker inspect q3ded-ffa --format '{{.Config.Image}} {{range .Mounts}}{{.Name}}={{.Destination}} {{end}}' &&
  old=$(docker inspect --type container -f '{{.Image}}' q3ded-ffa) &&
  saved=$(mktemp -d ./q3ded-rollback.XXXXXXXX) &&
  docker image inspect "$old" --format '{{.Id}}{{println}}{{range .RepoDigests}}{{println .}}{{end}}' > "$saved/image.txt" &&
  echo "$saved/image.txt" && cat "$saved/image.txt"
```

Первая строка `image.txt` — локальный ID. Для отката нужна полная строка, которая начинается с `ghcr.io/doszoner/q3ded@sha256:`. Если такой строки нет, **до обновления** сохраните локальный образ командой `docker image save -o "$saved/stock.tar" "$old"`. Убедитесь, что команда завершилась успешно.

Сохраните прежние тома `run` и `home`. У двух примеров имена томов разные. При ошибке остановитесь и выясните причину. **Не выполняйте `docker compose down -v`** при обновлении. Эта команда удаляет тома. Для stock, CPMA и OSP используйте отдельные тома.

**Переходите с сентябрьского stock `20260920-29517a4`?** Без `MAP` и списка карт дуэль теперь начинается на `ztn3tourney1`, командный бой — на `q3dm6`. Чтобы сохранить прежнюю стартовую карту для любого из этих режимов, задайте `MAP` со значением `q3dm17`.

### Compose

В прежнем проекте замените только значение `image:` на образ stock из примера. Сохраните имя проекта и файл Compose. Команды проверяют соответствие сервиса и контейнера, скачивают образ, затем останавливают только `q3ded`, создают резервную копию домашнего каталога в новой папке и пересоздают сервис.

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

В прежней команде `docker run` замените тег stock и оставьте оба именованных тома. Скачайте образ и сделайте резервную копию.

```bash
docker pull ghcr.io/doszoner/q3ded:20261220-map-bots-stock &&
  backup=$(mktemp -d ./q3ded-home.XXXXXXXX) &&
  docker stop -t 20 q3ded-ffa &&
  docker cp q3ded-ffa:/data/home/. "$backup/"
```

Проверьте копию в `$backup`. Только после успешного копирования удалите остановленный контейнер командой `docker rm q3ded-ffa` и выполните подготовленную команду запуска. Если копирование не удалось, сохраните прежний контейнер. Его можно запустить командой `docker start q3ded-ffa`.

### Откат

Сентябрьский образ по умолчанию может обращаться к публичным мастер-серверам Quake III. Он игнорирует `PUBLISH_Q3_MASTER=0`. Если такие обращения недопустимы, не запускайте его с доступом к сети.

Верните прежние настройки и имена томов. В `image:` или команде запуска укажите сохранённую ссылку `ghcr.io/doszoner/q3ded@sha256:…` целиком. Загрузите образ по этой ссылке до остановки текущего сервера. Загрузка по `latest` или без тега не гарантирует возврата прежней версии.

Для локальной копии задайте `saved` по пути к папке с архивом и `old` по ID из `image.txt`. Выполните `docker image load -i "$saved/stock.tar"`, затем `docker image tag "$old" "q3ded-rollback:${old#sha256:}"`. Укажите этот локальный тег и пропустите загрузку из реестра.

Пересоздайте только этот сервис командой `docker compose up -d --no-deps --pull never q3ded`. Для `docker run` остановите и удалите только обновлённый контейнер, затем повторите прежнюю команду с восстановленным образом и `--pull=never`. Сверьте ID запущенного образа с сохранённым.

## Проверка работающего сервера

```bash
docker inspect q3ded-ffa --format '{{.Config.Image}} {{.Image}} {{.State.StartedAt}}'
docker logs --tail 100 q3ded-ffa
docker exec q3ded-ffa grep -E '^(profile|browser_version)=' /app/runtime-manifest.txt
docker exec q3ded-ffa stat -c %y /data/run/status.json
docker exec q3ded-ffa cat /data/run/status.json
```

Дождитесь загрузки карты. Проверьте, что файл статуса обновился после запуска контейнера и в нём указана нужная карта. В манифесте stock должны быть `profile=stock` и `browser_version=37`. В браузере может загрузиться более новый клиент.

- `onlineUsers` показывает число занятых слотов, включая ботов.
- `humanPlayers` показывает число людей, включая игроков по UDP. Число `0` означает, что людей нет. Если поля нет, число людей неизвестно. На пустом сервере оба счётчика равны нулю.

Решение о входе принимает игровой сервер. Hub обновляется отдельно. В версии Hub с поддержкой нового поля `—` означает, что число людей неизвестно, а `6+` — что известны как минимум шесть человек и часть комнат не передала данные.

Если сервер не появился в лобби, проверьте журнал и оставьте `RUN_ROOM_AGENT=1`. Убедитесь, что `NET_SERVER_NAME` уникально, начинается с `room.q3ded.` и не заканчивается на `p` (признак приватной комнаты).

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
| `MAP`             | FFA: `q3dm17`, Duel: `ztn3tourney1`, TDM: `q3dm6`, CTF: `q3ctf1` | Имя карты из образа, без расширения. Регистр важен.                                |
| `Q3_BOTS` | `0` | При `1` нужны [назначения по картам](#боты-по-картам) в `/data/map-bots.txt`. |
| `MAXCLIENTS`      | `8`; дуэль: `2`         | Максимум подключений, включая наблюдателей: 2–26.                                  |
| `TIMELIMIT`       | `15`                    | Минуты с начала раунда, даже на пустом сервере. `0` снимает ограничение.           |
| `FRAGLIMIT`       | `30`                    | Фраги для завершения матча. `0` снимает ограничение.                               |
| `CAPTURELIMIT`    | `8`                     | Лимит захватов флага в CTF. `0` снимает ограничение.                               |
| `PORT`            | `27960`                 | Отдельный свободный порт для каждого сервера на одной машине.                      |
| `NATIVE_UDP`      | `0`                     | `1` включает прямой UDP. Одного `PORT` недостаточно. Откройте выбранный UDP-порт в firewall. |
| `RUN_ROOM_AGENT`  | `1`                     | Оставьте `1` для публикации сервера в DOS.Zone и получения настроек подключения.   |

Числовые параметры задаются целыми числами.

</details>

## Карты

Список карт образа можно прочитать командой `docker exec q3ded-ffa cat /app/maps.txt`. Регистр имени важен. Для CTF нужна карта CTF. Без списка сервер запускается на `MAP` или карте режима по умолчанию и повторяет её. Путь к списку по умолчанию — `/data/maplist.txt`, его можно изменить через `Q3_MAPLIST`. При подключении списка уберите `MAP` или задайте в нём первую карту списка. Несовпадение мешает запуску. Список из одной карты повторяет её. Список из двух и более карт включает ротацию. При старте и рестарте контейнера сервер начинает с первой карты списка. Подробнее в [рецепте ротации](https://github.com/doszoner/q3-dedicated-handbook/blob/main/recipes/rotation.md).

## Боты по картам

Предыдущий образ `20261220-human-count-stock` игнорирует `Q3_BOTS`. В [рецепте stock и примере Compose](https://github.com/doszoner/q3-dedicated-handbook/blob/main/recipes/stock-bots.md) используется тот же образ stock, что и выше. Сохраните свой проект и тома. В примере выше нет интерактивной консоли. Чтобы пользоваться `docker attach q3ded-ffa`, перед пересозданием задайте сервису `q3ded` параметры `stdin_open: true` и `tty: true`.

Задайте `Q3_BOTS: "1"`, подключите `./map-bots.txt:/data/map-bots.txt:ro` и впишите в файл, например, `q3dm17 Sarge Visor` для FFA. Ротацию по-прежнему задаёт `maplist.txt`. На карте без строки ботов нет. В Duel оставьте не меньше трёх публичных мест и назначьте одного бота. Второй человек имеет приоритет даже во время загрузки или наблюдения. При изменении режима, вместимости, закрытых мест или назначений пересоздайте контейнер. Проверьте фактический ID образа, затем выполните в консоли сервера `mapbots` и `status`. Для выхода нажмите Ctrl-P, затем Ctrl-Q.

Для Chronic используйте `prepare-bots.py` из образа и строку `chronic eminem dre`. Держите оригинал вне каталога карт. Если совместимая карта уже установлена, подключите только подготовленные каталоги публичных и частных данных ботов. Штатным ботам обновление браузерного клиента не требуется. Для авторских моделей владельцу сайта нужно отдельно выпустить совместимый клиент. До обновления браузер может отклонить пакет модели. Проверьте разрешение на обработку и раздачу материалов. В образе авторского комплекта нет. Для отключения задайте `Q3_BOTS: "0"`, снимите подключения ботов и пересоздайте контейнер с прежними томами.
