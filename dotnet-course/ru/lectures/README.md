# Лекции курса «.NET: от установки до веб-сервиса»

Пятнадцать устных сценариев по 80 минут. Каждая лекция лежит в своём подкаталоге.
Источник структуры и тезисов: [../course-structure.md](../course-structure.md) и [../lecture-notes.md](../lecture-notes.md);
общие правила оформления — [../../CLAUDE.md](../../CLAUDE.md).

## Что лежит в каталоге лекции

- `Lnn-*.md` — устный сценарий, источник истины.
- `README.md` — тезисы с номером кадра, на котором живёт каждый; `[—]` — тезис идёт голосом.
- `slides/` — колода: один кадр на каждую пометку `[СЛАЙД n — …]` сценария. Сборка — `make` в этой папке.
- `lab/` — лабораторная: `LABnn-task.md` выдаётся студенту, `LABnn-review.md` — заметки принимающему.
- `CLAUDE.md` — рабочие заметки по лекции: форма колоды, что и как проверялось.

## Пометки в тексте

- `[СЛАЙД n — …]` — что на слайде в этом месте. Пометки пронумерованы подряд, каждой соответствует ровно один
  кадр колоды; спикер не делает лайв-кодинг, весь код и вывод показываются слайдами.
- `[ВОПРОС В ЗАЛ]` — спикер ждёт реакции зала.
- `[ПАУЗА]` — дать залу подумать; это не слайд.

## Лекции

| № | Лекция | Разделов | Кадров | Листингов | Слов прозы | Материалы |
|---|---|---|---|---|---|---|
| L01 | [Л1. Платформа .NET и dotnet CLI](L01-platform/L01-platform.md) | 6 | 37 | 12 | 8 125 | [тезисы](L01-platform/README.md) · [слайды](L01-platform/slides/L01-platform-slides.tex) · [лабораторная](L01-platform/lab/LAB01-task.md) |
| L02 | [Л2. Сборки, модели поставки и память](L02-assemblies-and-memory/L02-assemblies-and-memory.md) | 5 | 31 | 5 | 9 216 | [тезисы](L02-assemblies-and-memory/README.md) · [слайды](L02-assemblies-and-memory/slides/L02-assemblies-and-memory-slides.tex) · [лабораторная](L02-assemblies-and-memory/lab/LAB02-task.md) |
| L03 | [Л3. C#: философия языка и система типов](L03-csharp-philosophy/L03-csharp-philosophy.md) | 5 | 30 | 6 | 6 676 | [тезисы](L03-csharp-philosophy/README.md) · [слайды](L03-csharp-philosophy/slides/L03-csharp-philosophy-slides.tex) · [лабораторная](L03-csharp-philosophy/lab/LAB03-task.md) |
| L04 | [Л4. C#: конструкции, делегаты и ошибки](L04-csharp-constructs/L04-csharp-constructs.md) | 5 | 49 | 6 | 7 760 | [тезисы](L04-csharp-constructs/README.md) · [слайды](L04-csharp-constructs/slides/L04-csharp-constructs-slides.tex) · [лабораторная](L04-csharp-constructs/lab/LAB04-task.md) |
| L05 | [Л5. C#: коллекции, IEnumerable и LINQ](L05-collections-and-linq/L05-collections-and-linq.md) | 5 | 72 | 37 | 10 060 | [тезисы](L05-collections-and-linq/README.md) · [слайды](L05-collections-and-linq/slides/L05-collections-and-linq-slides.tex) · [лабораторная](L05-collections-and-linq/lab/LAB05-task.md) |
| L06 | [Л6. C#: ресурсы, файлы и асинхронность](L06-resources-and-async/L06-resources-and-async.md) | 2 | 55 | 12 | 8 208 | [тезисы](L06-resources-and-async/README.md) · [слайды](L06-resources-and-async/slides/L06-resources-and-async-slides.tex) · [лабораторная](L06-resources-and-async/lab/LAB06-task.md) |
| L07 | [Л7. Веб-фундамент: HTTP и стили взаимодействия](L07-web-fundamentals/L07-web-fundamentals.md) | 4 | 67 | 5 | 8 773 | [тезисы](L07-web-fundamentals/README.md) · [слайды](L07-web-fundamentals/slides/L07-web-fundamentals-slides.tex) · [лабораторная](L07-web-fundamentals/lab/LAB07-task.md) |
| L08 | [Л8. ASP.NET Core: хост и конвейер запроса](L08-host-and-pipeline/L08-host-and-pipeline.md) | 5 | 45 | 6 | 8 299 | [тезисы](L08-host-and-pipeline/README.md) · [слайды](L08-host-and-pipeline/slides/L08-host-and-pipeline-slides.tex) · [лабораторная](L08-host-and-pipeline/lab/LAB08-task.md) |
| L09 | [Л9. Эндпоинты, контракт и JSON](L09-endpoints-and-json/L09-endpoints-and-json.md) | 5 | 48 | 14 | 8 901 | [тезисы](L09-endpoints-and-json/README.md) · [слайды](L09-endpoints-and-json/slides/L09-endpoints-and-json-slides.tex) · [лабораторная](L09-endpoints-and-json/lab/LAB09-task.md) |
| L10 | [Л10. DI, конфигурация и исходящие вызовы](L10-di-and-configuration/L10-di-and-configuration.md) | 4 | 55 | 9 | 8 179 | [тезисы](L10-di-and-configuration/README.md) · [слайды](L10-di-and-configuration/slides/L10-di-and-configuration-slides.tex) · [лабораторная](L10-di-and-configuration/lab/LAB10-task.md) |
| L11 | [Л11. Безопасность: аутентификация и авторизация](L11-security/L11-security.md) | 5 | 58 | 4 | 8 505 | [тезисы](L11-security/README.md) · [слайды](L11-security/slides/L11-security-slides.tex) · [лабораторная](L11-security/lab/LAB11-task.md) |
| L12 | [Л12. Кэширование, логирование и наблюдаемость](L12-caching-and-observability/L12-caching-and-observability.md) | 4 | 52 | 4 | 9 099 | [тезисы](L12-caching-and-observability/README.md) · [слайды](L12-caching-and-observability/slides/L12-caching-and-observability-slides.tex) · [лабораторная](L12-caching-and-observability/lab/LAB12-task.md) |
| L13 | [Л13. Данные: базы, ADO.NET и EF Core](L13-data-access/L13-data-access.md) | 5 | 57 | 11 | 9 213 | [тезисы](L13-data-access/README.md) · [слайды](L13-data-access/slides/L13-data-access-slides.tex) · [лабораторная](L13-data-access/lab/LAB13-task.md) |
| L14 | [Л14. Тестирование и качество](L14-testing/L14-testing.md) | 8 | 58 | 6 | 8 395 | [тезисы](L14-testing/README.md) · [слайды](L14-testing/slides/L14-testing-slides.tex) · [лабораторная](L14-testing/lab/LAB14-task.md) |
| L15 | [Л15. Контейнер и оркестратор: от образа до публикации](L15-containers-and-orchestration/L15-containers-and-orchestration.md) | 5 | 49 | 0 | 7 329 | [тезисы](L15-containers-and-orchestration/README.md) · [слайды](L15-containers-and-orchestration/slides/L15-containers-and-orchestration-slides.tex) · [лабораторная](L15-containers-and-orchestration/lab/LAB15-task.md) |

Кадров в колоде столько же, сколько пометок `[СЛАЙД n — …]` в сценарии. Листинги — блоки кода в сценарии; на
слайдах их может быть больше или меньше. Слова прозы считаются без кода, таблиц и пометок; ориентир —
8 500–10 000 на лекцию.

Л13 собрана из двух лекций про данные — про голый драйвер и про EF Core, — поэтому тестирование стало Л14.
Л15 — поставка и эксплуатация: образ, процесс в контейнере, оркестратор, публикация. В её сценарии нет блоков
кода: каждый листинг кадра описан в пометке `[СЛАЙД n — …]` и проверен запуском.
