# Техническое задание: Task Tracker API (Contract-First & Database-Agnostic)

## Навигация

- [1. Концепция и стратегия разработки (Git Flow)](#1-концепция-и-стратегия-разработки-git-flow)
  - [1.1. Ветки репозитория](#11-ветки-репозитория-всего-4-долгоживущие)
  - [1.2. Содержание веток](#12-содержание-веток)
- [2. Технологический стек](#2-технологический-стек)
- [3. Архитектурные требования (Строгие правила)](#3-архитектурные-требования-строгие-правила)
  - [3.0. Слои приложения](#30-слои-приложения-аналогия-для-фронтенда)
  - [3.1. Сегрегация слоя данных (Repository Pattern)](#31-сегрегация-слоя-данных-repository-pattern)
  - [3.2. Правила In-Memory репозиториев](#32-правила-реализации-in-memory-репозиториев-только-ветка-main)
  - [3.3. Абстракция транзакций (Unit of Work)](#33-абстракция-транзакций-unit-of-work)
  - [3.4. Адаптеры Drizzle и Mongoose](#34-адаптеры-drizzle-и-mongoose-ветки-featpostgres-featmongodb-relational)
- [4. Доменные сущности (Domain Entities)](#4-доменные-сущности-domain-entities)
  - [4.1. User](#41-user)
  - [4.2. Project](#42-project)
  - [4.3. Task](#43-task)
  - [4.4. Comment](#44-comment)
- [5. Функциональные требования: Этап 1 (Core MVP)](#5-функциональные-требования-и-бизнес-правила-этап-1-core-mvp)
  - [5.0. Общие соглашения API](#50-общие-соглашения-api)
  - [5.0.1. Пагинация и списки](#501-пагинация-и-списки)
  - [5.0.2. Сериализация ответов](#502-сериализация-ответов-response-dto)
  - [5.0.3. Конфигурация окружения](#503-конфигурация-окружения)
  - [5.0.4. Сидинг](#504-сидинг-для-локальной-отладки-и-e2e-фикстур)
  - [5.0.5. Системные комментарии](#505-шаблоны-системных-комментариев-issystem-true)
  - [5.0.6. Базовая валидация полей](#506-базовая-валидация-полей-dto)
  - [Модуль 1: Авторизация и пользователи](#модуль-1-авторизация-и-пользователи-authmodule-usersmodule)
  - [Модуль 2: Проекты](#модуль-2-проекты-projectsmodule)
  - [Модуль 3: Задачи](#модуль-3-задачи-tasksmodule)
  - [Модуль 4: Комментарии](#модуль-4-комментарии-commentsmodule)
- [6. Функциональные требования: Этап 2](#6-функциональные-требования-этап-2-инфраструктура-очереди-и-real-time)
  - [Модуль 5: Фоновые задачи и уведомления](#модуль-5-фоновые-задачи-и-уведомления-notificationsmodule-bullmq)
  - [Модуль 6: Real-Time обновления](#модуль-6-real-time-обновления-eventsgateway-socketio)
- [7. Тестирование и документация](#7-требования-к-тестированию-и-документации)
- [8. Критерии приёмки (Definition of Done)](#8-критерии-приёмки-definition-of-done)
  - [8.1. Ветки main, mongodb-relational, postgres](#81-ветки-main-featmongodb-relational-featpostgres)
  - [8.2. Ветка feat/mongodb-documents](#82-ветка-featmongodb-documents-отдельный-dod)
  - [8.3. Расшифровка пунктов](#83-расшифровка-пунктов-подробнее)
- [9. Согласованность ТЗ (аудит)](#9-согласованность-тз-аудит)

---

## 1. Концепция и стратегия разработки (Git Flow)

Проект разрабатывается по принципу **Contract-First / In-Memory First**:

* **Сервисы** (`*.service.ts`) зависят **только от контрактов** — интерфейсов репозиториев и `ITransactionManager` в `domain/` (паттерн **Repository**).
* **Реализации** контрактов (адаптеры персистентности) подключаются через Nest DI: на `main` — **только In-Memory** (`Map`), без реальной СУБД; на feature-ветках — **Mongoose** (MongoDB) или **Drizzle** + **Drizzle Kit** (PostgreSQL).
* Бизнес-логика не импортирует Mongoose/Drizzle; смена хранилища = другой `provider` на тот же DI-токен.

### 1.1. Ветки репозитория (всего **4** долгоживущие)

| Ветка | Ответвление от | Назначение |
|-------|----------------|------------|
| `main` | — | Core API, домен, контракты репозиториев, In-Memory, E2E |
| `feat/mongodb-relational` | `main` | MongoDB: **нормализованные** коллекции (1 сущность ≈ 1 документ), те же `domain/*.repository.interface.ts`, те же сервисы |
| `feat/mongodb-documents` | `main` | MongoDB: **документная** модель (вложенность, денормализация), обход контрактов репозиториев — учебный трек |
| `feat/postgres` | `main` | PostgreSQL: те же контракты; адаптеры на **Drizzle ORM** + миграции **Drizzle Kit** |

```text
main
├── feat/mongodb-relational   ← E2E из main без изменений
├── feat/mongodb-documents    ← отдельные цели обучения (см. ниже)
└── feat/postgres             ← E2E из main без изменений
```

Ветки `feat/mongodb-relational` и `feat/postgres` **не обязаны** мержиться друг в друга: обе демонстрируют один и тот же порт домена на разных СУБД. `feat/mongodb-documents` — параллельный эксперимент, не блокирует приёмку `main`.

### 1.2. Содержание веток

1. **`main` (Core + Domain Logic + Contracts + In-Memory только):**
   * Полная реализация API, бизнес-правил, авторизации на `HttpOnly` куках, гардов, валидации, Swagger, Unit и E2E-тестов.
   * Контракты репозиториев объявляются в `domain/`; единственная реализация на этой ветке — **In-Memory** (`Map<string, Entity>`).
   * **Запрещено** на `main`: зависимости и модули **Mongoose**, **Drizzle**, Docker с БД, подключение к PostgreSQL/MongoDB. Реальные СУБД — только на `feat/*`.
2. **`feat/mongodb-relational` (MongoDB, реляционный стиль):**
   * Классы **`*MongooseRepository`** (или `infrastructure/persistence/mongoose/`) реализуют **те же** интерфейсы из `domain/`; схемы — `@nestjs/mongoose` (коллекции `users`, `projects`, `tasks`, `comments`, ссылки по `string` id).
   * Сервисы и контроллеры с `main` **не меняются**; в `AppModule` меняется привязка токенов `USERS_REPOSITORY` и т.д. с In-Memory на Mongoose.
   * MongoDB Replica Set в Docker для транзакций.
   * Критерий готовности: **все E2E-тесты из `main` проходят без изменения файлов тестов.**
3. **`feat/mongodb-documents` (MongoDB, вложенные документы):**
   * Допускается **прямая** работа со схемами Mongoose (например, проект с вложенными `members`, `tasks[]` с `comments[]` или гибрид «тяжёлых» read-моделей).
   * **Не требуется** соблюдать правило «сервисы без импорта mongoose»: логика чтения/записи может жить в document-сервисах или тонком API-слое поверх агрегаций.
   * Цели тренинга: `$lookup` / `$unwind`, atomic updates вложенных массивов, проектирование trade-off «один документ vs много коллекций», индексы по вложенным полям.
   * **E2E из `main` не являются обязательным DoD** для этой ветки (контракт HTTP можно сохранить вручную или покрыть отдельным урезанным набором тестов).
4. **`feat/postgres` (PostgreSQL):**
   * Схема таблиц и миграции — **Drizzle Kit** (`drizzle.config.ts`, `drizzle/`); доступ к данным в адаптерах — **Drizzle ORM** (`drizzle-orm`).
   * Классы **`*DrizzleRepository`** реализуют интерфейсы из `domain/`; маппинг строк SQL ↔ `domain`-entity внутри адаптера.
   * Критерий готовности: **те же E2E из `main` без изменения файлов тестов.**

---

## 2. Технологический стек

* **Core:** NestJS (TypeScript, `strict: true`)
* **Безопасность и Auth:** `cookie-parser`, `@nestjs/jwt`, `@nestjs/passport`, `passport-jwt`, `bcrypt`, `@nestjs/throttler`
* **Валидация и конфигурация:** `class-validator`, `class-transformer`, `@nestjs/config`, `joi`
* **Документация и тестирование:** `@nestjs/swagger`, `jest`, `supertest`
* **Ветка `main` (только персистентность):** без ORM/ODM — реализации контрактов In-Memory в `infrastructure/persistence/in-memory/` (или аналог).
* **Ветка `feat/mongodb-relational`:** `@nestjs/mongoose`, `mongoose`; Docker Compose, Replica Set для транзакций.
* **Ветка `feat/postgres`:** `drizzle-orm`, `drizzle-kit`, драйвер `pg`; Docker Compose с PostgreSQL.
* **Этап 2 и БД-ветки (опционально позже):**
  * Redis + `@nestjs/bullmq` (очереди фоновых задач)
  * Socket.io (`@nestjs/websockets`, `@nestjs/platform-socket.io`)

---

## 3. Архитектурные требования (Строгие правила)

> **Где действуют эти правила:** ветки `main`, `feat/mongodb-relational`, `feat/postgres`.  
> Ветка `feat/mongodb-documents` — **осознанное отступление** для изучения Mongoose без прослойки репозиториев (см. п. **1.2**); DoD для неё отдельный (п. **8.2**).

### 3.0. Слои приложения (аналогия для фронтенда)

```text
HTTP-запрос
    → Controller     (@Get, @Post)        ≈ route + handler, почти без логики
    → Guard          (JwtAuthGuard, …)     ≈ protected route / проверка роли
    → Pipe           (ValidationPipe)      ≈ zod/yup на входе, до handler
    → Service        (*.service.ts)        ≈ бизнес-логика; знает только interface репозитория
    → Repository     (контракт в domain/)  ≈ «порт»; реализация подключается через DI
         ↑ реализации (не в сервисе):
         In-Memory (main) | Mongoose (mongo-relational) | Drizzle (postgres)
```

* **DTO** (`*.dto.ts`) — форма тела запроса и ответа; декораторы `class-validator` описывают правила, как схема формы в React.
* **Entity (domain)** — внутренняя модель приложения; не обязана совпадать 1:1 с документом Mongo или строкой SQL.
* **Модуль** (`@Module`) — группа controller + service + providers; по смыслу близко к feature-папке с публичным API модуля.

### 3.1. Сегрегация слоя данных (Repository Pattern)

**Правило:** `*.service.ts` импортирует только типы из `domain/` (entity, `IUsersRepository`, токены). Вся доменная логика (лимиты, state machine, каскады) — **в сервисах**. Запросы к данным — **только через методы контракта**.

Mongoose (`Model`, `Schema`, …) и Drizzle (`drizzle-orm`, схемы из `drizzle/`) допустимы **только** в классах-адаптерах (`infrastructure/persistence/...`), не в сервисах.

```text
domain/
  *.entity.ts
  *.repository.interface.ts    ← контракт (порт)
  tokens.ts                    ← USERS_REPOSITORY, …

infrastructure/persistence/
  in-memory/                   ← main: *InMemoryRepository implements I…
  mongoose/                    ← feat/mongodb-relational
  drizzle/                     ← feat/postgres

*.service.ts  ──inject──►  IUsersRepository  ◄──implements──  конкретный адаптер
```

1. **Domain Entities (`domain/*.entity.ts`):** чистые TypeScript-классы без декораторов БД. Все идентификаторы (`id`, `ownerId`, `projectId`) имеют тип `string`.
2. **Repository Interfaces (`domain/*.repository.interface.ts`):** асинхронные контракты (все методы — `Promise<...>`). Контракты **закладываются на `main`** и не меняются при подключении Mongoose/Drizzle.
3. **Dependency Injection:** в модуле один раз `{ provide: USERS_REPOSITORY, useClass: UsersInMemoryRepository }` на `main`; на `feat/postgres` — `useClass: UsersDrizzleRepository` и т.д. Сервисы не меняются.
4. **Изоляция ошибок БД:** коды драйверов (Mongo `11000`, Postgres unique violation / Drizzle, невалидный id) перехватываются **в адаптере** и превращаются в `ConflictException`, `BadRequestException`, `NotFoundException`.

### 3.2. Правила реализации In-Memory репозиториев (только ветка `main`)
* **Хранилище:** `private readonly store = new Map<string, Entity>()`.
* **Генерация ID:** встроенный модуль `crypto.randomUUID()`.
* **Защита от мутаций по ссылке (`clone`):** при чтении и записи репозиторий обязан возвращать копию объекта (`new Entity({ ...item })` или `structuredClone`), чтобы случайная мутация в сервисе не изменяла состояние в `Map` без вызова `.update()`.
* **Имитация ограничений БД:** проверка уникальности полей (например, `email` при создании пользователя) с выбросом `ConflictException`.
* **Утилиты для разработки и тестов:**
  * Метод `clear(): void` для мгновенной очистки хранилища в `beforeEach` при запуске E2E-тестов.
  * Начальный сидинг тестовых данных (`ADMIN` и `USER`) через хук жизненного цикла `OnModuleInit` для удобства локальной отладки (учётные данные — см. п. **5.0.4**).

### 3.3. Абстракция транзакций (Unit of Work)
Для атомарных операций над несколькими сущностями (каскадное удаление проекта или пользователя, исключение участника со снятием задач) вводится интерфейс `ITransactionManager`:

```typescript
export const TRANSACTION_MANAGER = Symbol('TRANSACTION_MANAGER');

export interface ITransactionManager {
  runInTransaction<T>(work: (context?: unknown) => Promise<T>): Promise<T>;
}
```

* В `InMemoryTransactionManager` метод просто выполняет `await work()`.
* В `MongoTransactionManager` / `PostgresTransactionManager` оборачивает выполнение в реальную транзакцию БД.

### 3.4. Адаптеры Drizzle и Mongoose (ветки `feat/postgres`, `feat/mongodb-relational`)

| Адаптер | Где живёт ORM/ODM | Что не трогаем при смене БД |
|---------|-------------------|-----------------------------|
| **In-Memory** (`main`) | только `Map` в `in-memory/` | — |
| **Mongoose** | схемы, `Model`, query в `mongoose/` | `domain/`, `*.service.ts`, controllers, DTO |
| **Drizzle** | `drizzle/schema.ts`, запросы в `drizzle/` | то же |

* **Drizzle Kit** — источник правды для DDL (миграции, `push`/`migrate` в dev); доменные entity остаются отдельными классами, маппинг row → entity в репозитории.
* **Mongoose** — схемы могут отличаться от shape entity (например, `memberIds: string[]`), наружу репозиторий всё равно отдаёт `Project` из `domain/`.
* На `main` **нет** файлов `drizzle.config.ts`, `*.schema.ts` Mongoose и т.п. — только контракты + In-Memory.

---

## 4. Доменные сущности (Domain Entities)

### 4.1. User
* `id`: `string`
* `email`: `string` (уникальный)
* `passwordHash`: `string` (исключается из ответов API)
* `name`: `string`
* `role`: `enum Role { USER = 'USER', ADMIN = 'ADMIN' }`
* `isActive`: `boolean` (по умолчанию `true`)
* `refreshTokenHash`: `string | null` (исключается из ответов API)
* `createdAt`: `Date`
* `updatedAt`: `Date`

### 4.2. Project
* `id`: `string`
* `title`: `string`
* `description`: `string`
* `ownerId`: `string`
* `memberIds`: `string[]`
* `isArchived`: `boolean` (по умолчанию `false`)
* `createdAt`: `Date`
* `updatedAt`: `Date`

### 4.3. Task
* `id`: `string`
* `title`: `string`
* `description`: `string`
* `status`: `enum TaskStatus { TODO = 'TODO', IN_PROGRESS = 'IN_PROGRESS', REVIEW = 'REVIEW', DONE = 'DONE' }`
* `priority`: `enum TaskPriority { LOW = 'LOW', MEDIUM = 'MEDIUM', HIGH = 'HIGH' }`
* `projectId`: `string`
* `assigneeId`: `string | null`
* `tags`: `string[]`
* `dueDate`: `Date | null`
* `createdAt`: `Date`
* `updatedAt`: `Date`

### 4.4. Comment
* `id`: `string`
* `text`: `string`
* `taskId`: `string`
* `authorId`: `string`
* `isSystem`: `boolean` (по умолчанию `false` — флаг для автоматических аудит-комментариев)
* `createdAt`: `Date`
* `updatedAt`: `Date`

---

## 5. Функциональные требования и Бизнес-правила: Этап 1 (Core MVP)

### 5.0. Общие соглашения API

#### 5.0.1. Пагинация и списки

Все list-эндпоинты используют единый формат query-параметров:

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `page` | `number` | `1` | Номер страницы (с 1), целое ≥ 1 |
| `limit` | `number` | `20` | Размер страницы, целое от 1 до 100 |

Формат ответа:

```json
{
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 0,
    "totalPages": 0
  }
}
```

Одиночные ресурсы (`GET /projects/:id`, `GET /tasks/:id`, `GET /users/me`) возвращают объект сущности **без** обёртки `data`/`meta`.

#### 5.0.2. Сериализация ответов (Response DTO)

* Поля `passwordHash` и `refreshTokenHash` **никогда** не возвращаются клиенту (`@Exclude()` + `ClassSerializerInterceptor` или явные Response-DTO).
* Даты в JSON — строки **ISO 8601** (UTC).
* Вложенные сущности в MVP **не** раскрываются: в задаче возвращаются только `projectId` и `assigneeId`, без объекта пользователя/проекта (при необходимости клиент запрашивает их отдельно).
* Ошибки — стандартный формат NestJS (`statusCode`, `message`, `error`).

#### 5.0.3. Конфигурация окружения

| Переменная | Назначение |
|------------|------------|
| `NODE_ENV` | При значении `production` куки с `secure: true` |
| `JWT_ACCESS_SECRET` | Подпись access JWT |
| `JWT_REFRESH_SECRET` | Подпись refresh JWT |
| `COOKIE_SECRET` | Секрет для `cookie-parser` (подпись кук) |

Валидация через `Joi` при старте: все перечисленные переменные **обязательны** на Этапе 1.

#### 5.0.4. Сидинг для локальной отладки и E2E-фикстур

При `OnModuleInit` (только если пользователей с такими email ещё нет в хранилище):

| Email | Пароль | Роль |
|-------|--------|------|
| `admin@example.com` | `Admin123!` | `ADMIN` |
| `user@example.com` | `User123!` | `USER` |

E2E-тесты **не** полагаются на сидинг: в `beforeEach` вызывается `clear()` у in-memory репозиториев и создаются пользователи через API или фабрики внутри теста.

#### 5.0.5. Шаблоны системных комментариев (`isSystem: true`)

Текст фиксированный (для unit/E2E можно сравнивать по подстроке или полному совпадению):

| Событие | Шаблон `text` |
|---------|----------------|
| Смена статуса | `Status changed from {oldStatus} to {newStatus}` |
| Приоритет стал `HIGH` | `Priority set to HIGH` |
| Снятие исполнителя при исключении из проекта | `Assignee removed: user left the project` |

`authorId` у системных комментариев — `id` пользователя, инициировавшего действие (кто сменил статус, исключил участника и т.д.). Если действие инициирует системный сценарий без явного пользователя в HTTP-запросе, используется `ownerId` проекта.

#### 5.0.6. Базовая валидация полей (DTO)

| Поле | Правила |
|------|---------|
| `email` | Корректный email, нормализация в lower-case при сохранении |
| `password` (register/login) | Минимум 8 символов |
| `name` | Непустая строка, максимум 100 символов |
| `title` (проект/задача) | Непустая строка, максимум 200 символов |
| `description` | Максимум 5000 символов, может быть пустой строкой |
| `text` (комментарий) | Непустая строка, максимум 2000 символов |

Дубликат `email` при регистрации → `409 Conflict`.

---

### Модуль 1: Авторизация и пользователи (`AuthModule`, `UsersModule`)
* **Транспорт токенов:** оба токена передаются и читаются **исключительно через `HttpOnly` куки** (`httpOnly: true`, `sameSite: 'lax'`, `secure: true` в production). Имена кук: **`accessToken`**, **`refreshToken`**.
  * `accessToken`: время жизни `15m`, `path: '/'`.
  * `refreshToken`: время жизни `7d`, `path: '/auth/refresh'`.
* **Клиент (React / fetch):** для всех запросов к API, кроме публичных `register`/`login`, указывать `credentials: 'include'`, чтобы браузер отправлял куки. Refresh — `POST /auth/refresh` с тем же `credentials` (кука refresh уходит только на этот path).
* **Коды ошибок auth:** нет или невалидная access-кука на защищённом маршруте → `401 Unauthorized`; пользователь аутентифицирован, но нет прав (не ADMIN, не участник проекта) → `403 Forbidden`.
* **Бизнес-правила:**
  * **Token Reuse Detection:** при вызове `/auth/refresh` если подпись JWT валидна, но токен не совпадает с `refreshTokenHash` в БД — обнулить `refreshTokenHash` пользователя (компрометация сессии) и вернуть `403 Forbidden`.
  * **Заблокированные аккаунты:** если `user.isActive === false`, запретить вход (`/auth/login`) и обновление токенов (`/auth/refresh`) с ошибкой `403 Forbidden`.
  * **Защита последнего администратора:** запретить блокировку, удаление или понижение роли последнего активного пользователя с ролью `ADMIN` (`400 Bad Request`).
* **Регистрация:** `POST /auth/register` всегда создаёт пользователя с ролью `Role.USER`. Назначить `ADMIN` через публичную регистрацию нельзя.
* **Эндпоинты:**

| Метод | Путь | Доступ | Тело / query | Поведение |
|-------|------|--------|--------------|-----------|
| `POST` | `/auth/register` | публичный | `{ email, password, name }` | валидация, `bcrypt`, роль `USER`, сохранение `refreshTokenHash`, установка кук |
| `POST` | `/auth/login` | публичный | `{ email, password }` | аутентификация, проверка `isActive`, установка кук |
| `POST` | `/auth/refresh` | `JwtRefreshGuard` | — | проверка хеша и `isActive`, ротация обеих кук |
| `POST` | `/auth/logout` | — | — | обнуление `refreshTokenHash` и удаление кук (`clearCookie` с учётом `path: '/auth/refresh'`) |
| `GET` | `/users/me` | аутентифицированный | — | профиль текущего пользователя (`@CurrentUser()`) |
| `GET` | `/users` | `Role.ADMIN` | пагинация (п. **5.0.1**); опционально `?isActive=true\|false` | список пользователей |
| `PATCH` | `/users/:id/status` | `Role.ADMIN` | `{ isActive: boolean }` | смена статуса; срабатывает защита последнего `ADMIN` |
| `PATCH` | `/users/:id/role` | `Role.ADMIN` | `{ role: 'USER' \| 'ADMIN' }` | смена роли; запрет понижения последнего активного `ADMIN` |
| `DELETE` | `/users/:id` | `Role.ADMIN` | — | запрет, если цель — последний активный `ADMIN` (`400 Bad Request`); каскад в **`ITransactionManager`** — см. ниже |

Каскад `DELETE /users/:id` (для отработки сложных запросов):

1. **Владелец проектов:** для каждого проекта с `ownerId === id` — полное каскадное удаление, как в `DELETE /projects/:id` (задачи, комментарии к ним, проект).
2. **Участник (не владелец):** во всех проектах, где `id` ∈ `memberIds`, — то же поведение, что при `DELETE /projects/:projectId/members/:userId` (удаление из `memberIds`, снятие с незакрытых задач, системные комментарии по шаблону п. **5.0.5**).
3. **Комментарии автора:** удалить все пользовательские комментарии (`isSystem: false`) с `authorId === id` (в т.ч. по задачам чужих проектов). Системные комментарии **не** удалять (`authorId` может ссылаться на уже удалённого пользователя — в API профиля по такому id будет `404`).
4. Удалить запись пользователя.

### Модуль 2: Проекты (`ProjectsModule`)
* **Бизнес-правила:**
  * **Квота проектов:** пользователь с ролью `Role.USER` может владеть максимум **5 неархивными проектами** (`403 Forbidden` при попытке создать 6-й). Для `Role.ADMIN` лимит не действует.
  * **Правила команды:** при создании проекта `ownerId` автоматически включается в `memberIds`. Удалить владельца из `memberIds` нельзя (`400 Bad Request`).
  * **Каскадное снятие задач при исключении участника:** при удалении пользователя из проекта (`DELETE /projects/:id/members/:userId`) все его незакрытые задачи (`status !== 'DONE'`) в этом проекте автоматически снимаются с него (`assigneeId = null`), а в каждой такой задаче создаётся системный комментарий.
  * **Режим архива (`isArchived: true`):** архивный проект доступен только для чтения. Любые попытки создать/изменить задачи, комментарии или состав участников в архивном проекте блокируются с ошибкой `400 Bad Request`. Исключение: `PATCH /projects/:id/archive` с `{ isArchived: false }` (восстановление) доступен владельцу.
  * **Удаление проекта:** только `ownerId`; в одной транзакции (`ITransactionManager`) удаляются все задачи проекта, все комментарии к этим задачам и сам проект.
* **Эндпоинты:**

| Метод | Путь | Доступ | Тело / query | Поведение |
|-------|------|--------|--------------|-----------|
| `POST` | `/projects` | аутентифицированный | `{ title, description }` | `ownerId` = текущий пользователь; квота для `USER` (п. выше) |
| `GET` | `/projects` | аутентифицированный | пагинация (п. **5.0.1**); опционально `?isArchived=true\|false` (без параметра — все) | проекты, где текущий пользователь `ownerId` **или** входит в `memberIds` |
| `GET` | `/projects/:id` | `ProjectAccessGuard` | — | карточка проекта |
| `PATCH` | `/projects/:id` | `ProjectAccessGuard`; редактировать может только `ownerId` | `title`, `description` | изменение полей проекта |
| `DELETE` | `/projects/:id` | `ownerId` | — | каскадное удаление (п. выше) |
| `PATCH` | `/projects/:id/archive` | `ownerId` | `{ isArchived: boolean }` | архивация или восстановление |
| `POST` | `/projects/:id/members` | — | `{ userId }` | несуществующий `userId` → `404`; `isActive === false` → `400 Bad Request`; уже в `memberIds` → `409 Conflict` |
| `DELETE` | `/projects/:id/members/:userId` | `ownerId` | — | исключение участника; каскадное снятие задач (п. выше) |

* **Безопасность:** `ProjectAccessGuard` проверяет, что пользователь является `ownerId` или входит в `memberIds`.

### Модуль 3: Задачи (`TasksModule`)
* **Бизнес-правила:**
  * **Конечный автомат статусов (State Machine):** переходы между статусами строго ограничены:
    * `TODO` -> `IN_PROGRESS`
    * `IN_PROGRESS` -> `REVIEW` или `TODO`
    * `REVIEW` -> `DONE` или `IN_PROGRESS`
    * `DONE` -> `IN_PROGRESS` (переоткрытие)
    * *Любой другой переход (например, `TODO` -> `DONE`) отклоняется с ошибкой `400 Bad Request`.*
  * **WIP-лимит (Work In Progress):** один исполнитель (`assigneeId`) не может иметь одновременно более **3 задач в статусе `IN_PROGRESS`** в рамках одного проекта (`400 Bad Request`). Проверка выполняется:
    * при `PATCH /tasks/:id/status`, если новый статус — `IN_PROGRESS` (текущая задача учитывается в подсчёте);
    * при `PATCH /tasks/:id`, если у задачи уже `status === IN_PROGRESS` и меняется `assigneeId` на непустое значение (новый исполнитель);
    * при `POST /projects/:projectId/tasks`, если в теле указан `status: IN_PROGRESS`.
  * **Статус задачи:** смена статуса после создания — **только** через `PATCH /tasks/:id/status`. Поле `status` в `PATCH /tasks/:id` запрещено (`400 Bad Request`). При создании допустимы только `TODO` (значение по умолчанию, если поле опущено) или `IN_PROGRESS`; любой другой статус — `400`.
  * **Валидация назначения и дедлайна:**
    * Назначить исполнителем (`assigneeId`) можно только участника этого проекта (`memberIds`).
    * При создании и при `PATCH /tasks/:id`, если передан `dueDate`, он не может быть **строго раньше** текущего момента (`dueDate >= now()`).
    * Задачу с приоритетом `HIGH` нельзя перевести в `REVIEW` или `DONE`, если не назначен исполнитель (`assigneeId === null`).
  * **Авто-аудит:** при смене статуса или повышении приоритета до `HIGH` сервис автоматически добавляет системный комментарий (`isSystem: true`) в историю задачи.
* **Эндпоинты:**

| Метод | Путь | Доступ | Тело / query | Поведение |
|-------|------|--------|--------------|-----------|
| `POST` | `/projects/:projectId/tasks` | участник неархивного проекта | `{ title, description, priority?, assigneeId?, tags?, dueDate?, status? }` | `assigneeId` ∈ `memberIds`; правила `dueDate` и `status` — см. выше |
| `GET` | `/projects/:projectId/tasks` | — | пагинация (п. **5.0.1**); фильтры и сортировка — см. ниже | список задач проекта |
| `GET` | `/tasks/:id` | участник родительского проекта | — | детальная информация о задаче |
| `PATCH` | `/tasks/:id` | — | `title`, `description`, `priority`, `assigneeId`, `tags`, `dueDate` | частичное обновление **без** `status`; при повышении приоритета до `HIGH` — системный комментарий (п. **5.0.5**) |
| `PATCH` | `/tasks/:id/status` | — | `{ status }` | State Machine, WIP-лимит (максимум 3 задачи в `IN_PROGRESS`), обязательный исполнитель для `HIGH`, системный аудит-комментарий |
| `DELETE` | `/tasks/:id` | `ownerId` проекта | — | в транзакции удаляются все комментарии с `taskId === id`, затем задача |

Query для `GET /projects/:projectId/tasks`:

| Параметр | Описание |
|----------|----------|
| `status` | фильтр по статусу |
| `priority` | фильтр по приоритету |
| `assigneeId` | фильтр по исполнителю; значение `unassigned` — задачи с `assigneeId IS NULL` |
| `tag` | один тег: задача должна **содержать** его в `tags` |
| `search` | подстрока в `title`, без учёта регистра |
| `sortBy` | `createdAt` \| `dueDate` \| `priority` \| `title` (по умолчанию `createdAt`) |
| `order` | `asc` \| `desc` (по умолчанию `desc`); для `priority` порядок: `HIGH` > `MEDIUM` > `LOW` |

### Модуль 4: Комментарии (`CommentsModule`)
* **Бизнес-правила:**
  * **Доступ на уровне проекта:** создавать и читать комментарии могут только участники проекта (`ownerId` или `memberIds`), к которому относится задача.
  * **Защита системного аудита:** комментарии с флагом `isSystem: true` генерируются автоматически сервисами проектов и задач. Попытка отредактировать или удалить системный комментарий через API отклоняется с ошибкой `403 Forbidden`.
  * **Окно редактирования и удаления:** пользовательский комментарий (`isSystem: false`) может изменить или удалить только его автор (`authorId`), и только в течение **15 минут** после создания (`createdAt`). По истечении этого времени возвращается `400 Bad Request`.
  * **Режим архива:** в архивном проекте (`isArchived: true`) запрещено создавать, редактировать или удалять любые комментарии (`400 Bad Request`).
* **Эндпоинты:**

| Метод | Путь | Доступ | Тело / query | Поведение |
|-------|------|--------|--------------|-----------|
| `POST` | `/tasks/:taskId/comments` | участник проекта | `{ text }` | добавление нового комментария |
| `GET` | `/tasks/:taskId/comments` | участник проекта | пагинация (п. **5.0.1**) | список комментариев к задаче (включая системные аудит-записи), сортировка по дате создания (`ASC`) |
| `PATCH` | `/comments/:id` | автор, в течение 15 минут | `{ text }` | редактирование текста своего комментария |
| `DELETE` | `/comments/:id` | автор, в течение 15 минут | — | удаление своего комментария |

---

## 6. Функциональные требования: Этап 2 (Инфраструктура, Очереди и Real-Time)

*Реализуется после стабилизации ветки `main` и подключения реальной БД (`feat/mongodb-relational` или `feat/postgres`; на ветке `feat/mongodb-documents` — по желанию, с учётом другой модели данных).*

### Модуль 5: Фоновые задачи и уведомления (`NotificationsModule` + BullMQ)
* **Архитектура:** используется Redis и `@nestjs/bullmq`. Продюсеры ставят задачи в очередь без блокировки основного HTTP-ответа.
* **Сценарии фоновой обработки:**
  1. **Уведомление о назначении задачи:** при изменении `assigneeId` (если новый исполнитель не совпадает с тем, кто сделал запрос) в очередь `notifications` отправляется джоба `task-assigned` (имитация отправки email через логгер с задержкой 1–2 сек и настройкой `attempts: 3`, `backoff: exponential`).
  2. **Ежедневный дайджест просроченных задач (Cron / Repeatable Job):** раз в сутки фоновый воркер находит задачи со статусом `!== 'DONE'`, у которых `dueDate < now()`, группирует по `ownerId` проекта и пишет сводку в лог (`Logger`) — без реальной почты в scope тренинга.
* **Тестирование Этапа 2:** E2E на HTTP остаются обязательными из Этапа 1; для очередей и WebSocket достаточно unit/integration smoke (постановка джобы, событие в комнату) — отдельный полный E2E-набор не требуется.
* **Эндпоинты (для отладки и мониторинга):**

| Метод | Путь | Доступ | Поведение |
|-------|------|--------|-----------|
| `GET` | `/admin/queues/stats` | `Role.ADMIN` | количество активных, завершённых и упавших джоб |

### Модуль 6: Real-Time обновления (`EventsGateway` + Socket.io)
* **Аутентификация WebSocket:** при подключении (`handleConnection`) гард/мидлвар извлекает `accessToken` из `handshake.headers.cookie`, валидирует JWT и привязывает `userId` к объекту сокета. Неавторизованные подключения принудительно разрываются (`client.disconnect()`).
* **Комнаты (Rooms):**

| Направление | Событие | Тело | Поведение |
|-------------|---------|------|-----------|
| клиент → сервер | `joinProject` | `{ projectId }` | сервер проверяет права доступа пользователя к проекту и подписывает сокет на комнату `project:${projectId}` |
| клиент → сервер | `leaveProject` | `{ projectId }` | отписка сокета от комнаты |

* **События от сервера (Server-to-Client):**

| Событие | Когда отправляется |
|---------|-------------------|
| `task:created` | новая задача в проекте |
| `task:updated` | изменение полей или статуса задачи |
| `task:deleted` | удаление задачи |
| `comment:created` | новый комментарий (включая системные аудит-записи) |

---

## 7. Требования к тестированию и документации

1. **Swagger / OpenAPI (`/api/docs`):**
   * Полное описание всех DTO (`@ApiProperty`), кодов ошибок (`400`, `401`, `403`, `404`, `409`) и схема авторизации через куки (`@ApiCookieAuth()`).
2. **Unit-тесты (`*.spec.ts`):**
   * Покрытие ключевой бизнес-логики сервисов с моками репозиториев:
     * Все разрешённые и запрещённые переходы `TaskStatus` (State Machine).
     * Проверка WIP-лимита (3 задачи в `IN_PROGRESS`).
     * Квота на 5 проектов для `Role.USER` и отсутствие лимита для `Role.ADMIN`.
     * Логика Token Reuse Detection и защита последнего `ADMIN`.
     * Каскад `DELETE /users/:id` (владелец проекта / участник / комментарии автора).
3. **E2E-тесты (`test/*.e2e-spec.ts`):**
   * Сквозные сценарии через `supertest` с сохранением кук между запросами (`request.agent(app.getHttpServer())`).
   * **Обязательное условие архитектуры (ветки `feat/mongodb-relational` и `feat/postgres`):** весь набор E2E из `main` должен проходить **без единого изменения в коде тестов**. Ветка `feat/mongodb-documents` эту планку **не наследует** (см. п. **1.2**).

---

## 8. Критерии приёмки (Definition of Done)

**Definition of Done** — чеклист «фича/ветка считается сданной». Ниже — общие пункты и различия по веткам.

### 8.1. Ветки `main`, `feat/mongodb-relational`, `feat/postgres`

| # | Критерий | Зачем (кратко) |
|---|----------|----------------|
| 1 | `strict: true` в `tsconfig.json`, нет `any` и `@ts-ignore` | Типы ловят ошибки до рантайма, как строгий TS на фронте |
| 2 | В `*.service.ts` **нет** импортов `mongoose`, `drizzle-orm`, `pg` и т.п. | Сервис смотрит только на контракт; Mongoose/Drizzle — в `infrastructure/persistence/` |
| 2a | На `main` нет зависимостей Mongoose/Drizzle и нет реальной БД | Только In-Memory-адаптеры на контрактах |
| 3 | Env валидируются через `Joi` при старте | Нет «упало из‑за пустого секрета» |
| 4 | Глобальный `ValidationPipe`: `whitelist`, `forbidNonWhitelisted`, `transform` | Лишние поля в JSON → 400; типы query/body приводятся автоматически |
| 5 | `ThrottlerGuard` на `POST /auth/login` и `POST /auth/register` | Лимит частоты запросов (анти-брутфорс) |
| 6 | Swagger на `/api/docs`, куки в схеме (`@ApiCookieAuth`) | Контракт для клиента и ручной проверки |
| 7 | Unit-тесты на правила из п. **7** (с моками репозиториев) | Быстрая проверка логики без поднятия HTTP |
| 8 | E2E через `supertest` + `agent` (куки), `clear()` в `beforeEach` | Сквозной сценарий как у браузера с `credentials: 'include'` |
| 9 | Реализованы все эндпоинты и правила **Этапа 1** (раздел **5**) | MVP закрыт по функционалу |

**Дополнительно для БД-веток (`feat/mongodb-relational`, `feat/postgres`):**

| # | Критерий |
|---|----------|
| 10 | Те же E2E из `main` проходят **без изменения файлов тестов** |
| 11 | Каскады и мульти-шаговые операции используют `ITransactionManager` (на in-memory — no-op обёртка, на БД — реальная транзакция) |

Чеклист для самопроверки:

* [ ] П. 1–9 выполнены (`main`).
* [ ] П. 10–11 выполнены (только для выбранной БД-ветки).

### 8.2. Ветка `feat/mongodb-documents` (отдельный DoD)

* [ ] Поднят MongoDB (Replica Set при необходимости транзакций).
* [ ] Реализована **хотя бы одна** осмысленная вложенная модель (например, проект с вложенными задачами/комментариями) и публичные HTTP-операции поверх неё **или** задокументированное отличие от контракта `main`.
* [ ] Есть примеры запросов: обновление вложенного массива, агрегация (`$lookup` / pipeline) — в коде или в `docs/`.
* [ ] Unit или integration-тесты на критичные document-операции (без требования полного набора E2E из `main`).

### 8.3. Расшифровка пунктов (подробнее)

**`ValidationPipe` и React-формы.** Если отправить `{ "title": "x", "hack": true }`, сервер ответит `400`, а не проигнорирует `hack` молча (`forbidNonWhitelisted`). Это защита контракта API.

**Сервис → контракт, адаптер → Drizzle/Mongoose.** `TasksService` вызывает `tasksRepository.countInProgressByAssignee(...)`. `TasksInMemoryRepository`, `TasksMongooseRepository` и `TasksDrizzleRepository` реализуют один интерфейс; сервис не знает, какой из них подставлен в DI.

**E2E и `agent`.** Обычный `request(app).get()` не хранит куки между вызовами. `request.agent(app)` ведёт себя как браузер: после `login` последующие запросы несут `accessToken`.

**`clear()` в тестах.** In-memory `Map` общий для процесса тестов; без очистки тест «создал проект» влияет на следующий. Аналог — сброс тестовой БД между кейсами.

---

## 9. Согласованность ТЗ (аудит)

Ниже — явные решения, чтобы реализация и тесты не расходились.

| Тема | Решение в ТЗ |
|------|----------------|
| Ветки | 4 долгоживущие: `main` + 3 `feat/*` (п. **1.1**) |
| Один контракт HTTP + E2E | `main`, `feat/mongodb-relational`, `feat/postgres` |
| Mongo «как документы» | `feat/mongodb-documents`, свой DoD (п. **8.2**) |
| Удаление пользователя | Каскад в транзакции (Модуль 1) |
| Удаление проекта / задачи | Каскад задач/комментариев (Модули 2–3) |
| Статус задачи | Только `PATCH /tasks/:id/status` (кроме create с `TODO` / `IN_PROGRESS`) |
| Сидинг | Только для ручной отладки; E2E не зависят (п. **5.0.4**) |
| Сервисы → контракты | `main`, `feat/mongodb-relational`, `feat/postgres`; на `main` только In-Memory-адаптеры |
| Mongoose / Drizzle | Только в адаптерах; не применяется к `feat/mongodb-documents` (врезка в п. **3**) |

**Рекомендуемый порядок тренинга:** `main` → `feat/mongodb-relational` или `feat/postgres` → (по желанию) `feat/mongodb-documents` → Этап 2 на БД-ветке с тем же контрактом, что и `main`.
