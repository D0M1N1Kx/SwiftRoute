# SwiftRoute — Courier & Delivery Service Backend

**SwiftRoute** (backend project: **RouteXY API**) is a courier and delivery management REST API built with **ASP.NET Core Minimal APIs (.NET 10)**, **PostgreSQL**, **Entity Framework Core**, **JWT authentication with refresh-token rotation**, and **SignalR** for real-time courier location tracking.

> **Project Status:** The **backend API is complete**. The Flutter frontend in [`frontend/swift_route`](frontend/swift_route) was **skipped / left unfinished**.

---

## Table of Contents

- [API at a Glance](#api-at-a-glance)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Documentation & Scalar](#api-documentation--scalar)
- [Authentication & Authorization](#authentication--authorization)
- [Endpoint Reference](#endpoint-reference)
- [Real-Time Tracking (SignalR)](#real-time-tracking-signalr)
- [Database Schema & Enums](#database-schema--enums)
- [Validation & Error Handling](#validation--error-handling)
- [Developer Notes & Conventions](#developer-notes--conventions)

---

## API at a Glance

| Metric | Count | Details |
| :--- | :---: | :--- |
| **Modules** | **7** | `Auth`, `Courier`, `Inventory`, `Location`, `Order`, `Status`, `Warehouse` |
| **Endpoint Groups** | **8** | `/auth`, `/users`, `/warehouse`, `/inventory`, `/orders`, `/couriers`, `/courier`, `/status` |
| **REST Endpoints** | **31** | Production endpoints (+ **1** dev-only `POST /setup` = **32** in Development) |
| **SignalR Hubs** | **1** | `/hubs/location` (`JoinAsDispatcher`, `JoinAsCourier`) |
| **Database Entities** | **7** | `User`, `RefreshToken`, `Warehouse`, `InventoryItem`, `Order`, `OrderStatusHistory`, `CourierLocation` |
| **Enums** | **2** | `UserRole` (5 values), `OrderStatus` (7 values) |
| **FluentValidation Validators** | **13** | Organized under `Validators/` |
| **User Roles** | **5** | `Admin`, `Dispatcher`, `Courier`, `WarehouseStaff`, `Driver` |

---

## Tech Stack

- **Runtime & Framework:** .NET 10.0 (`net10.0`), ASP.NET Core Minimal APIs
- **Database:** PostgreSQL via `Npgsql.EntityFrameworkCore.PostgreSQL` `10.0.2`
- **ORM:** Entity Framework Core `10.0.9` with `EFCore.NamingConventions` `10.0.1` (`snake_case`)
- **Authentication:** `Microsoft.AspNetCore.Authentication.JwtBearer` `10.0.9` + `BCrypt.Net-Next` `4.2.0`
- **Validation:** `FluentValidation` `12.1.1` / `FluentValidation.AspNetCore` `11.3.1`
- **Real-Time:** `Microsoft.AspNetCore.SignalR` `1.2.11`
- **API Reference:** `Microsoft.AspNetCore.OpenApi` `10.0.9` + `Scalar.AspNetCore` `2.16.10`
- **Frontend (skipped):** Flutter (`frontend/swift_route`) with `dio`, `flutter_riverpod`, `fl_chart`, `flutter_secure_storage`, `flutter_dotenv`

---

## Project Structure

```text
SwiftRoute/
├── backend/
│   └── RouteXY/
│       ├── Data/                   # AppDbContext (EF Core + PostgreSQL)
│       ├── Entities/               # 7 domain entities
│       ├── Enums/                  # OrderStatus, UserRole
│       ├── Hubs/                   # LocationHub (SignalR)
│       ├── Migrations/             # EF Core migrations
│       ├── Modules/                # 7 feature modules (Endpoints, Services, Requests, Responses)
│       │   ├── Auth/               # AuthEndpoints (/auth), UserEndpoints (/users), AuthService
│       │   ├── Courier/            # CourierEndpoints (/courier), CourierService
│       │   ├── Inventory/          # InventoryItemEndpoints (/inventory), InventoryService
│       │   ├── Location/           # LocationEndpoints (/couriers), LocationService
│       │   ├── Order/              # OrderEndpoints (/orders), OrderService
│       │   ├── Status/             # StatusEndpoints (/status), StatusService
│       │   └── Warehouse/          # WarehouseEndpoints (/warehouse), WarehouseService
│       ├── Settings/               # JwtSettings, GlobalExceptionHandler, BearerSecuritySchemeTransformer
│       ├── Shared/                 # TokenService, UserClaims
│       ├── Validators/             # 13 FluentValidation request validators
│       ├── Program.cs              # DI, middleware, OpenAPI/Scalar, endpoint mapping
│       ├── appsettings.json        # DB connection & JWT configuration template
│       ├── RouteXY.Api.csproj
│       └── RouteXY.sln
├── docs/
│   ├── dashboard.png               # UI/dashboard mockup
│   ├── database/tables.drawio      # Database schema diagram
│   └── endpoints/endpoints.drawio  # Endpoint diagram
└── frontend/
    └── swift_route/                # Skipped Flutter client
```

---

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [PostgreSQL](https://www.postgresql.org/)
- EF Core CLI (optional, for running migrations): `dotnet tool install --global dotnet-ef`

### 1. Configure Database & JWT

Update `backend/RouteXY/appsettings.json` (or override via `appsettings.Development.json` / environment variables / `dotnet user-secrets`) with your PostgreSQL connection string and a strong JWT secret key (at least 32 bytes).

### 2. Apply Migrations

```bash
cd backend/RouteXY
dotnet ef database update
```

### 3. Run the API

```bash
dotnet run
```

By default (from `Properties/launchSettings.json`):
- **HTTP:** `http://localhost:5243`
- **HTTPS:** `https://localhost:7009`

### 4. Seed the Initial Admin User (Development Only)

In the `Development` environment, a helper endpoint is mapped at `POST /setup` which creates an initial admin account:

```bash
curl -X POST http://localhost:5243/setup
```

Default seeded credentials (development only):
- **Email:** `admin@gmail.com`
- **Password:** `jelszo123`
- **Role:** `Admin`

> Change or remove this before deploying anywhere outside local development.

---

## Configuration

`backend/RouteXY/appsettings.json` defines the following configuration sections:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=<db_name>;User Id=<user>;Password=<password>;"
  },
  "JwtSettings": {
    "SecretKey": "<strong-base64-secret-key>",
    "Issuer": "RouteXY",
    "Audience": "RouteXY",
    "AccessTokenExpirationMinutes": 15,
    "RefreshTokenExpirationDays": 30
  }
}
```

> **Note:** In `AuthService`, refresh token expiration is currently set directly to `DateTime.UtcNow.AddDays(30)` when persisted to the database, matching the default `RefreshTokenExpirationDays` value.

---

## API Documentation & Scalar

When running with `ASPNETCORE_ENVIRONMENT=Development`, the API exposes:
- **OpenAPI JSON:** `/openapi/v1.json`
- **Scalar Interactive UI:** `/scalar/v1` (configured with the `BluePlanet` theme and Bearer JWT security scheme via `BearerSecuritySchemeTransformer`)

---

## Authentication & Authorization

- **Access Tokens:** Short-lived JWTs (default: 15 minutes) signed with HMAC-SHA256 (`JwtSettings:SecretKey`).
  - Claims included: `sub` (User ID), `email`, `role`, `jti`.
  - Pass via header: `Authorization: Bearer <access_token>`.
- **Refresh Tokens:** 64 random bytes encoded as Base64, stored in PostgreSQL as **SHA-256 hashes**. Calling `POST /auth/refresh` **rotates** the token (marks the old token `Revoked = true` and issues a new pair).
- **Passwords:** Hashed using `BCrypt.Net-Next`.
- **Roles (`UserRole`):** `Admin`, `Dispatcher`, `Courier`, `WarehouseStaff`, `Driver`.
- **Enum Serialization:** All enums are serialized/deserialized as strings via `JsonStringEnumConverter`.

---

## Endpoint Reference

### Auth Module — `/auth` (3 endpoints)

| Method | Route | Auth / Roles | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/login` | Anonymous | Authenticate user and receive access + refresh tokens |
| `POST` | `/auth/logout` | Authenticated | Revoke the provided refresh token (`204 No Content`) |
| `POST` | `/auth/refresh` | Anonymous | Rotate refresh token and issue a new token pair |

### Auth Module — `/users` (6 endpoints)

| Method | Route | Auth / Roles | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/users/` | Authenticated | List all users |
| `GET` | `/users/{id:guid}` | Authenticated | Get a user by ID |
| `POST` | `/users/` | `Admin` | Create a new user (`201 Created`, `409 Conflict` if email exists) |
| `PATCH` | `/users/{id:guid}` | `Admin` | Update user fields (`FullName`, `Phone`, `IsActive`) |
| `DELETE` | `/users/{id:guid}` | `Admin` | Delete a user (`204 No Content`) |
| `PATCH` | `/users/{id:guid}/password` | Authenticated | Change password (self or `Admin` only; verifies old password) |

### Warehouse Module — `/warehouse` (6 endpoints)

| Method | Route | Auth / Roles | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/warehouse/` | Authenticated | List all warehouses |
| `GET` | `/warehouse/{id:guid}` | Authenticated | Get a warehouse by ID |
| `POST` | `/warehouse/` | `Admin` | Create a warehouse |
| `PATCH` | `/warehouse/{id:guid}` | `Admin` | Update a warehouse |
| `DELETE` | `/warehouse/{id:guid}` | `Admin` | Delete a warehouse |
| `PATCH` | `/warehouse/{id:guid}/status` | `Admin` | Toggle warehouse active/inactive status |

### Inventory Module — `/inventory` (5 endpoints)

| Method | Route | Auth / Roles | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/inventory/` | `Admin`, `Dispatcher`, `WarehouseStaff` | Add an inventory item (`201 Created`) |
| `GET` | `/inventory/{warehouse:guid}` | Authenticated | Get all inventory items for a warehouse |
| `GET` | `/inventory/item/{item:guid}` | Authenticated | Get a single inventory item by ID |
| `PATCH` | `/inventory/item/{id:guid}` | `Admin`, `Dispatcher` | Update an inventory item |
| `DELETE` | `/inventory/item/{i:guid}` | `Admin`, `Dispatcher` | Delete an inventory item |

### Order Module — `/orders` (7 endpoints)

| Method | Route | Auth / Roles | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/orders/` | Authenticated | List all orders |
| `GET` | `/orders/{id:guid}` | Authenticated | Get an order by ID |
| `POST` | `/orders/` | `Admin`, `Dispatcher` | Create a new order (generates tracking number `RXY-yyyyMMdd-XXXX`) |
| `PATCH` | `/orders/{id:guid}` | `Admin`, `Dispatcher` | Assign a courier (sets status to `Assigned` and records history) |
| `PATCH` | `/orders/{id:guid}/status` | Authenticated | Update order status (records history; sets `DeliveredAt` when `Delivered`) |
| `DELETE` | `/orders/{id:guid}` | `Admin`, `Dispatcher` | Delete an order |
| `GET` | `/orders/{id:guid}/history` | Authenticated | Get status transition history for an order |

### Location Module — `/couriers` (2 endpoints)

| Method | Route | Auth / Roles | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/couriers/locations` | `Admin`, `Dispatcher` | Get the latest recorded location for each courier |
| `POST` | `/couriers/location` | `Courier`, `Driver`, `Admin` | Save courier coordinates and broadcast via SignalR |

### Courier Module — `/courier` (1 endpoint)

| Method | Route | Auth / Roles | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/courier/me/orders` | `Courier` | Get orders assigned to the authenticated courier |

### Status Module — `/status` (1 endpoint)

| Method | Route | Auth / Roles | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/status/workers` | `Admin` | Get worker counts grouped by `UserRole` |

### Development Utility (1 endpoint, Dev only)

| Method | Route | Environment | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/setup` | `Development` | Seed default `Admin` user (`admin@gmail.com` / `jelszo123`) |

---

## Real-Time Tracking (SignalR)

- **Hub URL:** `/hubs/location` (`[Authorize]` — requires valid JWT)
- **Client → Server Methods:**
  - `JoinAsDispatcher()` — Adds the connection to the `"dispatchers"` group to receive live courier updates.
  - `JoinAsCourier(string courierId)` — Adds the connection to the `"courier_{courierId}"` group.
- **Server → Client Events:**
  - `CourierLocationUpdated` — Broadcast to the `"dispatchers"` group whenever `POST /couriers/location` is called. Payload (`CourierLocationResponse`):
    ```json
    {
      "courierId": "guid",
      "latitude": 47.4979,
      "longitude": 19.0402,
      "speedKmh": 42.5,
      "heading": 180.0,
      "recordedAt": "2026-12-27T20:00:00Z"
    }
    ```

---

## Database Schema & Enums

All table and column names use **snake_case** via `EFCore.NamingConventions`. See [`docs/database/tables.drawio`](docs/database/tables.drawio) and [`docs/endpoints/endpoints.drawio`](docs/endpoints/endpoints.drawio) for visual diagrams.

### Entities (`AppDbContext`)

| Entity | DbSet | Key Relationships & Indexes |
| :--- | :--- | :--- |
| `User` | `Users` | Unique index on `Email`; has many `RefreshTokens`, `DispatchedOrders`, `CourierOrders`, `Locations` |
| `RefreshToken` | `RefreshTokens` | Belongs to `User` (`Cascade` delete) |
| `Warehouse` | `Warehouses` | Has many `InventoryItems` (`Restrict` delete), `Orders` (`SetNull` delete) |
| `InventoryItem` | `InventoryItems` | Belongs to `Warehouse`; referenced by `Orders` (`SetNull` delete) |
| `Order` | `Orders` | Unique index on `TrackingNumber`; `Status` stored as string; links to `Dispatcher` (`Restrict`), `Courier` (`Restrict`), `Warehouse` (`SetNull`), `InventoryItem` (`SetNull`) |
| `OrderStatusHistory` | `OrderStatusHistories` | `OldStatus`/`NewStatus` stored as strings; links to `Order` (`Cascade`), `ChangedByUser` (`Restrict`) |
| `CourierLocation` | `CourierLocations` | Links to `Courier` (`Cascade`), optional `Order` (`SetNull`) |

### Enums

- **`UserRole`:** `Admin`, `Dispatcher`, `Courier`, `WarehouseStaff`, `Driver`
- **`OrderStatus`:** `Pending`, `Assigned`, `PickedUp`, `InTransit`, `Delivered`, `Failed`, `Cancelled`

---

## Validation & Error Handling

### Input Validation

13 **FluentValidation** validators are automatically registered via `AddValidatorsFromAssemblyContaining<Program>()`:
- **Auth (2):** `LoginRequestValidator`, `RefreshTokenRequestValidator`
- **Users (3):** `CreateuserRequestValidator`, `UpdateUserRequestValidator`, `ChangePasswordRequestValidator`
- **Warehouses (2):** `CreateWarehouseRequestValidator`, `UpdateWarehouseRequestValidator`
- **Inventory (2):** `CreateInventoryItemRequestValidator`, `UpdateInventoryItemRequestValidator`
- **Orders (3):** `CreateOrderRequestValidator`, `AssignCourierRequestValidator`, `UpdateOrderStatusRequestValidator`
- **Locations (1):** `UpdateCourierLocationRequestValidator`

Failed validations return HTTP `400 Bad Request` via `Results.ValidationProblem(...)`.

### Global Exception Handling

`GlobalExceptionHandler` maps common exceptions to RFC 7807 `ProblemDetails` JSON responses:

| Exception | HTTP Status |
| :--- | :---: |
| `UnauthorizedAccessException` | `401 Unauthorized` |
| `InvalidOperationException` | `400 Bad Request` |
| `KeyNotFoundException` | `404 Not Found` |

---

## Developer Notes & Conventions

- **Adding a new module:**
  1. Create a folder under `backend/RouteXY/Modules/<ModuleName>/` with `Requests/`, `Responses/`, `<ModuleName>Service.cs`, and `<ModuleName>Endpoints.cs` exposing a `Map<ModuleName>Endpoints(this WebApplication app)` extension method.
  2. Add FluentValidation validators under `backend/RouteXY/Validators/<ModuleName>/` (auto-discovered at startup).
  3. Register the service in `Program.cs` (`builder.Services.AddScoped<...>()`) and map the endpoints (`app.Map<ModuleName>Endpoints()`).
- **Database changes:** After modifying entities or `AppDbContext`, create and apply a migration:
  ```bash
  dotnet ef migrations add <MigrationName>
  dotnet ef database update
  ```
- **Role checks when assigning couriers:** `OrderService.AssignCourierAsync` enforces that the target user has `UserRole.Courier`.
- **Tracking numbers:** Generated automatically in `OrderService` with format `RXY-yyyyMMdd-XXXX`.
