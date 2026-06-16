# Учебная программа по Python на базе проекта

Статус: active.

Дата: 2026-06-16.

## Методическая заметка

Обучение в рабочем проекте должно быть привязано к реальным изменениям: прочитать существующий путь данных, сформулировать инварианты, добавить или изменить тест, внести минимальную правку, проверить контракты и обновить документацию. Такой цикл быстрее переводит знание синтаксиса в инженерную привычку: думать о данных, правах, отказах, сопровождении и последствиях изменений.

## Исходные условия

У владельца уже есть опыт JavaScript, PHP, SQL и профильное образование. Поэтому программа не тратит время на базовые алгоритмы, переменные, циклы и общие структуры управления. Базовый Python изучается как новый язык и runtime, а общие алгоритмические темы рассматриваются только на senior-уровне: сложность запросов, индексы, графы, очереди, кэширование, согласованность, конкурентность и надежность.

Проект используется как основная учебная среда:

- Django 5.2 monorepo;
- домены в `apps/`;
- декларативные контракты в `contracts/`;
- runtime-данные в `data/`;
- AI runtime и gateway-контур;
- память, ingestion, аналитика, уведомления и deployment-документация;
- обязательные проверки через `make check`, `make test`, `make contracts` и e2e по крупным сценариям.

## Лучшие практики, на которых строится программа

1. Читать проект перед изменением. В Python важна согласованность с локальным стилем: PEP 8 прямо ставит согласованность внутри проекта выше механического следования внешнему стилю.
2. Держать среду воспроизводимой. Использовать `.venv`, зависимости проекта и команды `Makefile`, не смешивать системный Python и проектные пакеты.
3. Писать маленькие изменения через проверяемые границы. В этом проекте запись состояния должна идти через доменные `services.py`, чтение через selectors/querysets, права через policies, AI-действия через gateway и audit.
4. Проверять поведение, а не реализацию. Unit-тесты нужны для локальных правил, integration/e2e - для связки view/service/contract/audit/runtime.
5. Отделять код от данных. Git хранит `apps/`, `contracts/`, `templates/`, `static/`; изменяемое состояние хранится в `data/`.
6. Фиксировать существенные решения в ADR. План объясняет порядок работ, ADR объясняет почему выбран именно такой подход.
7. Проектировать security и privacy как часть обычной разработки. Для web-проекта минимальная опора - Django security docs и OWASP ASVS.
8. Оптимизировать после измерения. Для Django это означает знать ORM, ленивые QuerySet, индексы, транзакции, кэширование, профилирование запросов и фактические p50/p95.
9. Не делать учебные изменения обходными. Личные учебные материалы остаются в `learning/`, временные скрипты и логи - в `.local/`; в кодовую базу попадают только реальные полезные изменения.

## Учебный цикл одной задачи

Каждая учебная задача выполняется по одному шаблону:

1. Прочитать `README.md`, `AGENTS.md`, `PROJECT_STRUCTURE.yaml` и профильный guide/ADR.
2. Найти путь данных: model -> service/selector/policy -> view/tool/command -> test.
3. Записать краткую гипотезу: что меняется, какие инварианты нельзя нарушить, какие проверки нужны.
4. Сначала добавить или уточнить тест, если поведение уже понятно.
5. Сделать минимальную правку в существующем стиле.
6. Запустить targeted проверки.
7. Обновить документацию или явно зафиксировать, почему она не нужна.
8. В конце записать личную заметку в `learning/notes/`: что было непонятно, что проверено, какие вопросы остались.

## Этап 1. Обзор Python как языка

Цель: понять, как устроена Python-программа: из чего состоят файлы, как читается синтаксис, как запускается код и чем Python отличается от JavaScript/PHP на уровне повседневной разработки.

Что изучить:

- Python interpreter, `.py` файл, модуль, пакет, `__init__.py`, импорт и точка входа;
- отступы как часть синтаксиса, блоки кода, комментарии, docstring;
- имена, присваивание, ссылки на объекты, изменяемые и неизменяемые значения;
- базовые типы: `int`, `float`, `bool`, `str`, `list`, `tuple`, `dict`, `set`, `None`;
- выражения, операторы, truthiness, сравнение, `is` против `==`;
- управляющие конструкции: `if`, `for`, `while`, `match`, `break`, `continue`, `return`;
- функции: обычные и keyword-only аргументы, default values, `*args`, `**kwargs`;
- comprehensions и генераторы как идиоматичный способ обработки коллекций;
- исключения, `try/except/finally`, context managers и `with`;
- классы, методы, `self`, наследование без глубокого ухода в ООП-теорию;
- type hints как документация границ: `Optional`, `Literal`, `Protocol`, `TypedDict`, generics;
- стандартная библиотека, которая уже встречается в проекте: `pathlib`, `json`, `datetime`, `zoneinfo`, `logging`, `dataclasses`, `Enum`.

Практика до погружения в проект:

- запустить короткие примеры через `.venv/bin/python -c "<код>"` или интерактивный Python;
- написать в `learning/notes/python-language-overview.md` личную шпаргалку по синтаксису;
- отдельно выписать отличия от JavaScript/PHP: отступы, truthiness, исключения, imports, изменяемость, типовые подсказки;
- прочитать `manage.py` только как пример минимальной Python-точки входа.

Проверка уровня:

- понятно, чем модуль отличается от пакета;
- можно прочитать функцию, класс, импорт и обработку исключения без подсказок;
- понятно, почему изменяемые default arguments опасны;
- можно объяснить, что делает `if __name__ == "__main__"`;
- типовые подсказки воспринимаются как контракт чтения кода, а не как замена тестам.

## Этап 2. Обзор проекта через Python

Цель: понять структуру этого репозитория и увидеть, как она связана с Python: какие папки являются пакетами, где запускается Django, где живут приложения, команды, тесты и настройки.

Что изучить:

- `README.md`, `AGENTS.md`, `PROJECT_STRUCTURE.yaml`;
- `manage.py` как вход в Django CLI;
- `config/settings.py`, `config/urls.py`, `config/asgi.py`, `config/wsgi.py`;
- `INSTALLED_APPS` и связь с папками в `apps/`;
- Django-приложение как Python-пакет: `models.py`, `services.py`, `selectors.py`, `policies.py`, `views.py`, `urls.py`, `tests.py`, `management/commands/`;
- migrations как Python-файлы изменения схемы;
- `requirements.txt`, `.venv`, `Makefile`, `pytest.ini`;
- `contracts/` как данные, которые читает Python-код;
- `services/agent_runtime/` как отдельный Python runtime рядом с Django;
- правила `.desc.json` и `make gen-struct`.

Практика в проекте:

- поднять `.venv` и зависимости, если среда еще не готова;
- выполнить `make check`, `make contracts`, один выборочный `make test TEST_SCOPE=<app>.tests`;
- составить в `learning/notes/project-python-map.md` карту: точка входа -> настройки -> приложения -> доменные модули -> тесты;
- пройти один простой путь чтения, например `config/urls.py` -> `apps/workorders/urls.py` -> `views.py` -> `selectors.py`;
- выбрать один существующий тест и объяснить, какую бизнес-гарантию он проверяет.

Проверка уровня:

- можно найти владельца любого сценария по `PROJECT_STRUCTURE.yaml`;
- понятно, когда править `apps/`, `contracts/`, `data/contracts/`, `docs/adr/`, `docs/planning/`;
- понятно, как Django-команда `manage.py` находит настройки и приложения;
- проверки запускаются без записи временных файлов в корень проекта.

## Этап 3. Django: базовый рабочий слой

Цель: понимать обычный пользовательский путь в проекте и безопасно менять маленькие сценарии.

Что изучить:

- Django app, model, migration, admin, form, view, template, URL;
- QuerySet, lazy evaluation, `select_related`, `prefetch_related`;
- forms validation и серверная проверка входных данных;
- messages, redirects, status codes;
- management commands;
- migrations workflow и проверка `makemigrations --check --dry-run`.

Практика в проекте:

- взять один read-only сценарий в `workorders` или `inventory`;
- пройти путь от URL до selector/service и шаблона;
- добавить небольшой фильтр, колонку или проверку доступа только после теста;
- обновить view/unit tests по затронутому сценарию.

Проверка уровня:

- изменение проходит через существующий service/selector/policy слой;
- миграция создается только при реальном изменении модели;
- тест проверяет пользовательское поведение, а не внутреннее имя переменной.

## Этап 4. Тестирование и качество

Цель: научиться выбирать правильный уровень проверки и не бояться менять код.

Что изучить:

- `unittest`/Django TestCase и текущий проектный запуск через `manage.py test`;
- pytest good practices: изоляция среды, discovery, осмысленные fixtures;
- разница unit, integration, e2e;
- negative tests: отказ в доступе, неверные данные, истекшее подтверждение, пустой результат;
- `git diff --check`, `py_compile`, `make test-fast`, `.local/` для артефактов.

Практика в проекте:

- для одного существующего сценария добавить отрицательный тест;
- для одного service добавить тест идемпотентности или атомарности;
- для UI-сценария прочитать существующий Playwright-тест и объяснить, где его стоит применять, а где достаточно Django Client.

Проверка уровня:

- для каждой правки выбран минимальный достаточный набор проверок;
- крупный сценарий имеет e2e через HTTP/UI/API/management command;
- тесты не зависят от реального LLM, внешних сервисов и локального состояния пользователя.

## Этап 5. Данные, ORM и транзакции

Цель: использовать SQL-опыт внутри Django без обхода ORM и проектных границ.

Что изучить:

- QuerySet как отложенный запрос;
- `annotate`, `aggregate`, `Subquery`, `Exists`, constraints, indexes;
- `transaction.atomic`, блокировки и race conditions;
- data migrations и обратимость;
- PostgreSQL как основное хранилище, SQLite как legacy/dev fallback;
- explain-планы и N+1.

Практика в проекте:

- найти один потенциальный N+1 в read-сценарии и подтвердить его тестом или измерением;
- добавить индекс только при понятном запросе и ожидаемой пользе;
- разобрать одну миграцию с backfill и записать риски rollback;
- сделать dry-run одной memory/analytics management command и объяснить, какие таблицы она трогает.

Проверка уровня:

- raw SQL используется только при ясной необходимости и с параметрами;
- изменение схемы сопровождается тестом и планом миграции данных;
- оптимизация объясняется фактическим запросом, а не предположением.

## Этап 6. Архитектура проекта и доменные границы

Цель: мыслить не файлами, а границами ответственности.

Что изучить:

- `services.py` как write-path;
- selectors/querysets как read-path;
- policies как единая точка проверки прав;
- contracts как декларативные правила;
- ADR как фиксация причин решения;
- workflow-пакеты для сложных работ;
- source adapters и `SourceObjectEnvelope`.

Практика в проекте:

- взять один сценарий AI/tool/UI и проверить, не обходит ли он service layer;
- описать один маленький ADR draft в `learning/notes/adr-draft.md` без добавления в `docs/adr/`, если решение учебное;
- реализовать небольшой contract-backed rule только после согласования реальной ценности;
- обновить `.desc.json` и `PROJECT_STRUCTURE.yaml` при добавлении важного файла.

Проверка уровня:

- новая логика не превращается в God Object;
- AI runtime не получает прямой доступ к Django-моделям;
- runtime-изменения не пишутся в `contracts/` вместо `data/contracts/`;
- понятно, когда нужен ADR, а когда достаточно guide/backlog.

## Этап 7. Security, privacy и DevSecOps

Цель: делать безопасные изменения по умолчанию.

Что изучить:

- Django security: validation, CSRF, XSS, SQL injection, host headers, sessions, HTTPS;
- OWASP ASVS как проверяемый список требований;
- секреты, `.env`, deployment silos, service accounts;
- audit logs, request id, trace id, безопасные ошибки;
- fail-closed authorization;
- privacy pipeline памяти и ограничения ingestion.

Практика в проекте:

- провести ревью одного view/tool на fail-closed поведение;
- добавить negative test на доступ к чужому объекту или неверную роль;
- проверить, что ошибка не пишет секреты, prompt или полный actor context в лог;
- разобрать `docs/deployment/MEMORY_DEPLOYMENT.md` и один deployment guide.

Проверка уровня:

- пользовательский ввод валидируется на сервере;
- права проверяются в одном месте, а не только в шаблоне;
- секреты и host-specific конфигурация не попадают в Git;
- security-риски фиксируются в тестах, документации или ADR.

## Этап 8. Фоновые задачи, интеграции и надежность

Цель: проектировать работу, которая переживает сбои, повторы и внешние ошибки.

Что изучить:

- outbox/job record pattern;
- idempotency key, retry, backoff, dead-letter/manual review;
- external connectors, landing zone, source adapters;
- атомарная запись через `.tmp` + `os.replace`;
- worker commands и операционные runbook;
- наблюдаемость: structured logs, metrics, p50/p95, error budget.

Практика в проекте:

- разобрать `docs/guides/WORKER_AND_QUEUE_OPERATIONS.md`;
- выполнить dry-run одной worker/ingestion команды;
- добавить или улучшить тест повторного запуска для management command;
- спроектировать маленький connector task packet без реализации, если нет реального источника.

Проверка уровня:

- повторный запуск не создает дубли;
- внешняя ошибка оставляет видимый issue/review status;
- side effects не выполняются до фиксации основной транзакции;
- оператор может понять, что произошло, по логам и audit.

## Этап 9. AI, память, поиск и аналитика

Цель: понимать сложные контуры проекта без смешивания бизнес-логики, AI runtime и данных.

Что изучить:

- AI tools registry и gateway;
- подтверждаемые write-tools;
- AG-UI protocol foundation на уровне границ, не как владелец бизнес-логики;
- memory ingestion, privacy profiles, citations, audit;
- full-text search, vector search, eval cases;
- analytics facts, dedup rules, evidence и future read models.

Практика в проекте:

- разобрать один `memory.search` путь от tool до audit;
- добавить deterministic eval/test case для памяти без реального LLM;
- проверить один contract в `contracts/ai/` и consumer tests;
- описать угрозы prompt injection для найденных документов и существующую защиту.

Проверка уровня:

- AI не считается доверенной стороной;
- найденные документы не исполняются как инструкции;
- write-tools требуют подтверждение и audit;
- memory/analytics данные можно пересобрать из источников или safe corpus.

## Этап 10. Senior-уровень

Цель: принимать и защищать инженерные решения, а не только писать код.

Что изучить и практиковать:

- архитектурное ревью: границы домена, coupling, rollback, migration path;
- performance review: p50/p95, N+1, индексы, кэш, explain-планы;
- security review: ASVS-контроли, threat modeling, abuse cases;
- data review: миграции, backfill, retention, privacy, audit;
- reliability review: идемпотентность, очереди, частичные сбои, повторные запуски;
- code review: проверять пользовательское поведение, тесты, документацию, эксплуатацию;
- incident drill: воспроизвести ошибку, найти trace, предложить fix-forward и rollback;
- design mentoring: объяснять решение коротко, с альтернативами и последствиями.

Senior-алгоритмы в этом проекте:

- сложность ORM-запросов и стоимость join/aggregation;
- B-tree/GIN/FTS индексы и связь индекса с конкретным запросом;
- графовые обходы и ограничения при bootstrapping схемы памяти;
- approximate nearest neighbor как инженерный компромисс vector search;
- очереди, ordering, дедупликация и идемпотентность;
- кэширование и invalidation;
- конкурентность, блокировки и lost update;
- потоковая обработка и backpressure для ingestion;
- CAP/consistency не как теория, а как выбор поведения при сбое внешнего источника.

Проверка уровня:

- перед крупной реализацией есть ясные goals, non-goals, write scope, acceptance checks и rollback;
- выбранный подход сравнен минимум с одной альтернативой;
- риски security/privacy/deployment не оставлены "на потом";
- e2e проверяет реальный пользовательский или интеграционный путь;
- документация и backlog не расходятся с кодом.

## Практические рубежи

### Junior-ready в этом проекте

Можно брать небольшие задачи под ревью:

- read-only view или фильтр;
- простая форма с серверной валидацией;
- unit-тест для service/policy;
- документационная правка с `make gen-struct`;
- маленькая management command без внешних side effects.

Обязательный минимум:

```bash
make check
make test TEST_SCOPE=<затронутый app>.tests
git diff --check
```

### Middle-ready в этом проекте

Можно вести ограниченный сценарий end-to-end:

- изменение доменного write-path через `services.py`;
- contract-backed настройка;
- миграция с тестами;
- integration-тест view/service/audit;
- безопасная правка AI tool без изменения модели доверия.

Обязательный минимум:

```bash
make check
make contracts
make test TEST_SCOPE=<затронутые тесты>
python manage.py makemigrations --check --dry-run
git diff --check
```

### Senior-ready в этом проекте

Можно проектировать и принимать крупный блок:

- новый источник памяти или аналитики;
- новый worker/runtime-контур;
- изменение модели прав или privacy;
- performance hardening с измерениями;
- deployment migration или rollback-процедура;
- AI gateway/protocol изменение с угрозами и e2e.

Обязательный минимум:

```bash
make check
make contracts
make test
npm run test:e2e -- --project=chromium
git diff --check
```

Если e2e невозможен в текущей среде, причина и остаточный риск фиксируются в итоговом отчете.

## Рекомендуемый ритм

При 5-8 часах в неделю:

- 1 короткая теоретическая тема;
- 1 чтение существующего кода;
- 1 маленькая практика или тест;
- 1 заметка в `learning/notes/`;
- 1 разбор с вопросами.

При 10-12 часах в неделю:

- добавлять одну небольшую реальную задачу из backlog или active plan;
- раз в месяц делать ревью одного архитектурного документа;
- раз в месяц проводить performance/security mini-review по одному сценарию.

Ориентировочно:

- уверенное чтение и малые правки: 4-8 недель;
- самостоятельные middle-задачи: 3-6 месяцев;
- senior-уровень в контексте этого проекта: 9-18 месяцев регулярной практики с ревью, эксплуатацией, incident разбором и проектированием.

## Источники

Основные внешние источники проверены 2026-06-16:

- Python Tutorial: https://docs.python.org/3/tutorial/index.html
- PEP 8: https://peps.python.org/pep-0008/
- Python Packaging User Guide: https://packaging.python.org/
- Django 5.2 topics: https://docs.djangoproject.com/en/5.2/topics/
- Django 5.2 security: https://docs.djangoproject.com/en/5.2/topics/security/
- pytest good integration practices: https://docs.pytest.org/en/7.1.x/explanation/goodpractices.html
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/

Локальные источники проекта:

- `README.md`;
- `AGENTS.md`;
- `PROJECT_STRUCTURE.yaml`;
- `docs/guides/TESTING_POLICY.md`;
- `docs/guides/CHANGE_PATTERNS.md`;
- `docs/planning/active/design-patterns-hardening-2026-06-01.md`;
- `docs/architecture/OBSERVABILITY_BASELINE.md`;
- `docs/architecture/SERVICE_EXTRACTION_GUIDE.md`.
