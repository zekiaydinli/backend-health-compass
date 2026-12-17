# Health Compass – Backend Architecture (C# / .NET 9)

Health Compass (original Turkish name **Sağlık Pusulası**) is a four-person Computer Engineering bachelor capstone at Konya Food and Agriculture University. This repository is the ASP.NET Core backend for a family-oriented health tracking app: users, profiles, illnesses, allergies, medicines, reminders, vaccines, notifications, and an AI-assisted wellness chat.

It is an academic prototype. It is not a production medical system and it does not give clinically validated diagnoses or treatment.

---

## Project Overview

The backend is a four-project N-tier solution: **HealthApp.Domain**, **HealthApp.DataAccess**, **HealthApp.Business**, and **HealthApp.API**. HTTP requests hit controllers, services apply rules and map DTOs, repositories talk to Entity Framework Core, and SQL Server stores the data. Google Gemini is called over HTTP from the business layer; that path does not go through the database.

Typical client is a Flutter app (CORS policy `AllowFlutter`). Auth is JWT (login / register / refresh). Most healthcare controllers require `[Authorize]`. `POST /api/Chat` currently does not.

The `.csproj` files and Docker images target **net9.0**. Persistence is **SQL Server** (`UseSqlServer`, LocalDB in `appsettings.json`, `mssql/server:2022-latest` in Compose).

---

## System Architecture

```mermaid
flowchart TB
  Client["Flutter / HTTP client"] --> API["HealthApp.API<br/>controllers, JWT, OpenAPI"]
  API --> Biz["HealthApp.Business<br/>services, DTOs, AutoMapper"]
  Biz --> DA["HealthApp.DataAccess<br/>EF Core, repositories, UnitOfWork"]
  DA --> DB["SQL Server"]
  API --> Gemini["IGeminiService / GeminiService<br/>typed HttpClient"]
  Gemini --> GAPI["Google Gemini generateContent"]
```

**HealthApp.Domain** holds entities and enums (`User`, `Person`, `Child`, `Illness`, `Allergy`, `Medicine`, `Reminder`, `Vaccine`, `VaccineSchedule`, `Notification`) and has no project references.

**HealthApp.DataAccess** has `AppDbContext`, a generic repository plus typed repositories, `IUnitOfWork`, and EF Core migrations.

**HealthApp.Business** has application services, request/response DTOs, AutoMapper `MappingProfile`, `GeminiService` / `IGeminiService`, `GeminiHealthService`, and `GeminiApiOptions`.

**HealthApp.API** is the host: `Program.cs` (DI, JWT, CORS, OpenAPI), controllers, `Dockerfile`.

Data flow for CRUD: Controller → Service → Repository / UnitOfWork → DbContext → SQL Server. Entities are not returned from controllers; DTOs are.

---

## Core Healthcare Modules

These modules are **team** deliverables. Controllers live under `HealthApp.API/Controllers`.

- **Users and profiles.** `AuthController`: `POST /api/Auth/register`, `/login`, `/refresh`. Access tokens (~60 minutes) and refresh tokens (~7 days, stored on `User`). Passwords hashed with BCrypt. `UserController` and `PersonsController` cover account and family profiles. A `Person` can be the account owner or a family member and stores name, birth date, gender, optional height/weight, and simple chronic-disease / allergy lists.
- **Illness tracking.** `IllnessesController` — list / filter by person / create / update / delete (`[Authorize]`).
- **Allergy management.** `AllergiesController` — same CRUD shape, including `GET /api/Allergies/person/{personId}`.
- **Medicine reminders.** `MedicinesController` and `RemindersController`. Medicines can have reminder times; reminders may target a user, medicine, or vaccine, with audience grouping (adult / elderly / child).
- **Vaccine schedules.** `VaccinesController` and `ChildrenController`. Creating a child can generate a schedule via `VaccineScheduleGenerator`. Vaccines also attach to a `Person` (adult). Status updates go through `POST /api/Vaccines/{id}/status`.
- **Health metrics.** No separate metrics module. Height, weight, and child physical-info updates (`PUT /api/Children/{id}/physical-info`) sit on profile/child records.
- **Notifications.** `NotificationsController` — `GET` / `POST` `/api/Notifications`. This controller is not marked `[Authorize]`.
- **AI-assisted chat.** `POST /api/Chat` (Gemini wellness chat) and `POST /api/AI/analyze` (JWT-protected helper that asks Gemini to extract structured medicine/reminder JSON). Chat is described in the next section.

`HealthFacilitiesController` is an empty class. `WeatherForecastController` is leftover template code.

---

## Google Gemini API Integration

Chat is implemented as `IGeminiService` / `GeminiService`, registered in `Program.cs` with a **typed HttpClient** and `IOptions<GeminiApiOptions>` bound to the `GeminiApi` config section (`BaseUrl`, `ApiKey`).

```csharp
builder.Services.Configure<GeminiApiOptions>(builder.Configuration.GetSection("GeminiApi"));
builder.Services.AddHttpClient<IGeminiService, GeminiService>();
```

`ChatController` exposes `POST /api/Chat`. Body: `GeminiChatRequestDTO` (`message`). Success body: `GeminiChatResponseDTO` (`response`). Empty or whitespace messages return 400 before Gemini is called.

Flow: the controller calls `ProcessMessageAsync`. The service prepends a Turkish system-style prompt, POSTs JSON `contents.parts.text` to `generativelanguage.googleapis.com` (`gemini-2.5-flash:generateContent` in appsettings), and reads `candidates[0].content.parts[0].text`. The API key is sent as a **query string** `?key=` (trimmed and URL-encoded), not as a header. Failures come back as `Result<T>` and the controller maps them to 400.

The prompt restricts the assistant to health and wellness (general information on sleep, nutrition, exercise, vaccines, medicines, and similar). Off-topic questions are declined. It tells the model not to issue diagnoses or treatment orders and to point to a doctor or emergency services when needed. That is a prompt constraint, not medical validation.

Config troubleshooting that exists in code: refuse a missing key or base URL at service construction; ignore accidental whitespace in the key; avoid a Development appsettings placeholder wiping a real key. In DEBUG the service logs only a key **prefix** — do not treat that as acceptable for shared logs.

A separate `GeminiHealthService` + `AIController` (`POST /api/AI/analyze`, `[Authorize]`) is a team analyze helper, not the public chat endpoint.

Do not commit a real API key. `appsettings.json` contains the placeholder `YOUR_GEMINI_API_KEY`.

---

## REST API and Screenshots

OpenAPI is enabled with `AddOpenApi()` / `MapOpenApi()` in **Development** (`Microsoft.AspNetCore.OpenApi`). The document is served at `/openapi/v1.json`. This repo does not include Swagger UI or Swashbuckle; the screenshots below load that generated document in Swagger UI.

Representative healthcare tags from a local run (`http://127.0.0.1:5105`):

![OpenAPI healthcare endpoints](swagger-openapi-endpoints.webp)

`POST /api/Chat` request body (`GeminiChatRequestDTO`):

![Chat endpoint request schema](swagger-chat-endpoint.webp)

Synthetic local call with an empty message (no personal health data). The controller validates before Gemini:

![Chat empty-message 400](api-chat-validation-response.webp)

```http
POST /api/Chat
{"message": ""}

HTTP 400
{"message": "Lutfen gecerli bir metin girin."}
```

A non-empty chat call with the repository placeholder key reaches Google and returns `API_KEY_INVALID`. That response is not shown here. `GET /api/Illnesses` without a JWT returns 401, as expected.

JSON uses camelCase. DTO names include `RegisterRequestDTO`, `LoginRequestDTO`, `RefreshTokenRequestDTO`, `IllnessCreateDto`, `AllergyCreateDto`, `CreateMedicineDto`, `CreateReminderDto`, `CreateVaccineDto`, `GeminiChatRequestDTO`, `GeminiChatResponseDTO`.

---

## Engineering Team and Contributions

Developed by a four-person academic engineering team at Konya Food and Agriculture University (Computer Engineering Bachelor Capstone Project):

- [Zeki Zafer Aydınlı](https://github.com/zekiaydinli)
- [Emir Ata Karagenç](https://github.com/ONLYPREVIEW)
- [Rümeysa Semiz](https://github.com/rumeysa-semiz)
- [Beyza](https://github.com/777beyza)

User/auth/profile, illness, allergy, medicine, reminder, vaccine, notification, EF Core mapping, and Docker Compose are **collective** team work. Git history shows substantial module work from Emir (`ONLYPREVIEW`), Docker Compose from Rümeysa, and the notification controller from Beyza. No one person owns the whole backend.

### Individual Contributions – Zeki Zafer Aydınlı

Within that team, Zeki’s verified backend work is the Gemini chat integration (commits including `fe25831`, `4fb8dc3`, `b9143ba`, `eaabb9a`; several are co-authored with Cursor):

- Contributed to the modular C# / ASP.NET Core backend (projects target net9.0) in a four-person agile capstone team.
- Integrated the Google Gemini API and implemented the chat service (`GeminiService`, `POST /api/Chat`) with `GeminiChatRequestDTO` / `GeminiChatResponseDTO` for structured JSON exchange.
- Wired an interface-based service (`IGeminiService`) using dependency injection and a typed HttpClient, including configuration (`GeminiApiOptions`) and API-key loading/troubleshooting.
- Restricted the chat assistant to health and wellness topics via a system-style prompt (off-topic refusal; no claim of medical diagnosis).

---

## Technology Stack and Installation

- C# / ASP.NET Core, target framework **net9.0**
- Entity Framework Core with **SQL Server**
- Generic and typed repositories, `IUnitOfWork`
- JWT Bearer + BCrypt
- AutoMapper
- Google Gemini via `HttpClient`
- OpenAPI (`/openapi/v1.json` in Development)
- Docker / Docker Compose (API + SQL Server 2022)

```
HealthApp.sln
HealthApp.API/          # host, controllers, Program.cs, Dockerfile
HealthApp.Business/     # services, DTOs, mappings, Gemini
HealthApp.DataAccess/   # DbContext, repositories, migrations
HealthApp.Domain/       # entities, enums
docker-compose.yml
```

**Local (SDK):**

```bash
git clone https://github.com/zekiaydinli/backend-health-compass.git
cd backend-health-compass
```

On Windows, the default connection string uses SQL Server LocalDB (`HealthAppDb`). On Linux/macOS run SQL Server yourself or use Compose (below) and override `ConnectionStrings__DefaultConnection`. Apply migrations, then run:

```bash
dotnet ef database update --project HealthApp.DataAccess --startup-project HealthApp.API
dotnet run --project HealthApp.API
```

`launchSettings.json` binds **http://localhost:5105**. OpenAPI: `http://localhost:5105/openapi/v1.json` (Development only).

Set the Gemini key **outside** git (user secrets or environment). Do not paste it into `appsettings.json`.

```bash
dotnet user-secrets init --project HealthApp.API
dotnet user-secrets set "GeminiApi:ApiKey" "YOUR_KEY" --project HealthApp.API
# or: export GeminiApi__ApiKey="YOUR_KEY"
```

Replace the development JWT signing key in configuration before any shared deployment. Do not commit real secrets.

**Docker Compose:** `docker compose up --build` starts SQL Server on port 1433 and the API on **8080**. The Compose file injects the SQL connection string; it does not inject a Gemini key. Add `GeminiApi__ApiKey` to the `api` service environment locally. Change the Compose SQL password if this is more than a private lab.

---

## Limitations and Future Improvements

This is a student healthcare **prototype**. Prompt text and CRUD records are not clinical decision support. CORS allows any origin in this codebase. `POST /api/Chat` is unauthenticated. JWT and SQL passwords currently live in committed config/Compose files as development placeholders. DEBUG Gemini logging prints a key prefix. `HealthFacilitiesController` is unimplemented. There is no test project. Restore may warn about AutoMapper 16.1.1 advisories.

Useful follow-ups: protect Chat with JWT; keep secrets only in user-secrets/environment; add Swagger UI or Scalar to the host; tests; implement or remove health-facility and weather-forecast leftovers; tighten CORS; stop logging key prefixes.
