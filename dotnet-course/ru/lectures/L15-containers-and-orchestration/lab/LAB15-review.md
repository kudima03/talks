# Лабораторная 15 — заметки принимающему

Служебный файл; студенту выдаётся [LAB15-task.md](LAB15-task.md). Рекомендации, а не регламент.

**Приёмка живая, минут на десять.** `docker compose ps`, три `curl` из шага 4 с остановленной базой,
строка о лимитах в логе, затем одна правка вживую с предсказанием (см. «Правки вживую»). На что смотреть:

1. **Шаг 1.** `/health` не тронут, `/health/live` рядом и фильтрует по тегу `live`, а не по имени
   проверки. Строка лога — через `[LoggerMessage]`, не интерполяцией (иначе `CA1848` с анализаторами
   четырнадцатой). Новых проверок здоровья студент не писал: `self` дал `AddServiceDefaults()`, PostgreSQL и
   Redis — интеграции Aspire.
2. **Шаг 2.** Три свойства в `Shop.Api.csproj`, тег — хэш коммита, а не `latest` и не `1.0`. Образ собран
   SDK, Dockerfile нет. Студент может сказать, на какой базе собран образ, не открывая вывод.
3. **Шаг 3.** Строки подключения — переменными в `compose.yaml`, а не в `appsettings.json` внутри образа.
   Migration запущена с хоста отдельной командой, а не `Migrate()` при старте сервиса.
4. **Шаг 4.** Готовность без базы — `503`, живость — `200`; студент объясняет, что из этого сделал бы
   оркестратор. Остановка — доли секунды, в логе «Application is shutting down...».

## Эталон

Всё ниже — с эталонной заготовки на dotnet SDK 11.0.101 с `TargetFramework` net10.0 (рантайм в образе
10.0.16), Aspire 13.6.4, Docker Desktop 29.10 на macOS arm64; образы `postgres:17-alpine` и
`redis:7-alpine`. Заготовка — сокращённое состояние LAB14: `Shop.ServiceDefaults`, `Shop.Data` с одной
migration, `Shop.Api` с Redis, `HybridCache`, PostgreSQL и `GET /orders/{number}`; **без JWT и без
tests**. Анализаторы четырнадцатой (`latest-recommended`, `TreatWarningsAsErrors`) включены — сборка чистая.

**Шаг 2.**

```text
$ dotnet publish Shop.Api -t:PublishContainer -p:ContainerImageTag=$TAG
  Building image 'shop-api' with tags 'add5b48' on top of base image 'mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled'.
  Pushed image 'shop-api:add5b48' to local registry via 'Docker'.
$ docker images shop-api
IMAGE              ID             DISK USAGE   CONTENT SIZE   EXTRA
shop-api:add5b48   4836e5b045b8        201MB         56.9MB
$ docker inspect shop-api:$TAG --format '{{.Config.User}}'
1654
$ docker inspect shop-api:$TAG --format '{{json .Config.Entrypoint}}'
["dotnet","/app/Shop.Api.dll"]
$ docker inspect shop-api:$TAG --format '{{json .Config.ExposedPorts}}'
{"8080/tcp":{}}
```

Без `InvariantGlobalization`: `on top of base image 'mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra'`,
258 MB на диске и 72,8 MB по сети — на 57 и 16 больше. Разница — ICU и часовые пояса.

**Шаги 3 и 4.**

```text
$ dotnet ef database update --project Shop.Data
Applying migration '20261217200552_Initial'.
Done.
$ curl -s -w ' %{http_code}\n' localhost:8080/health/live
Healthy 200
$ curl -s -w ' %{http_code}\n' localhost:8080/health
Healthy 200
$ docker compose stop postgres
$ curl -s -w ' %{http_code}\n' localhost:8080/health
Unhealthy 503
$ curl -s -w ' %{http_code}\n' localhost:8080/health/live
Healthy 200
$ docker compose logs api | grep -A1 fail:
fail: Microsoft.Extensions.Diagnostics.HealthChecks.DefaultHealthCheckService[103]
      Health check PostgreSql with status Unhealthy completed after 2.3891ms with message '57P01: terminating connection due to administrator command'
```

После `docker compose start postgres` готовность снова `Healthy 200` через несколько секунд, без перезапуска
сервиса. Сообщение в строке `fail` у каждого своё: здесь база закрыла соединение при остановке; на
следующих запросах — ошибка подключения.

```text
$ time docker compose stop api
  0.05s user 0.02s system 36% cpu 0.200 total
```

В логе перед концом — `Microsoft.Hosting.Lifetime[0] Application is shutting down...`; после неё
StackExchange.Redis на уровне `info` пишет `SocketClosed` с исключением внутри — это закрытие
подключения к Redis при остановке, не ошибка.

Строка о лимитах: без `deploy` — `GC limit 7933 MiB, 12 CPU` (машина Docker Desktop у автора), с `deploy` —

```text
info: Shop.Api[1684568859]
      GC limit 384 MiB, 2 CPU
```

**Дополнительное задание.** Манифест эталона — Deployment и Service, как на кадрах 35, 40 и 45 лекции, с
`shop-api`, `ConnectionStrings__shopdb` и готовностью на `/health`:

```text
$ docker run --rm -v "$PWD/k8s":/m ghcr.io/yannh/kubeconform -strict -summary /m/shop-api.yaml
Summary: 2 resources found in 1 file - Valid: 2, Invalid: 0, Errors: 0, Skipped: 0
```

Проверка по схеме ловит опечатки и лишние поля (`-strict`), но не смысл: `livenessProbe` на `/health`
она пропустит. В кластере эталон не применялся.

## Правки вживую

| Правка | Что будет |
|---|---|
| `Predicate` у `/health/live` убрать | Живость начинает проверять базу и Redis: без базы — `Unhealthy 503`, как готовность. В кластере это каскад с кадра 41 |
| `ContainerFamily` убрать | База — `aspnet:10.0` на Debian, образ заметно больше; пользователь всё равно 1654: его ставит SDK |
| Лимит памяти `256M` | Строка лога — `GC limit 192 MiB` |
| `cpus` убрать | В строке — все процессоры машины Docker Desktop, у автора 12 |
| Свой Dockerfile с shell-формой точки входа на `aspnet:10.0` | `docker compose stop api` ждёт десять секунд, код выхода 137, строки «Application is shutting down» нет. На chiseled такой образ не запустится вовсе: оболочки нет |

## Вопросы и короткие ответы

- **Почему не `MapDefaultEndpoints()`?** *Метод публикует `/health` и `/alive` только в Development
  (`app.Environment.IsDevelopment()`). Контейнер по умолчанию — Production: пробам нечего было бы спросить.*
- **Какую базу выбрал SDK без `InvariantGlobalization` и почему?** *`noble-chiseled-extra`: приложению
  нужна культура, а значит ICU. Плюс 57 MB на диске. Решение — ваше, а не случайное.*
- **Где ключ подписи token из `user-jwts`?** *В user secrets на машине разработчика; они читаются только
  в Development. В контейнере Production ключа нет — валидировать token нечем, запросы с ним получат `401`.
  Ключ — переменной окружения в `compose.yaml` (или секретом в кластере), не в образе.* В эталоне JWT
  нет; ответ проверен рассуждением, не запуском.
- **Откуда 384 и 2?** *75 % от 512 МиБ — по умолчанию для кучи в контейнере с лимитом; 1,5 процессора
  округлены вверх. Без `cpus` — все ядра машины, на сервере — все ядра узла.*
- **Liveness на `/health` и база недоступна минуту?** *Проваливается живость у всех трёх подов, все
  перезапускаются, холодный старт под нагрузкой; база вернулась — а сервиса нет.*

**Спросить устно, если есть время:** почему migration не запускается при старте сервиса (три экземпляра
одновременно, права на схему у сервиса); почему `ports` у Redis нет, а у PostgreSQL есть (migration с
хоста); что изменится, если пересобрать образ через месяц без единого коммита (другая база — патчи).

**Частые ошибки:** тег `latest`; `TAG` не задан в той оболочке, где запущен `docker compose` (compose
предупреждает `The "TAG" variable is not set` и ищет образ `shop-api:` — не найдёт); строка подключения
`Host=localhost` внутри `compose.yaml` (в контейнере localhost — сам контейнер); пароль в
`appsettings.json`; `/health/live`, который проверяет базу; миграция вызвана из `Program.cs`.

**Если сервис в compose не стартует.** `docker compose logs api` — обычно строка подключения: имя
секции должно совпадать с тем, что ждёт `AddNpgsqlDataSource("shopdb")` и `AddRedisDistributedCache("cache")`.
Options с `ValidateOnStart` из десятой требуют секцию `Shop` — её тоже передать переменной
(`Shop__RatesUrl`). Если порт 8080 занят другим процессом, `curl` попадёт не туда: смотреть
`docker compose ps`.
