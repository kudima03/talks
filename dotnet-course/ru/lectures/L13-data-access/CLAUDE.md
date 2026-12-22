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
Testing, which was Л15, is now Л14, and the course was then fourteen lectures (Л15 was added later).

The merge selected and renumbered; it did not rewrite. Every kept frame is the
original frame, and every kept paragraph is the original paragraph with only
its cross-references changed («в следующей лекции» → «в последнем разделе»,
«из пятнадцатой» → «из следующей»). Written new: two section openers (25, 45),
two keylines (37, 57), and the short bridging paragraphs in the script.

### After the merge (author's review)

- **Frame 4 is new**: «Модель данных: один заказ в пяти семействах» — the same
  order as rows of two tables, one nested document, a key and bytes, separate
  columns, nodes and edges. It is a drawing, not captured output. Its script
  paragraphs (what is stored as a whole, where the relation lives, who knows
  the structure) replace the one-paragraph tour of the other four families.
- **Two frames were removed at the author's request**: «Два ответа» (shop /
  game feed, was 6) and «Поток строк» (the run output of the reader, was 19).
  Their paragraphs stay in the script as voice. So did the «не держать весь
  HTTP-запрос» item of frame 13: gone from the slide, still said aloud.
- **The register of the slides is strict.** Slide text is formal: no
  metaphors and no colloquialisms («без магии», «грабли», «боли», «поездки»,
  the taxi), no «вы» / «ваш код» on a slide, titles that name the subject
  («Критерии выбора», «Число обращений к базе», «Найдите ошибки»). The script
  stays spoken and keeps its images. Do not bring the old wording back onto a
  slide.
- **The entity on frame 31 is flat on purpose** (author's decision): public
  `get; set;` properties and nothing else — no constructors, no methods, no
  `private set`. The slide shows `Order` only; the script's listing also has
  `OrderItem`. `Email` is `readonly record struct Email(string Value)` in the
  check. Consequences that were followed through: frame 54's «было» assigns
  `order.Status` instead of calling `Cancel()`, frame 55 says «проверить
  правило и изменить», the script no longer argues from «методы сущности».
- **Three more frames were removed at the author's request**: «Соглашения»,
  the full bad-migration listing «Найдите ошибки», and the Bugayenko
  `\statement`. Paragraphs stay as voice; the migration listing in the script
  now sits under frame 41 «Три ошибки», which shows its two commands.
- **Three frames were added to give EF Core more structure and depth**: 30
  «Из чего состоит EF Core» (the map: model, context, queries, migrations over
  the provider and ADO.NET), 51 «Состояния сущности» (how tracking works,
  before 52 says why not to lean on it) and 53 «Конкурентное изменение» (the
  old Л14 frame «Транзакции и гонки», reworded, without the isolation bullet).
- **Frame 28 is a vertical two-way diagram**: the query goes down to the
  driver, the result comes back up. Frame 48 carries a label on almost every
  line of the listing.

## Shape

- **57 frames**: title 1, §1 2–9, §2 10–24, §3 25–37, §4 38–44, §5 45–57.
  Timings 10 + 25 + 20 + 10 + 15 = 80. The course cap is 60.
- **The split is deliberate: EF Core is the main part** (45 minutes), ADO.NET
  is the foundation under it (25), the choice of a database is the lead-in
  (10). By word count the lecture now runs over eighty minutes — see «Открытые
  вопросы». Do
  not rebalance toward the driver.
- **§3 opens with the bridge**: three drawbacks of hand-written code (26),
  LINQ → SQL (27), the mechanism (28) — and only then EF Core itself (29) and its map (30). It is what makes one
  lecture out of two; keep the bridge before the model.
- **Two `\vote` frames**: 21 (the concatenated query) and 42 (migrations at
  startup). They are the script's only two `[ВОПРОС В ЗАЛ]` markers. Every other question goes by voice — marker removed,
  paragraph kept.
- **Keylines close all five sections** (9, 24, 37, 44, 57). There is no
  `\statement` and no `\shout`, no speaker notes, no lab mentions on slides.
- **Script listings are cut for the slides, not rewritten**: 18 shows only the
  reader part of `ReadForCustomerAsync`; the transaction is split over 19–20;
  the script's one entity + configuration listing is two frames (31, 32); long
  lines are broken so the text labels clear the code. Labels beside listings
  are text placed with `\mk` marks (two pdflatex passes); mark names carry the
  frame number the frame had at the merge (`f20x1` now sits on frame 19) —
  they only have to be unique, do not rename them.
- **Frames 22–23 use `count(*)` and a `::text` cast**, not the script's
  `select *` — see «Открытые вопросы» in `README.md`. Do not align them with
  the script without re-running.
- **The two halves use two scratch schemas**: `orders` with `customer_id` and
  a `products` table on 15–23, `orders` with `customer_email` on 27–54. Left as
  is because the output is real; do not unify by editing listings.
- **Frame 36's tree is ASCII** (indentation, no box-drawing characters); the
  script keeps the drawn tree and its Russian comments, the slide carries them
  as labels.
- A `\colhead` containing «Й» sits lower than its neighbour in `\versus`;
  choose heads without it.

### Cut in the merge

Voice only now (the paragraph stayed or was condensed, the frame went): the
«какие базы вы знаете» and «интернет-магазин» votes, the shop / game-feed pair of answers, consistency
and scaling, the relational vocabulary and constraints, the pool per process, the reader's run output, the `break` out of a reader,
the conventions, the bad migration in full, the Bugayenko line, check-in-one-command, where a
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
`First`, isolation levels, AOT.

If a slot opens, the first candidate to come back is zero-downtime migrations
(old Л14 frame 38).

## Slides — how they were checked

Nothing was re-run for the merge or for the rewording that followed: the
frames are the checked frames of the two decks with their prose reworded,
frames 4, 28 and 30 are drawings. The frames that depend on the entity were
re-run when it became flat (below). The deck was built and every page looked
at after each change.

**Frames 14–23 (driver).** Scratch `dotnet new console -n HelloWorld`, SDK
**10.0.114**, **Npgsql 10.0.3**, **PostgreSQL 18** in a container; not in the
repo. The program takes a mode, so slide commands are `dotnet run -- <mode>`:
14 `leak` (`Maximum Pool Size=3;Timeout=3`; the one-line exception is wrapped
on the slide), 15 `count`, 18 `read` (its run output was on the frame
cut later), 19–20 `tx` (the exception message is English on the slide, Russian
in the script), 22 `inject`, 23 `param`. SQL on 8 and 27 is text, not run;
27's SQL is the script's, not captured from EF
Core.

**Frames 31–54 (EF Core), first runs.** Scratch `dotnet new console -n HelloWorld`: SDK
**10.0.114**, EF Core and `dotnet-ef` **10.0.15**, Npgsql provider **10.0.3**,
`EFCore.NamingConventions` **10.0.1**, PostgreSQL **17** in Docker. Output is
real; `...` marks omitted lines, and one long line on 41 and one on 49 are wrapped by
`breaklines`.

| Frames | How it was checked |
|---|---|
| 33, 49 | `ToQueryString()` with the snake-case convention; 49 omits the leading `-- @email=…` line that 33 shows. Re-run, see below. |
| 40 | `dotnet ef migrations add / list`. |
| 41 | The script's migration applied for real: `25001: CREATE INDEX CONCURRENTLY cannot run inside a transaction block`. |
| 47 | 100 orders, a command-counting interceptor: 101 commands with lazy-loading proxies, 1 with `Include`. **Not re-run** with the flat entity: a `sealed` class with non-virtual navigations cannot be proxied, so this output belongs to the earlier scratch entity. |
| 54 | SQL from the `Database.Command` log, indentation as logged. Re-run, see below. |

**Re-run for the flat entity (frames 31, 33, 49, 51, 53, 54).** Scratch
console project, not in the repo: SDK **11.0.100**, runtime **11.0.0**
(`net11.0` — the only runtime on the machine), EF Core **10.0.15**, Npgsql
provider **10.0.4**, `EFCore.NamingConventions` **10.0.1**, PostgreSQL **18**
in Docker. The flat `Order` / `OrderItem` compile with the configuration of
frame 32 as written. `ToQueryString()` for 33 and 49: the SQL gained
`o.created_at`, nothing else changed. 51: `context.Entry(order).State`
printed `Unchanged`, `Modified`, `Unchanged`, and the log shows the one-column
`UPDATE`; `Added` and `Deleted` gave `INSERT … RETURNING id` and `DELETE` in
one batch. 53: two contexts on one row with `IsRowVersion()` — the `UPDATE`
with `xmin` as on the slide, then `DbUpdateConcurrencyException`. 54: both
ways run; the `ExecuteUpdateAsync` SQL is the one on the slide.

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
