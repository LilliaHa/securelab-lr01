# Карта архітектури

Карта архітектури системи SecureLab (варіант 2-A), доповнена за результатами трасування маршрутів та реалізації точки розширення `GET /api/incidents/severity-summary` під час ЛР 1.

## Компоненти

| Компонент | Розташування | Відповідальність |
|---|---|---|
| Browser client | `src/SecureLab.Api/Client/` (`index.html`, `styles.css`, `app.js`) | Надсилає HTTP-запити через `fetch`, відображає стани завантаження/помилок і безпечно вставляє дані у DOM через `textContent` |
| Presentation | `src/SecureLab.Api/Presentation/` (`Endpoints/`, `Contracts/`) | Описує Minimal API endpoints (`IncidentEndpoints.cs`), валідує зовнішні параметри маршруту й query-рядка, формує HTTP-відповіді через вузькі DTO (`IncidentResponses.cs`) |
| Application | `src/SecureLab.Api/Application/` (`Incidents/IncidentQueries.cs`) | Виконує сценарії читання списку, деталей та агрегації підсумку інцидентів без відстеження змін (`AsNoTracking()`) |
| Data | `src/SecureLab.Api/Data/` (`SecureLabDbContext.cs`, `Entities/`, `Seeding/`) | Відображає C#-сутності (`Incident`, `IncidentComment`, `StudyUser`) на таблиці PostgreSQL через EF Core/Npgsql та ініціалізує навчальні дані |
| PostgreSQL | `infra/compose.yaml`, `infra/.env.example` | Зберігає навчальні дані у локальному контейнері (`127.0.0.1:54329`) |

## Наскрізний маршрут розширення (`GET /api/incidents/severity-summary`)

- **Ланцюжок обробки:** `click на #summary-button у Client/index.html` → `loadSeveritySummary() у Client/app.js` → `GET /api/incidents/severity-summary(?status=...)` → `Presentation/Endpoints/IncidentEndpoints.cs` (`GetSeveritySummaryAsync`: валідація `status`) → `Application/Incidents/IncidentQueries.cs` (`GetSeveritySummaryAsync`: `AsNoTracking`, `Where`, `GroupBy`) → `Data/SecureLabDbContext.cs` (`DbSet<Incident> Incidents`) → `PostgreSQL` (таблиця `incidents`, колонки `severity`, `status`) → `IReadOnlyList<IncidentSeveritySummaryResponse>` у `Presentation/Contracts/IncidentResponses.cs` → `JSON` (`200 OK` або `400 application/problem+json`) → `document.createElement("li")` та `textContent` у `Client/app.js` (`#summary-list`).
- **Політика контракту:** повертається повний перелік усіх значень `IncidentSeverity` (`Low`, `Medium`, `High`, `Critical`) у сталому порядку оголошення enum; рівні, для яких немає інцидентів, отримують `count: 0`.
- **Ключові файли маршруту:** `Client/index.html`, `Client/app.js`, `Presentation/Endpoints/IncidentEndpoints.cs`, `Application/Incidents/IncidentQueries.cs`, `Presentation/Contracts/IncidentResponses.cs`, `Data/SecureLabDbContext.cs`.

## Межі довіри

| Межа | Чому даним ще не можна довіряти | Де перевіряємо або обмежуємо |
|---|---|---|
| Користувач → Browser client | Користувач контролює вибір фільтра та може змінити DOM або параметри запиту в DevTools | Кодування параметра через `encodeURIComponent(status)` у `Client/app.js` перед підстановкою в URL |
| Browser client → API | HTTP-метод, URL, path- і query-параметри можна надіслати напряму (через `curl`, Scalar чи скрипт) в обхід форми UI | Маршрутне обмеження `/{id:guid}` (відсікає не-UUID), перевірка `status` через `Enum.TryParse` + `Enum.IsDefined` (повертає `400 Validation Problem Details` для невідомих значень), обробка `null` (`404 Problem Details`) у `IncidentEndpoints.cs` |
| API → PostgreSQL | Вхідні параметри фільтрації формуються з недовіреного зовнішнього запиту | Параметризовані LINQ-запити EF Core (`Where`, `GroupBy`, `AsNoTracking()`) у `IncidentQueries.cs`, що унеможливлює SQL-ін'єкції |
| PostgreSQL → API → DOM | У БД може зберігатися раніше введений недовірений текст (наприклад, `<script>` в описі інциденту) або внутрішні атрибути | Явна проєкція у вузькі DTO (`IncidentDetailsResponse`, `IncidentSeveritySummaryResponse` без `OwnerUserId`, `Email` та коментарів із `IsInternal = true`) на сервері; виведення у клієнті виключно через `textContent` / `createTextNode` без `innerHTML` у `Client/app.js` |

## Конфігураційні входи

- `global.json` — фіксує версію .NET SDK (`10.0.100`, `rollForward: latestFeature`);
- `src/SecureLab.Api/appsettings*.json` — режим міграцій, рівень журналювання та локальний connection string для `Development`;
- `infra/compose.yaml` та `infra/.env.example` — версія образу PostgreSQL, локальний порт (`127.0.0.1:54329`) і відкриті навчальні облікові дані;
- змінна середовища `ConnectionStrings__SecureLab` — безпечний спосіб перевизначити connection string поза репозиторієм (локальний файл `infra/.env` ігнорується через `.gitignore`).