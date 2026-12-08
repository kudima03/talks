# Л13. Данные: базы, ADO.NET и EF Core — house rules

Course-wide rules live in [`../../../CLAUDE.md`](../../../CLAUDE.md); read
that first. This file carries only what is specific to Л13.

| File | What it is |
|---|---|
| `L13-data-access.md` | The spoken script. **Source of truth.** |
| `README.md` | Theses with the frame each one lives on; `[—]` = voice only. |
| `slides/L13-data-access-slides.tex` | The deck. One frame per `[СЛАЙД n — …]` cue. |
| `lab/LAB13-task.md`, `lab/LAB13-review.md` | The lab for the student and for whoever accepts it. |

Adding, cutting or reordering a frame means renumbering the cues and the
`**[n]**` tags in the same commit.

## Where this lecture came from

It is two 80-minute lectures merged into one: «Л13. Данные: семейства баз и
ADO.NET» (60 frames) and «Л14. EF Core: модель, миграции, запросы» (59
frames). Their last separate state is on the branches
`docs/lecture-L13-databases-and-ado` and `docs/lecture-L14-ef-core` (PRs #25
and #26, closed unmerged) — go there for a frame or a paragraph that was cut.
Testing, which was Л15, is now Л14, and the course is fourteen lectures.

The merge selected and renumbered; it did not rewrite. Every kept frame is the
original frame, and every kept paragraph is the original paragraph with only
its cross-references changed («в следующей лекции» → «в последнем разделе»,
«из пятнадцатой» → «из следующей»). Written new: two section openers (26, 47),
two keylines (38, 58), and the short bridging paragraphs in the script.

## Shape

- **58 frames**: title 1, §1 2–9, §2 10–25, §3 26–38, §4 39–46, §5 47–58.
  Timings 10 + 25 + 20 + 10 + 15 = 80. The course cap is 60.
- **The split is deliberate: EF Core is the main part** (45 minutes), ADO.NET
  is the foundation under it (25), the choice of a database is the lead-in
  (10). Do not rebalance toward the driver.
- **§3 opens with the bridge**: three pains (27), LINQ → SQL (28), the
  mechanism (29) — and only then EF Core itself (30). It is what makes one
  lecture out of two; keep the bridge before the model.
- **Two `\vote` frames**: 22 (the glued query) and 44 (migrations at startup).
  Frame 42 is the third `[ВОПРОС В ЗАЛ]`: the bad migration under the title
  «Что здесь не так?». Every other question goes by voice — marker removed,
  paragraph kept.
- **Keylines close all five sections** (9, 25, 38, 46, 58). Frame 55 is the
  deck's one `\statement` (the Bugayenko line, with the source under it); the
  «ни один байт снаружи» statement of the old Л13 is voice only, so that
  there is one. No `\shout`, no speaker notes, no lab mentions on slides.
- **Script listings are cut for the slides, not rewritten**: 18 shows only the
  reader part of `ReadForCustomerAsync`; the transaction is split over 20–21;
  the script's one entity + configuration listing is two frames (31, 32); long
  lines are broken so the text labels clear the code. Labels beside listings
  are text placed with `\mk` marks (two pdflatex passes); mark names carry the
  frame number (`f15c1`).
- **Frames 23–24 use `count(*)` and a `::text` cast**, not the script's
  `select *` — see «Открытые вопросы» in `README.md`. Do not align them with
  the script without re-running.
- **The two halves use two scratch schemas**: `orders` with `customer_id` and
  a `products` table on 15–24, `orders` with `customer_email` on 28–54. Left as
  is because the output is real; do not unify by editing listings.
- **Frame 37's tree is ASCII** (indentation, no box-drawing characters); the
  script keeps the drawn tree and its Russian comments, the slide carries them
  as labels.
- A `\colhead` containing «Й» sits lower than its neighbour in `\versus`;
  frame 6's heads («Магазин» / «Лента игры») avoid it.

### Cut in the merge

Voice only now (the paragraph stayed or was condensed, the frame went): the
«какие базы вы знаете» and «интернет-магазин» votes, the other four families,
consistency and scaling, the relational vocabulary and constraints, the pool
per process, the `break` out of a reader, check-in-one-command, where a
parameter does not save, relational algebra, client evaluation (one
paragraph: Л5 promised it for Л13), names and the snake-case
convention, «чего в контексте нет», the singleton vote, «как правильно» for a
migration, compatibility during a rollout, the N+1 vote, reading without
tracking.

Gone from both script and deck: «без схемы», polyglot storage, two `null`s,
paging by key, common `Db*` types, transaction rules beyond «короткая»
(savepoints, retries, row version, pessimistic lock), `select *`,
«IQueryable — это описание SQL»; from EF Core — «чем не
является», «где доверять», the three words (entity / DTO / domain), shadow
properties and the query filter, owned types, key generation, 1:1 and
many:many, the idempotent script as a frame, split queries, `Find` against
`First`, isolation levels and the concurrency token, AOT.

If a slot opens, the first candidates to come back are the concurrency token
(old Л14 frame 53) and zero-downtime migrations (old Л14 frame 38).

## Slides — how they were checked

Nothing was re-run for the merge: the frames are the checked frames of the two
decks, and the merged deck was built and every page looked at.

**Frames 14–24 (driver).** Scratch `dotnet new console -n HelloWorld`, SDK
**10.0.114**, **Npgsql 10.0.3**, **PostgreSQL 18** in a container; not in the
repo. The program takes a mode, so slide commands are `dotnet run -- <mode>`:
14 `leak` (`Maximum Pool Size=3;Timeout=3`; the one-line exception is wrapped
on the slide), 15 `count`, 18–19 `read`, 20–21 `tx` (the exception message is
English on the slide, Russian in the script), 23 `inject`, 24 `param`. SQL on
8 and 28 is text, not run; 28's SQL is the script's, not captured from EF
Core.

**Frames 31–54 (EF Core).** Scratch `dotnet new console -n HelloWorld`: SDK
**10.0.114**, EF Core and `dotnet-ef` **10.0.15**, Npgsql provider **10.0.3**,
`EFCore.NamingConventions` **10.0.1**, PostgreSQL **17** in Docker. Output is
real; `...` marks omitted lines, and one long line on 43 is wrapped by
`breaklines`.

| Frames | How it was checked |
|---|---|
| 34, 51 | `ToQueryString()` with the snake-case convention; 51 omits the leading `-- @email=…` line that 34 shows. |
| 41 | `dotnet ef migrations add / list`. |
| 42, 43 | The script's migration applied for real: `25001: CREATE INDEX CONCURRENTLY cannot run inside a transaction block`. |
| 49 | 100 orders, a command-counting interceptor: 101 commands with lazy-loading proxies, 1 with `Include`. |
| 54 | SQL from the `Database.Command` log, indentation as logged. The scratch entity adds `CreatedAt` and `Cancel()`, which the script's entity listing lacks. |

## Lab

One lab, on EF Core, about twenty-five minutes: three steps (PostgreSQL in the
AppHost plus `Shop.Data` with two configuration classes and the context; a
migration through local `dotnet-ef`, applied by a separate command;
`EfOrderStore` swapped in for `InMemoryOrderStore` by one registration and its
SQL read in the log against the SQL the student wrote down beforehand), one
question per step, one «усложнённый», one «сломайте нарочно» (drop `Include` →
`"total":0`). The task is long because the boilerplate is given as code; do
not grow the main path.

Bare ADO.NET is **not** in the main path — a decision made at the merge. It is
the first optional task: `PgOrderStore` reading with a parameter and a Reader
(the old LAB13 step 2 as written), registered temporarily and compared. The
second optional task is the second migration with the idempotent script.
Dropped from the old LAB13: `schema.sql`, the hand-written transaction in
`AddAsync`, the injection «сломайте нарочно» — they survive as oral questions
in the review file.

Carried forward to Л14 (tests): `Shop.Data`, `ShopDbContext`, `Migrations/`,
`EfOrderStore` (scoped, in `AddOrders()`), resource `postgres`, database
`shopdb`. `PgOrderStore` exists only for students who did the optional task —
**the testing lab must not depend on it**.

Do not reverse without re-running the reference:

- Order number and item key are **shadow properties**, `Customer` is an
  **owned type**, `Order.Id` (the domain `Guid`) is ignored — the domain gains
  only a private constructor. Column names come out as `number`,
  `customer_email`, `customer_name`, `status` and `order_number`, `product`,
  `quantity`, `price` — which is what the optional `PgOrderStore` reads.
- `Microsoft.EntityFrameworkCore.Relational` is referenced explicitly and
  `Design`/`dotnet-ef` are pinned to `10.*`: without the first `Shop.Api`
  fails with `CS1705`; without the pin the .NET 11 packages are picked up.
- `EfOrderStore` lives in `Shop.Api`, so the lab works wherever Л10 put
  `IOrderStore`. `dotnet ef` goes through an `IDesignTimeDbContextFactory` in
  `Shop.Data` and never builds `Shop.Api`.

**The merged lab was not run end to end.** Each half had its own reference
(see `lab/LAB13-review.md`): the AppHost + PostgreSQL + `PgOrderStore` half on
Aspire **13.6.4**, the `Shop.Data` + migration + `EfOrderStore` half on plain
Docker without the AppHost. Neither had JWT or the cache. Not checked: the two
halves together, `$AUTH`, interplay with `HybridCache`, spans on the
dashboard, `PgOrderStore` against the tables the migration creates.
