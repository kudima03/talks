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

The lecture picks up what Л14 §8 left «за рамками курса»: deployment and operation. It is an
infrastructure lecture taught from the service's side — what the image, the process and the probes
must be for an orchestrator to run them — not a Kubernetes course. Kubernetes vocabulary is limited to
the five words of frame 33; Helm, Ingress controllers, operators, service meshes and autoscaling
configuration stay out. Docker Compose is the local tool (Л12), Aspire's own deploy is not covered.

## Shape

- **49 frames**: §1 2–8, §2 9–21, §3 22–29, §4 30–42, §5 43–49. Timings 12/23/15/20/10 = 80.
- **Two `\vote` frames**: 3, 31. The third `[ВОПРОС В ЗАЛ]` (base down — restart?) is voice only and
  leads into frame 37's table.
- **Keylines** close every section: 8, 21, 29, 42, 49. **Statement**: 17 («Образ, который не
  пересобирают, стареет без единого коммита.»).
- **The one `\lo` caution line** is frame 40: «Liveness не проверяет зависимости.» Other `\lo` uses
  are the second side of a comparison or a single word inside a sentence.
- **Ending is the same as every other lecture's**: keyline 49, then a voice-only «Сегодня мы…» recap and
  the lab announcement. No farewell, no contact frame, no speaker notes, no lab mentions on slides.
- Frame 5's title carries the claim («процесс, которому ядро урезало мир») to free height for the
  diagram and the two-column comparison under it.
- Frame 14 is a **filtered excerpt** of the BuildKit output (only the `build` stage steps 3–6 kept); no
  line is altered. Frame 15 drops the trailing spaces Docker prints in the empty `EXTRA` column.
- Frame 26 shows output only; the command is in the aside (256 MiB, `--memory-swap=256m`, three
  `POST /leak?mb=100`). The leading spaces of the GC line are the logger's own indentation.
- Frame 34 is one `kubectl` output split into two columns at `template:`; nothing is cut.
- Frame 47 shows `kubectl rollout` commands **without output**: there was no cluster.
- **The script has no code blocks.** Every listing on a frame is described in its cue and was run in
  scratch; the index row therefore shows 0 listings. Prose is 8 390 words by the index count, just under
  the 8 500 floor, like Л10 and Л14.

## How it was checked (SDK 11.0.101 targeting net10.0, runtime 10.0.16 in the images, Docker Desktop 29.10.1, macOS arm64; scratch projects, not committed)

- `HelloWorld` = `dotnet new web` retargeted to net10.0, plus `InvariantGlobalization`, health checks
  (`Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore` 10.0.16,
  `Npgsql.EntityFrameworkCore.PostgreSQL` 10.0.4), a startup log line `GC limit … MiB, … CPU, server GC …`
  and a `POST /leak?mb=` endpoint for frame 26. The leak endpoint and the extra log field are demo scaffolding
  and are not on any slide.
- 11, 12: `dotnet publish -t:PublishContainer` with the four properties of frame 11 → base
  `aspnet:10.0-noble-chiseled`; without `InvariantGlobalization` → `noble-chiseled-extra`. User 1654 is set
  by the SDK even on the Debian base; a hand-written Dockerfile on `aspnet:10.0` gives root.
- 13, 14: the frame-13 Dockerfile, rebuilt after editing `Program.cs`. Base digest `sha256:b0d2fb52…` on
  frame 7 is the one BuildKit resolved for `aspnet:10.0-noble-chiseled` that day; it will change.
- 15, 16: a separate minimal app (`CreateSlimBuilder`) on four bases; AOT image built on
  `sdk:10.0-noble-aot` into `runtime-deps:10.0-noble-chiseled`, `-r linux-arm64`, `PublishAot` passed to
  `restore` as well (without it the result is silently self-contained, 184 MB).
- 23, 24: exec form on chiseled vs shell form on `aspnet:10.0` (chiseled has no shell); `--timeout 10`
  is explicit because the default `docker stop` here waited about 3 s, not 10.
- 25: `--memory=512m --cpus=1.5`. 12 CPU without a limit = Docker Desktop VM cores.
- 26: Docker Desktop allows swap by default — without `--memory-swap` the container is never OOM-killed.
- 34: `kubectl create deployment … --dry-run=client -o yaml` with `KUBECONFIG=/dev/null`; no cluster.
- 35, 40, 45: the full Deployment + Service manifest (`k8s/helloworld.yaml` in scratch) validated with
  `ghcr.io/yannh/kubeconform -strict -summary -kubernetes-version 1.34.0`: Valid 2, Invalid 0, including
  `preStop: sleep`. **Not applied anywhere**: probe, rollout and pod-shutdown behaviour on 37–47 is from the
  Kubernetes documentation.
- 38, 39: the frame-38 code with a PostgreSQL container on a Docker network; `docker stop db` → ready 503,
  live 200, log line `Health check db with status Unhealthy`.
- 38 aside: Aspire 13.6.4 ServiceDefaults template — `self` check tagged `live`, `/health` and `/alive`
  mapped only in Development.
- Lab: reduced LAB14-state reference (ServiceDefaults, Data with one migration, Api with Redis, HybridCache,
  PostgreSQL, LAB14 analyzers; **no JWT, no tests**) — every output in the review file observed on it. The
  JWT question is answered by reasoning only. The lab against a real LAB10–LAB14 chain has **not** been run.

## Lab

Carries forward the LAB14 solution; adds `/health/live`, a `[LoggerMessage]` startup line, three csproj
properties and `compose.yaml`. About twenty-five minutes: four steps, one question per step, three
experiments that mirror frames 24, 25 and 39. Migration runs from the host with `dotnet ef`, as in LAB13 —
not at service start. Kubernetes is the extra task, checked by schema (kubeconform), cluster optional.

## Open items (the author's call — see «Открытые вопросы» in `README.md`)

1. No Kubernetes cluster was used; frames 37–47 describe documented behaviour, not observed.
2. Output is from Docker Desktop on arm64 (12 CPU, 3 s default stop timeout locally).
3. Built with SDK 11 targeting net10.0; SDK-version lines (image history) kept off the slides.
4. Server GC heap-count adaptation in small containers (frame 27) is from the .NET docs, not measured.
5. Latin Modern fallback not checked.
