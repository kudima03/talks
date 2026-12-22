# Л15. Контейнер и оркестратор — house rules

Course-wide rules live in [`../../../CLAUDE.md`](../../../CLAUDE.md); read that first. This file
carries only what is specific to Л15.

| File | What it is |
|---|---|
| `L15-containers-and-orchestration.md` | The spoken script. **Source of truth.** |
| `README.md` | Theses with the frame each one lives on; `[—]` = voice only. |
| `slides/L15-containers-and-orchestration-slides.tex` | The deck. One frame per `[СЛАЙД n — …]` cue. |
| `lab/LAB15-task.md`, `lab/LAB15-review.md` | The lab for the student and for whoever accepts it. |

Adding, cutting or reordering a frame means renumbering the cues and the README tags in one commit.

## Scope

The lecture picks up what Л14 §8 announces as the next lecture: deployment and operation. It is an
infrastructure lecture taught from the service's side — what the image, the process and the health
checks must be for an orchestrator to run them — not a Kubernetes course. Kubernetes vocabulary is
limited to the five words of frames 32–33 (cluster, node, Pod, Deployment, Service); ReplicaSet, Helm,
Ingress controllers, operators, service meshes and autoscaling configuration stay out. Docker Compose is
the local tool (Л12), Aspire's own deploy is not covered.

## Settled by the author's review — do not reverse

- **No jargon.** Technical wording only: an image is «запускают», «передают», «загружают», never «едет»;
  a tag is «изменяемая ссылка», not «табличка»; production, not «прод».
- **No tour of concrete base images** (Debian, Alpine, chiseled, sizes per base). The deck uses the default
  `aspnet:10.0` and says only «базовый образ».
- **No frame on the container user.** User 1654 is one line on frame 14, `USER $APP_UID` one line on 15.
- **Stopping is one frame (22): graceful shutdown.** No exec/shell-form comparison, no PID 1 details, no
  `preStop` timeline.
- **«Экземпляр», not «под».** Pod is introduced once, on frame 32, in Latin script, as «один экземпляр
  сервиса»; everything else says «экземпляр».
- **The orchestrator is shown in diagrams.** The generated manifest (35) stays; the probes are a timeline
  (41), not YAML — the YAML is in the lab's extra task.
- **«Публикация» means the new version reaching users.** `dotnet publish` is always named as the command.

## Shape

- **50 frames**: §1 2–10, §2 11–20, §3 21–28, §4 29–43, §5 44–49, closing 50. Timings 17/17/13/23/10 = 80.
- **Two `\vote` frames**: 3, 30. The third `[ВОПРОС В ЗАЛ]` (database down — restart?) is voice only and
  leads into frame 38.
- **Keylines** close every section: 10, 20, 28, 43, 49. **Statement**: 17.
- **The one `\lo` caution line** is frame 41: «Liveness не проверяет зависимости.» Other `\lo` uses are the
  second side of a comparison or a single word inside a sentence.
- **This lecture closes the course** (author's request): keyline 49, a voice-only «Сегодня мы…» recap and
  the lab announcement, then one frame (50): «Спасибо за прослушивание моего курса!» with Telegram and
  e-mail. No other lecture has this ending. No speaker notes, no lab mentions on slides.
- `slides/img/telegram-qr.png` is a copy of the one in Л1; if the contact changes, change both.
- Layers take two frames: 7 is what a layer is (and the read/write/delete rules), 8 is what it is for.
  Frame 19 relies on the delete rule of 7; frame 16 on the cache point of 8.
- Frames 24–26 are one argument: two limits, then each limit hit in turn. The bars are to scale.
- Frame 16 is a **filtered excerpt** of the BuildKit output (only the `build` stage steps 3–6 kept); no
  line is altered. Frame 13 lets the listing wrap one long line.
- Frame 35 is one `kubectl` output split into two columns at `template:`; nothing is cut.
- Frame 47 shows `kubectl rollout` commands **without output**: there was no cluster.
- **The script has no code blocks.** Every listing on a frame is described in its cue; the index row
  therefore shows 0 listings. Prose is about 7 300 words, under the 8 500 floor.

## How it was checked

Docker 29.1.3 on Linux x64, SDK 11.0.100 targeting net10.0, runtime 10.0.16 in the images; scratch
projects, not committed. Exceptions are marked.

- `HelloWorld` = `dotnet new web` retargeted to net10.0, plus a startup log line `GC limit … MiB, … CPU`, a
  `POST /leak?mb=` endpoint (25, 26) and a three-second `GET /slow` (22). The endpoints are demo scaffolding
  and are not on any slide.
- 4: `uname -r` is identical on the host and in the container.
- 5: `docker top` gives PID 1322901, `/proc/1/cmdline` inside is the same `dotnet`. `/proc/1/ns` differs from
  the host in cgroup, ipc, mnt, net, pid, uts and is **the same** in `user` and `time`.
- 8: two Dockerfile builds one line apart: 9 layers, 1 differs. Layer sizes from `docker history`: OS
  87.7 + 45.7 MB, runtime 83.2 + 27.5 MB, application 147 kB. An SDK-built pair: 8 layers, 1 differs.
- 9: digest `sha256:48d99854…` is what `aspnet:10.0` resolved to that day; it will change.
- 13, 14: `dotnet publish -t:PublishContainer` with the two properties of frame 13. User 1654 is set by the
  SDK; a hand-written Dockerfile on `aspnet:10.0` without `USER` gives root.
- 22: `docker stop` during a `GET /slow`: the response is 200, then `Exited (0)`.
- 23: `--memory=512m --cpus=1.5`; inside, `cpu.max` is `150000 100000` — the 150 ms per 100 ms of the diagram.
  The 75 + 25 ms split is arithmetic for two busy threads, not a measurement. Without limits: 12 CPU, 38328 MiB (37 GiB).
- 25, 26: `--memory=256m --memory-swap=256m`, three `POST /leak?mb=100`; frame 26 adds
  `DOTNET_GCHeapHardLimit=0x20000000`. After frame 25 `GET /` still answers 200.
- 27: `--read-only` — starts and answers.
- 35: `kubectl create deployment … --dry-run=client -o yaml` with `KUBECONFIG=/dev/null`; no cluster.
- 36: part of a full Deployment + Service manifest validated with `ghcr.io/yannh/kubeconform -strict
  -kubernetes-version 1.34.0`, probes included. **Not applied anywhere**: behaviour on 34, 37, 38, 41, 42, 45
  and 47 is from the Kubernetes documentation.
- 39, 40: the frame-39 code with a PostgreSQL container; `docker stop db` → ready 503, live 200 (Docker
  Desktop, macOS arm64).
- 39 aside: Aspire 13.6.4 ServiceDefaults template — `self` check tagged `live`, `/health` and `/alive`
  mapped only in Development.
- Lab: reduced LAB14-state reference (ServiceDefaults, Data with one migration, Api with Redis, HybridCache,
  PostgreSQL, LAB14 analyzers; **no JWT, no tests**), macOS arm64. The JWT question is answered by reasoning
  only. That run used another base image; what was not re-run on the default base is marked in the review
  file. The lab against a real LAB10–LAB14 chain has **not** been run.

## Lab

Carries forward the LAB14 solution; adds `/health/live`, a `[LoggerMessage]` startup line, a csproj property
and `compose.yaml`. About twenty-five minutes: four steps, one question per step, three experiments that
mirror frames 22, 23 and 40. Migration runs from the host with `dotnet ef`, as in LAB13 — not at service
start. Kubernetes is the extra task, checked by schema (kubeconform), cluster optional.

## Open items

The author's call — see «Открытые вопросы» in `README.md`.
