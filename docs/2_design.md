# Розділ 2. Проєктування та обґрунтування архітектурних рішень

Проєктування архітектури системи «Шипшина» (Rosehip) за методологією Docs-as-Code. Усі діаграми
виконано як Diagrams-as-Code (Mermaid.js) і рендеряться безпосередньо в інтерфейсі GitHub. Документ
побудовано з наскрізним трасуванням вимог ([`srs.md`](srs.md)) в архітектуру та рішення
([`adr/`](adr/)). Контракти API зафіксовано у [`api/openapi.yaml`](api/openapi.yaml).

## 2.1 Обґрунтування архітектурного стилю та патернів

**Макро-стиль.** Систему реалізовано як набір **мікросервісів на Java / Spring Boot** за єдиним
**API Gateway** (Spring Cloud Gateway) із **Database per Service**. Поділ на сервіси відповідає
межам предметних областей (bounded contexts): `drone-service` (каталог бортів і стік),
`threat-service` (загрози РЕБ/ППО на PostGIS), `operation-service` (операції, леги, планування та
підтвердження маршрутів), `operation-tracking-service` (трекінг наживо), `operation-simulation-service`
(симуляція польотів) та `weather-service` (прогноз через Open-Meteo). Такий поділ дозволяє
масштабувати обчислювально навантажений планувальник і трекінг незалежно від решти
([SRS-NFR-PERF-03](srs.md#srs-nfr-perf-03), [SRS-NFR-REL-01](srs.md#srs-nfr-rel-01)).

**Взаємодія.** Синхронні запити «запит–відповідь» (планування, CRUD) ідуть через REST поверх HTTP;
довготривалі міжсервісні потоки — підтверджена операція та події дронів — розв'язано асинхронно
через брокер **ActiveMQ**, що усуває часову зв'язність між `operation-service`,
`operation-tracking-service` та `operation-simulation-service`. Автентифікація делегована зовнішньому
**Keycloak** (realm `rosehip`), доступ розмежовує Gateway.

**Мікро-патерни (рівень коду).** У сервісах застосовано:

- **API Gateway** — єдина точка входу, перевірка JWT і розмежування доступу за ролями та шляхами;
- **Repository** — ізоляція доступу до даних (`OperationRepository`, `RouteRepository`), доменне
  ядро не залежить від JDBC;
- **Dependency Injection / Dependency Inversion** — зовнішні сервіси підключено через інтерфейси
  (`DroneClient`, `ThreatClient`, `WeatherClient`);
- **Strategy** — набір λ-політик планувальника (безпечний / баланс / швидкий) дає альтернативні
  маршрути тим самим алгоритмом без розгалужень у ядрі;
- **Observer / Publish–Subscribe** — `OperationEventPublisher` публікує `operation.confirmed` у
  ActiveMQ, розв'язуючи підтвердження від трекінгу та симуляції;
- **Circuit Breaker + Retry/Timeout** — міжсервісні виклики захищено від каскадних збоїв; за
  недоступності залежного сервісу повертається `502` замість блокування потоку
  ([SRS-NFR-REL-02](srs.md#srs-nfr-rel-02)).

## 2.2 Контекстне та контейнерне моделювання системи (C4 Model: Levels 1–2)

### C4 Level 1 — System Context Diagram

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'IBM Plex Sans, Segoe UI, sans-serif','fontSize':'15px','primaryColor':'#FBF8F2','primaryTextColor':'#221C18','primaryBorderColor':'#9E2B37','lineColor':'#8C8276'}}}%%
flowchart LR
    subgraph users[" "]
        direction TB
        VW(["👤 Viewer"])
        SP(["👤 Supplier"])
        OPr(["👤 Operator"])
        AD(["👤 Administrator"])
        VW ~~~ SP ~~~ OPr ~~~ AD
    end
    SYS["<b>Шипшина (Rosehip)</b><br/>планування, підтвердження,<br/>трекінг і симуляція<br/>операцій доставки БПЛА"]
    subgraph ext["Зовнішні системи"]
        direction TB
        KC["Keycloak<br/><i>realm rosehip</i>"]
        OM["Open-Meteo<br/><i>прогноз погоди</i>"]
        MT["Map tiles<br/><i>схема / супутник</i>"]
        KC ~~~ OM ~~~ MT
    end
    VW -- "HTTPS/REST · WS" --> SYS
    SP -- "HTTPS/REST" --> SYS
    OPr -- "HTTPS/REST · WS" --> SYS
    AD -- "HTTPS/REST" --> SYS
    SYS -- "OIDC / JWT" --> KC
    SYS -- "HTTPS/REST" --> OM
    SYS -. "тайли" .-> MT
    classDef person fill:#F0D9D6,stroke:#9E2B37,stroke-width:1.5px,color:#221C18
    classDef sys fill:#9E2B37,stroke:#7a1f28,stroke-width:2px,color:#FBF8F2,font-weight:bold
    classDef extn fill:#EFE9DF,stroke:#8C8276,stroke-width:1px,color:#221C18
    class VW,SP,OPr,AD person
    class SYS sys
    class KC,OM,MT extn
    style users fill:transparent,stroke:transparent
    style ext fill:#F3EFE8,stroke:#DDD4C7,stroke-dasharray:4 3
```

Система «Шипшина» взаємодіє з чотирма ролями користувачів (Viewer, Supplier, Operator, Administrator)
через HTTPS/REST та WebSocket, делегує автентифікацію **Keycloak** (OIDC, realm `rosehip`), отримує
прогноз погоди з **Open-Meteo** і завантажує картографічні тайли. Реальні борти в поточній версії не
є зовнішнім актором: їхній політ відтворює внутрішній сервіс симуляції.

### C4 Level 2 — Container Diagram

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'IBM Plex Sans, Segoe UI, sans-serif','fontSize':'14px','primaryColor':'#FBF8F2','primaryTextColor':'#221C18','primaryBorderColor':'#9E2B37','lineColor':'#8C8276'}}}%%
flowchart TB
    OP(["👤 Operator"]):::person
    OM["Open-Meteo"]:::extn

    subgraph edge["① Клієнт та Edge"]
        direction LR
        UI["shypshyna-ui<br/><i>React / TypeScript</i>"]:::app
        GW["gateway<br/><i>Spring Cloud Gateway · /ws</i>"]:::app
        KC["Keycloak<br/><i>realm rosehip · OIDC</i>"]:::app
    end

    subgraph services["② Мікросервіси · Java / Spring Boot"]
        direction LR
        DRN["drone-service"]:::svc
        THR["threat-service"]:::svc
        OPS["operation-service"]:::coreMain
        TRK["operation-<br/>tracking-service"]:::svc
        SIM["operation-<br/>simulation-service"]:::svc
        WEA["weather-service"]:::svc
    end

    BUS{{"ActiveMQ · брокер подій"}}:::bus

    subgraph data["③ Сховища · PostgreSQL (+ PostGIS), схема на сервіс"]
        direction LR
        PG[("drone / threat /<br/>operation")]:::db
        PG2[("tracking /<br/>simulation")]:::db
        PGW[("weather<br/>snapshots")]:::db
    end

    OP -- "HTTPS" --> UI
    UI -- "REST/HTTPS · WSS" --> GW
    GW -. "OIDC / JWKS" .-> KC
    GW -- "REST/HTTP" --> DRN & THR & OPS & SIM & WEA
    GW -- "REST · STOMP/WSS" --> TRK
    OPS -- "REST · планування" --> DRN & THR & WEA
    OPS & SIM & TRK <== "операції / події дронів" ==> BUS
    DRN & THR & OPS -- "JDBC" --> PG
    TRK & SIM -- "JDBC" --> PG2
    WEA -- "JDBC" --> PGW
    WEA -. "HTTPS/REST" .-> OM

    classDef person fill:#F0D9D6,stroke:#9E2B37,stroke-width:1.5px,color:#221C18
    classDef app fill:#E7EEF0,stroke:#2F5D63,stroke-width:1.5px,color:#13302f
    classDef svc fill:#FBF8F2,stroke:#9E2B37,stroke-width:1.5px,color:#221C18
    classDef coreMain fill:#9E2B37,stroke:#7a1f28,stroke-width:2px,color:#FBF8F2,font-weight:bold
    classDef db fill:#EAF3EC,stroke:#2E7D5B,stroke-width:1.5px,color:#13342a
    classDef bus fill:#F6E8CC,stroke:#C08A2E,stroke-width:2px,color:#4a3410,font-weight:bold
    classDef extn fill:#EFE9DF,stroke:#8C8276,stroke-width:1px,color:#221C18
    style edge fill:#F3EFE8,stroke:#DDD4C7
    style services fill:#FAF6EF,stroke:#DDD4C7
    style data fill:#F3EFE8,stroke:#DDD4C7
```

**Контейнери та протоколи.** Веб-застосунок `shypshyna-ui` (React/TS) працює з Gateway через
REST/HTTPS і WebSocket (STOMP). Gateway (Spring Cloud Gateway) маршрутизує запити, валідує JWT за
JWKS Keycloak і розмежовує доступ. Шість мікросервісів (Java/Spring Boot) взаємодіють синхронно
(REST) під час планування та асинхронно (ActiveMQ) для підтверджених операцій і подій дронів.
Сховище — **PostgreSQL** зі **схемою на сервіс**; у `threat-service` та `operation-service`
застосовано розширення **PostGIS** (`geography`, GiST, `ST_DWithin`). `weather-service` звертається
до Open-Meteo та кешує знімки прогнозу.

**Трасування SRS → контейнери:** [SRS-FUN-01](srs.md#srs-fun-01) → drone-service;
[SRS-FUN-02](srs.md#srs-fun-02)/[SRS-FUN-03](srs.md#srs-fun-03) → threat-service;
[SRS-FUN-04](srs.md#srs-fun-04)/[SRS-FUN-05](srs.md#srs-fun-05)/[SRS-FUN-06](srs.md#srs-fun-06) →
operation-service; [SRS-FUN-07](srs.md#srs-fun-07) → operation-tracking-service;
[SRS-FUN-08](srs.md#srs-fun-08) → operation-simulation-service;
[SRS-FUN-09](srs.md#srs-fun-09) → weather-service;
[SRS-FUN-10](srs.md#srs-fun-10) → gateway + Keycloak.

## 2.3 Компонентне моделювання критичного сервісу (C4 Model: Level 3)

Критичним для декомпозиції обрано **operation-service** — він несе основне навантаження (планування
ризик-зважених маршрутів, скоринг бортів, транзакційне підтвердження зі зняттям стоку) і реалізує
[SRS-FUN-05](srs.md#srs-fun-05)/[SRS-FUN-06](srs.md#srs-fun-06).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'IBM Plex Sans, Segoe UI, sans-serif','fontSize':'14px','primaryColor':'#FBF8F2','primaryTextColor':'#221C18','primaryBorderColor':'#9E2B37','lineColor':'#8C8276'}}}%%
flowchart TB
    subgraph edge["Зовнішні · вхід"]
        direction LR
        GW["gateway<br/><i>REST (JWT вже перевірено)</i>"]:::extn
    end

    subgraph inb["① Inbound · REST-контролери"]
        direction LR
        OC["OperationController"]:::in
        LC["LegController"]:::in
        RC["RouteController"]:::in
        VAL["RequestValidator<br/><i>DTO</i>"]:::xcut
    end

    subgraph core["② Core · бізнес-логіка"]
        direction LR
        OSVC["OperationService<br/><i>оркестратор</i>"]:::coreMain
        PLAN["PlanningService"]:::core
        SCORE["RouteScoringService<br/><i>pDelivery · ETA · feasible</i>"]:::core
        CONF["ConfirmService<br/><i>атомарне зняття стоку</i>"]:::core
        GRAPH["RiskGraphBuilder + AStar<br/><i>−ln(p) · haversine</i>"]:::core
    end

    subgraph outb["③ Outbound · клієнти та адаптери"]
        direction LR
        DC["DroneClient"]:::out
        TC["ThreatClient<br/><i>in-corridor</i>"]:::out
        WC["WeatherClient"]:::out
        OREPO["OperationRepository"]:::out
        PUB["OperationEventPublisher"]:::out
    end

    subgraph data["Сервіси, сховище та шина · вихід"]
        direction LR
        DS["drone-service"]:::extn
        TS["threat-service"]:::extn
        WS["weather-service"]:::extn
        PG[("PostgreSQL + PostGIS")]:::db
        MQ["ActiveMQ<br/><i>operation.confirmed</i>"]:::extn
    end

    GW --> OC & LC & RC --> VAL --> OSVC
    OSVC --> PLAN & CONF
    PLAN --> SCORE & GRAPH
    SCORE --> DC & TC & WC
    CONF --> DC
    OSVC --> OREPO & PUB
    DC --> DS
    TC --> TS
    WC --> WS
    OREPO --> PG
    PUB -. "operation.confirmed" .-> MQ

    classDef in fill:#E7EEF0,stroke:#2F5D63,stroke-width:1.5px,color:#13302f
    classDef xcut fill:#F0D9D6,stroke:#9E2B37,stroke-width:1.2px,color:#221C18
    classDef coreMain fill:#9E2B37,stroke:#7a1f28,stroke-width:2px,color:#FBF8F2,font-weight:bold
    classDef core fill:#FBF8F2,stroke:#9E2B37,stroke-width:1.3px,color:#221C18
    classDef out fill:#F6E8CC,stroke:#C08A2E,stroke-width:1.3px,color:#4a3410
    classDef db fill:#EAF3EC,stroke:#2E7D5B,stroke-width:1.5px,color:#13342a
    classDef extn fill:#EFE9DF,stroke:#8C8276,stroke-width:1px,color:#221C18
    style edge fill:#F3EFE8,stroke:#DDD4C7
    style inb fill:#F3EFE8,stroke:#DDD4C7
    style core fill:#FAF6EF,stroke:#DDD4C7
    style outb fill:#F3EFE8,stroke:#DDD4C7
    style data fill:#F3EFE8,stroke:#DDD4C7
```

**Шари Clean Architecture.** Inbound: `OperationController`, `LegController`, `RouteController`
приймають REST (JWT уже перевірено на Gateway) і проходять `RequestValidator` (DTO). Core:
`OperationService` (оркестратор), `PlanningService` (будує граф і запускає A*), `RouteScoringService`
(pDelivery, ETA, feasibility), `ConfirmService` (атомарне зняття стоку). Outbound: клієнти
`DroneClient`/`ThreatClient`/`WeatherClient`, `OperationRepository` (PostgreSQL+PostGIS) та
`OperationEventPublisher` (ActiveMQ). Контролери не звертаються напряму до репозиторіїв — лише через
Service, що ізолює доменне ядро від інфраструктури.

## 2.4 Контур безпеки програмного рішення (Application Security)

Контур AppSec реалізує оборону за принципом defense-in-depth і задовольняє
[SRS-NFR-SEC-01..03](srs.md#srs-nfr-sec-01).

- **Автентифікація.** OAuth 2.0 / OIDC через **Keycloak** (realm `rosehip`, client `rosehip-ui`).
  Клієнт отримує `access_token` і `refresh_token` (Resource Owner Password / refresh grant); токен
  оновлюється до закінчення TTL. Зберігання й хешування паролів делеговано Keycloak (PBKDF2/Argon2,
  конфігуровано на рівні realm) — жодних самописних схем.
- **Валідація токена.** Gateway перевіряє підпис JWT за JWKS Keycloak; відсутній або недійсний токен
  → `401`. Для WebSocket токен передається параметром `?access_token=` на `/ws`.
- **Авторизація (RBAC на Gateway).** Чотири ролі з розмежуванням за методом і шляхом:
  `GET /api/**` та `/ws` — усі ролі; запис у `/drones/**` — `SUPPLIER`/`ADMIN`; у `/operations/**`
  та `/simulations/**` — `OPERATOR`/`ADMIN`; у `/threat-types/**`, `/threat-emplacements/**` —
  `ADMIN`; решта — `ADMIN`. Невідповідність ролі → `403`.
- **Валідація вхідних даних.** DTO-валідація на межі сервісу: whitelist полів (захист від Mass
  Assignment), перевірка діапазонів і переліків за контрактом (напр. числові `> 0`, `tempMinC <
  tempMaxC`, `jammingResistance ∈ {LOW, MEDIUM, HIGH}`); невалідний запит → `400`.
- **Цілісність станів.** Підтвердження операції атомарне з optimistic locking (`version`);
  конкурентне підтвердження або нестача стоку → `409` без часткового зняття (див. 2.8, алгоритм 2).
- **Захист периметра.** Rate limiting і CORS allow-list на Gateway; обмеження обсягу запитів
  (пагінація `size` 1..200; прогноз погоди ≤ 400 точок і ≤ 72 год) проти Resource Consumption.
- **Модель помилок.** Більшість сервісів — стандартний Spring error JSON (`timestamp`, `status`,
  `error`, `path`); `weather-service` — RFC 9457 Problem Details. Клієнт покладається на HTTP-код.
- **Покриття OWASP API Security Top-10 (2023):** BOLA/BFLA → RBAC за шляхом і методом на Gateway;
  Broken Authentication → Keycloak OIDC + підписані JWT; Unrestricted Resource Consumption →
  пагінація та ліміти; Mass Assignment → whitelist DTO; Security Misconfiguration → quality gate у
  CI ([SRS-NFR-SEC-03](srs.md#srs-nfr-sec-03)).

## 2.5 Специфікація міжсервісних контрактів та топологія API-маршрутів

Повну специфікацію інтерфейсів оформлено за підходом API-First у [`api/openapi.yaml`](api/openapi.yaml)
(OpenAPI 3.0): схеми запитів/відповідей, авторизація `bearerAuth` (Keycloak JWT) та модель помилок
(`400/401/403/404/409/422/502`). Базовий префікс усіх шляхів — `/api/v1`; формат — JSON/UTF-8; час —
ISO-8601 UTC; координати — WGS-84.

### Карта інтерфейсних маршрутів системи (API topology)

| ID | Метод | Шлях (URI) | Payload / параметри | Сервіс-обробник | Роль |
|---|---|---|---|---|---|
| API-01 | GET | `/api/v1/drones` | query: `requiredRange`, `expectedWindKmh`, `expectedTempMinC/MaxC` | drone-service | any |
| API-02 | POST | `/api/v1/drones` | `CreateDroneRequest` | drone-service | SUPPLIER |
| API-03 | POST | `/api/v1/drones/{droneId}/stock` | `{refIds[]}` | drone-service | SUPPLIER |
| API-04 | POST | `/api/v1/threat-emplacements` | `PlaceThreatRequest` | threat-service | ADMIN |
| API-05 | GET | `/api/v1/threats/in-corridor` | query: `fromLat,fromLon,toLat,toLon` | threat-service | any |
| API-06 | POST | `/api/v1/operations` | `CreateOperationRequest` (legs?) | operation-service | OPERATOR |
| API-07 | POST | `/api/v1/operations/{id}/legs/{legId}/routes-plan` | `PlanRoutesRequest` | operation-service | OPERATOR |
| API-08 | POST | `/api/v1/operations/{id}/legs/{legId}/routes/{routeId}/choose` | `{droneIds[]}` | operation-service | OPERATOR |
| API-09 | POST | `/api/v1/operations/{id}/confirm` | — | operation-service | OPERATOR |
| API-10 | GET | `/api/v1/tracking/operations/{opRefId}` | path `op-{id}` | tracking-service | any |
| API-11 | WS | `/ws` + sub `/topic/drones/{refId}` | `?access_token=` | gateway → tracking | any |
| API-12 | GET | `/api/v1/weather/forecast` | query: `minLat..maxLon,from,to` | weather-service | any |

### Потоки даних (Data Flows)

**DF-1. Планування маршруту (синхронний).** `shypshyna-ui` → Gateway (JWT, RBAC) →
`operation-service.routes-plan`. Сервіс звертається REST до `drone-service` (борти у стоку),
`threat-service` (`in-corridor`) та `weather-service` (прогноз на `departureAt`), будує 2–3
альтернативи й повертає їх із `pDelivery`, `etaMin`, `feasible` для кожного борта-кандидата.

**DF-2. Підтвердження → трекінг → симуляція (асинхронний).** `operation-service.confirm` атомарно
знімає серійники зі стоку (`drone-service`), створює наряди й публікує `operation.confirmed` у
ActiveMQ. `operation-tracking-service` реєструє операцію як `AWAITING_LAUNCH`;
`operation-simulation-service` запускає симуляцію, а її події (позиція, втрата сигналу,
переривання) надходять назад через брокер і транслюються оператору по WebSocket (STOMP).

**Мережеві обмеження:** пагінація обов'язкова для списків (`size` ≤ 200); прогноз — ≤ 400 точок і
≤ 72 год; усі маршрути запису (POST/PUT/PATCH/DELETE) вимагають Bearer-токен з відповідною роллю.

## 2.6 Моделювання користувацького досвіду (Use Cases)

Система підтримує **21 прецедент** (UC-01..UC-21) для чотирьох ролей; колір блоку = первинний актор.
Усе, що доступне Viewer (читання, трекінг, перегляд), доступне й іншим ролям; Administrator має права
на всі прецеденти.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'IBM Plex Sans, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#FBF8F2','primaryTextColor':'#221C18','primaryBorderColor':'#9E2B37','lineColor':'#8C8276'}}}%%
flowchart LR
    VW(["👤 Viewer"]):::actor
    SP(["👤 Supplier"]):::actor
    OP(["👤 Operator"]):::actor
    AD(["👤 Administrator"]):::actor
    KC["⚙ Keycloak"]:::sactor
    WE["⚙ Open-Meteo"]:::sactor
    SM["⚙ Flight simulator"]:::sactor

    subgraph SYS["Межі системи «Шипшина» · 21 use case (колір = первинний актор)"]
        UC01(["UC-01 Вхід / вихід"]):::uca
        UC02(["UC-02 Каталог бортів"]):::ucv
        UC07(["UC-07 Загрози на мапі"]):::ucv
        UC14(["UC-14 Огляд операцій"]):::ucv
        UC15(["UC-15 Трекінг наживо"]):::ucv
        UC19(["UC-19 Перегляд симуляції"]):::ucv
        UC20(["UC-20 Прогноз погоди"]):::ucv
        UC21(["UC-21 Тема / шар мапи"]):::ucv
        UC03(["UC-03 Реєстрація типу борта"]):::ucs
        UC04(["UC-04 Керування стоком"]):::ucs
        UC05(["UC-05 Типи загроз"]):::ucad
        UC06(["UC-06 Мапа загроз"]):::ucad
        UC08(["UC-08 Створити операцію"]):::uco
        UC09(["UC-09 Час вильоту"]):::uco
        UC10(["UC-10 Спланувати маршрути"]):::uco
        UC11(["UC-11 Ручний маршрут"]):::uco
        UC12(["UC-12 Вибір маршрутів і бортів"]):::uco
        UC13(["UC-13 Підтвердити операцію"]):::uco
        UC16(["UC-16 Симулювати операцію"]):::uco
        UC17(["UC-17 Демо (fake) операція"]):::uco
        UC18(["UC-18 Швидкість симуляції"]):::uco
    end

    VW --- UC01 & UC02 & UC07 & UC14 & UC15 & UC19 & UC20 & UC21
    SP --- UC03 & UC04
    AD --- UC05 & UC06
    OP --- UC08 & UC09 & UC10 & UC11 & UC12 & UC13 & UC16 & UC17 & UC18
    UC01 -. "«include»" .-> KC
    UC10 -. "«include»" .-> UC20
    UC20 --- WE
    UC16 & UC17 -. "«include»" .-> SM

    classDef actor fill:#F0D9D6,stroke:#9E2B37,stroke-width:1.5px,color:#221C18,font-weight:bold
    classDef sactor fill:#EFE9DF,stroke:#8C8276,stroke-width:1px,color:#221C18
    classDef ucv fill:#EAF3EC,stroke:#2E7D5B,stroke-width:1.2px,color:#13342a
    classDef ucs fill:#E7EEF0,stroke:#2F5D63,stroke-width:1.2px,color:#13302f
    classDef uco fill:#FBF8F2,stroke:#9E2B37,stroke-width:1.2px,color:#221C18
    classDef ucad fill:#F6E8CC,stroke:#C08A2E,stroke-width:1.2px,color:#4a3410
    classDef uca fill:#F0D9D6,stroke:#9E2B37,stroke-width:1.2px,color:#221C18
    style SYS fill:#F3EFE8,stroke:#9E2B37,stroke-width:1.5px,stroke-dasharray:6 4
```

### Специфікації ключових прецедентів

**UC-10 — Спланувати маршрути для лега.** Primary: Operator. Secondary: weather-service (через UC-20),
drone-service, threat-service. *Precondition:* операція у стані `DRAFT`, у лега задано origin і
destination.

| Крок | Дія актора | Реакція системи |
|---|---|---|
| 1 | Обирає лег і «Спланувати маршрути» | Збирає активні загрози в коридорі, борти у стоку за дальністю, прогноз на `departureAt` |
| 2 | Очікує | Будує сітку й risk-поле, запускає A* з λ-політиками; для кожного борта рахує `pDelivery`, `etaMin`, `feasible`, `limitation` |
| 3 | Переглядає 2–3 маршрути | Відмальовує траси на мапі; позначає, чи застосовано погоду та для якого вильоту |

*Alternative (AF-10A):* прогноз недоступний → маршрути будуються без погоди з позначкою «без погоди».
*Exception (EF-10A):* жоден борт у стоку не покриває дистанцію → `422`, маршрути не додаються;
timeout `threat-service`/`drone-service` → circuit breaker, `502`.

**UC-13 — Підтвердити операцію.** Primary: Operator. Secondary: drone-service, ActiveMQ, tracking.
*Precondition:* у операції є обрані маршрути та борти; стан `DRAFT`.

| Крок | Дія актора | Реакція системи |
|---|---|---|
| 1 | Переглядає зведення й «Підтвердити» | Рахує потрібні одиниці за типами з обраних `route_drones` |
| 2 | Підтверджує | Атомарно знімає серійники зі стоку, створює наряди, `status := CONFIRMED` (optimistic lock), публікує `operation.confirmed` |

*Exception (EF-13A):* нічого не обрано / уже підтверджено / нестача стоку → `409`, нічого не знято;
конкурентне підтвердження — одне успішне, інше `409`; `drone-service` недоступний → `502`, rollback.

**UC-06 — Вести мапу загроз.** Primary: Administrator. *Precondition:* роль `ADMIN`.

| Крок | Дія актора | Реакція системи |
|---|---|---|
| 1 | Клікає мапу / вводить координати, обирає тип, радіус, достовірність, статус | Валідує (lat/lon, `radius > 0`, `confidence ∈ 0..1`), зберігає `geography(Point,4326)` |
| 2 | Пізніше рухає / змінює / деактивує | **М'яке** видалення: `status := INACTIVE / DESTROYED`, запис лишається в історії |

*Rule:* у планування потрапляють лише `ACTIVE` загрози, зважені за `confidence`.

## 2.7 Проєктування та документування моделей даних (ERD)

Відповідно до Database per Service модель даних подано за **обмеженими контекстами**. Схема A —
транзакційне ядро (drone / threat / operation); схема B — рантайм-моделі (weather / tracking /
simulation). Міжсервісні посилання (напр. `route_drones.drone_type_id`, `assignments.drone_unit_ref`)
логічні, без фізичного FK між базами.

### Схема A — транзакційне ядро (drone · threat · operation)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'IBM Plex Sans, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#FBF8F2','primaryTextColor':'#221C18','primaryBorderColor':'#9E2B37','lineColor':'#8C8276'}}}%%
erDiagram
    MANUFACTURERS ||--o{ DRONE_TYPES : "виробляє"
    DRONE_TYPES }o--o{ GNSS : "підтримує"
    DRONE_TYPES }o--o{ COM_LINKS : "має"
    DRONE_TYPES }o--o{ NAV_FEATURES : "має"
    DRONE_TYPES ||--o{ DRONE_UNITS : "екземпляри (стік)"
    THREAT_TYPES ||--o{ THREAT_EMPLACEMENTS : "розміщується"
    OPERATIONS ||--o{ LEGS : "складається з"
    LEGS ||--o{ ROUTES : "альтернативні маршрути"
    ROUTES ||--o{ ROUTE_DRONES : "кандидати-борти"
    OPERATIONS ||--o{ ASSIGNMENTS : "наряди (після confirm)"
    ROUTES ||--o{ ASSIGNMENTS : "виконується"

    MANUFACTURERS {
        int id PK
        varchar name UK
    }
    GNSS {
        int id PK
        varchar name
    }
    COM_LINKS {
        int id PK
        varchar name
    }
    NAV_FEATURES {
        int id PK
        varchar name
    }
    DRONE_TYPES {
        int id PK
        varchar name
        int manufacturer_id FK
        int max_range_m
        int cruise_speed_kmh
        int endurance_min_m
        int service_ceiling_m
        int min_agl_m
        int turn_radius_m
        numeric payload_kg
        int max_wind_kmh
        numeric fuel_capacity_l
        int temp_min_c
        int temp_max_c
        varchar jamming_resistance "ENUM LOW|MEDIUM|HIGH"
    }
    DRONE_UNITS {
        bigint id PK
        varchar ref_id UK "серійний, напр. SPS-0005"
        int drone_type_id FK
        varchar status "ENUM IN_STOCK|ALLOCATED"
    }
    THREAT_TYPES {
        int id PK
        varchar name UK
        varchar category "ENUM EW|AIR_DEFENSE"
        int effective_radius_m
        numeric severity "0..1"
        timestamptz created_at
        timestamptz updated_at
    }
    THREAT_EMPLACEMENTS {
        bigint id PK
        int threat_type_id FK
        geography location "Point 4326 · GiST"
        int radius_override_m "nullable"
        varchar status "ENUM ACTIVE|INACTIVE|DESTROYED"
        numeric confidence "0..1"
        varchar source "ENUM MANUAL"
        timestamptz last_confirmed_at
    }
    OPERATIONS {
        bigint id PK
        varchar name
        varchar status "ENUM DRAFT|CONFIRMED"
        timestamptz planned_departure_at "nullable"
        timestamptz created_at
        int version "optimistic lock"
    }
    LEGS {
        bigint id PK
        bigint operation_id FK
        int seq
        geography origin "Point 4326"
        geography destination "Point 4326"
    }
    ROUTES {
        bigint id PK
        bigint leg_id FK
        varchar source "ENUM PLANNED|MANUAL"
        numeric lambda_risk
        numeric distance_m
        boolean chosen
        geography waypoints "LineString 4326"
        timestamptz departure_at
        boolean weather_applied
        uuid weather_snapshot_id "ref -> weather-service"
        timestamptz created_at
    }
    ROUTE_DRONES {
        bigint id PK
        bigint route_id FK
        int drone_type_id "ref -> drone-service"
        numeric eta_min
        numeric p_delivery "0..1"
        boolean feasible
        varchar limitation "ENUM RANGE|WIND|TEMPERATURE · null"
        boolean chosen
    }
    ASSIGNMENTS {
        bigint id PK
        bigint operation_id FK
        bigint leg_id FK
        bigint route_id FK
        varchar drone_unit_ref "серійний, ref -> drone-service"
    }
```

### Схема B — рантайм-моделі (weather · tracking · simulation)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'IBM Plex Sans, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#FBF8F2','primaryTextColor':'#221C18','primaryBorderColor':'#9E2B37','lineColor':'#8C8276'}}}%%
erDiagram
    WEATHER_SNAPSHOTS ||--o{ WEATHER_POINTS : "сітка 0.25°"
    WEATHER_POINTS ||--o{ WEATHER_HOURLY : "погодинно"
    TRACKED_OPERATIONS ||--o{ TRACKED_DRONES : "борти в польоті"
    SIMULATIONS ||--o{ SIM_DRONE_RUNS : "прогін борта"

    WEATHER_SNAPSHOTS {
        uuid id PK
        varchar source "open-meteo"
        varchar status "ENUM OK|UNAVAILABLE"
        timestamptz fetched_at
        timestamptz from_ts
        timestamptz to_ts
        numeric grid_step_deg
        boolean from_cache
        varchar reason "nullable"
    }
    WEATHER_POINTS {
        bigint id PK
        uuid snapshot_id FK
        numeric lat
        numeric lon
    }
    WEATHER_HOURLY {
        bigint id PK
        bigint point_id FK
        timestamptz time
        numeric wind_speed_kmh
        numeric wind_direction_deg
        numeric wind_gust_kmh
        numeric temperature_c
        numeric precipitation_mm
        numeric visibility_m
    }
    TRACKED_OPERATIONS {
        varchar operation_ref_id PK "op-{id}"
        varchar source "PLANNED|FAKE"
        varchar status "ENUM AWAITING_LAUNCH|IN_PROGRESS"
        timestamptz created_at
    }
    TRACKED_DRONES {
        bigint id PK
        varchar operation_ref_id FK
        varchar drone_ref_id "серійний"
        varchar status "ENUM AT_SOURCE|IN_FLIGHT|SIGNAL_LOST|INTERRUPTED"
        numeric last_lat
        numeric last_lon
        timestamptz recorded_at
    }
    SIMULATIONS {
        bigint operation_id PK
        varchar status "ENUM RUNNING|COMPLETED"
        numeric speed_factor "0.1..1000"
    }
    SIM_DRONE_RUNS {
        bigint id PK
        bigint operation_id FK
        varchar drone_ref_id
        varchar status "ENUM PENDING|IN_FLIGHT|SIGNAL_LOST|COMPLETED|INTERRUPTED"
        numeric progress_pct
        numeric distance_m
        numeric eta_min
        numeric p_delivery
        varchar outcome
    }
```

**Специфікація сутностей (витяг).**

- **DRONE_TYPES** — стабільний профіль моделі борта (льотні, енергетичні, середовищні поля,
  `jamming_resistance`). Довідники (`GNSS`, `COM_LINKS`, `NAV_FEATURES`) зв'язані M:N через таблиці-
  посередники. **DRONE_UNITS** — фізичні екземпляри зі серійним `ref_id` (унікальним по всьому флоту).
- **THREAT_EMPLACEMENTS** — розміщення загроз; `location` — `geography(Point,4326)` з **GiST-індексом**
  для запиту «загрози в коридорі» ([SRS-FUN-03](srs.md#srs-fun-03)) через `ST_DWithin`. `status`
  реалізує м'яке видалення; `confidence`/`last_confirmed_at` — свіжість.
- **OPERATIONS → LEGS → ROUTES → ROUTE_DRONES** — ієрархія планування. `operations.version` —
  optimistic locking для безпечного `confirm`. `routes.source` розрізняє `PLANNED`/`MANUAL`;
  `route_drones` зберігає скоринг (`p_delivery`, `eta_min`, `feasible`, `limitation`). **ASSIGNMENTS**
  фіксує прив'язку серійника до маршруту після підтвердження.
- **WEATHER_SNAPSHOTS** — «чорна скринька» прогнозу (status `OK|UNAVAILABLE`, `from_cache`), на яку
  посилаються маршрути. **TRACKED_*/SIM_*** — рантайм-стани бортів у трекінгу та симуляції.

### Специфікація полів (data dictionary)

Детальний опис кожної таблиці: поле, тип, ключ/обмеження та призначення.

#### `drone-service`

**`manufacturers` / `gnss` / `com_links` / `nav_features`** (довідники, однакова структура)

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | int | PK | Ідентифікатор запису |
| name | varchar(128) | NOT NULL, UK (`manufacturers`) | Назва (виробник / система GNSS / канал зв'язку / навігаційна функція) |

**`drone_types`** — профіль моделі борта

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | int | PK | Ідентифікатор типу |
| name | varchar(128) | NOT NULL | Назва моделі |
| manufacturer_id | int | FK → `manufacturers` | Виробник |
| max_range_m | int | CHECK > 0 | Максимальна дальність, м |
| cruise_speed_kmh | int | CHECK > 0 | Крейсерська швидкість, км/год |
| endurance_min_m | int | CHECK > 0 | Тривалість польоту, хв |
| service_ceiling_m | int | CHECK > 0 | Практична стеля, м |
| min_agl_m | int | CHECK > 0 | Мінімальна висота над рельєфом, м |
| turn_radius_m | int | CHECK > 0 | Радіус розвороту, м |
| payload_kg | numeric(6,2) | CHECK > 0 | Максимальний вантаж, кг |
| max_wind_kmh | int | CHECK > 0 | Гранична сила вітру, км/год |
| fuel_capacity_l | numeric(8,2) | CHECK ≥ 0 | Запас пального, л |
| temp_min_c | int | CHECK temp_min_c < temp_max_c | Нижня межа робочої температури, °C |
| temp_max_c | int | — | Верхня межа робочої температури, °C |
| jamming_resistance | varchar(8) | ENUM LOW / MEDIUM / HIGH | Стійкість до РЕБ |

**`drone_type_gnss` / `drone_type_com_links` / `drone_type_nav_features`** — таблиці-посередники M:N

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| drone_type_id | int | PK (композитний), FK → `drone_types` | Тип борта |
| gnss_id / com_link_id / nav_feature_id | int | PK (композитний), FK → відповідний довідник | Підтримувана можливість |

**`drone_units`** — фізичні екземпляри (стік)

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | bigint | PK | Ідентифікатор одиниці |
| ref_id | varchar(32) | UK, NOT NULL | Серійний номер, напр. `SPS-0005` (унікальний по всьому флоту) |
| drone_type_id | int | FK → `drone_types` | Тип борта |
| status | varchar(16) | ENUM IN_STOCK / ALLOCATED | Стан: у стоку / зайнятий операцією |

#### `threat-service` (PostgreSQL + PostGIS)

**`threat_types`** — каталог типів загроз

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | int | PK | Ідентифікатор типу |
| name | varchar(128) | UK, NOT NULL | Назва засобу |
| category | varchar(16) | ENUM EW / AIR_DEFENSE | Клас: РЕБ (глушіння) / ППО (кінетика) |
| effective_radius_m | int | CHECK > 0 | Дефолтний радіус зони дії, м |
| severity | numeric(3,2) | CHECK 0..1 | Базова серйозність впливу |
| created_at / updated_at | timestamptz | DEFAULT now() | Часові мітки |

**`threat_emplacements`** — розміщення загроз

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | bigint | PK | Ідентифікатор розміщення |
| threat_type_id | int | FK → `threat_types` | Тип засобу |
| location | geography(Point,4326) | NOT NULL, **GiST** | Координата центра зони (WGS-84) |
| radius_override_m | int | NULL; CHECK > 0 | Перевизначення радіуса (інакше береться з типу) |
| status | varchar(16) | ENUM ACTIVE / INACTIVE / DESTROYED | Стан; м'яке видалення |
| confidence | numeric(3,2) | CHECK 0..1 | Достовірність даних |
| source | varchar(16) | ENUM MANUAL | Джерело запису |
| last_confirmed_at | timestamptz | NULL | Остання дата підтвердження (свіжість) |

#### `operation-service` (PostgreSQL + PostGIS)

**`operations`** — операція доставки

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | bigint | PK | Ідентифікатор операції |
| name | varchar(255) | NOT NULL | Назва операції |
| status | varchar(16) | ENUM DRAFT / CONFIRMED | Стан життєвого циклу |
| planned_departure_at | timestamptz | NULL | Планований час вильоту (для прогнозу) |
| created_at | timestamptz | DEFAULT now() | Час створення |
| version | int | NOT NULL, DEFAULT 0 | Лічильник для optimistic locking |

**`legs`** — лег (відрізок) операції

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | bigint | PK | Ідентифікатор лега |
| operation_id | bigint | FK → `operations` | Батьківська операція |
| seq | int | NOT NULL | Порядковий номер лега |
| origin | geography(Point,4326) | NOT NULL | Точка старту |
| destination | geography(Point,4326) | NOT NULL | Точка призначення |

**`routes`** — альтернативний маршрут лега

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | bigint | PK | Ідентифікатор маршруту |
| leg_id | bigint | FK → `legs` | Лег, якому належить маршрут |
| source | varchar(16) | ENUM PLANNED / MANUAL | Походження маршруту |
| lambda_risk | numeric(10,2) | CHECK ≥ 0 | Вага ризику в функції вартості |
| distance_m | numeric(12,2) | CHECK ≥ 0 | Довжина траси, м |
| chosen | boolean | DEFAULT false | Чи обрано маршрут оператором |
| waypoints | geography(LineString,4326) | NOT NULL, **GiST** | Геометрія траси |
| departure_at | timestamptz | NULL | Час вильоту, для якого пораховано |
| weather_applied | boolean | DEFAULT false | Чи враховано прогноз |
| weather_snapshot_id | uuid | NULL (ref → weather-service) | Знімок прогнозу (крос-контекст) |
| created_at | timestamptz | DEFAULT now() | Час побудови |

**`route_drones`** — кандидат-борт для маршруту (скоринг)

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | bigint | PK | Ідентифікатор запису |
| route_id | bigint | FK → `routes` | Маршрут |
| drone_type_id | int | ref → drone-service | Тип борта-кандидата (крос-контекст) |
| eta_min | numeric(8,2) | CHECK ≥ 0 | Очікуваний час у дорозі, хв (з вітром) |
| p_delivery | numeric(4,3) | CHECK 0..1 | Ймовірність дольоту |
| feasible | boolean | NOT NULL | Чи здатен борт пройти маршрут |
| limitation | varchar(16) | ENUM RANGE / WIND / TEMPERATURE; NULL | Причина непридатності (якщо є) |
| chosen | boolean | DEFAULT false | Чи обрано борт |

**`assignments`** — наряд (після `confirm`)

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | bigint | PK | Ідентифікатор наряду |
| operation_id | bigint | FK → `operations` | Операція |
| leg_id | bigint | FK → `legs` | Лег |
| route_id | bigint | FK → `routes` | Обраний маршрут |
| drone_unit_ref | varchar(32) | ref → drone-service | Серійник, знятий зі стоку (крос-контекст) |

#### Рантайм-контексти (weather · tracking · simulation)

**`weather_snapshots`** — знімок прогнозу («чорна скринька»)

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | uuid | PK | Ідентифікатор знімка |
| source | varchar(32) | NOT NULL | Провайдер (`open-meteo`) |
| status | varchar(16) | ENUM OK / UNAVAILABLE | Стан прогнозу |
| fetched_at | timestamptz | NOT NULL | Час отримання від провайдера |
| from_ts | timestamptz | NOT NULL | Початок вікна прогнозу |
| to_ts | timestamptz | CHECK to_ts > from_ts; ≤ 72 год | Кінець вікна прогнозу |
| grid_step_deg | numeric(4,2) | CHECK > 0 | Крок сітки, градуси (0.25) |
| from_cache | boolean | NOT NULL | Чи взято з кешу |
| reason | varchar(255) | NULL | Причина `UNAVAILABLE` |

**`weather_points`** — вузол сітки прогнозу

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | bigint | PK | Ідентифікатор вузла |
| snapshot_id | uuid | FK → `weather_snapshots`, B-Tree | Знімок |
| lat | numeric(9,6) | CHECK -90..90 | Широта вузла |
| lon | numeric(9,6) | CHECK -180..180 | Довгота вузла |

**`weather_hourly`** — погодинні значення у вузлі

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | bigint | PK | Ідентифікатор запису |
| point_id | bigint | FK → `weather_points` | Вузол сітки |
| time | timestamptz | NOT NULL; UK (point_id, time) | Година прогнозу |
| wind_speed_kmh | numeric(6,2) | CHECK ≥ 0 | Швидкість вітру, км/год |
| wind_direction_deg | numeric(5,1) | CHECK 0..360 | Напрям, звідки дме вітер |
| wind_gust_kmh | numeric(6,2) | CHECK ≥ 0 | Пориви вітру, км/год |
| temperature_c | numeric(5,2) | — | Температура, °C |
| precipitation_mm | numeric(6,2) | CHECK ≥ 0 | Опади, мм |
| visibility_m | numeric(8,1) | CHECK ≥ 0 | Видимість, м |

**`tracked_operations`** — операція в трекінгу

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| operation_ref_id | varchar(16) | PK | Посилання `op-{id}` (ref → operation-service) |
| source | varchar(16) | ENUM PLANNED / FAKE | Реальна чи демо-операція |
| status | varchar(24) | ENUM AWAITING_LAUNCH / IN_PROGRESS | Стан трекінгу |
| created_at | timestamptz | DEFAULT now() | Час реєстрації |

**`tracked_drones`** — борт у трекінгу

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | bigint | PK | Ідентифікатор запису |
| operation_ref_id | varchar(16) | FK → `tracked_operations`, B-Tree | Операція |
| drone_ref_id | varchar(32) | NOT NULL | Серійник борта |
| status | varchar(16) | ENUM AT_SOURCE / IN_FLIGHT / SIGNAL_LOST / INTERRUPTED | Стан борта |
| last_lat | numeric(9,6) | NULL | Остання відома широта |
| last_lon | numeric(9,6) | NULL | Остання відома довгота |
| recorded_at | timestamptz | NOT NULL | Час останньої події (події з меншим часом ігноруються) |

**`simulations`** — симуляція операції

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| operation_id | bigint | PK (ref → operation-service) | Операція, що симулюється |
| status | varchar(16) | ENUM RUNNING / COMPLETED | Стан симуляції |
| speed_factor | numeric(6,2) | CHECK 0.1..1000; NULL = глобальна | Коефіцієнт швидкості |

**`sim_drone_runs`** — прогін борта в симуляції

| Поле | Тип | Ключ / обмеження | Опис |
|---|---|---|---|
| id | bigint | PK | Ідентифікатор прогону |
| operation_id | bigint | FK → `simulations` | Симуляція |
| drone_ref_id | varchar(32) | NOT NULL | Серійник борта |
| status | varchar(16) | ENUM PENDING / IN_FLIGHT / SIGNAL_LOST / COMPLETED / INTERRUPTED | Стан прогону |
| progress_pct | numeric(5,2) | CHECK 0..100 | Прогрес маршруту, % |
| distance_m | numeric(12,2) | CHECK ≥ 0 | Пройдена відстань, м |
| eta_min | numeric(8,2) | CHECK ≥ 0 | Залишок часу, хв |
| p_delivery | numeric(4,3) | CHECK 0..1 | Ймовірність дольоту |
| outcome | varchar(16) | NULL | Підсумок: доставлено / перервано |

**План індексації:** GiST на `geography`-полях (`threat_emplacements.location`, `routes.waypoints`);
B-Tree на FK та `status`; унікальний індекс на `drone_units.ref_id`; B-Tree на `weather_points
(snapshot_id)` і `tracked_drones(operation_ref_id)`.

## 2.8 Моделювання логіки критичних вузлів

### Алгоритм 1 — Risk-aware планування маршруту (operation-service)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'IBM Plex Mono, monospace','fontSize':'13px','primaryColor':'#FBF8F2','primaryTextColor':'#221C18','primaryBorderColor':'#2F5D63','lineColor':'#8C8276'}}}%%
flowchart TD
    S(["Початок: planRoutes(leg) · operation-service"]):::term
    I["Вхід: origin, destination, departureAt<br/>drones у стоку, активні загрози, прогноз"]:::io
    GET["drones := drone-service(дистанція, вітер, темп.)<br/>threats := threat-service.in-corridor(A, B)<br/>wx := weather-service(bbox, departureAt)"]:::proc
    GRID["побудувати сітку над bbox(A, B)<br/>risk-поле: p_survive(клітинка) від загроз"]:::proc
    POLN{"Є ще λ-політика<br/>(безпечний / баланс / швидкий) ?"}:::dec
    ASTAR["A* на сітці:<br/>w(e) := довжина(e) + λ_risk·(−ln p_e) + λ_wind·вітер(e)<br/>евристика h := haversine(v, t)"]:::proc
    SCORE["для кожного борта-кандидата:<br/>ETA := довжина / cruise (з вітром)<br/>pDelivery := exp(−Σ ризик)<br/>feasible, limitation := RANGE | WIND | TEMPERATURE"]:::proc
    DEDUP["відкинути дублікати траси<br/>додати маршрут + кандидатів"]:::proc
    EMPTY{"Жодного маршруту ?"}:::dec
    OK(["Вихід: 2–3 маршрути з pDelivery, ETA, feasible"]):::termok
    NO(["Вихід: 422 — немає борта/шляху"]):::termno

    S --> I --> GET --> GRID --> POLN
    POLN -- "ТАК" --> ASTAR --> SCORE --> DEDUP --> POLN
    POLN -- "НІ" --> EMPTY
    EMPTY -- "ТАК" --> NO
    EMPTY -- "НІ" --> OK

    classDef term fill:#9E2B37,stroke:#7a1f28,color:#FBF8F2,font-weight:bold
    classDef termok fill:#2E7D5B,stroke:#1f5a40,color:#FBF8F2,font-weight:bold
    classDef termno fill:#8C8276,stroke:#5f574d,color:#FBF8F2,font-weight:bold
    classDef io fill:#E7EEF0,stroke:#2F5D63,color:#13302f
    classDef proc fill:#FBF8F2,stroke:#9E2B37,color:#221C18
    classDef dec fill:#F6E8CC,stroke:#C08A2E,color:#4a3410
```

Прокладання маршруту — пошук найдешевшого шляху на **ризик-зваженому графі** (сітка над bbox A–B).
Ключ — функція вартості ребра: логарифмічне перетворення `−ln(p_e)` робить мультиплікативну
ймовірність виживання **адитивною**, тож класичний **A\*** із гаверсинус-евристикою безпосередньо
максимізує `pDelivery = exp(−Σ ризик)`. Різні **λ-політики** (безпечний / баланс / швидкий) дають
2–3 альтернативи тим самим алгоритмом; для кожного борта-кандидата рахуються ETA (з вітром) та
`feasible`/`limitation` (RANGE | WIND | TEMPERATURE). Присвоєння позначено `:=`, індекси — `g[v]`,
логічні умови — `AND`/`OR`.

### Алгоритм 2 — Атомарне підтвердження операції (зняття стоку)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'IBM Plex Mono, monospace','fontSize':'13px','primaryColor':'#FBF8F2','primaryTextColor':'#221C18','primaryBorderColor':'#2F5D63','lineColor':'#8C8276'}}}%%
flowchart TD
    S(["Початок: confirm(operationId) · operation-service"]):::term
    I["Вхід: операція op, обрані маршрути та борти"]:::io
    PRE{"op.status = DRAFT<br/>AND Є обрані борти ?"}:::dec
    C409(["409 — нема чого підтверджувати /<br/>вже підтверджено"]):::termno
    TX["ВІДКРИТИ транзакцію<br/>зчитати op.version (optimistic lock)"]:::proc
    NEED["need := Σ по типах бортів<br/>із обраних route_drones"]:::proc
    TAKE["drone-service: POST /drones/stock/units(need)<br/>атомарно зняти серійники зі стоку"]:::proc
    DOK{"Відповідь drone-service ?"}:::dec
    E502(["502 — drone-service недоступний<br/>ROLLBACK"]):::termno
    E409S(["409 — недостатньо стоку<br/>ROLLBACK"]):::termno
    ASSIGN["assignments := прив'язати серійники до маршрутів<br/>op.status := CONFIRMED;  op.version := version + 1"]:::proc
    VER{"op.version не змінилася<br/>(без конкурентного confirm) ?"}:::dec
    E409C(["409 — конкурентне підтвердження<br/>ROLLBACK"]):::termno
    COMMIT["COMMIT"]:::procG
    PUB["publish operation.confirmed -> ActiveMQ<br/>tracking: op -> AWAITING_LAUNCH"]:::proc
    OK(["Вихід: 200 — операцію CONFIRMED, наряди створено"]):::termok

    S --> I --> PRE
    PRE -- "НІ" --> C409
    PRE -- "ТАК" --> TX --> NEED --> TAKE --> DOK
    DOK -- "помилка" --> E502
    DOK -- "мало стоку" --> E409S
    DOK -- "OK" --> ASSIGN --> VER
    VER -- "НІ" --> E409C
    VER -- "ТАК" --> COMMIT --> PUB --> OK

    classDef term fill:#9E2B37,stroke:#7a1f28,color:#FBF8F2,font-weight:bold
    classDef termok fill:#2E7D5B,stroke:#1f5a40,color:#FBF8F2,font-weight:bold
    classDef termno fill:#8C8276,stroke:#5f574d,color:#FBF8F2,font-weight:bold
    classDef io fill:#E7EEF0,stroke:#2F5D63,color:#13302f
    classDef proc fill:#FBF8F2,stroke:#9E2B37,color:#221C18
    classDef procG fill:#EAF3EC,stroke:#2E7D5B,color:#13342a
    classDef dec fill:#F6E8CC,stroke:#C08A2E,color:#4a3410
```

Підтвердження — транзакційний критичний вузол цілісності. Операція переходить у `CONFIRMED` лише
якщо всі потрібні серійники атомарно зняті зі стоку `drone-service`; за нестачі стоку або
конкурентного підтвердження (контроль через optimistic lock `version`) виконується **ROLLBACK** і
повертається `409`, за недоступності `drone-service` — `502`. Успіх публікує `operation.confirmed`
у ActiveMQ, після чого трекінг реєструє операцію як `AWAITING_LAUNCH`.

## 2.9 Інтеграційний аудит та верифікація цілісності доменів

Проведено перехресний контроль узгодженості артефактів: моделі даних (2.7), API-контрактів (2.5) та
логіки алгоритмів (2.8).

**Перевірка «API ↔ Database».** Типи полів `openapi.yaml` звірено зі схемою БД: `pDelivery`
(`number`, 0..1) ↔ `numeric`; `status`/`category`/`limitation` (`enum`) ↔ ENUM; серійник `refId`
(`string`) ↔ `drone_units.ref_id`; координати (`lat`/`lon`) ↔ `geography(Point,4326)`; час
(`date-time`) ↔ `timestamptz`; `weatherSnapshotId` (`uuid`) ↔ `weather_snapshots.id`. Розбіжностей
немає.

**Перевірка «Logic ↔ API/Database».** Алгоритм 1 оперує активними загрозами та їх радіусами —
поля `threat_emplacements.location`/`effective_radius_m` наявні й доступні через `threat-service`
(`in-corridor`); результат (`p_delivery`, `eta_min`, `feasible`, `limitation`) відповідає `route_drones`.
Алгоритм 2 змінює `operations.status`/`version` і `drone_units.status`, що узгоджено з контрактом
`confirm` (коди `409`/`502`).

**Перевірка «Контекст ↔ Контейнери».** Кожен зовнішній актор контексту (2.2) має контейнер-обробник:
Keycloak ↔ Gateway; Open-Meteo ↔ weather-service; ролі ↔ RBAC на Gateway. Асинхронні потоки
(2.5, DF-2) узгоджені з ActiveMQ у діаграмі контейнерів.

**Production Readiness Report.** Критичних блокерів інтеграції не виявлено; типи даних консистентні
між шарами; усі функціональні вимоги SRS мають архітектурний елемент-обробник; контури безпеки й
спостережуваності визначені. Статус готовності архітектурного ядра — **Approved for implementation**.

## Висновки до розділу 2

У розділі виконано наскрізне проєктування архітектури системи «Шипшина» за методологією Docs-as-Code.
Обґрунтовано вибір мікросервісного стилю з API Gateway, Database per Service та асинхронною
взаємодією через ActiveMQ; визначено мікро-патерни (Repository, DI, Strategy, Observer, Circuit
Breaker), що задовольняють нефункціональні вимоги щодо масштабованості, latency та відмовостійкості.

Побудовано ієрархічну модель C4 (рівні 1–3) реальної топології сервісів, специфіковано контур
безпеки (Keycloak, RBAC на Gateway, OWASP), міжсервісні контракти (OpenAPI) з топологією маршрутів і
потоками даних, поведінковий контур (21 use case з Happy/Alternative/Exception Flows), логіко-фізичну
модель даних за обмеженими контекстами (ERD із типами, ключами та планом індексації) і логіку
критичних вузлів (risk-aware планування та атомарне підтвердження) у формі блок-схем.

Інтеграційний аудит підтвердив узгодженість типів даних і сутностей між схемою БД, API-контрактами
та логікою алгоритмів; критичних конфліктів не виявлено. Спроєктоване архітектурне ядро є повним,
внутрішньо несуперечливим і готовим до програмної реалізації (Розділ 3).
