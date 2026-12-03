<!-- Розділ 2 (продовження): 2.4–2.7. Додається в кінець docs/2_design.md після 2.1–2.3 (ЛР№5). -->

## 2.4. Проєктування та моделювання баз даних

| Атрибут | Значення |
|---|---|
| СУБД | PostgreSQL 16 — персистентне сховище (реляційна модель); Redis 7 — лічильники Rate Limiting (Key-Value) |
| Нотація | ERD, Crow's Foot; Diagrams-as-Code, Mermaid.js `erDiagram` |
| Розміщення даних | Один екземпляр PostgreSQL, схема на сервіс: `sessions`, `collaboration`, `execution` (C4 L2, AD-03; SRS-DC-11) |
| Доступ до даних | Spring Data JPA (Session & Task Service, Execution Service); Spring `JdbcClient` (Collaboration Service, Execution Worker — C4 L3) |
| Версіонування схеми | Flyway, окремий набір міграцій на сервіс (SRS-DC-06); Execution Worker міграцій не виконує (`spring.flyway.enabled=false`, `ddl-auto=validate`) |
| Базові артефакти | [`srs.md`](./srs.md) v1.0 (табл. 2.4-1, 2.4-2, 2.6-1); підрозділи 2.1, 2.2; ADR-001 (2.3) |
| Версія моделі | 1.1 (після аудиту DR-01…DR-38 і інтеграційного аудиту 2.7; зміни — 2.4.12) |
| Перевірка рендерингу | `@mermaid-js/mermaid-cli` 11.16.0: 4 діаграми, 0 синтаксичних помилок |
| Перевірка DDL | PostgreSQL 16.15: 3 міграції V1 застосовано без помилок; 65 smoke-тестів від імені runtime-ролей — 65 пройдено (2.4.10) |
| Вихідні файли | діаграми — у цьому підрозділі; DDL — [`docs/db/`](./db/) (у Розділі 3 переноситься в `<service>/src/main/resources/db/migration/`) |

### 2.4.1. Принципи проєктування

| ID | Принцип | Реалізація | Підстава |
|---|---|---|---|
| DP-01 | Схема на сервіс; дані іншого сервісу — лише через API або події | Міжсхемні FK відсутні. Логічні посилання (UUID) перевіряються сервісом-власником до запису (R-16…R-18). Runtime-роль не має USAGE на чужі схеми | AD-03; DR-09 |
| DP-02 | Інваріанти домену контролює БД, а не лише застосунок | Закриті переліки — CHECK; ліміти розмірів SRS — CHECK `octet_length`; узгодженість стану й часових міток — CHECK | DR-17, DR-20 |
| DP-03 | Час — `timestamptz`, UTC | `ALTER DATABASE … SET timezone = 'UTC'`; `hibernate.jdbc.time_zone=UTC` | SRS-FUN-DAT-03; DR-16 |
| DP-04 | Ключі | UUID v4 для сутностей з власною ідентичністю; складені природні ключі для залежних сутностей ((session_id, revision), (task_version_id, number), (job_id, test_number)) | SRS-FUN-EXE-04; DR-06, DR-08 |
| DP-05 | Найменші привілеї | Роль-власник схеми виконує Flyway; runtime-роль має лише DML; Execution Worker оновлює лише стовпці стану й оренди | SRS-NFR-SEC-17; DR-34 |
| DP-06 | Видалення — фізичне | Строки зберігання і видалення ПД видаляють рядки. Логічні позначки — лише за вимогою домену (`archived_at`, `revoked_at`, надгробок `app_user`) | SRS-NFR-CMP-02, CMP-03; Д-05 |
| DP-07 | Ідемпотентність на рівні ключів | Повторна доставка AMQP і повторна відправка операцій OT відсікаються UNIQUE-обмеженнями | SRS-NFR-REL-02; DR-30, DR-31 |

### 2.4.2. Загальна схема даних

17 таблиць у трьох схемах. Діаграма показує сутності й зв'язки без атрибутів; детальні схеми — 2.4.3…2.4.5.

```mermaid
erDiagram
    APP_USER["sessions.app_user"]
    INTERVIEW_SESSION["sessions.interview_session"]
    SESSION_PARTICIPANT["sessions.session_participant"]
    INVITE_TOKEN["sessions.invite_token"]
    TASK["sessions.task"]
    TASK_VERSION["sessions.task_version"]
    TEST_CASE["sessions.test_case"]
    SESSION_TASK["sessions.session_task"]
    AUDIT_LOG_ENTRY["sessions.audit_log_entry"]
    ERASURE_REQUEST["sessions.erasure_request"]
    DOCUMENT["collaboration.document"]
    DOCUMENT_OPERATION["collaboration.document_operation"]
    DOCUMENT_SNAPSHOT["collaboration.document_snapshot"]
    SUBMISSION["execution.submission"]
    EXECUTION_JOB["execution.execution_job"]
    EXECUTION_RESULT["execution.execution_result"]
    TEST_CASE_RESULT["execution.test_case_result"]

    APP_USER ||--o{ INTERVIEW_SESSION : "owns"
    INTERVIEW_SESSION ||--o{ SESSION_PARTICIPANT : "has"
    APP_USER ||--o{ SESSION_PARTICIPANT : "joins"
    INTERVIEW_SESSION ||--o{ INVITE_TOKEN : "issues"
    APP_USER ||--o{ TASK : "authors"
    TASK ||--|{ TASK_VERSION : "versions"
    TASK_VERSION ||--o{ TEST_CASE : "contains"
    INTERVIEW_SESSION ||--o{ SESSION_TASK : "uses"
    TASK_VERSION ||--o{ SESSION_TASK : "attached"
    APP_USER ||--o{ ERASURE_REQUEST : "subject"
    APP_USER |o..o{ AUDIT_LOG_ENTRY : "actor"

    INTERVIEW_SESSION ||..o| DOCUMENT : "1:1 логічне"
    DOCUMENT ||--o{ DOCUMENT_OPERATION : "logs"
    DOCUMENT ||--o{ DOCUMENT_SNAPSHOT : "snapshots"
    APP_USER |o..o{ DOCUMENT_OPERATION : "author"

    INTERVIEW_SESSION ||..o{ EXECUTION_JOB : "логічне"
    APP_USER ||..o{ EXECUTION_JOB : "initiator"
    INTERVIEW_SESSION ||..o{ SUBMISSION : "логічне"
    APP_USER ||..o{ SUBMISSION : "author"
    TASK_VERSION ||..o{ SUBMISSION : "solves"
    SUBMISSION ||--o| EXECUTION_JOB : "checked by"
    EXECUTION_JOB ||--o| EXECUTION_RESULT : "summary"
    EXECUTION_JOB ||--o{ TEST_CASE_RESULT : "per test"
```

*Рис. 2.4-1. Загальна ERD: межі схем сервісів і логічні посилання між ними*

**Легенда.** Нотація Crow's Foot (Mermaid erDiagram): `||` — рівно один, `o|` — нуль або один, `o{` — нуль або багато, `|{` — один або багато. **Суцільна лінія** — зовнішній ключ, що контролюється PostgreSQL (підпис: стовпець FK і дія ON DELETE, якщо не RESTRICT). **Пунктирна лінія** — логічне посилання між схемами різних сервісів або на псевдонімізований ідентифікатор: UUID без FK, цілісність забезпечує сервіс-власник (DP-01). Блоки з позначкою «інший сервіс» — таблиці чужої схеми, показані для контексту без атрибутів.

| Схема | Сервіс-власник (запис) | Runtime-ролі | Таблиці |
|---|---|---|---|
| `sessions` | Session & Task Service | `sessions_app` | app_user, interview_session, session_participant, invite_token, task, task_version, test_case, session_task, audit_log_entry, erasure_request |
| `collaboration` | Collaboration Service | `collab_app` | document, document_operation, document_snapshot |
| `execution` | Execution Service (міграції); Execution Worker — спільний bounded context | `execution_app`, `worker_app` | submission, execution_job, execution_result, test_case_result |

**Сутності, що не зберігаються в БД:** позиції курсорів і виділення (SRS-FUN-COL-11) — ефемерний стан у пам'яті Collaboration Service; облікові дані й ролі — у Keycloak (SRS-DC-09); повідомлення черг — у RabbitMQ (контракт SRS-IF-AMQP-01…03).

### 2.4.3. Схема sessions (Session & Task Service)

```mermaid
erDiagram
    APP_USER["sessions.app_user"] {
        uuid id PK
        varchar(255) keycloak_sub UK "NOT NULL; псевдонім після видалення"
        varchar(100) display_name "NULL після видалення"
        varchar(320) email "NULL після видалення"
        timestamptz created_at
        timestamptz updated_at
        timestamptz erased_at "надгробок DAT-07"
    }
    INTERVIEW_SESSION["sessions.interview_session"] {
        uuid id PK
        uuid owner_id FK
        varchar(200) title
        varchar(16) state "CHECK: CREATED | ACTIVE | FINISHED"
        bigint version "оптимістичне блокування"
        timestamptz created_at
        timestamptz updated_at
        timestamptz activated_at
        timestamptz finished_at "NOT NULL лише у FINISHED"
    }
    SESSION_PARTICIPANT["sessions.session_participant"] {
        uuid session_id PK, FK
        uuid user_id PK, FK
        timestamptz joined_at
        timestamptz left_at
    }
    INVITE_TOKEN["sessions.invite_token"] {
        uuid id PK
        uuid session_id FK
        bytea token_hash UK "SHA-256, 32 байти"
        uuid created_by FK
        timestamptz created_at
        timestamptz expires_at
        timestamptz revoked_at
    }
    TASK["sessions.task"] {
        uuid id PK
        uuid author_id FK
        varchar(200) title
        bigint version "оптимістичне блокування"
        timestamptz created_at
        timestamptz updated_at
        timestamptz archived_at
    }
    TASK_VERSION["sessions.task_version"] {
        uuid id PK
        uuid task_id FK "UK (task_id, version_no)"
        integer version_no
        text statement "≤ 64 KiB, Markdown"
        integer time_limit_ms "CHECK 100..5000"
        smallint memory_limit_mib "CHECK 64..512"
        varchar(16)[] languages "⊆ SRS-DC-05"
        uuid created_by FK
        timestamptz created_at
        timestamptz frozen_at "незмінність після прив'язки"
    }
    TEST_CASE["sessions.test_case"] {
        uuid task_version_id PK, FK
        smallint number PK "CHECK 1..50"
        text input "≤ 1 MiB"
        text expected_output "≤ 1 MiB"
        varchar(8) visibility "PUBLIC | HIDDEN"
        integer input_size "NULL"
    }
    SESSION_TASK["sessions.session_task"] {
        uuid session_id PK, FK
        uuid task_version_id PK, FK
        smallint position "UK (session_id, position)"
        uuid attached_by FK
        timestamptz attached_at
    }
    AUDIT_LOG_ENTRY["sessions.audit_log_entry"] {
        uuid event_id PK "ідемпотентність споживача"
        timestamptz occurred_at PK "ключ секціонування (місяць)"
        timestamptz recorded_at
        uuid actor_id "без FK; HMAC-псевдонім"
        varchar(32) event_type "CHECK: 9 типів DAT-02"
        varchar(32) resource_type
        varchar(64) resource_id
        varchar(64) correlation_id "CHECK ^[A-Za-z0-9._-]+$"
        varchar(16) outcome "SUCCESS | DENIED | FAILURE"
    }
    ERASURE_REQUEST["sessions.erasure_request"] {
        uuid id PK
        uuid user_id FK "UK серед незавершених"
        uuid requested_by FK
        timestamptz requested_at
        timestamptz due_at "requested_at + 30 днів"
        varchar(16) status "PENDING | IN_PROGRESS | COMPLETED"
        timestamptz execution_erased_at
        timestamptz collaboration_erased_at
        timestamptz profile_erased_at
        timestamptz completed_at
        bigint version
    }

    APP_USER ||--o{ INTERVIEW_SESSION : "owner_id"
    INTERVIEW_SESSION ||--o{ SESSION_PARTICIPANT : "session_id, CASCADE"
    APP_USER ||--o{ SESSION_PARTICIPANT : "user_id"
    INTERVIEW_SESSION ||--o{ INVITE_TOKEN : "session_id, CASCADE"
    APP_USER ||--o{ INVITE_TOKEN : "created_by"
    APP_USER ||--o{ TASK : "author_id"
    TASK ||--|{ TASK_VERSION : "task_id"
    APP_USER ||--o{ TASK_VERSION : "created_by"
    TASK_VERSION ||--o{ TEST_CASE : "task_version_id, CASCADE"
    INTERVIEW_SESSION ||--o{ SESSION_TASK : "session_id, CASCADE"
    TASK_VERSION ||--o{ SESSION_TASK : "task_version_id"
    APP_USER ||--o{ SESSION_TASK : "attached_by"
    APP_USER ||--o{ ERASURE_REQUEST : "user_id"
    APP_USER ||--o{ ERASURE_REQUEST : "requested_by"
    APP_USER |o..o{ AUDIT_LOG_ENTRY : "actor_id (логічне)"
```

*Рис. 2.4-2. ERD схеми sessions*

##### `app_user`

Локальний профіль користувача, що створюється під час першого запиту з дійсним access token (SRS-FUN-IAM-06) командою `INSERT … ON CONFLICT (keycloak_sub) DO NOTHING`. Склад ПД обмежено SRS-NFR-CMP-01.

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `id` | `uuid` | PK, DEFAULT gen_random_uuid() | Внутрішній ідентифікатор; передається іншим сервісам як userId |
| `keycloak_sub` | `varchar(255)` | NOT NULL, UNIQUE | Claim `sub`. Після видалення ПД — псевдонім `erased:<sha256>` |
| `display_name` | `varchar(100)` | NOT NULL, поки `erased_at IS NULL` | Ім'я для відображення учасникам сесії |
| `email` | `varchar(320)` | NULL; без UNIQUE | Адреса з IdP; не є ідентифікатором (змінюється в Keycloak) |
| `created_at` | `timestamptz` | NOT NULL DEFAULT now() | Створення профілю |
| `updated_at` | `timestamptz` | NOT NULL; тригер set_updated_at | Остання зміна |
| `erased_at` | `timestamptz` | NULL; CHECK: якщо задано, display_name і email — NULL | Виконання DAT-07. Рядок зберігається як «надгробок»: FK сесій і завдань лишаються валідними, ПД відсутні |

##### `interview_session`

Технічна сесія. Агрегат JPA з оптимістичним блокуванням; приєднання учасника виконується в транзакції з `SELECT … FOR UPDATE` рядка сесії (SES-04, SES-05).

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `id` | `uuid` | PK | Ідентифікатор сесії; ключ destinations STOMP `/topic/sessions/{id}/…` |
| `owner_id` | `uuid` | NOT NULL, FK → app_user (RESTRICT) | Власник (SES-01); база умов «◐ власник сесії» табл. 2.2-1 |
| `title` | `varchar(200)` | NOT NULL | Назва в переліку сесій (SES-07) |
| `state` | `varchar(16)` | NOT NULL DEFAULT 'CREATED'; CHECK ∈ {CREATED, ACTIVE, FINISHED} | Стан життєвого циклу |
| `version` | `bigint` | NOT NULL DEFAULT 0 | Лічильник `@Version`; конфлікт → HTTP 409 |
| `created_at / updated_at` | `timestamptz` | NOT NULL | Технічні мітки |
| `activated_at` | `timestamptz` | CHECK: NOT NULL у стані ACTIVE | Перше приєднання не-власника (SES-05) |
| `finished_at` | `timestamptz` | CHECK: NOT NULL ⇔ state = FINISHED | Завершення (SES-06); початок відліку строку зберігання 365 днів |

##### `session_participant`

Членство в сесії; база перевірок SRS-FUN-IAM-05 і авторизації кадрів STOMP (SRS-FUN-COL-04). Власник додається учасником під час створення сесії.

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `session_id` | `uuid` | PK, FK → interview_session ON DELETE CASCADE | Сесія |
| `user_id` | `uuid` | PK, FK → app_user | Учасник |
| `joined_at` | `timestamptz` | NOT NULL DEFAULT now() | PARTICIPANT_JOINED |
| `left_at` | `timestamptz` | NULL; CHECK ≥ joined_at | PARTICIPANT_LEFT; повторне приєднання обнуляє значення |

##### `invite_token`

Токен запрошення (SES-02, SES-03, SES-10). Відкритий токен (≥ 128 біт ентропії) повертається власнику один раз і не зберігається; пошук — за SHA-256. Повільна функція гешування не потрібна: перебір 2<sup>128</sup> значень неможливий.

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `id` | `uuid` | PK | Ідентифікатор запрошення |
| `session_id` | `uuid` | NOT NULL, FK → interview_session ON DELETE CASCADE | Сесія |
| `token_hash` | `bytea` | NOT NULL, UNIQUE; CHECK octet_length = 32 | SHA-256 токена |
| `created_by` | `uuid` | NOT NULL, FK → app_user | Хто згенерував |
| `created_at` | `timestamptz` | NOT NULL | Створення |
| `expires_at` | `timestamptz` | NOT NULL; CHECK \> created_at | created_at + `session.invite-ttl` (24 год) |
| `revoked_at` | `timestamptz` | NULL | Відкликання власником |

##### `task`

Ідентичність алгоритмічного завдання. Зміст і ліміти винесено у версії (DR-01).

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `id` | `uuid` | PK | Ідентифікатор (taskId у фільтрах DAT-01) |
| `author_id` | `uuid` | NOT NULL, FK → app_user | Автор; доступ «◐ автор завдання» (табл. 2.2-1) |
| `title` | `varchar(200)` | NOT NULL | Назва |
| `version` | `bigint` | NOT NULL DEFAULT 0 | Оптимістичне блокування |
| `created_at / updated_at` | `timestamptz` | NOT NULL | Технічні мітки |
| `archived_at` | `timestamptz` | NULL | Приховування з каталогу; версії лишаються доступними для відтворення результатів |

##### `task_version`

Версія завдання. Після прив'язки до сесії версія «заморожується» тригером (`frozen_at`); подальше редагування створює нову версію (SRS-FUN-TSK-02 у редакції 2.4.11).

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `id` | `uuid` | PK | Ідентифікатор версії (taskVersionId) |
| `task_id` | `uuid` | NOT NULL, FK → task (RESTRICT); UNIQUE (task_id, version_no) | Завдання |
| `version_no` | `integer` | NOT NULL; CHECK ≥ 1 | Номер версії |
| `statement` | `text` | NOT NULL; CHECK ≤ 64 KiB | Умова (Markdown) |
| `time_limit_ms` | `integer` | NOT NULL DEFAULT 2000; CHECK 100…5000 | Ліміт часу тест-кейсу (TSK-01) |
| `memory_limit_mib` | `smallint` | NOT NULL DEFAULT 256; CHECK 64…512 | Ліміт пам'яті (TSK-01) |
| `languages` | `varchar(16)[]` | NOT NULL; CHECK 1…3 елементи ⊆ {JAVA_17, PYTHON_3_12, CPP_17}, без NULL | Дозволені мови (SRS-DC-05); масив обґрунтовано в Д-01 |
| `created_by` | `uuid` | NOT NULL, FK → app_user | Автор версії |
| `created_at` | `timestamptz` | NOT NULL | Створення |
| `frozen_at` | `timestamptz` | NULL; тригер trg_session_task_freeze | Момент заморожування; після нього UPDATE версії та DML тест-кейсів відхиляються |

##### `test_case`

Тест-кейс версії завдання. Видимість HIDDEN обмежує видачу CANDIDATE (TSK-05, TSK-06).

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `task_version_id` | `uuid` | PK, FK → task_version ON DELETE CASCADE | Версія |
| `number` | `smallint` | PK; CHECK 1…50 | Номер; разом із PK обмежує кількість ≤ 50 (TSK-03) і задає порядок агрегації (TST-08) |
| `input` | `text` | NOT NULL; CHECK ≤ 1 MiB | Вхідні дані; у sandbox — лише через stdin (TST-04) |
| `expected_output` | `text` | NOT NULL; CHECK ≤ 1 MiB | Еталон; у sandbox не передається (TST-05) |
| `visibility` | `varchar(8)` | NOT NULL; CHECK ∈ {PUBLIC, HIDDEN} | Видимість |
| `input_size` | `integer` | NULL; CHECK ≥ 0 | Розмір входу для графіка TST-14 |

##### `session_task`

Зв'язок M:N «сесія ↔ версія завдання» (TSK-04, DR-03).

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `session_id` | `uuid` | PK, FK → interview_session ON DELETE CASCADE | Сесія |
| `task_version_id` | `uuid` | PK, FK → task_version (RESTRICT) | Версія завдання |
| `position` | `smallint` | NOT NULL; CHECK 1…20; UNIQUE (session_id, position) | Порядок завдань у сесії |
| `attached_by` | `uuid` | NOT NULL, FK → app_user | Хто прив'язав |
| `attached_at` | `timestamptz` | NOT NULL | Момент прив'язки |

##### `audit_log_entry`

Незмінний журнал значущих подій (DAT-02…05). Секціонування `RANGE (occurred_at)` за календарними місяцями + секція DEFAULT. Секції створюються наперед на 3 місяці, видаляються після 365 днів функціями з `SECURITY DEFINER`. Runtime-роль має лише INSERT, SELECT і UPDATE стовпця actor_id (псевдонімізація).

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `event_id` | `uuid` | PK (event_id, occurred_at) | Ідентифікатор події від продюсера (`message_id` AMQP); повтор — `ON CONFLICT DO NOTHING` |
| `occurred_at` | `timestamptz` | PK; NOT NULL | Час події; ключ секціонування; в API — ISO 8601 UTC |
| `recorded_at` | `timestamptz` | NOT NULL DEFAULT now() | Час запису споживачем |
| `actor_id` | `uuid` | NULL; без FK | userId або HMAC-SHA-256-псевдонім у форматі UUID (DAT-08); NULL — системна дія |
| `event_type` | `varchar(32)` | NOT NULL; CHECK ∈ 9 типів SRS-FUN-DAT-02 | Тип події |
| `resource_type` | `varchar(32)` | NOT NULL; CHECK ∈ {SESSION, TASK, TASK_VERSION, SUBMISSION, USER, EXECUTION_JOB, API} | Тип ресурсу |
| `resource_id` | `varchar(64)` | NOT NULL | Ідентифікатор ресурсу (UUID або шлях API для ACCESS_DENIED) |
| `correlation_id` | `varchar(64)` | NULL; CHECK `^[A-Za-z0-9._-]{1,64}$` | Наскрізний ID (MNT-04); шаблон блокує log injection |
| `outcome` | `varchar(16)` | NOT NULL; CHECK ∈ {SUCCESS, DENIED, FAILURE} | Результат |

##### `erasure_request`

Запит на видалення ПД (DAT-07, CMP-03) і стан його виконання в трьох сервісах (2.4.9).

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `id` | `uuid` | PK | Ідентифікатор запиту |
| `user_id` | `uuid` | NOT NULL, FK → app_user; UNIQUE серед незавершених | Суб'єкт даних |
| `requested_by` | `uuid` | NOT NULL, FK → app_user | ADMINISTRATOR, що зареєстрував запит |
| `requested_at` | `timestamptz` | NOT NULL | Реєстрація |
| `due_at` | `timestamptz` | NOT NULL; CHECK \> requested_at | requested_at + 30 днів; обчислюється застосунком: `timestamptz + interval` не є IMMUTABLE і не допускається в generated column |
| `status` | `varchar(16)` | NOT NULL; CHECK ∈ {PENDING, IN_PROGRESS, COMPLETED} | Стан |
| `execution_erased_at / collaboration_erased_at / profile_erased_at` | `timestamptz` | NULL | Позначки завершення етапів |
| `completed_at` | `timestamptz` | CHECK: NOT NULL ⇔ COMPLETED; лише після трьох етапів | Завершення |
| `version` | `bigint` | NOT NULL | Оптимістичне блокування |

### 2.4.4. Схема collaboration (Collaboration Service)

```mermaid
erDiagram
    SES_SESSION["sessions.interview_session (інший сервіс)"]
    SES_USER["sessions.app_user (інший сервіс)"]
    DOCUMENT["collaboration.document"] {
        uuid session_id PK "логічне посилання, без FK"
        varchar(16) language "JAVA_17 | PYTHON_3_12 | CPP_17"
        timestamptz read_only_since "SES-08; база строків зберігання"
        timestamptz created_at
    }
    DOCUMENT_OPERATION["collaboration.document_operation"] {
        uuid session_id PK, FK
        bigint revision PK "CHECK >= 1; серверний порядок OT"
        uuid author_id "без FK; NULL після видалення ПД"
        uuid client_id UK "UK (session_id, client_id, client_seq)"
        bigint client_seq UK "дедуплікація повторної відправки"
        jsonb ops "масив retain / insert / delete, ≤ 64 KiB"
        timestamptz created_at
    }
    DOCUMENT_SNAPSHOT["collaboration.document_snapshot"] {
        uuid session_id PK, FK
        bigint revision PK "кожні 100 ревізій і при FINISHED"
        text content "≤ 64 KiB"
        timestamptz created_at
    }

    DOCUMENT ||--o{ DOCUMENT_OPERATION : "session_id, CASCADE"
    DOCUMENT ||--o{ DOCUMENT_SNAPSHOT : "session_id, CASCADE"
    SES_SESSION ||..o| DOCUMENT : "session_id (логічне)"
    SES_USER |o..o{ DOCUMENT_OPERATION : "author_id (логічне)"
```

*Рис. 2.4-3. ERD схеми collaboration*

**Модель зберігання документа.** Поточний вміст документа не зберігається в окремому стовпці: оновлення значення до 64 KiB на кожну операцію перезаписувало б TOAST-значення цілком. Стан документа ревізії N = останній знімок із revision ≤ N + операції з revision у (знімок, N\]. Collaboration Service (один екземпляр, SRS-DC-04) тримає поточний стан у пам'яті й послідовно присвоює ревізії; PK (session_id, revision) — захисний інваріант від подвійного присвоєння.

##### `document`

Спільний документ сесії, 1:1 з interview_session (логічне посилання). Створюється під час першого підключення до сесії.

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `session_id` | `uuid` | PK; без FK (інша схема) | Ідентифікатор сесії |
| `language` | `varchar(16)` | NOT NULL DEFAULT 'PYTHON_3_12'; CHECK ∈ SRS-DC-05 | Мова підсвічування Monaco (COL-01), спільна для учасників |
| `read_only_since` | `timestamptz` | NULL | Перехід у режим лише читання (SES-08) за подією SESSION_FINISHED; база строків зберігання |
| `created_at` | `timestamptz` | NOT NULL | Створення |

##### `document_operation`

Журнал прийнятих операцій OT у серверному порядку (COL-06…10, 13). Зберігається операція після трансформації: її базова ревізія завжди revision − 1.

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `session_id` | `uuid` | PK, FK → document ON DELETE CASCADE | Документ |
| `revision` | `bigint` | PK; CHECK ≥ 1 | Номер ревізії, монотонно +1 (COL-06) |
| `author_id` | `uuid` | NULL; без FK | Автор; NULL після видалення ПД (DAT-07) |
| `client_id` | `uuid` | NOT NULL; UNIQUE (session_id, client_id, client_seq) | Ідентифікатор екземпляра клієнта (вкладка браузера) |
| `client_seq` | `bigint` | NOT NULL; CHECK ≥ 1 | Порядковий номер операції клієнта; повторна відправка після перепідключення відхиляється й підтверджується наявною ревізією |
| `ops` | `jsonb` | NOT NULL; CHECK масив; CHECK ≤ 64 KiB | Компоненти retain / insert / delete (SRS-DC-03) |
| `created_at` | `timestamptz` | NOT NULL | Прийняття сервером |

##### `document_snapshot`

Знімок вмісту (COL-12): кожні 100 ревізій і під час FINISHED. Після видалення журналу операцій (30 днів) фінальний знімок — єдина копія документа.

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `session_id` | `uuid` | PK, FK → document ON DELETE CASCADE | Документ |
| `revision` | `bigint` | PK; CHECK ≥ 0 | Ревізія знімка |
| `content` | `text` | NOT NULL; CHECK ≤ 64 KiB (COL-14) | Вміст |
| `created_at` | `timestamptz` | NOT NULL | Створення |

### 2.4.5. Схема execution (Execution Service, Execution Worker)

```mermaid
erDiagram
    SES_SESSION["sessions.interview_session (інший сервіс)"]
    SES_USER["sessions.app_user (інший сервіс)"]
    SES_TASK_VERSION["sessions.task_version (інший сервіс)"]
    SUBMISSION["execution.submission"] {
        uuid id PK
        uuid session_id "логічне, без FK"
        uuid user_id "логічне, без FK"
        uuid task_id "денормалізовано для DAT-01"
        uuid task_version_id "логічне, без FK"
        varchar(16) language "SRS-DC-05"
        text source_code "≤ 64 KiB; незмінний запис"
        bytea source_sha256 "32 байти"
        bigint document_revision
        timestamptz created_at
    }
    EXECUTION_JOB["execution.execution_job"] {
        uuid id PK "UUID v4 (EXE-04)"
        varchar(16) type UK "RUN | SUBMISSION; UK (id, type) — V2"
        uuid session_id "логічне, без FK"
        uuid initiator_id "логічне, без FK"
        uuid submission_id FK, UK "NOT NULL лише для SUBMISSION"
        varchar(16) language "лише RUN"
        text source_code "лише RUN, ≤ 64 KiB"
        text stdin "лише RUN, ≤ 1 MiB"
        integer run_timeout_ms "лише RUN, 1000..20000"
        varchar(16) state "6 станів, табл. 2.6-1"
        smallint attempt "0..3; fencing token"
        varchar(64) lease_owner "NOT NULL лише у PROCESSING"
        timestamptz lease_expires_at "NOT NULL лише у PROCESSING"
        varchar(64) correlation_id
        timestamptz created_at
        timestamptz updated_at
        timestamptz published_at "PERF-06"
        timestamptz started_at "PERF-05, PERF-06"
        timestamptz finished_at "NOT NULL у фінальних станах"
    }
    EXECUTION_RESULT["execution.execution_result"] {
        uuid job_id PK, FK
        varchar(16) job_type FK "= execution_job.type (V2, INT-06)"
        varchar(24) verdict "залежить від job_type (V2)"
        integer exit_code
        text stdout "≤ 64 KiB"
        text stderr "≤ 64 KiB"
        text compile_output "≤ 64 KiB"
        boolean truncated
        integer wall_time_ms
        integer peak_memory_kib
        timestamptz created_at
    }
    TEST_CASE_RESULT["execution.test_case_result"] {
        uuid job_id PK, FK
        smallint test_number PK "1..50"
        varchar(16) job_type FK "= SUBMISSION (V2, INT-06)"
        varchar(8) visibility "знімок із task_version"
        integer input_size "знімок, TST-14"
        varchar(24) verdict "5 значень TST-07"
        integer exit_code
        integer wall_time_ms
        integer peak_memory_kib
        text stdout "NULL для PASSED"
        text stderr
        boolean truncated
    }

    JOB_PAYLOAD["execution.job_payload (VIEW, V2)"] {
        uuid job_id "execution_job.id"
        varchar(16) type
        uuid session_id
        uuid initiator_id
        uuid submission_id
        smallint attempt "fencing token"
        varchar(16) language "COALESCE(job, submission)"
        text source_code "COALESCE(job, submission)"
        text stdin "лише RUN"
        integer run_timeout_ms "лише RUN"
        uuid task_id "лише SUBMISSION"
        uuid task_version_id "лише SUBMISSION"
        varchar(64) correlation_id
    }

    SUBMISSION ||--o| EXECUTION_JOB : "submission_id, CASCADE"
    EXECUTION_JOB ||..|| JOB_PAYLOAD : "VIEW (Claim, А-1)"
    SUBMISSION ||..o| JOB_PAYLOAD : "LEFT JOIN submission_id"
    EXECUTION_JOB ||--o| EXECUTION_RESULT : "(job_id, job_type), CASCADE"
    EXECUTION_JOB ||--o{ TEST_CASE_RESULT : "(job_id, job_type), CASCADE"
    SES_SESSION ||..o{ SUBMISSION : "session_id"
    SES_USER ||..o{ SUBMISSION : "user_id"
    SES_TASK_VERSION ||..o{ SUBMISSION : "task_version_id"
    SES_SESSION ||..o{ EXECUTION_JOB : "session_id"
    SES_USER ||..o{ EXECUTION_JOB : "initiator_id"
```

*Рис. 2.4-4. ERD схеми execution*

##### `submission`

Незмінне відправлене рішення (TST-01, TST-02). Runtime-ролі не мають UPDATE. task_id денормалізовано: фільтр історії за taskId (DAT-01) без міжсхемного JOIN; значення незмінне, тому аномалії оновлення немає.

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `id` | `uuid` | PK | submissionId |
| `session_id` | `uuid` | NOT NULL; логічне | Сесія |
| `user_id` | `uuid` | NOT NULL; логічне | CANDIDATE-автор |
| `task_id` | `uuid` | NOT NULL; логічне | Завдання (денормалізація, DR-37) |
| `task_version_id` | `uuid` | NOT NULL; логічне | Версія завдання (TST-11) |
| `language` | `varchar(16)` | NOT NULL; CHECK ∈ SRS-DC-05 | Мова |
| `source_code` | `text` | NOT NULL; CHECK ≤ 64 KiB | Код (EXE-03) |
| `source_sha256` | `bytea` | NOT NULL; CHECK 32 байти | Геш коду (TST-02) |
| `document_revision` | `bigint` | NOT NULL; CHECK ≥ 0 | Ревізія документа, з якої відправлено рішення |
| `created_at` | `timestamptz` | NOT NULL | Відправлення; строк зберігання 180 днів |

##### `execution_job`

Execution Job (EXE-04, 05; JOB-01…15). Claim Check: повідомлення AMQP містить jobId, Worker читає дані запуску з рядка після CAS (C4 L3). Переходи — умовними UPDATE за поточним станом (табл. 2.6-1). **attempt — fencing token**: продовження оренди і фіксація результату виконуються з умовою `WHERE state = 'PROCESSING' AND attempt = :claimedAttempt`; Worker із простроченою орендою не перезапише результат повторної спроби.

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `id` | `uuid` | PK; UUID v4 від застосунку | jobId (EXE-04), `message_id` AMQP |
| `type` | `varchar(16)` | NOT NULL; CHECK ∈ {RUN, SUBMISSION} | Тип |
| `session_id` | `uuid` | NOT NULL; логічне | Сесія; трансляція результату (EXE-12) |
| `initiator_id` | `uuid` | NOT NULL; логічне | Ініціатор; Rate Limiting і ліміт незавершених Job |
| `submission_id` | `uuid` | FK → submission ON DELETE CASCADE; UNIQUE | Лише для SUBMISSION (CHECK ck_job_payload) |
| `language` | `varchar(16)` | Лише RUN; CHECK ∈ SRS-DC-05 | Мова запуску |
| `source_code` | `text` | Лише RUN; CHECK ≤ 64 KiB | Код запуску; для SUBMISSION — у submission (без дублювання) |
| `stdin` | `text` | Лише RUN; NULL; CHECK ≤ 1 MiB | Вхідні дані Run |
| `run_timeout_ms` | `integer` | Лише RUN; CHECK 1000…20000 | Значення `exec.run-timeout` на момент прийняття (REL-06) |
| `state` | `varchar(16)` | NOT NULL DEFAULT 'CREATED'; CHECK ∈ 6 станів | Стан (JOB-01) |
| `attempt` | `smallint` | NOT NULL DEFAULT 0; CHECK 0…3 | Кількість захоплень; fencing token |
| `lease_owner` | `varchar(64)` | CHECK: NOT NULL ⇔ PROCESSING | Ідентифікатор екземпляра Worker (діагностика, OrphanSandboxReaper) |
| `lease_expires_at` | `timestamptz` | CHECK: NOT NULL ⇔ PROCESSING | Термін оренди (JOB-03, 05, 07) |
| `correlation_id` | `varchar(64)` | NOT NULL; CHECK шаблону | Наскрізний ID (MNT-04) |
| `created_at / updated_at` | `timestamptz` | NOT NULL | Реєстрація (202) / остання зміна |
| `published_at` | `timestamptz` | NULL | Publisher confirm → PENDING; початок інтервалу PERF-06 |
| `started_at` | `timestamptz` | NULL | PENDING → PROCESSING (останнє захоплення) |
| `finished_at` | `timestamptz` | CHECK: NOT NULL ⇔ COMPLETED \| FAILED \| CANCELLED | Фінальний стан; кінець інтервалу PERF-05; REL-05 |

##### `execution_result`

Підсумок Job, 1:0..1 (EXE-11; TST-08, 09). Для RUN містить вивід програми; для SUBMISSION — підсумковий вердикт, вивід компіляції та максимальні метрики; вивід тест-кейсів — у test_case_result.

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `job_id` | `uuid` | PK, FK → execution_job ON DELETE CASCADE | Job |
| `verdict` | `varchar(24)` | NOT NULL; CHECK ∈ {OK, ACCEPTED, WRONG_ANSWER, TIME_LIMIT_EXCEEDED, MEMORY_LIMIT_EXCEEDED, RUNTIME_ERROR, COMPILATION_ERROR, INTERNAL_ERROR} | RUN: OK або вердикт помилки; SUBMISSION: за правилом TST-08. Відповідність вердикту типу Job перевіряє VerdictPolicy |
| `exit_code` | `integer` | NULL | Код завершення (NULL для COMPILATION_ERROR, INTERNAL_ERROR) |
| `stdout / stderr` | `text` | NULL; CHECK ≤ 64 KiB кожен | Вивід RUN (EXE-10) |
| `compile_output` | `text` | NULL; CHECK ≤ 64 KiB | Вивід компілятора (EXE-11) |
| `truncated` | `boolean` | NOT NULL DEFAULT false | Ознака обрізання виводу |
| `wall_time_ms / peak_memory_kib` | `integer` | NULL; CHECK ≥ 0 | Метрики виконання |
| `created_at` | `timestamptz` | NOT NULL | Фіксація результату |

##### `test_case_result`

Результат тест-кейсу Submission (TST-07, 10, 12, 13). visibility і input_size — знімок із замороженої версії завдання: Execution Service фільтрує HIDDEN для CANDIDATE (TST-12) без звернення до Session & Task Service. input і expected_output не копіюються: повний звіт (TST-13) отримує їх із sessions за API.

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| `job_id` | `uuid` | PK, FK → execution_job ON DELETE CASCADE | Job типу SUBMISSION |
| `test_number` | `smallint` | PK; CHECK 1…50 | Номер тест-кейсу |
| `visibility` | `varchar(8)` | NOT NULL; CHECK ∈ {PUBLIC, HIDDEN} | Знімок видимості |
| `input_size` | `integer` | NULL; CHECK ≥ 0 | Знімок для TST-14 |
| `verdict` | `varchar(24)` | NOT NULL; CHECK ∈ {PASSED, WRONG_ANSWER, TIME_LIMIT_EXCEEDED, MEMORY_LIMIT_EXCEEDED, RUNTIME_ERROR} | Вердикт тест-кейсу (TST-07) |
| `exit_code` | `integer` | NULL | Код завершення процесу |
| `wall_time_ms / peak_memory_kib` | `integer` | NOT NULL; CHECK ≥ 0 | Метрики (TST-10) |
| `stdout` | `text` | NULL; CHECK NULL для PASSED; ≤ 64 KiB | Вивід програми; для PASSED збігається з expected_output і не зберігається |
| `stderr` | `text` | NULL; ≤ 64 KiB | Потік помилок |
| `truncated` | `boolean` | NOT NULL DEFAULT false | Ознака обрізання |

### 2.4.6. Redis: keyspace Rate Limiting

Redis використовується лише для лічильників Rate Limiting (C4 L2). Сесії користувачів у Redis не зберігаються: сервіси працюють як OAuth2 Resource Server без серверної сесії.

| Ключ | Тип | Вміст | TTL | Операції | Вимога |
|---|---|---|---|---|---|
| `rl:exec:{userId}` | Sorted Set | member — requestId (UUID); score — час запиту, epoch ms | 60 000 мс, оновлюється при кожному додаванні | Атомарний Lua-скрипт: ZREMRANGEBYSCORE (старше 60 с) → ZCARD → якщо \< ліміту: ZADD + PEXPIRE, інакше повернути найстаріший score для Retry-After | SRS-FUN-JOB-12, JOB-13 |

| Параметр | Значення | Обґрунтування |
|---|---|---|
| Обсяг | ≤ 10 членів × ~70 байт на активного користувача | Ліміт `ratelimit.exec-per-minute` = 10 |
| `maxmemory` / `maxmemory-policy` | 64 MiB / `noeviction` | Витіснення ключа обнулило б ліміт (fail-open); при переповненні запис відхиляється |
| Персистентність | `appendonly no`, `save ""` | Втрата при рестарті скидає лише поточні 60-секундні вікна |
| Недоступність Redis | Run і Submission → HTTP 503 (fail-closed); редагування не залежить від Redis | Захист ресурсів sandbox; узгоджено з SRS-NFR-REL-11 |
| Ліміт незавершених Job (JOB-14) | У PostgreSQL: індекс `ix_job_inflight_initiator` | Джерело істини — стан Job, не лічильник |

### 2.4.7. План індексування

Індекси обрано за запитами, що випливають із вимог SRS і компонентів C4 L3. Часткові індекси за предикатом стану містять лише «живі» рядки (для PROCESSING — не більше `worker.max-parallel`), тому їх обслуговування не залежить від обсягу історії. Плани запитів перевірено `EXPLAIN` на 200 000 рядків execution_job (2.4.10).

| Індекс | Таблиця | Тип | Ключ / предикат | Запит / вимога |
|---|---|---|---|---|
| `uq_app_user_keycloak_sub` | app_user | B-tree UNIQUE | (keycloak_sub) | Профіль за claim sub на кожному запиті; IAM-06 |
| `ix_session_owner_created` | interview_session | B-tree | (owner_id, created_at DESC) | Сесії власника з пагінацією; SES-07 |
| `ix_session_finished_retention` | interview_session | B-tree, частковий | (finished_at) WHERE state = 'FINISHED' | Строк зберігання 365 днів; DAT-06 |
| `ix_participant_user` | session_participant | B-tree | (user_id) | Сесії, де користувач — учасник; SES-07 |
| `uq_invite_token_hash` | invite_token | B-tree UNIQUE | (token_hash) | Пошук запрошення; SES-03, SES-10 |
| `ix_invite_session`, `ix_invite_expires` | invite_token | B-tree | (session_id); (expires_at) | Каскад видалення сесії; очищення прострочених |
| `ix_task_author` | task | B-tree | (author_id) | Завдання автора; умова «автор завдання» табл. 2.2-1 |
| `uq_task_version_no` | task_version | B-tree UNIQUE | (task_id, version_no) | Остання версія завдання; унікальність номера |
| `ix_session_task_version`, `uq_session_task_position` | session_task | B-tree | (task_version_id); UNIQUE (session_id, position) | Перевірка FK при видаленні версії; порядок завдань |
| `ix_audit_occurred_brin` | audit_log_entry | BRIN | (occurred_at) | Перегляд журналу за періодом; append-only, фізичний порядок = час |
| `ix_audit_actor` | audit_log_entry | B-tree, частковий | (actor_id, occurred_at DESC) WHERE actor_id IS NOT NULL | Псевдонімізація (DAT-08); фільтр за користувачем |
| `ix_audit_resource` | audit_log_entry | B-tree | (resource_type, resource_id, occurred_at DESC) | Історія подій ресурсу |
| `uq_erasure_active_per_user`, `ix_erasure_due` | erasure_request | B-tree, часткові | UNIQUE (user_id), (due_at) WHERE status \<\> 'COMPLETED' | Один активний запит; планове виконання DAT-07 |
| `uq_document_operation_client` | document_operation | B-tree UNIQUE | (session_id, client_id, client_seq) | Дедуплікація повторно надісланих операцій; REL-12 |
| `ix_document_retention` | document | B-tree, частковий | (read_only_since) WHERE read_only_since IS NOT NULL | Строки зберігання журналу (30 днів) і знімків (365 днів) |
| `ix_submission_session`, `ix_submission_user`, `ix_submission_task` | submission | B-tree | (…, created_at DESC) | Історія з фільтрами sessionId / userId / taskId і пагінацією; DAT-01; видалення ПД |
| `ix_submission_created_brin` | submission | BRIN | (created_at) | Строк зберігання 180 днів |
| `uq_execution_job_submission` | execution_job | B-tree UNIQUE | (submission_id) | 1:1 Submission ↔ Job; каскад |
| `ix_job_processing_lease` | execution_job | B-tree, частковий | (lease_expires_at) WHERE state = 'PROCESSING' | Реконсилятор кожні 10 с (JOB-07, 08); OrphanSandboxReaper (EXE-15) |
| `ix_job_created_stale` | execution_job | B-tree, частковий | (created_at) WHERE state = 'CREATED' | Повторна публікація / FAILED (JOB-09, 10) |
| `ix_job_inflight_initiator` | execution_job | B-tree, частковий | (initiator_id) WHERE state IN (CREATED, PENDING, PROCESSING) | Ліміт незавершених Job на кожен запит (JOB-14); index-only scan |
| `ix_job_session_history`, `ix_job_initiator_history` | execution_job | B-tree | (session_id \| initiator_id, created_at DESC) | Історія запусків (DAT-01) |
| `ix_job_run_retention` | execution_job | B-tree, частковий | (created_at) WHERE type = 'RUN' | Строк зберігання RUN — 30 днів |

**Типи індексів, що не застосовуються.** *Hash* — усі рівності вже покриваються B-tree (PK, UNIQUE), який додатково підтримує діапазони й сортування. *GIN* — немає запитів пошуку за вмістом `jsonb` (ops читаються діапазоном ревізій) і за елементами масиву `languages` (Д-01). *HNSW / IVFFlat (pgvector)* — модель не містить ембеддінгів; AI-функціональність поза межами v1.0 (SRS 1.2). **FK без індексу:** посилання на `app_user` (created_by, attached_by, requested_by) — рядки app_user не видаляються (надгробок), тому перевірка FK при видаленні батьківського рядка не виконується.

### 2.4.8. Конкурентний доступ і цілісність

| Сценарій | Механізм | Вимога |
|---|---|---|
| Перший запит користувача паралельно з кількох вкладок | `INSERT … ON CONFLICT (keycloak_sub) DO NOTHING` | IAM-06 |
| Приєднання до сесії: ліміт учасників, CREATED → ACTIVE | Транзакція: `SELECT … FOR UPDATE` рядка сесії → підрахунок → INSERT учасника → оновлення стану; PK (session_id, user_id) | SES-03…05 |
| Завершення сесії паралельно з іншою зміною | `@Version` (`UPDATE … WHERE version = ?`); конфлікт → HTTP 409 | SES-06 |
| Редагування завдання | `@Version` task; UNIQUE (task_id, version_no); тригер незмінності замороженої версії | TSK-01, TSK-02 |
| Присвоєння ревізії OT | Послідовний обробник у пам'яті (SRS-DC-04) + PK (session_id, revision) як захисний інваріант | COL-06 |
| Повторна відправка операції | UNIQUE (session_id, client_id, client_seq) | COL-13, REL-12 |
| Захоплення Job | `UPDATE … SET state='PROCESSING', attempt=attempt+1 … WHERE id=? AND state='PENDING'` (1 рядок — успіх) | JOB-02…04 |
| Фіксація результату після прострочення оренди | Fencing: `… WHERE state='PROCESSING' AND attempt=:claimed`; 0 рядків → результат відкидається, транзакція відкочується | REL-02 |
| Паралельні цикли реконсилятора | `SELECT … FOR UPDATE SKIP LOCKED` по `ix_job_processing_lease` / `ix_job_created_stale` | JOB-07…10 |
| Повторна доставка `audit.events` | PK (event_id, occurred_at) + `ON CONFLICT DO NOTHING` | DAT-02 |
| Rate Limiting | Атомарний Lua-скрипт Redis | JOB-12 |

### 2.4.9. Життєвий цикл даних: строки зберігання та видалення ПД

| Категорія (табл. 2.4-2) | Таблиці | Механізм видалення | Опорна мітка / індекс |
|---|---|---|---|
| Session, учасники, знімки — 365 днів після FINISHED | interview_session (+ CASCADE: participant, invite_token, session_task); document, document_snapshot | Щоденне планове завдання кожного сервісу | finished_at / ix_session_finished_retention; read_only_since / ix_document_retention |
| Журнал операцій — 30 днів після FINISHED | document_operation | DELETE за session_id документів із read_only_since \< now() − 30 днів | ix_document_retention + PK |
| Submission і результати — 180 днів | submission (+ CASCADE: execution_job, execution_result, test_case_result) | DELETE пакетами | ix_submission_created_brin |
| Job типу RUN і результати — 30 днів | execution_job (+ CASCADE: execution_result) | DELETE пакетами | ix_job_run_retention |
| Audit Log — 365 днів | audit_log_entry | `drop_audit_partitions_before(now() - interval '365 days')` | Межі секцій |
| Task, TaskVersion, TestCase — без обмеження | task, task_version, test_case | — | — |

**Протокол видалення ПД (DAT-07, DAT-08).** Оркестратор — Session & Task Service; стан — `erasure_request`. Кожен крок ідемпотентний; планове завдання повторює незавершені кроки до `due_at`.

1.  ADMINISTRATOR реєструє запит: `erasure_request` (PENDING, due_at = requested_at + 30 днів).

2.  Execution Service (`/internal/users/{id}/erasure`): видаляє submission користувача (каскадно Job і результати) та Job типу RUN, де він ініціатор → `execution_erased_at`.

3.  Collaboration Service (`/internal/users/{id}/erasure`): `UPDATE document_operation SET author_id = NULL` → `collaboration_erased_at`.

4.  Session & Task Service: `audit_log_entry.actor_id` ← HMAC-SHA-256(ключ із Docker secret, userId), перші 128 біт у форматі UUID; профіль → надгробок (display_name, email = NULL; keycloak_sub = `erased:<sha256(sub)>`; erased_at) → `profile_erased_at`.

5.  Запис події USER_DATA_ERASED з actor_id = ADMINISTRATOR; status = COMPLETED.

### 2.4.10. Верифікація моделі

| Перевірка | Метод | Результат |
|---|---|---|
| Рендеринг діаграм | `mmdc` (@mermaid-js/mermaid-cli 11.16.0, Chromium) | 4 діаграми v1.0 + чернетка v0.1: 0 синтаксичних помилок |
| Застосування DDL | PostgreSQL 16.15: `00-init-roles.sql` + 3 міграції V1 від імені ролей-власників | 17 таблиць, 19 FK, 62 CHECK, 29 індексів (крім PK), 0 помилок |
| Інваріанти та привілеї | 65 smoke-тестів від імені runtime-ролей (`tests/smoke.sh`): обмеження доменів, каскади, незмінність, CAS і fencing, дедуплікація, ізоляція схем, протокол видалення ПД | 65 / 65 |
| Використання індексів | `EXPLAIN` на 200 000 рядків execution_job | Реконсилятор, ліміт незавершених Job, історія сесії — Index Scan / Index Only Scan за частковими та складеними індексами |

### 2.4.11. Уточнення SRS, що випливають з моделі даних

Пропонуються до наступної версії `srs.md`; до затвердження модель реалізує наведені формулювання.

| Вимога | Чинне формулювання (суть) | Уточнення | Підстава |
|---|---|---|---|
| Табл. 2.4-1 | 11 логічних сутностей | Замінити посиланням на підрозділ 2.4 (17 таблиць, 3 схеми) | DR-01, DR-07 |
| SRS-FUN-TSK-02 | Нова версія, якщо для поточної існує Submission | Нова версія, якщо поточна прив'язана хоча б до однієї сесії | DR-12 |
| SRS-FUN-EXE-11 | Множина вердиктів Run не визначена | Run: OK, COMPILATION_ERROR, RUNTIME_ERROR, TIME_LIMIT_EXCEEDED, MEMORY_LIMIT_EXCEEDED, INTERNAL_ERROR | DR-17 |
| SRS-FUN-DAT-07, DAT-08 | Видалення профілю і Submission; псевдонім в Audit Log | Додатково: Job типу RUN користувача; author_id операцій документа → NULL; внутрішні endpoint `/internal/users/{id}/erasure` у Execution і Collaboration Service | DR-13 |
| SRS-FUN-JOB-12 | Ліміт у ковзному вікні 60 с | Недоступність сховища лічильників → HTTP 503 (fail-closed) | DR-35 |

### 2.4.12. Зміни v1.1 за результатами інтеграційного аудиту (2.7)

Модель даних доповнено міграціями Flyway V2 (`docs/db/*/V2__integration_fixes.sql`). ERD схеми execution вище наведено у версії 1.1.

| Міграція / артефакт | Зміна | ID |
|---|---|---|
| `execution/V2__integration_fixes.sql` | UNIQUE (id, type) на execution_job; стовпець job_type у execution_result і test_case_result зі складеним FK (job_id, job_type) → execution_job (id, type) ON DELETE CASCADE; CHECK вердикту за типом Job (RunVerdict / SubmissionVerdict); test_case_result лише для SUBMISSION; тригер fill_result_job_type заповнює job_type, тому код Worker і реконсилятора не змінюється | INT-06 |
| `execution/V2__integration_fixes.sql` | Представлення execution.job_payload: мова і код SUBMISSION із submission, task_id, task_version_id, attempt; SELECT для worker_app і execution_app (Claim Check, А-1 і А-2) | INT-02, INT-18 |
| `sessions/V2__integration_fixes.sql` | freeze_task_version_on_attach відхиляє прикріплення версії без тест-кейсів (P0001) | INT-07 |

Тести моделі даних v1.1 від імені runtime-ролей: 79/79 (smoke 2.4 і 14 інтеграційних кейсів 2.7).


## 2.5. Специфікація міжсервісних контрактів (API)

Деталізовану специфікацію ендпоінтів у форматі OpenAPI 3.0 зафіксовано у файлі [openapi.yaml](./api/openapi.yaml); внутрішній API Session & Task Service — у файлі [session-task-internal-api.yaml](./api/session-task-internal-api.yaml); асинхронні інтерфейси (RabbitMQ, STOMP) — у файлі [asyncapi.yaml](./api/asyncapi.yaml) (AsyncAPI 3.0). Контракти є джерелом для серверних інтерфейсів і клієнтських SDK (API-First); текст підрозділу описує їх вибір, конвенції і помилки.

| Атрибут | Значення |
|---|---|
| Підхід | API-First Design: контракт — джерело для серверних стабів і клієнтських SDK |
| Формат | OpenAPI 3.0.3, YAML |
| Контракти | `openapi.yaml` (публічний, 6 операцій); `session-task-internal-api.yaml` (внутрішній, 4 операції) |
| Базові артефакти | C4 L2 (2.1), C4 L3 (2.2), модель даних (2.4), [`srs.md`](./srs.md) v1.0 (SRS-IF-API-01, 02) |
| Версія контрактів | 1.0.0 (після аудиту API-01…API-32 — див. AI Insights) |
| Валідація | `oaslint`: 0 ERROR, 0 WARN для обох документів; 20 прикладів валідні щодо схем (2.5.6) |
| Розташування | `docs/api/openapi.yaml`; `docs/api/session-task-internal-api.yaml` |

### 2.5.1. Обрані інтерфейси

Обрано інтерфейси критичного бізнес-сценарію «запуск і перевірка коду кандидата»: вхід запиту від користувача та отримання прихованих тест-кейсів Worker. Обидва пов'язані з ключовою інженерною проблемою роботи — безпечним виконанням недовіреного коду та конфіденційністю оцінювання.

| Контракт | Від → До (C4 L2) | Зв'язки | Транспорт | Автентифікація | SRS |
|---|---|---|---|---|---|
| `openapi.yaml` | Single-Page Application → API Gateway → Execution Service | R-06, R-11 | HTTPS (TLS на API Gateway), JSON | JWT Bearer (Keycloak, користувач) | SRS-FUN-EXE-01…05, 11, 13; TST-01, 12, 13; JOB-12…15; DAT-01 |
| `session-task-internal-api.yaml` | Execution Service, Collaboration Service, Execution Worker → Session & Task Service | R-16, R-17, R-18 | HTTP у внутрішній мережі Docker (SRS-DC-10) | OAuth 2.0 Client Credentials, scope | SRS-FUN-IAM-05, SES-08, SES-09, TSK-04, TST-03…05 |

### 2.5.2. Конвенції контрактів

| Аспект | Правило |
|---|---|
| Ресурси | Іменники в множині, kebab-case: /executions, /submissions, /task-versions/{taskVersionId}/test-cases. Дії над ресурсом — під-ресурс (/executions/{jobId}/cancellation) |
| Версіонування | Префікс шляху: /api/v1 (публічний), /internal/v1 (внутрішній); info.version — SemVer контракту |
| Асинхронність | Запуск і перевірка — 202 Accepted + Location + jobId (AD-04). Результат — подія STOMP; GET — резервний канал |
| Ідентичність | Лише з токена (claim sub); тіла запитів не містять userId |
| Помилки | application/problem+json (RFC 9457): type, title, status, detail, instance, correlationId, errors\[\] |
| Обмеження | maxLength у схемах — у символах; байтові ліміти SRS (64 KiB, 1 MiB) перевіряє сервер → 413 |
| Відсутні значення | Поля зі \$ref не позначаються nullable (OAS 3.0.3); незаповнене поле відсутнє у відповіді |
| Наскрізне трасування | Заголовок X-Correlation-Id: у публічному API — необов'язковий (генерує API Gateway), у внутрішньому — обов'язковий |
| Пагінація | page (≥ 0), size (1…50, за замовчуванням 20); відповідь — items, page, size, totalElements |
| Генерація коду | operationId для кожної операції; лише іменовані схеми тіл; openapi-generator: spring (interfaceOnly) — сервер, typescript-fetch — SPA |

### 2.5.3. Execution API: SPA → API Gateway → Execution Service

Single-Page Application викликає операції через API Gateway (`https://<host>/api/v1`). Gateway перевіряє JWT, обмежує тіло 1 MiB, генерує X-Correlation-Id і маршрутизує `/api/v1/executions/**`, `/api/v1/submissions/**` до Execution Service (R-11). Execution Service повторно перевіряє JWT як OAuth2 Resource Server, перевіряє членство через внутрішній API (2.5.4), застосовує ліміти Redis, реєструє Execution Job і публікує його в RabbitMQ. Retry-фільтр Gateway для POST вимкнено (Д-04).

| Метод і шлях | operationId | Ролі (табл. 2.2-1) | Успіх | Помилки |
|---|---|---|---|---|
| POST /executions | `createExecution` | CANDIDATE, INTERVIEWER — учасник ACTIVE-сесії | 202 + Location | 400, 401, 403, 409, 413, 415, 429, 500, 503 |
| GET /executions | `listExecutions` | Учасник сесії; ADMINISTRATOR | 200 | 400, 401, 403, 500 |
| GET /executions/{jobId} | `getExecution` | Учасник сесії Job; ADMINISTRATOR | 200 | 401, 403, 404, 500 |
| POST /executions/{jobId}/cancellation | `cancelExecution` | Ініціатор Job | 200 | 401, 403, 404, 409, 500 |
| POST /submissions | `createSubmission` | CANDIDATE — учасник ACTIVE-сесії | 202 + Location | 400, 401, 403, 409, 413, 415, 429, 500, 503 |
| GET /submissions/{submissionId} | `getSubmission` | Учасник сесії (CANDIDATE — без HIDDEN); власник сесії, ADMINISTRATOR — повний звіт | 200 | 401, 403, 404, 500 |

Повний контракт (версія 1.1.0) — [docs/api/openapi.yaml](./api/openapi.yaml).

### 2.5.4. Session & Task Internal API: сервіси → Session & Task Service

Внутрішні виклики між контейнерами Docker-мережі (`http://session-task-service:8080/internal/v1`); API Gateway маршрути `/internal/**` не обслуговує (AD-01). Execution Service перевіряє членство і стан сесії перед Run/Submission (R-17) та отримує метадані версії завдання; Collaboration Service перевіряє членство перед SUBSCRIBE/SEND (R-16); Execution Worker отримує тест-кейси по одному (R-18) і передає input у sandbox через stdin, expectedOutput залишається в пам'яті Worker (AD-07). Кожен сервіс отримує токен у Keycloak за Client Credentials; набір scope обмежує доступ до HIDDEN тест-кейсів двома клієнтами.

| Метод і шлях | operationId | Scope | Клієнти | Успіх | Помилки |
|---|---|---|---|---|---|
| GET /sessions/{sessionId}/participants/{userId} | `getSessionParticipant` | `sessions.membership.read` | execution-service, collaboration-service | 200 | 401, 403, 404, 500 |
| GET /task-versions/{taskVersionId} | `getTaskVersion` | `tasks.versions.read` | execution-service | 200 | 401, 403, 404, 500 |
| GET /task-versions/{taskVersionId}/test-cases | `listTestCases` | `tasks.test-cases.read` | execution-worker, execution-service | 200 | 401, 403, 404, 409, 500 |
| GET /task-versions/{taskVersionId}/test-cases/{number} | `getTestCase` | `tasks.test-cases.read` | execution-worker, execution-service | 200 | 401, 403, 404, 409, 500 |

Повний контракт (версія 1.1.0) — [docs/api/session-task-internal-api.yaml](./api/session-task-internal-api.yaml).

### 2.5.5. Матриця помилок

| Статус | Умова | Вимога / джерело | Заголовки |
|---|---|---|---|
| 400 | Порушення схеми; мова поза SRS-DC-05; версія завдання не прив'язана до сесії | SRS-FUN-EXE-02; TSK-04 | — |
| 401 | Токен відсутній, прострочений, недійсний підпис, iss або aud | SRS-FUN-IAM-02; SEC-03 | WWW-Authenticate |
| 403 | Роль не дозволяє операцію; не учасник сесії; scope сервісного токена недостатній | SRS-FUN-IAM-04, IAM-05; табл. 2.2-1 | WWW-Authenticate (внутрішній) |
| 404 | Ресурс не існує; у внутрішньому API — також «не учасник» | — | — |
| 409 | Сесія FINISHED; Job не в стані PENDING; версія завдання не заморожена | SRS-FUN-SES-09; JOB-15; 2.4.3 | — |
| 413 | sourceCode \> 64 KiB, stdin \> 1 MiB, тіло \> 1 MiB (у байтах) | SRS-FUN-EXE-03; SEC-14 | — |
| 415 | Content-Type ≠ application/json | — | — |
| 429 | \> 10 Run + Submission за 60 с; ≥ 2 незавершені Job користувача | SRS-FUN-JOB-12…14 | Retry-After |
| 500 | Непередбачена помилка | — | X-Correlation-Id |
| 503 | RabbitMQ або сховище лічильників недоступні; редагування працює | SRS-NFR-REL-11; 2.4.6 | Retry-After |

### 2.5.6. Верифікація контрактів

| Перевірка | Метод | Результат |
|---|---|---|
| Синтаксис YAML | PyYAML зі строгим завантажувачем: дублікати ключів, нерядкові ключі | 0 помилок |
| Структура OAS 3.0.3 | `oaslint`: обов'язкові поля, дозволені поля об'єктів, розв'язання \$ref, path-параметри, унікальність operationId, коди статусів, наявність 2xx і 4xx/5xx, securitySchemes і scope | execution-api: 6 операцій, 20 схем — 0 ERROR, 0 WARN; internal: 4 операції, 10 схем — 0 ERROR, 0 WARN |
| Приклади проти схем | jsonschema (Draft 4) після перетворення схем OAS (nullable, format uuid / date-time) | 20 прикладів — валідні |
| Здатність валідатора виявляти дефекти | 5 мутацій контракту: недопустиме значення enum у прикладі, неоголошений path-параметр, нерозв'язний \$ref, код статусу без лапок, невизначена схема безпеки | 5 / 5 виявлено |
| Готовність до кодогенерації | operationId для 10 операцій; 0 inline-схем тіл; enum як іменовані схеми | Виконано |
| Гейт CI (план) | `npx @redocly/cli lint docs/api/*.yaml`; `openapi-generator-cli generate -g spring --additional-properties=interfaceOnly=true`; `-g typescript-fetch` | Виконується в CI; у середовищі підготовки документа мережевий доступ до реєстрів пакетів відсутній |

### 2.5.7. Наслідки для архітектурних артефактів

| Артефакт | Зміна | Підстава |
|---|---|---|
| C4 L2 (2.1.2) | Нові зв'язки: Execution Service, Collaboration Service, Execution Worker → Keycloak (token endpoint, OAuth 2.0 Client Credentials) | API-28 |
| C4 L3 (2.2) | SessionTestCaseClient: listTestCases + getTestCase по одному; кеш вмісту замороженої версії в пам'яті Worker; отримання сервісного токена | API-15, API-28 |
| API Gateway | Retry-фільтр для POST вимкнено; маршрути /internal/\*\* заблоковано | Д-04; AD-01 |
| SRS | SRS-IF-API-03 (внутрішній API) формалізовано `session-task-internal-api.yaml`; множина вердиктів Run — enum RunVerdict (узгоджено з 2.4.11) | API-14, API-21 |
| Прогалина G-01 | Машиночитні контракти AMQP і STOMP (AsyncAPI 3.0) — наступна ітерація; нормативна база — SRS-IF-AMQP-01…03, SRS-IF-WS-01 | Д-06 |

### 2.5.8. Зміни v1.1 за результатами інтеграційного аудиту (2.7)

Контракти оновлено до версії 1.1.0 і доповнено асинхронним контрактом AsyncAPI 3.0 (розрив G-01 закрито).

| Файл | Елемент | Зміна | ID |
|---|---|---|---|
| `session-task-internal-api.yaml` | GET /sessions/{sessionId}/participants/by-subject/{subject} | нова операція findSessionParticipantBySubject: subject (JWT sub, 1..255 ↔ app_user.keycloak_sub) → SessionParticipant з userId; scope sessions.membership.read | INT-01 |
| `session-task-internal-api.yaml` | SessionParticipant.leftAt; TestCaseList.items | описи: Member(u, s) вимагає leftAt = null; minItems = 1 гарантує тригер sessions V2 | INT-13, INT-07 |
| `openapi.yaml` | TestCaseResult | \+ exitCode (int32, nullable), stderr (≤ 65536), truncated; правило HIDDEN як для stdout; stdout і stderr — валідний UTF-8 | INT-11, INT-03 |
| `openapi.yaml` | SubmissionReport.sourceSha256; SourceCode; stdin | x-db-encoding: hex (bytea(32) ↔ 64 hex); x-max-bytes: 65536 / 1048576 | INT-12, INT-17 |
| `openapi.yaml` | ExecutionJob | language для SUBMISSION береться з job_payload | INT-18 |
| `asyncapi.yaml` (новий) | 9 каналів, 11 операцій, 8 повідомлень | AMQP: JobMessage (лише jobId, type), JobCompleted; STOMP: OperationFrame, OperationAck, OperationError, OperationBroadcast, CursorFrame, CursorUpdate | INT-08, INT-09, INT-10, INT-19 |


## 2.6. Моделювання логіки критичних вузлів

| Атрибут | Значення |
|---|---|
| Нотація | Схеми алгоритмів за ISO 5807:1985 (символи «Термінатор», «Процес», «Підготовка», «Рішення», «Дані», «Визначений процес»); Mermaid.js `graph TD` |
| Запис операцій | Присвоювання `:=`; порівняння лише в символі «Рішення»; логічні зв'язки AND, OR, NOT; індекси елементів `X[i]` (2.6.1) |
| Алгоритми | А-1 (24 блоки), А-2 (55 блоків), А-3 (38 блоків) |
| Базові артефакти | C4 L2 (2.1), C4 L3 (2.2), модель даних (2.4), API-контракти (2.5), [`srs.md`](./srs.md) |
| Версія | 1.1 (після аудиту ALG-01…ALG-43 і інтеграційного аудиту 2.7; зміни — 2.6.7) |
| Верифікація | `flowlint`: 0 порушень; рендеринг Mermaid: 3/3; моделювання А-3: збіжність 2000/2000; тести А-1, А-2: 8/8 (2.6.5) |

**Обґрунтування вибору вузлів.** Обрано три вузли з найвищою щільністю координаційної логіки та найвищою ціною помилки. А-1 і А-2 реалізують ключове завдання роботи — безпечне виконання недовіреного коду: А-1 забезпечує виконання Job не більше ніж однією актуальною спробою за доставки «щонайменше один раз» і відмов Worker; А-2 — провіжінінг ізольованого контейнера з квотами і конфіденційність прихованих тест-кейсів. А-3 реалізує другу інженерну проблему — консистентність спільного редагування за конкурентного доступу. У системі відсутні виклики LLM; помилки зовнішніх сервісів, які обробляють алгоритми, — це відмови PostgreSQL, RabbitMQ, Docker Engine API і Session & Task Service.

| Алгоритм | Контейнер C4 L2 | Компоненти C4 L3 | Інженерна проблема |
|---|---|---|---|
| А-1 | Execution Worker | ExecuteJobService, ExecutionJobListener, LeaseHeartbeatScheduler | Конкурентне захоплення, втрата оренди, застарілий Worker, ідемпотентність |
| А-2 | Execution Worker | JudgeService, VerdictPolicy, DockerSandboxAdapter, SandboxConfigGuard | Ізоляція RCE, квотування ресурсів, конфіденційність expectedOutput |
| А-3 | Collaboration Service | — (рівень L3 не деталізовано) | Збіжність документа за паралельних правок, ідемпотентність після перепідключення |

### 2.6.1. Правила оформлення схем і запису операцій

**Таблиця 2.6-1. Символи схем алгоритмів (ISO 5807:1985) і синтаксис Mermaid.js**

| Символ | Mermaid | Застосування | Приклад |
|---|---|---|---|
| Термінатор | `([ … ])` | Початок і кінець алгоритму | `Початок А-1, Кінець А-1` |
| Процес | `[ … ]` | Обчислення, присвоювання | `k := M.jobId` |
| Підготовка | `{{ … }}` | Ініціалізація лічильників циклу | `i := 1; p := 0; f := ∅` |
| Рішення | `{ … }` | Умова з двома виходами «Так» / «Ні» | `i ≤ N` |
| Дані | `[/ … /]` | Ввід/вивід: повідомлення черги, БД, Docker Engine API, STOMP | `M := Receive(execution.jobs)` |
| Визначений процес | `[[ … ]]` | Виклик іншого алгоритму або підпрограми | `R := Judge(Job[k], lost[k])` |

Лінії потоку спрямовані зверху вниз; виходи символу «Рішення» підписано «Так» / «Ні». Кожен алгоритм має один термінатор «Початок» і один «Кінець». ISO 5807 регламентує символи і правила побудови схем, але не форму записів усередині символів; запис операцій визначено правилами нормоконтролю (табл. 2.6-2).

**Таблиця 2.6-2. Нотація операцій усередині символів**

| Позначення | Значення | Приклад |
|---|---|---|
| `:=` | Присвоювання (запис значення в змінну або поле) | `a := Job[k].attempt` |
| `=, ≠, <, ≤, >, ≥` | Порівняння — лише в символі «Рішення» | `i ≤ N` |
| `AND, OR, NOT` | Логічні зв'язки, лише великими літерами | `err ≠ ∅ OR NOT IsUuid(M.jobId)` |
| `∈, ∉` | Належність множині | `M.type ∉ {RUN, SUBMISSION}` |
| `X[i]` | i-й елемент колекції; індексація з 1 | `T[i], E[i], v[i], D.H[j]` |
| `X.f` | Поле запису | `E[i].oomKilled` |
| `\|X\|` | Кількість елементів колекції або довжина рядка в символах | `\|F.ops\|, \|D.content\|` |
| `Bytes(s)` | Довжина рядка в байтах UTF-8 | `Bytes(c) > DOC_LIMIT` |
| `∅` | Відсутнє значення (null) або порожня колекція | `C := ∅` |
| `TRUE, FALSE` | Логічні константи | `lost[k] := FALSE` |
| `(r, err) := F(…)` | Виклик зовнішнього ресурсу: результат r і помилка err; err ≠ ∅ — після вичерпання повторів клієнта | `(V, err) := GetTaskVersion(…)` |
| `p := e; q := e′` | Кілька присвоювань в одному символі «Процес» виконуються зліва направо | `i := 1; p := 0; f := ∅` |
| `ВЕЛИКІ_ЛІТЕРИ` | Іменовані константи і значення перелічень | `OUT_LIMIT, PASSED` |

**Таблиця 2.6-3. Іменовані константи**

| Константа | Значення | Призначення | Джерело |
|---|---|---|---|
| `LEASE_TTL` | 30 с | Тривалість оренди Job | SRS-FUN-JOB-03 |
| `RENEW_PERIOD` | 10 с | Період продовження оренди (LeaseHeartbeatScheduler) | SRS-FUN-JOB-05 |
| `RENEW_FAIL_MAX` | 2 | Невдалих продовжень поспіль до lost\[k\] := TRUE; 2 · RENEW_PERIOD \< LEASE_TTL | Новий (ALG-16) |
| `MAX_ATTEMPT` | 3 | Спроб виконання Job (реконсилятор) | SRS-FUN-JOB-07, 08 |
| `DELIVERY_LIMIT` | 3 | Доставок повідомлення до DLQ (x-delivery-limit) | SRS-DC-08; JOB-11 |
| `COMPILE_TIMEOUT` | 15 с | Ліміт компіляції (wall-clock) | SRS-FUN-EXE-07 |
| `Job.runTimeoutMs` | 10 000 мс | Ліміт Run за замовчуванням | SRS-FUN-EXE-08 |
| `tl := V.timeLimitMs` | 100…5000 мс | Ліміт тест-кейсу | SRS-FUN-EXE-08; схема TaskVersion (2.5) |
| `N_MAX` | 50 | Максимум тест-кейсів версії | Схема TaskVersion (2.5) |
| `OUT_LIMIT` | 65 536 Б | Ліміт stdout / stderr у звіті | SRS-FUN-EXE-10 |
| `DOC_LIMIT` | 65 536 Б | Ліміт розміру документа | SRS-FUN-COL-14 |
| `SNAPSHOT_EVERY` | 100 | Ревізій між знімками | SRS-FUN-COL-12 |
| `MAX_LAG` | 1000 | Операцій історії в пам'яті; максимальне відставання baseRevision | Новий (ALG-31) |
| `LOCK_TIMEOUT` | 2 с | Очікування блокування документа | Новий (ALG-29) |
| `Повтори клієнта` | 3 спроби, 2 с, затримка 100 · 2^k мс | Політика Resilience4j для внутрішнього API і БД | C4 L3: SessionTestCaseClient |

### 2.6.2. Алгоритм А-1. Координація виконання Execution Job: захоплення з орендою та фіксація з fencing token

| Атрибут | Значення |
|---|---|
| Призначення | Гарантує, що кожен Execution Job виконується не більше ніж однією актуальною спробою, а результат фіксується лише власником поточної оренди. Реалізує ExecuteJobService, ExecutionJobListener, LeaseHeartbeatScheduler, ListenerErrorHandler (C4 L3, 2.2). |
| Вхідні дані | M — повідомлення черги execution.jobs (Claim Check: jobId, type); W — ідентифікатор екземпляра Worker. |
| Вихідні дані | Фінальний стан Job (COMPLETED / FAILED) з результатом або звільнена оренда; підтвердження повідомлення (Ack / Nack / Reject). |
| Вимоги SRS | SRS-FUN-JOB-02…08, 11; TST-09; EXE-12, 13; SRS-IF-AMQP-02, 03; SRS-DC-08 |
| Склад схеми | 24 блоки: Рішення — 8, Процес — 8, Дані — 5, Підготовка — 0, Визначений процес — 1, Термінатор — 2; ліній — 31 |

#### Визначення операцій А-1

``` text
Claim(Job[k], W):  атомарно (одна транзакція, умовний UPDATE)
    якщо Job[k].state = PENDING:
        Job[k].state := PROCESSING; Job[k].attempt := Job[k].attempt + 1
        Job[k].leaseOwner := W; Job[k].leaseExpiresAt := now() + LEASE_TTL; n := 1
    інакше n := 0
    Job[k] := рядок execution.job_payload (Claim Check: для SUBMISSION мова, код і taskVersionId — із submission)

Fence(Job[k], a) ≡ Job[k].state = PROCESSING AND Job[k].attempt = a AND Job[k].leaseOwner = W

Renew(Job[k]; fence := a):    Fence(Job[k], a) ⇒ Job[k].leaseExpiresAt := now() + LEASE_TTL
Release(Job[k]; fence := a):  Fence(Job[k], a) ⇒ Job[k].leaseExpiresAt := now()
Complete(Job[k], s, R; fence := a):  одна транзакція, Fence(Job[k], a) ⇒
    Job[k].state := s; Job[k].finishedAt := now(); Job[k].leaseOwner := ∅; Job[k].leaseExpiresAt := ∅
    RUN: execution_result := R.results[1] ∪ (R.verdict, R.compileOutput)
    SUBMISSION: execution_result := (R.verdict, R.compileOutput); test_case_result[i] := R.results[i], i := 1 … |R.results|
    m — кількість змінених рядків, m ∈ {0, 1}

А-1.1 Heartbeat (LeaseHeartbeatScheduler), кожні RENEW_PERIOD для кожного k: HB[k] ≠ ∅
    (m, err) := Renew(Job[k]; fence := HB[k].a)
    m = 0                       ⇒ lost[k] := TRUE
    err ≠ ∅                     ⇒ g[k] := g[k] + 1;  g[k] ≥ RENEW_FAIL_MAX ⇒ lost[k] := TRUE
    err = ∅ AND m = 1           ⇒ g[k] := 0
```

#### Покроковий опис А-1 (таблиця 2.6-4)

Номер кроку збігається з номером блоку на схемі. Перехід «→ n» — безумовний; для символу «Рішення» вказано обидва виходи.

| № | Символ ISO 5807 | Вміст блоку | Перехід |
|---|---|---|---|
| 0 | Термінатор | Початок А-1 | → 1 |
| 1 | Дані | `M := Receive(execution.jobs)` | → 2 |
| 2 | Рішення | `M.jobId = ∅ OR NOT IsUuid(M.jobId) OR M.type ∉ {RUN, SUBMISSION}` | Так → 3; Ні → 4 |
| 3 | Дані | `Reject(M, requeue := FALSE)` | → 23 |
| 4 | Процес | `k := M.jobId` | → 5 |
| 5 | Процес | `(n, err) := Claim(Job[k], W)` | → 6 |
| 6 | Рішення | `err ≠ ∅` | Так → 7; Ні → 8 |
| 7 | Дані | `Nack(M, requeue := TRUE)` | → 23 |
| 8 | Рішення | `n = 0` | Так → 22; Ні → 9 |
| 9 | Процес | `a := Job[k].attempt; lost[k] := FALSE; HB[k] := (W, a)` | → 10 |
| 10 | Визначений процес | `R := Judge(Job[k], lost[k]) (алгоритм А-2)` | → 11 |
| 11 | Процес | `HB[k] := ∅` | → 12 |
| 12 | Рішення | `lost[k] = TRUE` | Так → 22; Ні → 13 |
| 13 | Рішення | `R.kind = TRANSIENT` | Так → 14; Ні → 15 |
| 14 | Процес | `(m, err) := Release(Job[k]; fence := a)` | → 22 |
| 15 | Рішення | `R.kind = PERMANENT` | Так → 16; Ні → 17 |
| 16 | Процес | `s := FAILED; R.verdict := INTERNAL_ERROR` | → 18 |
| 17 | Процес | `s := COMPLETED` | → 18 |
| 18 | Процес | `(m, err) := Complete(Job[k], s, R; fence := a)` | → 19 |
| 19 | Рішення | `err ≠ ∅` | Так → 7; Ні → 20 |
| 20 | Рішення | `m = 0` | Так → 22; Ні → 21 |
| 21 | Дані | `Publish(execution.events, JobCompleted(k, Job[k].type, Job[k].sessionId, s, R.verdict))` | → 22 |
| 22 | Дані | `Ack(M)` | → 23 |
| 23 | Термінатор | Кінець А-1 | — |

#### Схема А-1

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryBorderColor": "#000000", "primaryTextColor": "#000000", "lineColor": "#000000", "fontFamily": "Times New Roman, Liberation Serif, serif", "fontSize": "14px"}, "flowchart": {"curve": "linear", "nodeSpacing": 30, "rankSpacing": 34, "htmlLabels": true}}}%%
graph TD
    S(["Початок А-1"])
    I1[/"1. M := Receive(execution.jobs)"/]
    D1{"2. M.jobId = ∅ OR NOT IsUuid(M.jobId)<br/>OR M.type ∉ {RUN, SUBMISSION}"}
    O1[/"3. Reject(M, requeue := FALSE)"/]
    P1["4. k := M.jobId"]
    P2["5. (n, err) := Claim(Job[k], W)"]
    D2{"6. err ≠ ∅"}
    O2[/"7. Nack(M, requeue := TRUE)"/]
    D3{"8. n = 0"}
    P3["9. a := Job[k].attempt<br/>lost[k] := FALSE<br/>HB[k] := (W, a)"]
    SB[["10. R := Judge(Job[k], lost[k])<br/>(алгоритм А-2)"]]
    P4["11. HB[k] := ∅"]
    D4{"12. lost[k] = TRUE"}
    D5{"13. R.kind = TRANSIENT"}
    P5["14. (m, err) := Release(Job[k]; fence := a)"]
    D6{"15. R.kind = PERMANENT"}
    P6["16. s := FAILED<br/>R.verdict := INTERNAL_ERROR"]
    P7["17. s := COMPLETED"]
    P8["18. (m, err) := Complete(Job[k], s, R; fence := a)"]
    D7{"19. err ≠ ∅"}
    D8{"20. m = 0"}
    O3[/"21. Publish(execution.events,<br/>JobCompleted(k, Job[k].type, Job[k].sessionId, s, R.verdict))"/]
    O4[/"22. Ack(M)"/]
    E(["Кінець А-1"])
    S --> I1
    I1 --> D1
    D1 -->|Так| O1
    D1 -->|Ні| P1
    O1 --> E
    P1 --> P2
    P2 --> D2
    D2 -->|Так| O2
    D2 -->|Ні| D3
    O2 --> E
    D3 -->|Так| O4
    D3 -->|Ні| P3
    P3 --> SB
    SB --> P4
    P4 --> D4
    D4 -->|Так| O4
    D4 -->|Ні| D5
    D5 -->|Так| P5
    D5 -->|Ні| D6
    P5 --> O4
    D6 -->|Так| P6
    D6 -->|Ні| P7
    P6 --> P8
    P7 --> P8
    P8 --> D7
    D7 -->|Так| O2
    D7 -->|Ні| D8
    D8 -->|Так| O4
    D8 -->|Ні| O3
    O3 --> O4
    O4 --> E
    classDef default fill:#ffffff,stroke:#000000,stroke-width:1.2px,color:#000000
```

*Рисунок 2.6-1 — Схема алгоритму А-1. Координація виконання Execution Job: захоплення з орендою та фіксація з fencing token*

#### Обробка виняткових ситуацій А-1

| Ситуація | Поведінка | Блоки | SRS |
|---|---|---|---|
| Дублікат доставки, Job уже PROCESSING / COMPLETED / CANCELLED | Claim → n = 0 → Ack(M) без виконання | 8, 22 | JOB-04, 15 |
| Невалідне повідомлення (poison) | Reject(requeue := FALSE) → execution.jobs.dlq | 2, 3 | JOB-11 |
| PostgreSQL недоступний під час Claim або Complete | Nack(requeue := TRUE); ≤ DELIVERY_LIMIT доставок; оренда спливає → реконсилятор | 6, 7, 19 | JOB-07, 11; DC-08 |
| Інфраструктурний збій у А-2 (TRANSIENT) | Release з fence → Ack; реконсилятор: attempt \< 3 → PENDING, інакше FAILED/INTERNAL_ERROR | 13, 14 | JOB-07, 08; TST-09 |
| Дефект даних або порушення SANDBOX-PROFILE (PERMANENT) | FAILED, INTERNAL_ERROR без повторів | 15, 16 | TST-09; SEC-06 |
| Втрата оренди (Renew змінив 0 рядків або 2 невдалі продовження) | Результат відкидається, Ack; Job уже належить іншій спробі | 12 | JOB-05 |
| Застарілий Worker фіксує результат | Complete з fence := a → m = 0 → результат відкидається | 18, 20 | JOB-02 |
| Помилка публікації події після коміту | Стан Job зафіксовано; результат доступний через GET /executions/{jobId} | 21 | EXE-13 |

**Завершуваність.** Алгоритм не містить циклів. Кожен зовнішній виклик обмежено тайм-аутом і ≤ 3 повторами клієнта; виклик А-2 скінченний (2.6.3). Повторне виконання Job обмежено MAX_ATTEMPT = 3, повторна доставка — DELIVERY_LIMIT = 3.

### 2.6.3. Алгоритм А-2. Ізольоване виконання рішення в ефемерному sandbox-контейнері з квотуванням ресурсів (Judge)

| Атрибут | Значення |
|---|---|
| Призначення | Динамічний провіжінінг ефемерного sandbox-контейнера з квотуванням ресурсів, компіляція, запуск рішення на тест-кейсах окремими процесами, порівняння виводу поза контейнером і визначення вердикту. Реалізує JudgeService, VerdictPolicy, OutputComparator, DockerSandboxAdapter, SandboxSpecFactory, SandboxConfigGuard, BoundedOutputCollector (C4 L3, 2.2). |
| Вхідні дані | Job — рядок execution.job_payload (type, language, sourceCode, stdin, runTimeoutMs, taskVersionId); lost\[k\] — ознака втрати оренди, яку оновлює А-1.1. |
| Вихідні дані | R — kind, verdict, compileOutput, results\[1 … N\]. |
| Вимоги SRS | SRS-FUN-EXE-06…10, 14, 15; TST-03…10; SRS-NFR-SEC-06…08; табл. 2.3-2 |
| Склад схеми | 55 блоків: Рішення — 23, Процес — 21, Дані — 8, Підготовка — 1, Визначений процес — 0, Термінатор — 2; ліній — 77 |

#### Визначення операцій А-2

``` text
R.kind ∈ {OK, TRANSIENT, PERMANENT, LEASE_LOST}
    OK         — вердикт отримано (включно з COMPILATION_ERROR)
    TRANSIENT  — інфраструктурний збій після вичерпання повторів клієнта; повтор Job можливий
    PERMANENT  — дефект даних або конфігурації; повтор не змінить результат
    LEASE_LOST — оренду втрачено; результат не фіксується

Exec(C, cmd, stdin := in, timeout := t, outLimit := L) → E:
    E.exitCode, E.stdout (≤ L байт), E.stderr (≤ OUT_LIMIT), E.wallMs, E.peakMemKiB,
    E.timedOut (процес примусово завершено після t), E.oomKilled, E.truncated (вивід > L)
Norm(x):  видалення кінцевих пробільних символів кожного рядка і кінцевих порожніх рядків (SRS-FUN-TST-06)
Utf8Trunc(x, n):  невалідний UTF-8 і NUL → U+FFFD; обрізання до ≤ n байтів по межі кодової точки
Result(i, v, E, t) := (i, v, t.visibility, t.inputSize, E.exitCode, E.wallMs, E.peakMemKiB,
    stdout, stderr, E.truncated); stdout := ∅ при v = PASSED, інакше Utf8Trunc(E.stdout, OUT_LIMIT);
    stderr := Utf8Trunc(E.stderr, OUT_LIMIT); для RUN t = ∅
Conforms(Spec, SANDBOX_PROFILE):  network = none AND readOnlyRootfs = TRUE AND capDrop = ALL
    AND noNewPrivileges = TRUE AND pidsLimit ≤ 64 AND memorySwap = memory AND user = 10001:10001
    AND privileged = FALSE AND |bindMounts| = 0          (табл. 2.3-2; SandboxConfigGuard)
```

#### Покроковий опис А-2 (таблиця 2.6-5)

Номер кроку збігається з номером блоку на схемі. Перехід «→ n» — безумовний; для символу «Рішення» вказано обидва виходи.

| № | Символ ISO 5807 | Вміст блоку | Перехід |
|---|---|---|---|
| 0 | Термінатор | Початок А-2 | → 1 |
| 1 | Дані | `Ввід: Job, lost[Job.id]` | → 2 |
| 2 | Процес | `k := Job.id; C := ∅; Lang := Registry[Job.language]` | → 3 |
| 3 | Рішення | `Lang = ∅` | Так → 4; Ні → 5 |
| 4 | Процес | `R.kind := PERMANENT` | → 51 |
| 5 | Рішення | `Job.type = SUBMISSION` | Так → 6; Ні → 11 |
| 6 | Дані | `(V, err) := GetTaskVersion(Job.taskVersionId)` | → 7 |
| 7 | Рішення | `err ≠ ∅` | Так → 8; Ні → 9 |
| 8 | Процес | `R.kind := TRANSIENT` | → 51 |
| 9 | Рішення | `V.frozen = FALSE OR V.testCaseCount = 0 OR Job.language ∉ V.languages` | Так → 4; Ні → 10 |
| 10 | Процес | `N := V.testCaseCount; tl := V.timeLimitMs; mem := V.memoryLimitMiB` | → 12 |
| 11 | Процес | `N := 1; tl := Job.runTimeoutMs; mem := Lang.memoryMiB` | → 12 |
| 12 | Процес | `Spec := SandboxSpec(Lang.image, mem, SANDBOX_PROFILE); Spec.labels := {role: sandbox, jobId: k}` | → 13 |
| 13 | Рішення | `NOT Conforms(Spec, SANDBOX_PROFILE)` | Так → 4; Ні → 14 |
| 14 | Дані | `(C, err) := CreateAndUpload(Spec, Job.sourceCode)` | → 15 |
| 15 | Рішення | `err ≠ ∅` | Так → 8; Ні → 16 |
| 16 | Рішення | `Lang.compileCmd ≠ ∅` | Так → 17; Ні → 21 |
| 17 | Дані | `(X, err) := Exec(C, Lang.compileCmd, stdin := ∅, timeout := COMPILE_TIMEOUT)` | → 18 |
| 18 | Рішення | `err ≠ ∅` | Так → 8; Ні → 19 |
| 19 | Рішення | `X.timedOut = TRUE OR X.exitCode ≠ 0` | Так → 20; Ні → 21 |
| 20 | Процес | `R.kind := OK; R.verdict := COMPILATION_ERROR; R.compileOutput := Utf8Trunc(X.stderr, OUT_LIMIT)` | → 51 |
| 21 | Підготовка | `i := 1; p := 0; f := ∅` | → 22 |
| 22 | Рішення | `i ≤ N` | Так → 23; Ні → 46 |
| 23 | Рішення | `lost[k] = TRUE` | Так → 24; Ні → 25 |
| 24 | Процес | `R.kind := LEASE_LOST` | → 51 |
| 25 | Рішення | `Job.type = SUBMISSION` | Так → 26; Ні → 29 |
| 26 | Дані | `(T[i], err) := GetTestCase(Job.taskVersionId, i)` | → 27 |
| 27 | Рішення | `err ≠ ∅` | Так → 8; Ні → 28 |
| 28 | Процес | `t := T[i]; in := T[i].input; L := Bytes(T[i].expectedOutput) + OUT_LIMIT` | → 30 |
| 29 | Процес | `t := ∅; in := Job.stdin; L := OUT_LIMIT` | → 30 |
| 30 | Дані | `(E[i], err) := Exec(C, Lang.runCmd, stdin := in, timeout := tl, outLimit := L)` | → 31 |
| 31 | Рішення | `err ≠ ∅` | Так → 8; Ні → 32 |
| 32 | Рішення | `E[i].timedOut = TRUE` | Так → 33; Ні → 34 |
| 33 | Процес | `v[i] := TIME_LIMIT_EXCEEDED` | → 43 |
| 34 | Рішення | `E[i].oomKilled = TRUE` | Так → 35; Ні → 36 |
| 35 | Процес | `v[i] := MEMORY_LIMIT_EXCEEDED` | → 43 |
| 36 | Рішення | `E[i].exitCode ≠ 0` | Так → 37; Ні → 38 |
| 37 | Процес | `v[i] := RUNTIME_ERROR` | → 43 |
| 38 | Рішення | `Job.type = RUN` | Так → 39; Ні → 40 |
| 39 | Процес | `v[i] := OK` | → 43 |
| 40 | Рішення | `E[i].truncated = FALSE AND Norm(E[i].stdout) = Norm(T[i].expectedOutput)` | Так → 41; Ні → 42 |
| 41 | Процес | `v[i] := PASSED; p := p + 1` | → 45 |
| 42 | Процес | `v[i] := WRONG_ANSWER` | → 43 |
| 43 | Рішення | `v[i] ≠ PASSED AND f = ∅` | Так → 44; Ні → 45 |
| 44 | Процес | `f := v[i]` | → 45 |
| 45 | Процес | `R.results[i] := Result(i, v[i], E[i], t); i := i + 1` | → 22 |
| 46 | Рішення | `Job.type = RUN` | Так → 47; Ні → 48 |
| 47 | Процес | `R.kind := OK; R.verdict := v[1]` | → 51 |
| 48 | Рішення | `p = N` | Так → 49; Ні → 50 |
| 49 | Процес | `R.kind := OK; R.verdict := ACCEPTED` | → 51 |
| 50 | Процес | `R.kind := OK; R.verdict := f` | → 51 |
| 51 | Рішення | `C ≠ ∅` | Так → 52; Ні → 53 |
| 52 | Дані | `err := Remove(C, force := TRUE)` | → 53 |
| 53 | Дані | `Вивід: R` | → 54 |
| 54 | Термінатор | Кінець А-2 | — |

#### Схема А-2

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryBorderColor": "#000000", "primaryTextColor": "#000000", "lineColor": "#000000", "fontFamily": "Times New Roman, Liberation Serif, serif", "fontSize": "14px"}, "flowchart": {"curve": "linear", "nodeSpacing": 30, "rankSpacing": 34, "htmlLabels": true}}}%%
graph TD
    S(["Початок А-2"])
    I0[/"1. Ввід: Job, lost[Job.id]"/]
    P0["2. k := Job.id; C := ∅<br/>Lang := Registry[Job.language]"]
    D0{"3. Lang = ∅"}
    PP["4. R.kind := PERMANENT"]
    D1{"5. Job.type = SUBMISSION"}
    I1[/"6. (V, err) := GetTaskVersion(Job.taskVersionId)"/]
    D2{"7. err ≠ ∅"}
    PT["8. R.kind := TRANSIENT"]
    D3{"9. V.frozen = FALSE OR V.testCaseCount = 0<br/>OR Job.language ∉ V.languages"}
    P1["10. N := V.testCaseCount<br/>tl := V.timeLimitMs<br/>mem := V.memoryLimitMiB"]
    P2["11. N := 1<br/>tl := Job.runTimeoutMs<br/>mem := Lang.memoryMiB"]
    P3["12. Spec := SandboxSpec(Lang.image, mem, SANDBOX_PROFILE)<br/>Spec.labels := {role: sandbox, jobId: k}"]
    D4{"13. NOT Conforms(Spec, SANDBOX_PROFILE)"}
    I2[/"14. (C, err) := CreateAndUpload(Spec, Job.sourceCode)"/]
    D5{"15. err ≠ ∅"}
    D6{"16. Lang.compileCmd ≠ ∅"}
    I3[/"17. (X, err) := Exec(C, Lang.compileCmd,<br/>stdin := ∅, timeout := COMPILE_TIMEOUT)"/]
    D7{"18. err ≠ ∅"}
    D8{"19. X.timedOut = TRUE OR X.exitCode ≠ 0"}
    P4["20. R.kind := OK<br/>R.verdict := COMPILATION_ERROR<br/>R.compileOutput := Utf8Trunc(X.stderr, OUT_LIMIT)"]
    Q1{{"21. i := 1; p := 0; f := ∅"}}
    D9{"22. i ≤ N"}
    D10{"23. lost[k] = TRUE"}
    PL["24. R.kind := LEASE_LOST"]
    D11{"25. Job.type = SUBMISSION"}
    I4[/"26. (T[i], err) := GetTestCase(Job.taskVersionId, i)"/]
    D12{"27. err ≠ ∅"}
    P5["28. t := T[i]; in := T[i].input<br/>L := Bytes(T[i].expectedOutput) + OUT_LIMIT"]
    P6["29. t := ∅; in := Job.stdin<br/>L := OUT_LIMIT"]
    I5[/"30. (E[i], err) := Exec(C, Lang.runCmd, stdin := in,<br/>timeout := tl, outLimit := L)"/]
    D13{"31. err ≠ ∅"}
    D14{"32. E[i].timedOut = TRUE"}
    V1["33. v[i] := TIME_LIMIT_EXCEEDED"]
    D15{"34. E[i].oomKilled = TRUE"}
    V2["35. v[i] := MEMORY_LIMIT_EXCEEDED"]
    D16{"36. E[i].exitCode ≠ 0"}
    V3["37. v[i] := RUNTIME_ERROR"]
    D17{"38. Job.type = RUN"}
    V4["39. v[i] := OK"]
    D18{"40. E[i].truncated = FALSE AND<br/>Norm(E[i].stdout) = Norm(T[i].expectedOutput)"}
    V5["41. v[i] := PASSED<br/>p := p + 1"]
    V6["42. v[i] := WRONG_ANSWER"]
    D19{"43. v[i] ≠ PASSED AND f = ∅"}
    P7["44. f := v[i]"]
    P8["45. R.results[i] := Result(i, v[i], E[i], t)<br/>i := i + 1"]
    D20{"46. Job.type = RUN"}
    P9["47. R.kind := OK<br/>R.verdict := v[1]"]
    D21{"48. p = N"}
    P10["49. R.kind := OK<br/>R.verdict := ACCEPTED"]
    P11["50. R.kind := OK<br/>R.verdict := f"]
    DC{"51. C ≠ ∅"}
    I6[/"52. err := Remove(C, force := TRUE)"/]
    O1[/"53. Вивід: R"/]
    E(["Кінець А-2"])
    S --> I0
    I0 --> P0
    P0 --> D0
    D0 -->|Так| PP
    D0 -->|Ні| D1
    PP --> DC
    D1 -->|Так| I1
    D1 -->|Ні| P2
    I1 --> D2
    D2 -->|Так| PT
    D2 -->|Ні| D3
    PT --> DC
    D3 -->|Так| PP
    D3 -->|Ні| P1
    P1 --> P3
    P2 --> P3
    P3 --> D4
    D4 -->|Так| PP
    D4 -->|Ні| I2
    I2 --> D5
    D5 -->|Так| PT
    D5 -->|Ні| D6
    D6 -->|Так| I3
    D6 -->|Ні| Q1
    I3 --> D7
    D7 -->|Так| PT
    D7 -->|Ні| D8
    D8 -->|Так| P4
    D8 -->|Ні| Q1
    P4 --> DC
    Q1 --> D9
    D9 -->|Так| D10
    D9 -->|Ні| D20
    D10 -->|Так| PL
    D10 -->|Ні| D11
    PL --> DC
    D11 -->|Так| I4
    D11 -->|Ні| P6
    I4 --> D12
    D12 -->|Так| PT
    D12 -->|Ні| P5
    P5 --> I5
    P6 --> I5
    I5 --> D13
    D13 -->|Так| PT
    D13 -->|Ні| D14
    D14 -->|Так| V1
    D14 -->|Ні| D15
    D15 -->|Так| V2
    D15 -->|Ні| D16
    D16 -->|Так| V3
    D16 -->|Ні| D17
    D17 -->|Так| V4
    D17 -->|Ні| D18
    D18 -->|Так| V5
    D18 -->|Ні| V6
    V1 --> D19
    V2 --> D19
    V3 --> D19
    V4 --> D19
    V6 --> D19
    V5 --> P8
    D19 -->|Так| P7
    D19 -->|Ні| P8
    P7 --> P8
    P8 --> D9
    D20 -->|Так| P9
    D20 -->|Ні| D21
    D21 -->|Так| P10
    D21 -->|Ні| P11
    P9 --> DC
    P10 --> DC
    P11 --> DC
    DC -->|Так| I6
    DC -->|Ні| O1
    I6 --> O1
    O1 --> E
    classDef default fill:#ffffff,stroke:#000000,stroke-width:1.2px,color:#000000
```

*Рисунок 2.6-2 — Схема алгоритму А-2. Ізольоване виконання рішення в ефемерному sandbox-контейнері з квотуванням ресурсів (Judge)*

#### Обробка виняткових ситуацій А-2

| Ситуація | Поведінка | Блоки | SRS |
|---|---|---|---|
| Мова поза реєстром | PERMANENT | 3, 4 | DC-05 |
| Версія не заморожена, 0 тест-кейсів, мова не дозволена | PERMANENT (не ACCEPTED) | 9, 4 | TSK-04; TST-08 |
| Помилка внутрішнього API або Docker Engine API | TRANSIENT; контейнер видаляється | 7, 15, 18, 27, 31 → 8 | TST-09 |
| Невідповідність Spec профілю SANDBOX-PROFILE | PERMANENT, контейнер не створюється (fail-closed) | 13 | SEC-06 |
| Компіляція перевищила COMPILE_TIMEOUT | COMPILATION_ERROR | 19, 20 | EXE-07 |
| Нескінченний цикл програми | Примусове завершення після tl → TIME_LIMIT_EXCEEDED | 30, 32, 33 | EXE-08 |
| OOM-kill (exit code 137) | MEMORY_LIMIT_EXCEEDED, не RUNTIME_ERROR | 34, 35 | EXE-09 |
| Нескінченний вивід | Обрізання до L, truncated = TRUE → WRONG_ANSWER | 30, 40, 42 | EXE-10 |
| Оренду втрачено під час перевірки | LEASE_LOST на наступній ітерації | 23, 24 | JOB-05 |
| Помилка видалення контейнера | Не змінює R; OrphanSandboxReaper видаляє контейнер ≤ 60 с | 52 | EXE-15 |

**Завершуваність.** Єдиний цикл (блоки 22–45) обмежено умовою i ≤ N, N ≤ N_MAX = 50; i зростає на 1 у кожній ітерації (блок 45). Тривалість ітерації обмежено тайм-аутами виклику API і Exec. Верхня межа: T_max ≤ t_c + (COMPILE_TIMEOUT + δ) + N · (t_f + tl + δ) + t_r, де t_c, t_r ≤ 7 с — створення і видалення контейнера, t_f ≤ 3 · 2 с + 0,3 с — отримання тест-кейсу з повторами, δ = 5 с — запас тайм-ауту відповіді Docker Engine API. При N = 50 і tl = 5 с: T_max ≤ 7 + 20 + 50 · 16,3 + 7 = 849 с. Живучість контролює оренда: при втраті оренди цикл завершується на найближчій ітерації.

### 2.6.4. Алгоритм А-3. Серверна обробка операції спільного редагування (Operational Transformation, Collaboration Service)

| Атрибут | Значення |
|---|---|
| Призначення | Прийняття операції редагування від клієнта, трансформація відносно паралельних операцій, присвоєння ревізії, збереження і трансляція — серверно-впорядкований Operational Transformation (SRS-DC-03). Реалізується в Collaboration Service (контейнер C4 L2). |
| Вхідні дані | F — кадр STOMP SEND: sessionId, clientId, clientSeq, baseRevision, ops; u — автентифікований користувач з'єднання. |
| Вихідні дані | ACK (clientSeq, r) відправнику і операція (r, op, u) іншим учасникам або помилка e ∈ {FORBIDDEN, INVALID_OPERATION, BUSY, RETRY, RESYNC, DOCUMENT_TOO_LARGE}. |
| Вимоги SRS | SRS-FUN-COL-04, 06…10, 12…14; SES-09; SRS-DC-03, 04; SRS-NFR-REL-12 |
| Склад схеми | 38 блоків: Рішення — 11, Процес — 16, Дані — 6, Підготовка — 1, Визначений процес — 2, Термінатор — 2; ліній — 48 |

#### Визначення операцій А-3

``` text
u := Conn.userId — app_user.id учасника, визначений один раз на STOMP-з'єднання
    через findSessionParticipantBySubject (2.5.8)
Member(u, s) ⇔ існує участь (s, u) з leftAt = ∅
F.ops — операція, послідовність компонентів F.ops[j], j := 1 … |F.ops|:
    RETAIN(n), INSERT(t), DELETE(n), n ≥ 1, |t| ≥ 1
WellFormed(ops):  кожен ops[j] — один із трьох типів з допустимими параметрами
BaseLen(op) := Σ n по RETAIN(n) і DELETE(n)       — довжина документа, до якого застосовна op
Apply(x, op)  — застосування op до рядка x; визначено лише при BaseLen(op) = |x|
Transform(op, h) → op′:  для операцій op і h над одним станом x
    Apply(Apply(x, h), op′) = Apply(Apply(x, op), h′)               (властивість TP1)
    дві INSERT в одній позиції: вставка h (меншої ревізії) розміщується першою
Resolve(s):  якщо Doc[s] відсутній у пам'яті —
    (rev₀, x₀) := останній знімок; D.content := x₀ з послідовним Apply операцій журналу rev > rev₀;
    D.H := Last(журнал, MAX_LAG); D.lastSeq, D.ackRev — з (client_id, client_seq) журналу
Клієнт: одна непідтверджена операція + буфер; на e = RESYNC — запит знімка і операцій
    після підтвердженої ревізії (SRS-FUN-COL-13)
```

#### Покроковий опис А-3 (таблиця 2.6-6)

Номер кроку збігається з номером блоку на схемі. Перехід «→ n» — безумовний; для символу «Рішення» вказано обидва виходи.

| № | Символ ISO 5807 | Вміст блоку | Перехід |
|---|---|---|---|
| 0 | Термінатор | Початок А-3 | → 1 |
| 1 | Дані | `F := Receive(SEND /app/sessions/{s}/ops); u := Conn.userId; s := F.sessionId` | → 2 |
| 2 | Рішення | `NOT Member(u, s) OR State(s) ≠ ACTIVE` | Так → 3; Ні → 4 |
| 3 | Процес | `e := FORBIDDEN` | → 36 |
| 4 | Рішення | `\|F.ops\| = 0 OR NOT WellFormed(F.ops)` | Так → 5; Ні → 6 |
| 5 | Процес | `e := INVALID_OPERATION` | → 36 |
| 6 | Процес | `ok := TryLock(Doc[s], LOCK_TIMEOUT)` | → 7 |
| 7 | Рішення | `ok = FALSE` | Так → 8; Ні → 9 |
| 8 | Процес | `e := BUSY` | → 36 |
| 9 | Визначений процес | `(D, err) := Resolve(s) (знімок + журнал операцій)` | → 10 |
| 10 | Рішення | `err ≠ ∅` | Так → 11; Ні → 12 |
| 11 | Процес | `e := RETRY` | → 35 |
| 12 | Процес | `q := D.lastSeq[F.clientId]` | → 13 |
| 13 | Рішення | `F.clientSeq = q AND q ≥ 1` | Так → 14; Ні → 17 |
| 14 | Процес | `r := D.ackRev[F.clientId]` | → 15 |
| 15 | Процес | `Unlock(Doc[s])` | → 16 |
| 16 | Дані | `SendAck(u, F.clientSeq, r)` | → 37 |
| 17 | Рішення | `F.clientSeq ≠ q + 1 OR F.baseRevision > D.rev OR F.baseRevision < D.rev − \|D.H\|` | Так → 18; Ні → 19 |
| 18 | Процес | `e := RESYNC` | → 35 |
| 19 | Підготовка | `op := F.ops; j := F.baseRevision + 1` | → 20 |
| 20 | Рішення | `j ≤ D.rev` | Так → 21; Ні → 22 |
| 21 | Процес | `op := Transform(op, D.H[j]); j := j + 1` | → 20 |
| 22 | Рішення | `BaseLen(op) ≠ \|D.content\|` | Так → 23; Ні → 24 |
| 23 | Процес | `e := INVALID_OPERATION` | → 35 |
| 24 | Процес | `c := Apply(D.content, op); r := D.rev + 1` | → 25 |
| 25 | Рішення | `Bytes(c) > DOC_LIMIT` | Так → 26; Ні → 27 |
| 26 | Процес | `e := DOCUMENT_TOO_LARGE` | → 35 |
| 27 | Дані | `err := Append(document_operation, (s, r, u, F.clientId, F.clientSeq, op))` | → 28 |
| 28 | Рішення | `err ≠ ∅` | Так → 11; Ні → 29 |
| 29 | Процес | `D.rev := r; D.content := c; D.H[r] := op; D.lastSeq[F.clientId] := F.clientSeq; D.ackRev[F.clientId] := r; D.H := Last(D.H, MAX_LAG)` | → 30 |
| 30 | Рішення | `r mod SNAPSHOT_EVERY = 0` | Так → 31; Ні → 32 |
| 31 | Визначений процес | `SaveSnapshotAsync(s, r, D.content)` | → 32 |
| 32 | Процес | `Unlock(Doc[s])` | → 33 |
| 33 | Дані | `SendAck(u, F.clientSeq, r)` | → 34 |
| 34 | Дані | `Broadcast(/topic/sessions/{s}/ops, (r, op, u), exclude := u)` | → 37 |
| 35 | Процес | `Unlock(Doc[s])` | → 36 |
| 36 | Дані | `SendError(u, F.clientSeq, e)` | → 37 |
| 37 | Термінатор | Кінець А-3 | — |

#### Схема А-3

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryBorderColor": "#000000", "primaryTextColor": "#000000", "lineColor": "#000000", "fontFamily": "Times New Roman, Liberation Serif, serif", "fontSize": "14px"}, "flowchart": {"curve": "linear", "nodeSpacing": 30, "rankSpacing": 34, "htmlLabels": true}}}%%
graph TD
    S(["Початок А-3"])
    I1[/"1. F := Receive(SEND /app/sessions/{s}/ops)<br/>u := Conn.userId; s := F.sessionId"/]
    D1{"2. NOT Member(u, s) OR State(s) ≠ ACTIVE"}
    P1["3. e := FORBIDDEN"]
    D2{"4. |F.ops| = 0 OR NOT WellFormed(F.ops)"}
    P2["5. e := INVALID_OPERATION"]
    P3["6. ok := TryLock(Doc[s], LOCK_TIMEOUT)"]
    D3{"7. ok = FALSE"}
    P4["8. e := BUSY"]
    SB[["9. (D, err) := Resolve(s)<br/>(знімок + журнал операцій)"]]
    D4{"10. err ≠ ∅"}
    P5["11. e := RETRY"]
    P6["12. q := D.lastSeq[F.clientId]"]
    D5{"13. F.clientSeq = q AND q ≥ 1"}
    P7["14. r := D.ackRev[F.clientId]"]
    U1["15. Unlock(Doc[s])"]
    A1[/"16. SendAck(u, F.clientSeq, r)"/]
    D6{"17. F.clientSeq ≠ q + 1 OR F.baseRevision #gt; D.rev<br/>OR F.baseRevision #lt; D.rev − |D.H|"}
    P8["18. e := RESYNC"]
    Q1{{"19. op := F.ops; j := F.baseRevision + 1"}}
    D7{"20. j ≤ D.rev"}
    P9["21. op := Transform(op, D.H[j])<br/>j := j + 1"]
    D8{"22. BaseLen(op) ≠ |D.content|"}
    P10["23. e := INVALID_OPERATION"]
    P11["24. c := Apply(D.content, op)<br/>r := D.rev + 1"]
    D9{"25. Bytes(c) #gt; DOC_LIMIT"}
    P12["26. e := DOCUMENT_TOO_LARGE"]
    I2[/"27. err := Append(document_operation,<br/>(s, r, u, F.clientId, F.clientSeq, op))"/]
    D10{"28. err ≠ ∅"}
    P13["29. D.rev := r; D.content := c; D.H[r] := op<br/>D.lastSeq[F.clientId] := F.clientSeq<br/>D.ackRev[F.clientId] := r<br/>D.H := Last(D.H, MAX_LAG)"]
    D11{"30. r mod SNAPSHOT_EVERY = 0"}
    S2[["31. SaveSnapshotAsync(s, r, D.content)"]]
    U2["32. Unlock(Doc[s])"]
    A2[/"33. SendAck(u, F.clientSeq, r)"/]
    B1[/"34. Broadcast(/topic/sessions/{s}/ops,<br/>(r, op, u), exclude := u)"/]
    U3["35. Unlock(Doc[s])"]
    OE[/"36. SendError(u, F.clientSeq, e)"/]
    E(["Кінець А-3"])
    S --> I1
    I1 --> D1
    D1 -->|Так| P1
    D1 -->|Ні| D2
    P1 --> OE
    D2 -->|Так| P2
    D2 -->|Ні| P3
    P2 --> OE
    P3 --> D3
    D3 -->|Так| P4
    D3 -->|Ні| SB
    P4 --> OE
    SB --> D4
    D4 -->|Так| P5
    D4 -->|Ні| P6
    P5 --> U3
    P6 --> D5
    D5 -->|Так| P7
    D5 -->|Ні| D6
    P7 --> U1
    U1 --> A1
    A1 --> E
    D6 -->|Так| P8
    D6 -->|Ні| Q1
    P8 --> U3
    Q1 --> D7
    D7 -->|Так| P9
    D7 -->|Ні| D8
    P9 --> D7
    D8 -->|Так| P10
    D8 -->|Ні| P11
    P10 --> U3
    P11 --> D9
    D9 -->|Так| P12
    D9 -->|Ні| I2
    P12 --> U3
    I2 --> D10
    D10 -->|Так| P5
    D10 -->|Ні| P13
    P13 --> D11
    D11 -->|Так| S2
    D11 -->|Ні| U2
    S2 --> U2
    U2 --> A2
    A2 --> B1
    B1 --> E
    U3 --> OE
    OE --> E
    classDef default fill:#ffffff,stroke:#000000,stroke-width:1.2px,color:#000000
```

*Рисунок 2.6-3 — Схема алгоритму А-3. Серверна обробка операції спільного редагування (Operational Transformation, Collaboration Service)*

#### Обробка виняткових ситуацій А-3

| Ситуація | Поведінка | Блоки | SRS |
|---|---|---|---|
| Кадр від неучасника або сесія FINISHED | FORBIDDEN | 2, 3 | COL-04; SES-09 |
| Порожня або некоректна операція | INVALID_OPERATION | 4, 5 | — |
| Документ заблоковано довше LOCK_TIMEOUT | BUSY; клієнт повторює надсилання | 7, 8 | PERF-01 |
| Збій читання знімка / журналу або запису операції | RETRY; стан D не змінено | 10, 11, 28 | REL-12 |
| Повторне надсилання після перепідключення | SendAck з тією ж ревізією; повторне застосування виключено | 13–16 | COL-13; REL-12 |
| Розрив clientSeq; baseRevision \> D.rev; історію обрізано | RESYNC → клієнт отримує знімок | 17, 18 | COL-13 |
| BaseLen(op) ≠ \|D.content\| після трансформації | INVALID_OPERATION | 22, 23 | COL-10 |
| Документ після операції \> 64 KiB | DOCUMENT_TOO_LARGE | 25, 26 | COL-14 |

**Завершуваність.** Єдиний цикл (блоки 20–21) обмежено умовою j ≤ D.rev; j зростає на 1; кількість ітерацій D.rev − F.baseRevision ≤ \|D.H\| ≤ MAX_LAG = 1000 (гарантується рішенням 17). Складність трансформації O(k · (\|op\| + max \|D.H\[j\]\|)), k ≤ MAX_LAG. Блокування обмежено LOCK_TIMEOUT.

### 2.6.5. Верифікація алгоритмів

| Перевірка | Метод | Результат |
|---|---|---|
| Нормоконтроль нотації і структура схем | `flowlint`: правила S1–S7 (термінатори, два підписані виходи «Рішення», досяжність, відсутність тупиків, кожен цикл має обмежувальне «Рішення») і N1–N7 (`:=`, AND/OR/NOT, індекси, відсутність розмовних конструкцій) | А-1, А-2, А-3: 0 порушень |
| Здатність лінтера виявляти порушення | 9 мутацій А-1: «=» замість «:=», or малими літерами, розмовна умова, «:=» у ромбі, колекція без індексу, вихід без підпису, недосяжний блок, безумовний цикл, два «Початки» | 9/9 виявлено |
| Рендеринг схем | `mmdc` (@mermaid-js/mermaid-cli, Chromium) | 3 схеми, 0 синтаксичних помилок |
| Збіжність А-3 (SRS-FUN-COL-10) | Моделювання: 2000 випадкових сценаріїв, 3 клієнти, 80 кроків, упорядковані канали; сервер — кроки А-3; перевірка: документи клієнтів = документ сервера = відтворення з журналу | Збіжність 2000/2000; прийнято операцій 28326, трансформацій 43861. Варіант v0.1 (j := baseRevision): некоректні 2000/2000 |
| Крайові умови А-3 | 7 модульних перевірок: дублікат, baseRevision \> D.rev, розрив clientSeq, обрізана історія, BaseLen, 64 KiB, порожня операція | 7/7 PASS |
| Крайові умови А-2 | 8 сценаріїв на імітації Docker Engine API: N = 0, незаморожена версія, OOM-kill, перший непройдений тест-кейс, truncated, збій Docker, помилка компіляції, нормалізація виводу | 8/8 |
| Fencing token А-1 | Сценарій: Worker 1 втрачає оренду, реконсилятор видає Job Worker 2, Worker 1 фіксує застарілий результат | v1.0: застарілий результат відкинуто (m = 0), збережено результат актуальної спроби; v0.1: результат перезаписано застарілим Worker |

### 2.6.6. Наслідки для архітектурних артефактів

| Артефакт | Зміна | Підстава |
|---|---|---|
| SRS (пропозиція) | Нові параметри: MAX_LAG = 1000, LOCK_TIMEOUT = 2 с, RENEW_FAIL_MAX = 2. Нові вимоги: умови RESYNC (розрив clientSeq, baseRevision \> D.rev, baseRevision \< D.rev − \|D.H\|); вердикт WRONG_ANSWER при обрізаному виводі в Submission; ідемпотентність операції редагування за (clientId, clientSeq) | ALG-16, 24, 29, 31, 32 |
| C4 L3 (2.2) | Порт TestCaseProvider: testCases(taskVersionId) → testCase(taskVersionId, i) — отримання тест-кейсів по одному відповідно до контракту 2.5.4; JudgeService класифікує збої як TRANSIENT / PERMANENT | ALG-15, 28; 2.5 |
| C4 L3 (2.2) | LeaseHeartbeatScheduler встановлює lost\[k\] за результатом Renew; JudgeService перевіряє lost\[k\] між тест-кейсами | ALG-16, 27 |
| Модель даних (2.4) | Без змін: attempt і lease_owner використано як fencing token; uq_document_operation_client — ідемпотентність А-3 | ALG-11, 32 |
| API-контракти (2.5) | Без змін: listTestCases / getTestCase використано в А-2 | — |

### 2.6.7. Зміни v1.1 за результатами інтеграційного аудиту (2.7)

Схеми і таблиці кроків вище наведено у версії 1.1. Змінено 6 блоків; нумерацію блоків і структуру схем збережено (flowlint: 0 порушень).

| Алгоритм | Блок | v1.0 | v1.1 | ID |
|---|---|---|---|---|
| А-1 | 21 | `Publish(execution.events, (k, s, R.verdict))` | `Publish(execution.events, JobCompleted(k, Job[k].type, Job[k].sessionId, s, R.verdict))` | INT-09 |
| А-2 | 20 | `R.compileOutput := Trunc(X.stderr, OUT_LIMIT)` | `R.compileOutput := Utf8Trunc(X.stderr, OUT_LIMIT)` | INT-03 |
| А-2 | 28 | `in := T[i].input; L := …` | `t := T[i]; in := T[i].input; L := …` | INT-04 |
| А-2 | 29 | `in := Job.stdin; L := OUT_LIMIT` | `t := ∅; in := Job.stdin; L := OUT_LIMIT` | INT-04 |
| А-2 | 45 | `R.results[i] := Result(v[i], E[i])` | `R.results[i] := Result(i, v[i], E[i], t)` | INT-04 |
| А-3 | 1 | `u := F.principal; s := F.sessionId` | `u := Conn.userId; s := F.sessionId` | INT-01 |


## 2.7. Інтеграційний аудит та верифікація цілісності доменів

| Атрибут | Значення |
|---|---|
| Об'єкт аудиту | Модель даних 2.4, API-контракти 2.5, алгоритми 2.6 (версія 1.0) і SRS §2.1.2 (v1.3) |
| Метод | Самоконтроль типів за словником даних; ШІ-аудитор «Data & Logic Gatekeeper»; інструментальна перехресна перевірка `xcheck`; тести БД від імені runtime-ролей |
| Результат v1.0 | 18 розбіжностей: 3 критичні (showstoppers), 7 суттєвих, 8 незначних; 1 зауваження спростовано |
| Результат v1.1 | `xcheck`: 0 знахідок (273 перевірки); тести БД PASSED=79 FAILED=0; лінтери: 0 помилок |
| Вердикт | **\[ГОТОВО З УМОВАМИ\]** — специфікації передаються в розробку (Розділ 3) |
| Пакет | Версія 1.1: 2 міграції Flyway V2, OpenAPI 1.1.0 (2 файли), AsyncAPI 3.0 (новий), алгоритми 2.6 v1.1 (6 блоків), ERD v1.1, дельта SRS v1.4 |

Підрозділ фіксує quality gate інтеграції трьох шарів нижнього рівня: даних (2.4), інтерфейсів (2.5) і логіки (2.6). Кожне твердження про узгодженість перевірено на артефактах: схема БД — інтроспекцією розгорнутої PostgreSQL 16, контракти — розбором YAML, алгоритми — розбором вузлів і ребер схем. Повний лог сесії з ШІ-аудитором (AI Disclosure) — у PKM Workspace (Confluence, Lab_6).

### 2.7.1. Консолідований контур артефактів

| Шар | Артефакт | v1.0 | Зміни v1.1 |
|---|---|---|---|
| Дані (2.4) | `sql/*/V1__*.sql`, `final-*.mmd` | 3 схеми, 17 таблиць | `execution/V2`, `sessions/V2`; ERD execution: job_type, UK (id, type), представлення job_payload |
| Інтерфейси (2.5) | `openapi.yaml`, `session-task-internal-api.yaml` | 6 + 4 операції | 1.1.0: +1 операція (findSessionParticipantBySubject), +3 поля TestCaseResult, x-db-encoding, x-max-bytes |
| Асинхронні інтерфейси | `collaboration-execution-asyncapi.yaml` | відсутній (розрив G-01) | AsyncAPI 3.0: 9 каналів, 11 операцій, 8 повідомлень |
| Логіка (2.6) | А-1, А-2, А-3 (`algos.py`) | 24 + 55 + 38 блоків | 6 блоків змінено, нумерацію збережено; BINDINGS і 9 визначень |
| Вимоги | SRS §2.1.2 | v1.3 | дельта v1.4: IF-API-03 (нова), IF-WS-01, IF-AMQP-02, IF-AMQP-03 |

### 2.7.2. Самоконтроль узгодженості типів (Data Dictionary)

Словник даних зводить 69 полів запитів і відповідей OpenAPI до стовпців БД і атрибутів алгоритмів. Для кожного запису перевірено клас типу, перелік значень, діапазон, одиниці розміру (символи JSON Schema ↔ байти `octet_length`) і відповідність `required/nullable` ↔ `NOT NULL` з урахуванням умовних обмежень (`ck_job_payload`). Інструмент перевірки — `xcheck` (інтроспекція PostgreSQL 16, розбір YAML і вузлів схем).

| Тип API | Тип PostgreSQL | Полів | Сумісний |
|---|---|---|---|
| string/uuid | uuid | 16 | так |
| string (enum) | varchar | 14 | так |
| string | text | 13 | так |
| integer/int32 | integer | 11 | так |
| string/date-time | timestamptz | 5 | так |
| integer/int32 | smallint | 4 | так |
| integer/int64 | bigint | 2 | так |
| boolean | boolean | 2 | так |
| string (pattern hex) | bytea | 1 | так, з перетворенням hex |
| array | varchar\[\] | 1 | так |

> ℹ️ **Висновок самоконтролю.** Конфліктів класів типів (UUID ↔ INT, рядкова дата ↔ TIMESTAMP, int64 ↔ integer) немає ні у v1.0, ні у v1.1. Розбіжності, знайдені аудитом, лежать глибше за типи: умовна NULL-ність за типом Job, сенс ідентифікаторів (sub ↔ app_user.id), повнота записів і контракти, яких не було.

Словник даних v1.1 (69 записів)

| Поле API | Напрям | Тип API | Обмеження API | Прапори | Стовпець БД | Тип БД | Обмеження БД | NULL | Атрибут алгоритму |
|---|---|---|---|---|---|---|---|---|---|
| CreateExecutionRequest.sessionId | запит | string/uuid | | req | execution_job.session_id | uuid | | NOT NULL | Job.sessionId |
| CreateExecutionRequest.language | запит | Language (string enum) | | req | execution_job.language | varchar(16) | 3 знач. | NULL для SUBMISSION | Job.language |
| CreateExecutionRequest.sourceCode | запит | SourceCode (string) | ≤ 65536 | req | execution_job.source_code | text | ≤ 65536 B | NULL для SUBMISSION | Job.sourceCode |
| CreateExecutionRequest.stdin | запит | string | ≤ 1048576 | opt | execution_job.stdin | text | ≤ 1048576 B | NULL | Job.stdin |
| CreateSubmissionRequest.sessionId | запит | string/uuid | | req | submission.session_id | uuid | | NOT NULL | — |
| CreateSubmissionRequest.taskVersionId | запит | string/uuid | | req | submission.task_version_id | uuid | | NOT NULL | — |
| CreateSubmissionRequest.language | запит | Language (string enum) | | req | submission.language | varchar(16) | 3 знач. | NOT NULL | — |
| CreateSubmissionRequest.sourceCode | запит | SourceCode (string) | ≤ 65536 | req | submission.source_code | text | ≤ 65536 B | NOT NULL | — |
| CreateSubmissionRequest.documentRevision | запит | integer/int64 | 0.. | req | submission.document_revision | bigint | 0.. | NOT NULL | — |
| ExecutionJob.jobId | відповідь | string/uuid | | req | execution_job.id | uuid | | NOT NULL | Job.id |
| ExecutionJob.type | відповідь | JobType (string enum) | | req | execution_job.type | varchar(16) | 2 знач. | NOT NULL | Job.type |
| ExecutionJob.sessionId | відповідь | string/uuid | | req | execution_job.session_id | uuid | | NOT NULL | Job.sessionId |
| ExecutionJob.initiatorId | відповідь | string/uuid | | req | execution_job.initiator_id | uuid | | NOT NULL | — |
| ExecutionJob.language | відповідь | Language (string enum) | | opt | job_payload.language | varchar(16) | 3 знач. | NOT NULL | Job.language |
| ExecutionJob.state | відповідь | JobState (string enum) | | req | execution_job.state | varchar(16) | 6 знач. | NOT NULL | — |
| ExecutionJob.createdAt | відповідь | string/date-time | | req | execution_job.created_at | timestamptz | | NOT NULL | — |
| ExecutionJob.finishedAt | відповідь | string/date-time | | opt, null | execution_job.finished_at | timestamptz | | NULL | — |
| ExecutionJob.submissionId | відповідь | string/uuid | | opt, null | execution_job.submission_id | uuid | | NULL для RUN | — |
| RunResult.verdict | відповідь | RunVerdict (string enum) | | req | execution_result.verdict | varchar(24) | RUN: 6 знач.; SUBMISSION: 7 знач. | NOT NULL | R.verdict |
| RunResult.exitCode | відповідь | integer/int32 | | opt, null | execution_result.exit_code | integer | | NULL | R.results\[1\] (RUN) |
| RunResult.stdout | відповідь | string | ≤ 65536 | opt | execution_result.stdout | text | ≤ 65536 B | NULL | R.results\[1\] (RUN) |
| RunResult.stderr | відповідь | string | ≤ 65536 | opt | execution_result.stderr | text | ≤ 65536 B | NULL | R.results\[1\] (RUN) |
| RunResult.compileOutput | відповідь | string | ≤ 65536 | opt, null | execution_result.compile_output | text | ≤ 65536 B | NULL | R.compileOutput |
| RunResult.wallTimeMs | відповідь | integer/int32 | 0.. | opt, null | execution_result.wall_time_ms | integer | 0.. | NULL | R.results\[1\] (RUN) |
| RunResult.peakMemoryKiB | відповідь | integer/int32 | 0.. | opt, null | execution_result.peak_memory_kib | integer | 0.. | NULL | R.results\[1\] (RUN) |
| RunResult.truncated | відповідь | boolean | | req | execution_result.truncated | boolean | | NOT NULL | R.results\[1\] (RUN) |
| SubmissionReport.submissionId | відповідь | string/uuid | | req | submission.id | uuid | | NOT NULL | — |
| SubmissionReport.jobId | відповідь | string/uuid | | req | execution_job.id | uuid | | NOT NULL | Job.id |
| SubmissionReport.sessionId | відповідь | string/uuid | | req | submission.session_id | uuid | | NOT NULL | — |
| SubmissionReport.taskId | відповідь | string/uuid | | req | submission.task_id | uuid | | NOT NULL | — |
| SubmissionReport.taskVersionId | відповідь | string/uuid | | req | submission.task_version_id | uuid | | NOT NULL | — |
| SubmissionReport.language | відповідь | Language (string enum) | | req | submission.language | varchar(16) | 3 знач. | NOT NULL | — |
| SubmissionReport.sourceSha256 | відповідь | string | ^\[0-9a-f\]{64}\$ | req | submission.source_sha256 | bytea | ≤ 32 B | NOT NULL | — |
| SubmissionReport.documentRevision | відповідь | integer/int64 | 0.. | req | submission.document_revision | bigint | 0.. | NOT NULL | — |
| SubmissionReport.createdAt | відповідь | string/date-time | | req | submission.created_at | timestamptz | | NOT NULL | — |
| SubmissionReport.state | відповідь | JobState (string enum) | | req | execution_job.state | varchar(16) | 6 знач. | NOT NULL | — |
| SubmissionReport.verdict | відповідь | SubmissionVerdict (string enum) | | opt | execution_result.verdict | varchar(24) | RUN: 6 знач.; SUBMISSION: 7 знач. | NOT NULL | R.verdict |
| SubmissionReport.compileOutput | відповідь | string | ≤ 65536 | opt, null | execution_result.compile_output | text | ≤ 65536 B | NULL | R.compileOutput |
| TestCaseResult.number | відповідь | integer/int32 | 1..50 | req | test_case_result.test_number | smallint | 1..50 | NOT NULL | Result(…i…) |
| TestCaseResult.visibility | відповідь | Visibility (string enum) | | req | test_case_result.visibility | varchar(8) | 2 знач. | NOT NULL | Result(…t…) |
| TestCaseResult.verdict | відповідь | TestCaseVerdict (string enum) | | req | test_case_result.verdict | varchar(24) | 5 знач. | NOT NULL | Result(…v\[i\]…) |
| TestCaseResult.wallTimeMs | відповідь | integer/int32 | 0.. | opt | test_case_result.wall_time_ms | integer | 0.. | NOT NULL | Result(…E\[i\]…) |
| TestCaseResult.peakMemoryKiB | відповідь | integer/int32 | 0.. | opt | test_case_result.peak_memory_kib | integer | 0.. | NOT NULL | Result(…E\[i\]…) |
| TestCaseResult.inputSize | відповідь | integer/int32 | 0.. | opt, null | test_case_result.input_size | integer | 0.. | NULL | Result(…t…) |
| TestCaseResult.exitCode | відповідь | integer/int32 | | opt, null | test_case_result.exit_code | integer | | NULL | Result(…E\[i\]…) |
| TestCaseResult.stdout | відповідь | string | ≤ 65536 | opt | test_case_result.stdout | text | ≤ 65536 B | NULL | Result(…E\[i\]…) |
| TestCaseResult.stderr | відповідь | string | ≤ 65536 | opt | test_case_result.stderr | text | ≤ 65536 B | NULL | Result(…E\[i\]…) |
| TestCaseResult.truncated | відповідь | boolean | | opt | test_case_result.truncated | boolean | | NOT NULL | Result(…E\[i\]…) |
| TestCaseResult.input | відповідь | string | | opt | s.test_case.input | text | ≤ 1048576 B | NOT NULL | — |
| TestCaseResult.expectedOutput | відповідь | string | | opt | s.test_case.expected_output | text | ≤ 1048576 B | NOT NULL | — |
| SessionParticipant.sessionId | відповідь | string/uuid | | req | s.session_participant.session_id | uuid | | NOT NULL | — |
| SessionParticipant.userId | відповідь | string/uuid | | req | s.session_participant.user_id | uuid | | NOT NULL | Conn.userId |
| SessionParticipant.sessionState | відповідь | SessionState (string enum) | | req | s.interview_session.state | varchar(16) | 3 знач. | NOT NULL | — |
| SessionParticipant.joinedAt | відповідь | string/date-time | | req | s.session_participant.joined_at | timestamptz | | NOT NULL | — |
| SessionParticipant.leftAt | відповідь | string/date-time | | opt, null | s.session_participant.left_at | timestamptz | | NULL | Member(u, s) |
| TaskVersion.taskVersionId | відповідь | string/uuid | | req | s.task_version.id | uuid | | NOT NULL | — |
| TaskVersion.taskId | відповідь | string/uuid | | req | s.task_version.task_id | uuid | | NOT NULL | — |
| TaskVersion.versionNo | відповідь | integer/int32 | 1.. | req | s.task_version.version_no | integer | 1.. | NOT NULL | — |
| TaskVersion.timeLimitMs | відповідь | integer/int32 | 100..5000 | req | s.task_version.time_limit_ms | integer | 100..5000 | NOT NULL | V.timeLimitMs |
| TaskVersion.memoryLimitMiB | відповідь | integer/int32 | 64..512 | req | s.task_version.memory_limit_mib | smallint | 64..512 | NOT NULL | V.memoryLimitMiB |
| TaskVersion.languages | відповідь | array\<Language\> | | req | s.task_version.languages | varchar(16)\[\] | 3 знач. | NOT NULL | V.languages |
| TestCaseSummary.number | відповідь | integer/int32 | 1..50 | req | s.test_case.number | smallint | 1..50 | NOT NULL | — |
| TestCaseSummary.visibility | відповідь | Visibility (string enum) | | req | s.test_case.visibility | varchar(8) | 2 знач. | NOT NULL | — |
| TestCaseSummary.inputSize | відповідь | integer/int32 | 0.. | opt, null | s.test_case.input_size | integer | 0.. | NULL | — |
| TestCase.number | відповідь | integer/int32 | 1..50 | req | s.test_case.number | smallint | 1..50 | NOT NULL | — |
| TestCase.visibility | відповідь | Visibility (string enum) | | req | s.test_case.visibility | varchar(8) | 2 знач. | NOT NULL | — |
| TestCase.inputSize | відповідь | integer/int32 | 0.. | opt, null | s.test_case.input_size | integer | 0.. | NULL | — |
| TestCase.input | відповідь | string | ≤ 1048576 | req | s.test_case.input | text | ≤ 1048576 B | NOT NULL | T\[i\].input |
| TestCase.expectedOutput | відповідь | string | ≤ 1048576 | req | s.test_case.expected_output | text | ≤ 1048576 B | NOT NULL | T\[i\].expectedOutput |

### 2.7.3. Інтеграційні розбіжності та виправлення

| ID | Рівень | Клас | Розбіжність | Виправлення | Верифікація |
|---|---|---|---|---|---|
| **INT-01** | **\[Критичний\]** | Логіка ↔ API/БД | Ідентичність користувача: JWT sub ≠ app_user.id | Внутрішня операція findSessionParticipantBySubject: GET /sessions/{sessionId}/participants/by-subject/{subject} (subject — string 1..255 ↔ app_user.keycloak_sub) повертає SessionParticipant з userId. Collaboration Service визначає userId один раз на STOMP-з'єднання (ConnectionContext в AsyncAPI); А-3, блок 1: u := Conn.userId. Execution Service заповнює initiator_id і user_id з відповіді. | xcheck B4; тест БД «INT-01 evidence: sub is not uuid», «participant by subject»; 2 мутанти виявлено |
| **INT-02** | **\[Критичний\]** | Логіка ↔ API/БД | Payload SUBMISSION недоступний Worker (Claim Check) | Flyway execution V2: представлення execution.job_payload (COALESCE(j.language, s.language), COALESCE(j.source_code, s.source_code), s.task_id, s.task_version_id, j.attempt …) з GRANT SELECT для worker_app і execution_app. Claim після CAS читає рядок job_payload; BINDINGS Job → db:execution.job_payload. | xcheck B1 (аналіз шляхів RUN/SUBMISSION); тести БД INT-02 (3); мутант «Job з execution_job» виявлено |
| **INT-03** | **\[Критичний\]** | Логіка ↔ API/БД | Вивід програми не завжди може бути збережений у text | Функція Utf8Trunc(x, n): невалідні послідовності і NUL → U+FFFD, далі обрізання до ≤ n байтів по межі кодової точки; застосовано в блоці 20 і у визначенні Result (stdout, stderr). Контракт TestCaseResult фіксує, що stdout і stderr — валідний UTF-8 ≤ 65536 байтів. | test_utf8trunc.py: 5000 випадків, 0 порушень; PostgreSQL прийняв 200/200; тести БД INT-03 (2) |
| **INT-04** | **\[Суттєвий\]** | Логіка ↔ API/БД | Result не постачає обов'язкові стовпці test_case_result | Блоки 28 і 29: t := T\[i\] (SUBMISSION) і t := ∅ (RUN); блок 45: Result(i, v\[i\], E\[i\], t). Визначення Result відображає кожен аргумент на стовпці test_case_result. | xcheck B5; мутант «Result без t» виявлено |
| **INT-05** | **\[Суттєвий\]** | Логіка ↔ API/БД | Проєкція результату RUN не визначена | Визначення Complete: RUN — execution_result := R.results\[1\] ∪ (R.verdict, R.compileOutput); SUBMISSION — execution_result := (R.verdict, R.compileOutput), test_case_result := R.results\[1..N\]. | xcheck B8; мутант виявлено |
| **INT-06** | **\[Суттєвий\]** | API ↔ БД | Вердикт у БД не узгоджений із типом Job | Execution V2: UNIQUE (id, type) на execution_job; execution_result.job_type і test_case_result.job_type зі складеним FK (job_id, job_type) → execution_job (id, type) ON DELETE CASCADE; CHECK вердикту за типом; CHECK job_type = 'SUBMISSION' для test_case_result; тригер BEFORE INSERT заповнює job_type (код записувачів не змінюється). | xcheck A2, B10; тести БД INT-06 (4); мутація БД виявлена |
| **INT-07** | **\[Суттєвий\]** | Логіка ↔ API/БД | Версія завдання без тест-кейсів | Sessions V2: freeze_task_version_on_attach відхиляє прикріплення версії без тест-кейсів (P0001). | xcheck B9; тести БД INT-07 (3) |
| **INT-08** | **\[Суттєвий\]** | SRS / контракти | SRS-IF-AMQP-02 суперечить Claim Check | SRS v1.4: повідомлення містить лише jobId і type. AsyncAPI JobMessage: additionalProperties: false. | xcheck C; asynclint (негативний кейс) |
| **INT-09** | **\[Суттєвий\]** | Логіка ↔ API/БД | Подія завершення Job без схеми | Повідомлення JobCompleted (jobId, type, sessionId, state, verdict, occurredAt) в AsyncAPI; вердикт узгоджено з type (oneOf), FAILED → INTERNAL_ERROR. А-1, блок 21: JobCompleted(k, Job\[k\].type, Job\[k\].sessionId, s, R.verdict). | xcheck B7; asynclint (2 негативні кейси) |
| **INT-10** | **\[Суттєвий\]** | Логіка ↔ API/БД | Кадри STOMP не мають контракту | AsyncAPI 3.0: 9 каналів (2 AMQP, 7 STOMP), 11 операцій, 8 повідомлень; OperationFrame (additionalProperties: false, усі атрибути F обов'язкові), OperationAck, OperationError (6 кодів), OperationBroadcast. | xcheck B3; asynclint: 0 помилок, 9 прикладів, 8 негативних кейсів |
| **INT-11** | **\[Незначний\]** | API ↔ БД | TestCaseResult не містить exitCode, stderr, truncated | Поля exitCode (nullable), stderr, truncated у TestCaseResult; правило HIDDEN — як для stdout. | xcheck A6 (покриття); мутант виявлено |
| **INT-12** | **\[Незначний\]** | API ↔ БД | sourceSha256: hex ↔ bytea | x-db-encoding: hex і опис encode(source_sha256, 'hex'). | xcheck A1 |
| **INT-13** | **\[Незначний\]** | Логіка ↔ API/БД | Member(u, s) не враховує вихід учасника | Member(u, s) ⇔ участь з leftAt = ∅; опис leftAt в API. | xcheck B8 |
| **INT-14** | **\[Незначний\]** | Логіка ↔ API/БД | lastSeq після обрізання журналу | Старий clientId отримує RESYNC; клієнт генерує новий clientId при RESYNC і перепідключенні. | xcheck B8 |
| **INT-15** | **\[Незначний\]** | Логіка ↔ API/БД | Формат ідентифікатора Worker | W := \<hostname\>-\<pid\>, ≤ 64 символи ASCII. | xcheck B8 |
| **INT-16** | **\[Незначний\]** | SRS / контракти | SRS-IF-API-03 відсутня в SRS | Вимога SRS-IF-API-03 у дельті SRS v1.4. | xcheck C; мутант виявлено |
| **INT-18** | **\[Незначний\]** | API ↔ БД | ExecutionJob.language для SUBMISSION | Відповідь будується з job_payload (мова з submission); опис ExecutionJob. | xcheck A5 (стан NULL за типом Job) |
| **INT-19** | **\[Незначний\]** | SRS / контракти | Немає SEND-адреси для курсорів | /app/sessions/{id}/cursors (SEND) у SRS v1.4 і канал AsyncAPI з CursorFrame. | xcheck C; мутант виявлено |

**INT-17** (Символи API ↔ байти БД (sourceCode, stdin)) — спростовано: Аудитор позначив maxLength (символи JSON Schema) проти octet_length (байти) як Major. Перевірка показала: опис SourceCode і stdin у 2.5 уже вимагає перевірки в байтах UTF-8 з відповіддю 413, тож запит, що проходить валідацію API, БД не відхилить. Для відповідей розбіжність неможлива: n байтів ≤ n символів. Дефектом не визнано; для генераторів коду ліміт формалізовано як x-max-bytes.

### 2.7.4. Точкові зміни артефактів

#### Алгоритми 2.6 (v1.1)

| Алгоритм | Блок | v1.0 | v1.1 | ID |
|---|---|---|---|---|
| А-1 | 21 | `Publish(execution.events, (k, s, R.verdict))` | `Publish(execution.events, JobCompleted(k, Job[k].type, Job[k].sessionId, s, R.verdict))` | INT-09 |
| А-2 | 20 | `R.compileOutput := Trunc(X.stderr, OUT_LIMIT)` | `R.compileOutput := Utf8Trunc(X.stderr, OUT_LIMIT)` | INT-03 |
| А-2 | 28 | `in := T[i].input; L := …` | `t := T[i]; in := T[i].input; L := …` | INT-04 |
| А-2 | 29 | `in := Job.stdin; L := OUT_LIMIT` | `t := ∅; in := Job.stdin; L := OUT_LIMIT` | INT-04 |
| А-2 | 45 | `R.results[i] := Result(v[i], E[i])` | `R.results[i] := Result(i, v[i], E[i], t)` | INT-04 |
| А-3 | 1 | `u := F.principal; s := F.sessionId` | `u := Conn.userId; s := F.sessionId` | INT-01 |

Визначення, додані до таблиці позначень 2.6: `Claim`, `Complete`, `Result`, `Utf8Trunc`, `JobCompleted`, `Conn.userId`, `Member`, `D.lastSeq`, `W`.

Визначення підпрограм і функцій (DEFS v1.1)

| Позначення | Визначення |
|---|---|
| Claim | CAS execution_job: state PENDING → PROCESSING, attempt := attempt + 1, leaseOwner := W, leaseExpiresAt := now + LEASE; n — кількість змінених рядків; при n = 1 Job\[k\] := рядок execution.job_payload (для SUBMISSION мова, код і taskVersionId беруться з submission) \[INT-02\] |
| Complete | запис за умови attempt = a AND leaseOwner = W; RUN: execution_result := R.results\[1\] (exitCode, stdout, stderr, wallTimeMs, peakMemoryKiB, truncated) ∪ (R.verdict, R.compileOutput); SUBMISSION: execution_result := (R.verdict, R.compileOutput), test_case_result := R.results\[1..N\] \[INT-05\] |
| Result | Result(i, v, E, t) := (testNumber := i, verdict := v, visibility := t.visibility, inputSize := t.inputSize, exitCode := E.exitCode, wallTimeMs := E.wallTimeMs, peakMemoryKiB := E.peakMemoryKiB, stdout := ∅ якщо v = PASSED, інакше Utf8Trunc(E.stdout, OUT_LIMIT), stderr := Utf8Trunc(E.stderr, OUT_LIMIT), truncated := E.truncated OR stdout обрізано); для RUN t = ∅ і поля t не записуються \[INT-04\] |
| Utf8Trunc | Utf8Trunc(x, n): невалідні послідовності UTF-8 і NUL замінюються на U+FFFD, далі обрізання до ≤ n байтів по межі кодової точки \[INT-03\] |
| JobCompleted | подія execution.events (AsyncAPI JobCompleted): jobId, type, sessionId, state, verdict \[INT-09\] |
| Conn.userId | app_user.id учасника; визначається один раз на STOMP-з'єднання за JWT sub через findSessionParticipantBySubject (2.5) \[INT-01\] |
| Member | Member(u, s) = TRUE ⇔ існує session_participant(s, u) з leftAt = ∅ \[INT-13\] |
| D.lastSeq | відновлюється з журналу document_operation; після обрізання журналу (MAX_LAG) старий clientId отримує RESYNC, клієнт генерує новий clientId при RESYNC і перепідключенні \[INT-14\] |
| W | ідентифікатор Worker: \<hostname\>-\<pid\>, ≤ 64 символи ASCII (execution_job.lease_owner varchar(64)) \[INT-15\] |

#### Модель даних 2.4 (Flyway V2)

Міграції: [execution/V2](./db/execution/V2__integration_fixes.sql), [sessions/V2](./db/sessions/V2__integration_fixes.sql); ERD execution v1.1 — 2.4.5.

#### Контракти 2.5

| Файл | Елемент | Зміна | ID |
|---|---|---|---|
| `session-task-internal-api.yaml` | GET /sessions/{sessionId}/participants/by-subject/{subject} | нова операція findSessionParticipantBySubject (scope sessions.membership.read; subject 1..255 ↔ app_user.keycloak_sub) | INT-01 |
| `session-task-internal-api.yaml` | SessionParticipant.leftAt | опис: Member(u, s) вимагає leftAt = null | INT-13 |
| `session-task-internal-api.yaml` | TestCaseList.items | опис: minItems = 1 гарантує тригер sessions V2 | INT-07 |
| `openapi.yaml` | TestCaseResult | \+ exitCode (int32, nullable), stderr (≤ 65536), truncated; правило HIDDEN; UTF-8 | INT-11, INT-03 |
| `openapi.yaml` | SubmissionReport.sourceSha256 | x-db-encoding: hex; encode(source_sha256, 'hex') | INT-12 |
| `openapi.yaml` | SourceCode, CreateExecutionRequest.stdin | x-max-bytes: 65536 / 1048576 | INT-17 |
| `openapi.yaml` | ExecutionJob | опис: language для SUBMISSION з job_payload | INT-18 |
| `openapi.yaml`, `session-task-internal-api.yaml` | info.version | 1.0.0 → 1.1.0 | — |

Новий асинхронний контракт `collaboration-execution-asyncapi.yaml` (AsyncAPI 3.0):

| Канал | Адреса | Протокол | Повідомлення | Операції |
|---|---|---|---|---|
| executionJobs | `execution.jobs` | AMQP | JobMessage | send: execution-service; receive: execution-worker |
| executionEvents | `job.completed` | AMQP | JobCompleted | send: execution-worker; receive: collaboration-service |
| sessionOpsInbound | `/app/sessions/{sessionId}/ops` | STOMP | OperationFrame | receive: collaboration-service |
| sessionOpsTopic | `/topic/sessions/{sessionId}/ops` | STOMP | OperationBroadcast | send: collaboration-service |
| userAcks | `/user/queue/acks` | STOMP | OperationAck | send: collaboration-service |
| userErrors | `/user/queue/errors` | STOMP | OperationError | send: collaboration-service |
| sessionCursorsInbound | `/app/sessions/{sessionId}/cursors` | STOMP | CursorFrame | receive: collaboration-service |
| sessionCursorsTopic | `/topic/sessions/{sessionId}/cursors` | STOMP | CursorUpdate | send: collaboration-service |
| sessionExecutionsTopic | `/topic/sessions/{sessionId}/executions` | STOMP | JobCompleted | send: collaboration-service |

Повні тексти контрактів — [docs/api/](./api/).

#### Вимоги (дельта SRS v1.4)

| ID | Зміна | Нове формулювання | Пр. |
|---|---|---|---|
| SRS-IF-API-03 | нове | Session & Task Service повинен надавати внутрішній REST API з префіксом /internal/v1, доступний лише у внутрішній мережі (SRS-DC-10), з автентифікацією OAuth 2.0 Client Credentials і авторизацією за scope; контракт — OpenAPI 3 (session-task-internal-api.yaml), включно з розв'язанням subject JWT → ідентифікатор користувача (findSessionParticipantBySubject). | Must |
| SRS-IF-WS-01 | змінено | Система повинна надавати WebSocket-endpoint wss://\<host\>/ws із протоколом STOMP 1.2 та destinations: /app/sessions/{id}/ops, /app/sessions/{id}/cursors (SEND), /topic/sessions/{id}/ops, /topic/sessions/{id}/cursors, /topic/sessions/{id}/executions (SUBSCRIBE), /user/queue/acks, /user/queue/errors; формат кадрів — AsyncAPI 3.0 (collaboration-execution-asyncapi.yaml). | Must |
| SRS-IF-AMQP-02 | змінено | Повідомлення Execution Job має містити лише поля jobId і type (RUN \| SUBMISSION) (Claim Check); вихідний код, stdin, мову і версію завдання Execution Worker зчитує з БД під час захоплення Job. AMQP-властивості — message_id = jobId і заголовок x-correlation-id. | Must |
| SRS-IF-AMQP-03 | змінено | Система повинна публікувати події завершення Job (JobCompleted: jobId, type, sessionId, state, verdict, occurredAt) у topic exchange execution.events (routing key job.completed) та події аудиту в audit.events; формат — AsyncAPI 3.0. | Must |

### 2.7.5. Верифікація

| Перевірка | Інструмент | v1.0 | v1.1 |
|---|---|---|---|
| Перехресна перевірка БД ↔ API ↔ алгоритми ↔ SRS ↔ ERD | `xcheck` | 27 знахідок, 18 ID (260 перевірок) | 0 знахідок (273 перевірки) |
| Чутливість xcheck | `mutate_xcheck` | — | мутантів: 17; виявлено: 17; пропущено: 0 |
| Модель даних від імені runtime-ролей | `smoke.sh + int-cases.sh` | PASSED=70 FAILED=9 | PASSED=79 FAILED=0 |
| OpenAPI 3.0.3 | `oaslint` | 0 помилок | execution-api: 6 операцій, 20 схем, 0 помилок; internal: 5 операцій, 10 схем, 0 помилок |
| AsyncAPI 3.0 (структура, \$ref, приклади, негативні кейси) | `asynclint` | контракту немає | каналів: 9; операцій: 11; повідомлень: 8; прикладів: 9; негативних кейсів: 8; ERROR: 0; WARN: 0 |
| Нотація і структура схем алгоритмів | `flowlint` | 0 порушень | 0 порушень (24 + 55 + 38 блоків) |
| Utf8Trunc | `test_utf8trunc` | Trunc v1.0 невалідних для text = 4247 | Utf8Trunc v1.1 порушень = 0; PostgreSQL прийняв зразків Utf8Trunc: 200 |
| Рендеринг Mermaid (3 схеми + ERD) | `mmdc` | — | 4/4 |

> 📝 Схеми А-1…А-3 і ERD v1.1 відображаються в 2.4 і 2.6 з коду Mermaid (рендеринг GitHub).

### 2.7.6. Production Readiness Report

> ✅ **Висновок ШІ-аудитора (після верифікації v1.1).** Специфікації 2.4, 2.5 і 2.6 версії 1.1 утворюють узгоджену систему: кожне поле контракту має місце зберігання з сумісними типом, переліком, діапазоном і NULL-семантикою; кожен атрибут, яким оперують алгоритми, має джерело на кожній гілці виконання; асинхронні взаємодії описано контрактом. Showstoppers відсутні. Специфікації готові до передачі в розробку (Розділ 3) за умов, наведених нижче.

| Критерій | v1.0 | v1.1 | Доказ |
|---|---|---|---|
| Класи типів API ↔ БД (UUID, цілі, дата-час, рядки, масиви) | 0 конфліктів | 0 конфліктів | словник 69 записів; xcheck A1 |
| Переліки API = CHECK БД (з урахуванням типу Job) | INT-06 | узгоджено | xcheck A2; тести БД INT-06 |
| Діапазони і розміри (int32/int64, символи ↔ байти) | 0 (INT-17 спростовано) | узгоджено | xcheck A1, A3, A4 |
| required / nullable ↔ NOT NULL / NULL | INT-18 | узгоджено | xcheck A5 |
| Кожен атрибут алгоритму має джерело (БД, OpenAPI, AsyncAPI) на кожній гілці | INT-02, INT-10 | узгоджено | xcheck B1–B3 (аналіз шляхів RUN / SUBMISSION) |
| Наскрізна ідентичність користувача (JWT → app_user.id) | INT-01 | узгоджено | xcheck B4; тести БД |
| Запис результатів не порушує обмежень БД | INT-03, INT-04, INT-05 | узгоджено | xcheck B5, B6, B8; test_utf8trunc |
| Інваріанти, на які спирається логіка, гарантує БД | INT-07 | узгоджено | xcheck B9; тести БД INT-07 |
| Асинхронні контракти (AMQP, STOMP) формалізовано | INT-08, INT-09, INT-10 | AsyncAPI 3.0 | asynclint; xcheck B3, B7, C |
| Трасування до SRS | INT-16, INT-19 | SRS v1.4 (дельта) | xcheck C |
| ERD = DDL | так | так | xcheck ERD |
| Тести моделі даних від імені runtime-ролей | 70 / падінь 9 | 79 / падінь 0 | smoke 2.4 + 14 кейсів 2.7 |
| Лінтери контрактів і схем алгоритмів | 0 помилок | 0 помилок | oaslint, asynclint, flowlint, mmdc |

#### Showstoppers

| ID | Чому блокує розробку | Стан |
|---|---|---|
| INT-01 | Кожен Append в А-3 завершується помилкою 22P02 (invalid input syntax for type uuid); Run і Submission не реєструються. Основні сценарії системи не працюють. | закрито у v1.1 |
| INT-02 | Registry\[∅\] = ∅ → рішення 3 → R.kind := PERMANENT → FAILED з INTERNAL_ERROR для кожного рішення кандидата. Сценарій Submission (ключовий для співбесіди) повністю непрацездатний. | закрито у v1.1 |
| INT-03 | Програма кандидата, що друкує \0 або кирилицю на межі 65536 байтів, спричиняє помилку Complete → Nack → повтори → INTERNAL_ERROR. Відмова керується вхідними даними користувача. | закрито у v1.1 |

#### Умови передачі в розробку

1.  Quality gate у CI (Розділ 3): xcheck, міграції Flyway на Testcontainers PostgreSQL 16 з тестами БД, oaslint і Redocly, asynclint і @asyncapi/cli validate, flowlint; злиття блокується за будь-якої знахідки.
2.  Генерація серверних інтерфейсів і DTO з OpenAPI (openapi-generator, interfaceOnly) і класів повідомлень з AsyncAPI; ручне дублювання схем у коді заборонене.
3.  Дельту SRS v1.4 (IF-API-03, IF-WS-01, IF-AMQP-02, IF-AMQP-03) внесено в [srs.md](./srs.md); ADR — [adr/](./adr/); залишається і оновлення C4 L3 (2.2): розв'язання sub → userId у Collaboration і Execution, представлення job_payload у Worker.
4.  Кеш findSessionParticipantBySubject у Collaboration Service на час STOMP-з'єднання; членство (leftAt) перевіряється на кожному SEND за поточними правилами А-3.

#### Залишкові ризики

| Ризик | Ймовірність | Контроль |
|---|---|---|
| Коректність OT підтверджена моделюванням (2000/2000, TP1), а не формальним доведенням | низька | property-based тести А-3 у Розділі 3 |
| Додатковий внутрішній виклик на STOMP-з'єднання і на Run/Submission | низька | кеш, тайм-аут 2 с, метрика затримки |
| Тригер заповнення job_type — неявна логіка в БД | низька | тест «job_type derived»; коментар у міграції |

**Ризик «спагеті-коду».** Головні джерела — відсутні контракти (STOMP, події) і неявні перетворення (sub → userId, payload SUBMISSION, вердикт за типом). Після v1.1 кожне з них має одне місце визначення: AsyncAPI, операцію findSessionParticipantBySubject, представлення job_payload і обмеження БД. Код, що дублює ці правила, не потрібен.
