# 🛍️ EShop Microservices

> Учебный backend интернет-магазина на ASP.NET Core 10, EF Core 10 и SQL Server с outbox, RabbitMQ и наблюдаемостью через OpenTelemetry

[![.NET](https://img.shields.io/badge/.NET-10-purple)](https://dotnet.microsoft.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-blue)](https://www.docker.com/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-2019-red)](https://www.microsoft.com/sql-server)

---

## 📋 Содержание

- [О проекте](#-о-проекте)
- [Архитектура](#-архитектура)
- [Технологический стек](#-технологический-стек)
- [Быстрый старт](#-быстрый-старт)
- [Структура проекта](#-структура-проекта)
- [API Endpoints](#-api-endpoints)
- [Обработка ошибок](#-обработка-ошибок)
- [Конфигурация](#-конфигурация)
- [База данных](#-база-данных)
- [Docker](#-docker)
- [Разработка](#-разработка)
- [Тестирование](#-тестирование)
- [Мониторинг и логирование](#-мониторинг-и-логирование)
- [Production](#-production)
- [Устранение неполадок](#-устранение-неполадок)
- [Дорожная карта](#-дорожная-карта)
- [Вклад в проект](#-вклад-в-проект)

---

## 🎯 О проекте

**EShop Microservices** - это образовательный проект, демонстрирующий современную микросервисную архитектуру с использованием лучших практик разработки на .NET.

### Ключевые особенности:

- ✅ **Микросервисная архитектура** - независимые, слабо связанные сервисы
- ✅ **API Gateway (Aggregator)** - единая точка входа для всех клиентов
- ✅ **Database per Service** - каждый сервис имеет свою БД
- ✅ **Docker контейнеризация** - легкое развертывание и масштабирование
- ✅ **Глобальная обработка ошибок** - централизованная обработка исключений
- ✅ **Dependency Injection** - слабая связанность компонентов
- ✅ **Entity Framework Core** - ORM для работы с БД
- ✅ **Swagger/OpenAPI** - автоматическая документация API
- ✅ **Retry Policy** - устойчивость к временным сбоям БД
- ✅ **Health Checks** - мониторинг состояния сервисов
- ✅ **JWT и роли** - проверка подписей, ролей и владельца ресурса
- ✅ **Резервирование остатков** - идемпотентные reserve/release и компенсация отменённых заказов
- ✅ **Transactional outbox и RabbitMQ** - доставка событий заказа в Customer-проекцию
- ✅ **Устойчивость Gateway** - retry, timeout, circuit breaker и ограничение параллелизма
- ✅ **OpenTelemetry** - W3C trace context, Jaeger, Prometheus и Grafana
- ✅ **CI** - миграции EF Core, интеграционные тесты, coverage gate и NuGet audit

---

## 🏗️ Архитектура

### Диаграмма компонентов:

```
┌──────────────────────────────────────────────────────────┐
│                    Client Applications                    │
│              (Web, Mobile, Desktop, etc.)                 │
└────────────────────────┬─────────────────────────────────┘
                         │ HTTP/HTTPS
                         ▼
┌──────────────────────────────────────────────────────────┐
│                  API Gateway (Aggregator)                 │
│                       Port: 5000                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │  - Request Routing                                 │  │
│  │  - Response Aggregation                            │  │
│  │  - Global Exception Handling                       │  │
│  │  - Service Discovery                               │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────┬───────────────┬─────────────┬─────────────┘
               │               │             │
       ┌───────▼──────┐ ┌─────▼──────┐ ┌───▼──────────┐
       │  Customer    │ │   Order    │ │   Product    │
       │  Service     │ │  Service   │ │   Service    │
       │  Port: 5001  │ │ Port: 5002 │ │ Port: 5003   │
       └──────┬───────┘ └─────┬──────┘ └──────┬───────┘
              │               │               │
              ▼               ▼               ▼
       ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
       │  Customer   │ │   Order     │ │  Product    │
       │     DB      │ │     DB      │ │     DB      │
       │ SQL Server  │ │ SQL Server  │ │ SQL Server  │
       │ Port: 1433  │ │ Port: 1434  │ │ Port: 1435  │
       └─────────────┘ └─────────────┘ └─────────────┘
```

### Принципы архитектуры:

1. **Service Independence** - каждый сервис может разрабатываться, развертываться и масштабироваться независимо
2. **Database per Service** - изоляция данных, каждый сервис владеет своей БД
3. **API Gateway Pattern** - единая точка входа, упрощение клиентского кода
4. **Containerization** - упаковка в Docker для consistent deployment
5. **Resilience** - retry policies, circuit breakers, graceful degradation

Order фиксирует reservation intent до вызова Product, затем сохраняет заказ и событие outbox в одной транзакции. Outbox publisher отправляет `OrderCreated` в RabbitMQ, а Customer consumer дедуплицирует повторную доставку. Сервисы отправляют traces и metrics через OpenTelemetry Collector.

---

## 🔧 Технологический стек

### Backend:
- **Framework**: .NET 10
- **Web**: ASP.NET Core Web API
- **ORM**: Entity Framework Core 10
- **Database**: SQL Server 2019
- **API Documentation**: Swagger/OpenAPI (Swashbuckle)
- **API Gateway**: ASP.NET Core Aggregator with `HttpClient` resilience
- **Messaging**: RabbitMQ, transactional outbox, idempotent event projection
- **Authentication**: JWT Bearer, role and resource ownership checks
- **Observability**: OpenTelemetry, Jaeger, Prometheus, Grafana

### DevOps:
- **Containerization**: Docker
- **Orchestration**: Docker Compose
- **CI**: GitHub Actions, SQL Server migration integration test, Coverlet coverage gate
- **Dependency updates**: Dependabot for NuGet, Docker images and GitHub Actions

### Patterns & Practices:
- Microservices Architecture
- API Gateway Pattern
- Database per Service Pattern
- Repository Pattern (implicit via EF Core)
- Dependency Injection
- Global Exception Handling
- Retry Pattern
- Health Checks

---

## 🚀 Быстрый старт

### Предварительные требования:

- **Docker Engine и Compose v2** с поддержкой Linux containers
- **.NET SDK 10** для локальной сборки и тестов вне контейнеров
- **Минимум 8 GB RAM** для полного локального стека SQL Server и observability
- Свободное место для Docker images и volumes
- **Порты свободны**: 3000, 4317, 5000-5003, 5672, 9090, 1433-1435, 15672, 16686

### Установка и запуск:

1. Скопируйте `.env.example` в `.env` и задайте уникальные пароли и ключи вместо демонстрационных значений. `.env` не добавляйте в Git.
2. Запустите полный стек:

```bash
docker compose up --build -d
```

Compose ждёт готовность SQL Server и RabbitMQ. Сервисы создают базы, применяют EF Core migrations и создают отдельные runtime и migration логины при первом запуске.

Для Windows можно выполнить `start-services.bat` после настройки `.env`. Стек включает три экземпляра SQL Server, RabbitMQ и observability-сервисы; рекомендуется выделить Docker не менее 8 ГБ RAM.

### Проверка работы:

Откройте в браузере:

| Сервис | URL | Описание |
|--------|-----|----------|
| 🌐 **Aggregator** | http://localhost:5000/swagger | **Главная точка входа** (используйте этот!) |
| 👤 Customer | http://localhost:5001/swagger | Управление клиентами |
| 📦 Order | http://localhost:5002/swagger | Управление заказами |
| 🛍️ Product | http://localhost:5003/swagger | Управление товарами |
| Prometheus | http://localhost:9090 | Metrics |
| Grafana | http://localhost:3000 | EShop dashboard |
| Jaeger | http://localhost:16686 | Traces |
| RabbitMQ Management | http://localhost:15672 | Broker status |

---

## 📁 Структура проекта

```
EShopMicroservices/
│
├── 📂 Aggregator.WebApi/              # API Gateway
│   ├── Controllers/                   # REST контроллеры
│   ├── HealthChecks/                  # Проверка downstream-сервисов
│   ├── Customer/                      # Customer service client
│   ├── Order/                         # Order service client
│   ├── Product/                       # Product service client
│   ├── Middleware/                    # Exception handling
│   ├── Dockerfile                     # Docker образ
│   └── appsettings.json              # Конфигурация
│
├── 📂 Customer.Microservice/          # Микросервис клиентов
│   ├── Controllers/                   # CustomerController
│   ├── Data/                         # DbContext, Repositories
│   ├── Contracts/                    # Request/response DTOs
│   ├── Entities/                     # Customer and order projection
│   ├── Events/                       # RabbitMQ consumer and projection handler
│   ├── Migrations/                   # EF Core migrations
│   ├── Middleware/                   # Exception handling
│   ├── Dockerfile                    # Docker образ
│   └── appsettings.json             # Конфигурация + Connection String
│
├── 📂 Order.Microservice/             # Микросервис заказов
│   ├── Controllers/                   # OrderController
│   ├── Data/                         # DbContext
│   ├── Clients/                      # Product inventory client
│   ├── Contracts/                    # Request/response DTOs
│   ├── Entities/                     # Order, outbox and reservation intent
│   ├── Events/                       # Outbox publisher and recovery worker
│   ├── Enums/                        # OrderStatus
│   ├── Migrations/                   # EF Core migrations
│   ├── Middleware/                   # Exception handling
│   ├── Dockerfile                    # Docker образ
│   └── appsettings.json             # Конфигурация + Connection String
│
├── 📂 Product.Microservice/           # Микросервис товаров
│   ├── Controllers/                   # ProductController
│   ├── Data/                         # DbContext
│   ├── Contracts/                    # Request/response DTOs
│   ├── Entities/                     # Product and inventory reservation
│   ├── Services/                     # Idempotent reserve/release logic
│   ├── Migrations/                   # EF Core migrations
│   ├── Middleware/                   # Exception handling
│   ├── Dockerfile                    # Docker образ
│   └── appsettings.json             # Конфигурация + Connection String
│
├── 📂 sql-init/                       # SQL инициализационные скрипты
│   └── initialize-sqlserver.sh       # Инициализация БД и отдельных логинов
│
├── 📄 docker-compose.yml              # Оркестрация всех сервисов
├── 📄 .dockerignore                   # Docker игнорируемые файлы
├── 📄 start-services.bat              # Скрипт запуска (Windows)
├── 📄 stop-services.bat               # Скрипт остановки (Windows)
├── 📄 .env.example                    # Шаблон локальных секретов
├── 📄 Directory.Build.targets        # Ошибки NuGet audit
├── 📄 Integration.Tests/             # Интеграционные тесты и SQL Server test
├── 📄 .github/workflows/ci.yml       # CI build, tests, migrations, images
├── 📂 observability/                  # Collector, Prometheus, Grafana
├── 📂 eng/                            # Coverage gate
├── 📂 docs/                           # Demo walkthrough and REST Client requests
│
├── 📚 README.md                       # Этот файл
├── 📚 TROUBLESHOOTING.md              # Решение проблем
├── 📚 CHANGES.md                      # Changelog
└── 📚 PROJECT_ROADMAP.md              # Статус развития и оставшиеся проверки
```

---

## 🔌 API Endpoints

### Authentication and authorization

Клиенты и заказы требуют JWT Bearer токен от доверенного issuer (`iss=eshop`, `aud=eshop-api`). Запросы создания заказа также должны содержать `customer_id` для владельца заказа. Изменение каталога требует роль `Admin`; операции резервирования и освобождения остатков Product API принимают внутренний `X-Service-Key`. Endpoint выдачи токенов в этот репозиторий не входит.

### Aggregator API (Port 5000)

Списки Customer, Order и Product принимают `page`, `pageSize` (максимум 100), `sortBy` и `descending`. Product также принимает префиксный фильтр `name` и диапазон `minRate`/`maxRate`. Ответ списка содержит `items`, `totalCount`, `page` и `pageSize`.

#### Shop Controller

```http
GET /api/v1/Shop/Customers/{customerName}
```

**Описание**: Получить все заказы и товары клиента по имени
**Параметры**:
- `customerName` (string) - Имя клиента

**Пример запроса**:
```bash
curl http://localhost:5000/api/v1/Shop/Customers/Guest
```

**Пример ответа**:
```json
[
  {
    "id": 1,
    "name": "Computer 1",
    "rate": 1000
  },
  {
    "id": 2,
    "name": "Computer 2",
    "rate": 1500
  }
]
```

### Customer Service (Port 5001)

Чтение клиентов доступно без авторизации. Создание, изменение и удаление требуют JWT; изменение и удаление также проверяют, что клиент является владельцем записи.

#### Get All Customers
```http
GET /api/v1/Customer
```

#### Get Customer by ID
```http
GET /api/v1/Customer/{id}
```

#### Get Customer by Nickname
```http
GET /api/v1/Customer/Nickname/{nickname}
```

#### Create Customer
```http
POST /api/v1/Customer
Content-Type: application/json

{
  "name": "John Doe",
  "city": "Moscow"
}
```

#### Update Customer
```http
PUT /api/v1/Customer/{id}
Content-Type: application/json

{
  "name": "John Updated",
  "contact": "+7 900 000-00-00",
  "city": "Saint Petersburg",
  "email": "john@example.com"
}
```

#### Delete Customer
```http
DELETE /api/v1/Customer/{id}
```

### Order Service (Port 5002)

Все операции с заказами требуют JWT и проверки владения заказом.

#### Get All Orders
```http
GET /api/v1/Order
```

#### Get Order by ID
```http
GET /api/v1/Order/{id}
```

#### Get Orders by Customer ID
```http
GET /api/v1/Order/Customers/{customerId}
```

#### Create Order
```http
POST /api/v1/Order
Content-Type: application/json

{
  "customerId": 1,
  "productId": 2,
  "quantity": 1,
  "date": "2026-11-29T12:00:00Z",
  "orderStatus": 2
}
```

#### Update Order
```http
PUT /api/v1/Order/{id}
Content-Type: application/json

{
  "orderStatus": 3
}
```

#### Delete Order
```http
DELETE /api/v1/Order/{id}
```

**OrderStatus enum**:
- `0` - Cancelled
- `1` - Accepted
- `2` - InProgress
- `3` - Finished

### Product Service (Port 5003)

Чтение каталога доступно без авторизации. Создание, изменение и удаление требуют роль `Admin`; reserve/release используются Order сервисом с `X-Service-Key`.

#### Get All Products
```http
GET /api/v1/Product
```

#### Get Product by ID
```http
GET /api/v1/Product/{id}
```

#### Create Product
```http
POST /api/v1/Product
Content-Type: application/json

{
  "name": "New Computer",
  "rate": 2500,
  "inventoryCount": 25
}
```

#### Update Product
```http
PUT /api/v1/Product/{id}
Content-Type: application/json

{
  "name": "Updated Computer",
  "rate": 2000,
  "inventoryCount": 25
}
```

#### Delete Product
```http
DELETE /api/v1/Product/{id}
```

---

## ⚠️ Обработка ошибок

### Глобальный обработчик исключений

Все микросервисы и Aggregator имеют **глобальный middleware для обработки исключений**, который:

1. ✅ **Перехватывает все необработанные исключения**
2. ✅ **Логирует ошибки** с полной информацией
3. ✅ **Возвращает единообразный JSON ответ**
4. ✅ **Скрывает внутренние детали** в production

### Формат ответа при ошибке:

```json
{
  "type": "about:blank",
  "title": "An error occurred while processing your request.",
  "status": 500,
  "instance": "/api/v1/Customer",
  "traceId": "00-..."
}
```

Ответ использует формат RFC 7807 Problem Details. Внутреннее сообщение исключения клиенту не возвращается; `traceId` помогает найти подробности в логах.

### Типы ошибок:

| Код | Тип | Описание |
|-----|-----|----------|
| 400 | Bad Request | Невалидные данные запроса |
| 404 | Not Found | Ресурс не найден |
| 500 | Internal Server Error | Внутренняя ошибка сервера |
| 502 | Bad Gateway | Ошибка downstream-сервиса в Gateway |
| 503 | Service Unavailable | Временная недоступность сервиса или его зависимости |
| 504 | Gateway Timeout | Downstream-сервис не ответил вовремя |

### Примеры обработки:

#### В микросервисах:
```csharp
// Customer.Microservice/Middleware/GlobalExceptionHandler.cs
public async Task InvokeAsync(HttpContext context)
{
    try
    {
        await _next(context);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "An unhandled exception occurred");
        await HandleExceptionAsync(context, ex);
    }
}
```

#### В Aggregator:
```csharp
// Aggregator.WebApi/Middleware/GlobalExceptionHandler.cs
catch (HttpRequestException ex)
{
    // Специальная обработка для ошибок связи с микросервисами
    _logger.LogError(ex, "Microservice communication error");
    await HandleExceptionAsync(context, ex,
        HttpStatusCode.ServiceUnavailable,
        "Unable to communicate with downstream service.");
}
```

---

## ⚙️ Конфигурация

### Environment Variables

Скопируйте `.env.example` в `.env` и замените все демонстрационные значения. Compose использует отдельные runtime и migration credentials для каждой базы, а также ключи JWT и межсервисной авторизации:

- `DB_PASSWORD` — пароль системного логина SQL Server для локального администрирования.
- `CUSTOMER_DB_PASSWORD`, `ORDER_DB_PASSWORD`, `PRODUCT_DB_PASSWORD` — пароли runtime логинов сервисов.
- `CUSTOMER_MIGRATOR_DB_PASSWORD`, `ORDER_MIGRATOR_DB_PASSWORD`, `PRODUCT_MIGRATOR_DB_PASSWORD` — пароли миграционных логинов.
- `RABBITMQ_PASSWORD`, `JWT_SIGNING_KEY`, `SERVICE_AUTH_KEY`, `GRAFANA_ADMIN_PASSWORD` — credentials соответствующих компонентов.

JWT signing key и service key должны содержать минимум 32 байта. Храните `.env` локально и не коммитьте его.

### appsettings.json

Каждый сервис имеет свой конфигурационный файл:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "runtime connection string, provided by environment",
    "MigrationConnection": "migration connection string, provided by environment"
  }
}
```

### Docker Compose конфигурация

**Полная конфигурация**: см. `docker-compose.yml`

**Ключевые параметры**:
- Networks: `eshop-network` (bridge)
- Volumes: persistentdata storage для каждой БД
- Restart policy: `on-failure`
- Health checks и порядок запуска: SQL Server/RabbitMQ готовы до старта зависимых сервисов
- Demo seed: включён Compose явно, в Development включается по умолчанию
- Runtime users: только чтение и запись; право на DDL есть у отдельных migration users
- Gateway service URLs, RabbitMQ и OTLP endpoint задаются через environment

---

## 💾 База данных

### Схема данных:

#### CustomerDB
```sql
Table: Customers
├── Id (int, PK, Identity)
├── Name (nvarchar(max))
├── Contact (nvarchar(max))
├── City (nvarchar(max))
└── Email (nvarchar(max))

Table: OrderProjections
└── EventId (unique event key, PK)
```

#### OrderDB
```sql
Table: Orders
├── Id (int, PK, Identity)
├── CustomerId (int)
├── ProductId (int)
├── Quantity (int)
├── Date (datetime2)
├── OrderStatus (int)
└── InventoryReservationId (uniqueidentifier)

Additional tables: InventoryReservationAttempts, OutboxMessages
```

#### ProductDB
```sql
Table: Products
├── Id (int, PK, Identity)
├── Name (nvarchar(max))
├── Rate (int)
├── InventoryCount (int)
└── InventoryReservations (idempotency and release tombstones)
```

### Connection Strings:

**Development (локально)**:
```
Server=localhost,{port};Database={name};User Id=sa;Password=<DB_PASSWORD from .env>;TrustServerCertificate=True;
```

**Docker**:
```
Server={service-name};Database={name};User Id=<service runtime login>;Password=<service password from .env>;TrustServerCertificate=True;
```

### Подключение через SSMS:

| База данных | Server | Port | User | Password |
|-------------|--------|------|------|----------|
| CustomerDB | localhost | 1433 | sa | `DB_PASSWORD` из `.env` |
| OrderDB | localhost | 1434 | sa | `DB_PASSWORD` из `.env` |
| ProductDB | localhost | 1435 | sa | `DB_PASSWORD` из `.env` |

### Миграции:

```bash
# Создать миграцию (пример для Customer)
cd Customer.Microservice
dotnet ef migrations add MigrationName
```

Сервисы применяют миграции при старте через отдельный migration login. Перед подключением существующей базы проверьте её migration history и схему и создайте резервную копию.

---

## 🐳 Docker

### Команды управления:

#### Запуск:
```bash
docker compose up -d
```

#### Остановка:
```bash
docker compose stop
```

#### Перезапуск:
```bash
docker compose restart
```

#### Пересборка:
```bash
docker compose up --build -d
```

#### Логи:
```bash
# Все сервисы
docker compose logs -f

# Конкретный сервис
docker logs customer-service -f
```

#### Статус:
```bash
docker compose ps
```

#### Полная очистка (удалит все данные!):
```bash
docker compose down -v
```

### Образы Docker:

Все сервисы используют **multi-stage build** для оптимизации размера образа:

1. **Stage 1: Build** - SDK образ для компиляции
2. **Stage 2: Publish** - публикация приложения
3. **Stage 3: Runtime** - минимальный runtime образ

---

## 👨‍💻 Разработка

### Локальная разработка (без Docker):

Для локального запуска нужны SQL Server и RabbitMQ. Настройте `ConnectionStrings__DefaultConnection`, `ConnectionStrings__MigrationConnection`, JWT signing key и service key через user secrets или переменные окружения. Не храните credentials в `appsettings.Development.json`. OpenTelemetry отправляет данные на OTLP endpoint, если задан `OTEL_EXPORTER_OTLP_ENDPOINT`.

1. **Установите SQL Server** локально
2. **Создайте базы данных**:
```sql
CREATE DATABASE CustomerDB;
CREATE DATABASE OrderDB;
CREATE DATABASE ProductDB;
```

3. **Настройте connection strings и ключи** через user secrets или переменные окружения. Не записывайте локальные credentials в отслеживаемые `appsettings*.json`.

4. **Запустите сервисы**:
```bash
# Терминал 1
cd Customer.Microservice
dotnet run --urls "http://localhost:5001"

# Терминал 2
cd Order.Microservice
dotnet run --urls "http://localhost:5002"

# Терминал 3
cd Product.Microservice
dotnet run --urls "http://localhost:5003"

# Терминал 4
cd Aggregator.WebApi
dotnet run --urls "http://localhost:5000"
```

### Hot Reload:

```bash
dotnet watch run
```

### Добавление нового микросервиса:

1. Создайте новый ASP.NET Core Web API проект
2. Добавьте DbContext и entities
3. Создайте Dockerfile
4. Добавьте сервис в `docker-compose.yml`
5. Обновите Aggregator для интеграции

---

## 🧪 Тестирование

Требуется .NET SDK 10. Команды сборки и автоматических тестов:

```bash
dotnet restore Microservice.WebApi.sln -m:1
dotnet tool restore
dotnet build Microservice.WebApi.sln --configuration Release --no-restore -m:1
dotnet test Integration.Tests/Integration.Tests.csproj --configuration Release --collect:"XPlat Code Coverage" --results-directory TestResults
./eng/verify_coverage.ps1 -ResultsDirectory TestResults -MinimumLine 20 -MinimumBranch 30
```

42 SQLite/HTTP теста покрывают API, JWT, ownership checks, валидацию, gateway resilience, trace propagation, inventory idempotency, outbox и recovery сценарии. Отдельный SQL Server тест применяет миграции к чистым отдельным базам; он включается через `ESHOP_SQLSERVER_ADMIN_CONNECTION` и запускается в CI. Последний локальный отчёт: 25,42% line coverage и 35,63% branch coverage; CI проверяет минимумы 20% и 30% соответственно. NuGet security audit warnings NU1901–NU1904 считаются ошибками.

### Ручное тестирование через Swagger:

1. Откройте http://localhost:5000/swagger
2. Выберите endpoint
3. Нажмите "Try it out"
4. Введите параметры
5. Execute

### Тестирование через curl:

```bash
# Создать клиента
curl -X POST http://localhost:5001/api/v1/Customer \
  -H "Authorization: Bearer <JWT>" \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","city":"Moscow","email":"test@example.com"}'

# Получить всех клиентов
curl http://localhost:5001/api/v1/Customer

# Через Aggregator
curl http://localhost:5000/api/v1/Shop/Customers/Guest
```

### Postman Collection:

Импортируйте Swagger JSON в Postman:
```
http://localhost:5000/swagger/v1/swagger.json
```

---

## 📊 Мониторинг и логирование

### Логи:

**Просмотр логов в реальном времени**:
```bash
docker logs -f customer-service
```

**Все логи**:
```bash
docker compose logs
```

### Health Checks:

Все приложения публикуют `/health/live` и `/health/ready`. Readiness микросервисов проверяет базу данных; Gateway проверяет readiness Customer, Order и Product. SQL Server и RabbitMQ также имеют Docker health checks, от которых зависит порядок запуска сервисов.

**Проверка здоровья**:
```bash
docker inspect customer-sqlserver | grep Health
```

Откройте Prometheus на `http://localhost:9090`, Grafana на `http://localhost:3000` и Jaeger на `http://localhost:16686`. Collector экспортирует traces в Jaeger, а metrics — в Prometheus; datasource и dashboard Grafana загружаются из `observability/`.

### Метрики:

**Использование ресурсов**:
```bash
docker stats
```

---

## 🚀 Production

### ⚠️ ВАЖНО для Production:

#### 1. Безопасность:

```bash
# Задайте независимые credentials из .env.example через менеджер секретов
DB_PASSWORD=<secret>
CUSTOMER_DB_PASSWORD=<secret>
ORDER_DB_PASSWORD=<secret>
PRODUCT_DB_PASSWORD=<secret>
CUSTOMER_MIGRATOR_DB_PASSWORD=<secret>
ORDER_MIGRATOR_DB_PASSWORD=<secret>
PRODUCT_MIGRATOR_DB_PASSWORD=<secret>
RABBITMQ_PASSWORD=<secret>
JWT_SIGNING_KEY=<at-least-32-bytes>
SERVICE_AUTH_KEY=<at-least-32-bytes>
GRAFANA_ADMIN_PASSWORD=<secret>
```

JWT issuer и endpoint выпуска токенов не входят в этот репозиторий: подключите доверенный identity provider и согласуйте issuer/audience с настройками сервисов. Внешний доступ к каталогу и gateway запускайте за TLS termination proxy; внутренний `X-Service-Key` не выдавайте клиентам.

#### 2. HTTPS и логирование:

Завершайте TLS на reverse proxy или ingress и не публикуйте внутренние порты микросервисов наружу. OpenTelemetry уже настроен для локального сбора traces и metrics; для production подключите защищённый OTLP backend и задайте endpoint через secret manager.

#### 3. Масштабирование:

`docker-compose.yml` предназначен для локальной демонстрации и разработки. Для production подготовьте отдельные manifests для выбранной платформы (например, Kubernetes) с управляемыми секретами, health probes, ресурсными лимитами и стратегией обновления.

#### 4. База данных:

- Используйте managed БД (Azure SQL, AWS RDS)
- Настройте регулярные бэкапы
- Используйте read replicas для масштабирования чтения

#### 5. API Gateway:

Рассмотрите использование:
- Azure API Management
- Kong
- Traefik

---

## 🔧 Устранение неполадок

### Частые проблемы и решения:

#### 1. Docker контейнеры не запускаются

**Проблема**: `Cannot connect to Docker daemon`

**Решение**:
```bash
# Проверьте что Docker Desktop запущен
docker version

# Перезапустите Docker Desktop
```

#### 2. Порты заняты

**Проблема**: `Port 5001 is already allocated`

**Решение**:
```powershell
# Найдите процесс
netstat -ano | findstr :5001

# Убейте процесс
taskkill /PID <PID> /F
```

#### 3. Ошибка подключения к БД

**Проблема**: `Cannot open database "CustomerDB"`

**Решение**:
```bash
# Посмотрите состояние баз и сервисов
docker compose ps
docker compose logs customer-db order-db product-db customer-service order-service product-service

# Миграции применяются сервисами при старте
docker compose up --build -d
```

#### 4. Недостаточно памяти

**Проблема**: SQL Server контейнеры падают

**Решение**:
- Docker Desktop → Settings → Resources
- Установите Memory: минимум 8 GB
- Apply & Restart

#### 5. Aggregator не может подключиться к сервисам

**Проблема**: `Service Unavailable (503)`

**Решение**:
```bash
# Проверьте что все сервисы запущены
docker compose ps

# Проверьте сеть
docker network inspect eshopmicroservices_eshop-network

# Перезапустите aggregator
docker restart aggregator
```

**Подробнее**: см. [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

---

## 🗺️ Дорожная карта

### Реализовано:

- [x] JWT authentication, Admin role checks и ownership checks для Customer/Order.
- [x] Валидация DTO, безопасная пагинация, сортировка и фильтры каталога.
- [x] Идемпотентные резервы остатков, компенсация отмены заказа и stale-intent recovery.
- [x] Transactional outbox, RabbitMQ и дедупликация событий в Customer projection.
- [x] Gateway retry, timeout, circuit breaker и concurrency limiter.
- [x] Problem Details, W3C trace propagation, OpenTelemetry, Prometheus и Grafana provisioning.
- [x] GitHub Actions, миграции EF Core, интеграционные тесты, coverage gate и NuGet audit.

### Следующие проверки и развитие:

- [ ] Выполнить SQL Server, RabbitMQ и observability smoke tests в CI/Compose и подтвердить их первым успешным запуском.
- [ ] Проверить миграции и права runtime/migration логинов на целевой базе с её реальной историей.
- [ ] Увеличивать покрытие и добавлять отдельные нагрузочные и отказоустойчивые сценарии.
- [ ] Подготовить Kubernetes deployment, API rate limiting и cache только при наличии целевых требований.

Подробный чек-лист и текущие ограничения: [PROJECT_ROADMAP.md](PROJECT_ROADMAP.md).

---

## 🤝 Вклад в проект

Проект открыт для contributions! Вы можете:

1. 🐛 Сообщить об ошибке (создайте Issue)
2. 💡 Предложить улучшение (создайте Issue)
3. 🔧 Исправить баг (создайте Pull Request)
4. ✨ Добавить новую фичу (создайте Pull Request)

### Как внести вклад:

```bash
# 1. Fork репозиторий
# 2. Создайте ветку
git checkout -b feature/amazing-feature

# 3. Сделайте изменения и commit
git commit -m 'Add amazing feature'

# 4. Push в ветку
git push origin feature/amazing-feature

# 5. Создайте Pull Request
```

---

## 📞 Контакты и поддержка

- 🐛 **Issues**: [GitHub Issues](https://github.com/Heraxizator/EShopMicroservices/issues)
- 💻 **Репозиторий**: [Heraxizator/EShopMicroservices](https://github.com/Heraxizator/EShopMicroservices)

---

## 🙏 Acknowledgments

- Inspired by [eShopOnContainers](https://github.com/dotnet-architecture/eShopOnContainers)
- Built with ❤️ using .NET and Docker
- Special thanks to the .NET community

---

## 📚 Дополнительные ресурсы

### Документация проекта:
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) - Troubleshooting Guide
- [CHANGES.md](CHANGES.md) - Changelog
- [PROJECT_ROADMAP.md](PROJECT_ROADMAP.md) - Implementation status and remaining checks
- [docs/demo-walkthrough.md](docs/demo-walkthrough.md) - Demo walkthrough
- [docs/demo.http](docs/demo.http) - REST Client requests

### Внешние ресурсы:
- [.NET Documentation](https://docs.microsoft.com/dotnet/)
- [Docker Documentation](https://docs.docker.com/)
- [SQL Server Documentation](https://docs.microsoft.com/sql/)
- [Microservices Architecture](https://microservices.io/)
- [The Twelve-Factor App](https://12factor.net/)

---

<div align="center">

**⭐ Поставьте звезду, если проект был полезен! ⭐**

Made with ❤️ for learning and education

[⬆ Вернуться к началу](#️-eshop-microservices)

</div>
