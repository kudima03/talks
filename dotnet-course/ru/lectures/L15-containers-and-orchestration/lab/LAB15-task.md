# Лабораторная 15. Сервис в контейнере: образ, проверки состояния и остановка

**К лекции:** [Л15. Контейнер и оркестратор: от образа до публикации](../L15-containers-and-orchestration.md)
**Условие:** всё из терминала. Нужно решение из четырнадцатой лабораторной: `Shop.Api` с
`AddServiceDefaults()`, `AddRedisDistributedCache("cache")` и `AddNpgsqlDataSource("shopdb")`, `/health` из
восьмой, `ShopDbContext` и migrations в `Shop.Data`, `dotnet-ef` в tool manifest, `Directory.Build.props` с
analyzers. Docker запущен. AppHost сегодня не нужен: сервис работает в контейнере.
**Сдаётся вживую:** отчёта нет. Вы показываете `docker compose ps`, три `curl` и лог сервиса, и отвечаете на
вопросы по любому шагу.

## 1. Живость отдельно от готовности

1. В `Program.cs` сервиса рядом с `MapHealthChecks("/health")`:

   ```csharp
   app.MapHealthChecks("/health/live", new HealthCheckOptions
   {
       Predicate = check => check.Tags.Contains("live")
   });
   ```

   `/health` не меняется: он выполняет все проверки и теперь служит готовностью. Проверку с тегом `live`
   (`self`) уже зарегистрировал `AddServiceDefaults()`. Проверки PostgreSQL и Redis — интеграции Aspire из
   двенадцатой и тринадцатой.
2. Сразу после `Build` — одна строка лога о том, что видит рантайм. Через `[LoggerMessage]`, как в
   двенадцатой:

   ```csharp
   GCMemoryInfo gc = GC.GetGCMemoryInfo();
   Startup.Limits(app.Logger, gc.TotalAvailableMemoryBytes / 1024 / 1024, Environment.ProcessorCount);
   ```

   ```csharp
   static partial class Startup
   {
       [LoggerMessage(Level = LogLevel.Information, Message = "GC limit {Memory} MiB, {Cpu} CPU")]
       public static partial void Limits(ILogger logger, long memory, int cpu);
   }
   ```

3. `dotnet build` без предупреждений, `dotnet test` зелёный: test на `/health` из четырнадцатой не
   изменился.

**Вопрос:** почему в `MapDefaultEndpoints()` из `Shop.ServiceDefaults` есть почти то же самое, но здесь его
не вызывают? Откройте метод и найдите условие.

## 2. Образ средствами SDK

1. В `Shop.Api.csproj`, в `<PropertyGroup>`:

   ```xml
   <ContainerRepository>shop-api</ContainerRepository>
   ```

2. Commit, затем образ с тегом этого коммита:

   ```sh
   TAG=$(git rev-parse --short HEAD)
   dotnet publish Shop.Api -t:PublishContainer -p:ContainerImageTag=$TAG
   ```

   В PowerShell — `$env:TAG = git rev-parse --short HEAD` и `-p:ContainerImageTag=$env:TAG`.
3. Найдите в выводе строку `Building image` и прочитайте, какой базовый образ выбрал SDK. Затем
   `docker images shop-api` и три вопроса к образу:

   ```sh
   docker inspect shop-api:$TAG --format '{{.Config.User}}'
   docker inspect shop-api:$TAG --format '{{json .Config.Entrypoint}}'
   docker inspect shop-api:$TAG --format '{{json .Config.ExposedPorts}}'
   ```

4. Измените одну строку в коде `Shop.Api`, сделайте ещё один commit и соберите образ с его тегом. Сравните
   слои двух образов:

   ```sh
   docker inspect shop-api:<ТЕГ> --format '{{range .RootFS.Layers}}{{println .}}{{end}}'
   ```

   Дальше работайте со вторым образом: `TAG` — его тег.

**Вопрос:** сколько слоёв в образе и сколько из них различаются? Что в этом слое и что из этого следует для
сервера, на котором предыдущая версия уже есть?

## 3. Сервис рядом с базой и Redis

1. В корне решения — `compose.yaml`. Образ сервиса — тот, что вы собрали; строки подключения — переменными с
   двойным подчёркиванием, как в десятой:

   ```yaml
   services:
     postgres:
       image: postgres:17-alpine
       environment:
         POSTGRES_PASSWORD: dev
         POSTGRES_DB: shopdb
       ports:
         - "5432:5432"
     cache:
       image: redis:7-alpine
     api:
       image: shop-api:${TAG}
       environment:
         ConnectionStrings__shopdb: "Host=postgres;Database=shopdb;Username=postgres;Password=dev"
         ConnectionStrings__cache: "cache:6379"
       ports:
         - "8080:8080"
       depends_on:
         - postgres
         - cache
   ```

2. `docker compose up -d`, затем `docker compose ps`: три контейнера `running`. `TAG` должен быть задан в
   той же оболочке.
3. База пустая. Migration — отдельной командой с вашей машины, как в тринадцатой, но на базу в контейнере:

   ```sh
   export ConnectionStrings__shopdb='Host=localhost;Port=5432;Database=shopdb;Username=postgres;Password=dev'
   dotnet ef database update --project Shop.Data
   ```

4. `curl -s -w ' %{http_code}\n' localhost:8080/health/live` и то же для `/health`. Оба — `Healthy 200`.

**Вопрос:** заказы в вашем решении закрыты token из `dotnet user-jwts` (одиннадцатая). Где лежит ключ
подписи, в каком окружении работает контейнер, что он ответит на запрос с таким token и как передать ключ,
не положив его в образ? Сначала ответьте, потом проверьте.

## 4. Три проверки из лекции

1. **Готовность и живость.** `docker compose stop postgres`, затем оба `curl` из шага 3. Готовность —
   `503`, живость — `200`. Найдите в `docker compose logs api` строку о проваленной проверке. Верните базу:
   `docker compose start postgres`.
2. **Остановка.** `time docker compose stop api`, затем последние строки `docker compose logs api`. Сколько
   заняла остановка и что сервис успел записать в лог?
3. **Лимиты.** В `compose.yaml` у `api` добавьте:

   ```yaml
       deploy:
         resources:
           limits:
             memory: 512M
             cpus: "1.5"
   ```

   `docker compose up -d api` и найдите в логе вашу строку из шага 1. Сравните с той же строкой до лимитов.

**Вопрос:** откуда 384 и откуда 2? Что увидел бы рантайм без строки `cpus`?

Остановите всё: `docker compose down`. Commit — с `compose.yaml`.

## Дополнительное задание (по желанию)

**Манифест Kubernetes.** Сгенерируйте скелет: `kubectl create deployment shop-api --image=shop-api:<TAG>
--replicas=3 --port=8080 --dry-run=client -o yaml > k8s/shop-api.yaml`. Допишите: строки подключения из
`Secret`, `requests` и `limits` по памяти, `livenessProbe` на `/health/live` и `readinessProbe` на `/health`.
Проверка — это несколько строк у контейнера:

```yaml
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          periodSeconds: 10
          failureThreshold: 3
```

Рядом — `Service` на порт `8080`. Кластер не нужен: проверьте файл по схеме,

```sh
docker run --rm -v "$PWD/k8s":/m ghcr.io/yannh/kubeconform -strict -summary /m/shop-api.yaml
```

Если у вас есть кластер (kind, minikube, Kubernetes в Docker Desktop) — примените и посмотрите
`kubectl rollout status`.

**Вопрос:** что случится со всеми тремя экземплярами, если `livenessProbe` направить на `/health`, а база станет
недоступна на минуту?

## Как проходит приёмка

Принимающий смотрит `docker compose ps`, просит повторить три `curl` из шага 4 и может попросить изменить одну
вещь — `Predicate` у `/health/live`, строку кода перед пересборкой или лимит памяти — и заранее сказать, что
изменится в ответе проверки, в слоях образа или в строке лога.
