# Л12. Кэширование, логирование и наблюдаемость — house rules

Course-wide rules live in [`../../../CLAUDE.md`](../../../CLAUDE.md). Read that first; this file
carries only what is specific to Л12.

| File | What it is |
|---|---|
| `L12-caching-and-observability.md` | The spoken script. **Source of truth.** |
| `README.md` | Theses with the frame each one lives on; `[—]` = voice only. |
| `slides/L12-caching-and-observability-slides.tex` | The deck. One frame per `[СЛАЙД n — …]` cue. |
| `lab/LAB12-task.md`, `lab/LAB12-review.md` | The lab for the student and for whoever accepts it. |

Adding, cutting or reordering a frame means renumbering the cues and the README tags in the same commit.

## Shape

- **52 frames**: §1 2–18, §2 19–29, §3 30–44, §4 45–52. Timings 25 + 25 + 20 + 10 = 80.
- **Overview first, then each kind.** §1: the five kinds of cache (6) and how they stack as layers (7), then
  each from the client inward (HTTP headers 8, output cache 9, memory 10–11, Redis 12, hybrid 13–15), then what
  is common to all: the key by voice, invalidation (16), boundaries (17). §3: three signals (32) and
  OpenTelemetry (33), how it works inside the service (34) and what it gives with no code (35), then traces
  (36–39), then metrics (40–41), then how they connect (42–43). §4: two ways side by side (46), Docker Compose
  (47), then Aspire (48–51). Keep this order when adding material.
- **§3 has no listings.** It explains how the pipeline works and what it gives; the registration, own span and
  own counter listings were cut on review. Do not bring code back into §3.
- **Cut on review, do not restore:** the key frames («ключ по частям», «чужой ответ») and their vote — the key
  rule is voice only; the §2 listings «было / стало», `LoggerMessage` and `BeginScope` — those go by voice.
- **One `\vote` frame**: 31 (where did three seconds go). Every other `[ВОПРОС В ЗАЛ]` goes by voice, marker
  removed, paragraph kept. Do not add vote frames back.
- **The cache definition is softened**: «копия результата вместо нового вычисления; цена — копия может отстать»,
  not «согласие отдавать устаревшие данные». Frame 3 is the deck's one `\statement`.
- **Keylines close all four sections** (18, 29, 44, 52). No `\shout`, no speaker notes, no lab mentions on
  slides.
- **The `[ЛАБА 12 — …]` block is gone from the script**; its content is in `lab/`. The §4 closing
  thought was already the last paragraph, so the last frame is its keyline.
- Labels beside listings are text placed with `\mk` marks (two pdflatex passes). The `jq` listing on 25
  contains `|` and has no escapechar.
- Frame 27 (interleaved log lines) is a table, not terminal output: it is schematic by design.
- Frame 14 says `ValueTask`, the script listing says `Task` (which does not compile). Frame 13
  does not carry the script's «сброс уведомлением» claim. Both are in README «Открытые вопросы».

## How the slides were checked

Scratch `dotnet new web -n HelloWorld`, SDK 10.0.114, `Microsoft.Extensions.Caching.Hybrid` 11.0.0,
OpenTelemetry 1.21.0; not in the repo. Compiled there: frame 14 and the policy on 9 (the
slide's handler body `catalog.All()` is illustrative). Frame 50 compiled in the lab reference. Frame 48
(`AddPostgres`, `Projects.OrdersService`) was not compiled as written; the reference AppHost has the Redis
half. Frame 47's `compose.yaml` was run with Docker Compose v5.6.1: both containers up, `redis-cli ping` →
`PONG`, `psql -d orders -c 'select 1'` → one row.

Real output: 22 (console formatter) and 25 (`jq` over `app.log`, the JSON console formatter with
`IncludeScopes`, one `POST /orders/42`; two records because the scratch logs both the template and the
`LoggerMessage` form). Observed but not shown: output cache returns `Age` on the second request and skips
requests with `Authorization`. The `traceparent` on 39 is assembled from the real trace and span ids of the
same scratch run. The «раз в минуту» the script says for 40 is the OpenTelemetry spec default
(`OTEL_METRIC_EXPORT_INTERVAL`); Aspire's service defaults may shorten it locally.

## Lab

About twenty minutes, three steps: AppHost + ServiceDefaults + Redis `cache`; `HybridCache` on
`GET /orders/{number:int}` with the user in the key, tag `orders`, `RemoveByTagAsync` on `POST`,
and the one break experiment (key without the user); scope `OrderNumber` + one `LoggerMessage`,
read in the dashboard. Leaves the state the chain contract fixes for LAB13: service started
through the AppHost, Redis resource `cache`. Cut from the composer's block: output caching, JSON
formatter, level override by environment, `Meter`, second service. Do not grow it back.

Checked on a stub LAB11-state solution (Aspire **13.6.4**, `AspireUseCliBundle=false`, port 5090),
telemetry read from the dashboard's API. Verified: env vars, 200/200/404, the leak, Redis keys,
log fields, trace difference, tag removal, the extra-task span, three of the five live edits.
**Not verified:** the 13.6.5 template's CLI-bundle first run, the dashboard UI itself (pages and
labels named in the task), the last two live edits. `OrderServed` is logged after
`GetOrCreateAsync` on purpose: inside the factory neither scope nor trace flows.
