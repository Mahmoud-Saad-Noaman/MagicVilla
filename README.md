# MagicVilla

A villa booking project built as two ASP.NET Core 8 applications: a versioned REST API secured with JWT, and an MVC client that consumes it.

## Overview

MagicVilla is a two part solution. `MagicVilla_VillaAPI` is the backend: villas, villa numbers (the individual rooms of a villa), user registration and login, and a JWT protected admin surface. `MagicVilla_Web` is a server rendered MVC client that talks to the API through typed `HttpClient` services, keeps the JWT in session and renders the villa and villa number screens.

A third project, `MagicVilla_Utility`, holds the shared constants used by the client (`SD.ApiType` and the session token key).

## Features

### API

- Villa endpoints: list, get by id, create, update, delete, and a JSON Patch partial update.
- Villa list supports an occupancy filter, an in-memory name search, and pagination with the paging details returned in the `X-Pagination` response header.
- Villa numbers: list, get by id, create, update, delete, with a duplicate room number check and a check that the parent villa exists.
- API versioning with `Microsoft.AspNetCore.Mvc.Versioning`: v1 controllers, a v2 `VillaNumberAPI` controller on `api/v2/...`, default version 1.0 and the supported versions reported in the response headers.
- Response caching profile of 30 seconds on the villa list, and both JSON and XML output formatters.
- Swagger UI with separate v1 and v2 documents and a Bearer token field.
- Users: `POST /api/v1/UsersAuth/register` and `POST /api/v1/UsersAuth/login`. Login returns a JWT that carries the user role claim. The first account registered gets the `admin` role, and `admin` and `customer` roles are created on the fly.
- Admin only writes on villas and villa numbers (`[Authorize(Roles = "admin")]`).
- Every action returns a consistent `APIResponse` envelope with success flag, status code, result and error messages.

### Web client

- Home page, villa catalogue and villa detail pages.
- Admin only screens for creating, updating and deleting villas.
- Villa number screens (list, create, update, delete) with view models for the forms.
- Login and register pages that call the API, store the returned token in session, and forward it as a Bearer token on later calls.
- Cookie authentication on the web side with a 30 minute sliding expiry, an access denied page and a login path under `/Auth`.
- Bootstrap based Razor views with client side validation and a notification partial for success and error messages.

## Architecture

```
MagicVilla_Web (MVC, cookies, session)  ──HTTP + Bearer JWT──►  MagicVilla_VillaAPI
        │                                                              │
        └──────────────► MagicVilla_Utility (shared constants) ◄───────┘
                                                                       │
                                                            EF Core + SQL Server
```

- **Repository pattern**: a generic `Repository<T>` with `GetAsync`, `GetAllAsync` (filter, includes, pagination), `CreateAsync`, `RemoveAsync` and `SaveAsync`, plus `VillaRepository`, `VillaNumberRepository` and `UserRepository` behind interfaces.
- **DTOs and mapping**: separate create, update and read DTOs per entity, mapped with AutoMapper (`MappingConfig`).
- **Auth**: ASP.NET Core Identity stores users; `UserRepository` issues the JWT signed with `ApiSettings:Secret` and puts the role into a `ClaimTypes.Role` claim.
- **Client side services**: `BaseService` builds the `HttpRequestMessage` from an `APIRequest` (URL, verb, body, token) and deserializes into the expected type, and `VillaService`, `VillaNumberService` and `AuthService` call the versioned endpoints under `ServiceUrls:VillaAPI`.

## Tech Stack

- .NET 8, ASP.NET Core Web API and MVC
- Entity Framework Core 8 with SQL Server
- ASP.NET Core Identity, JWT Bearer authentication
- AutoMapper 11, Newtonsoft.Json and `Microsoft.AspNetCore.JsonPatch`
- `Microsoft.AspNetCore.Mvc.Versioning` 5.1 with the API explorer
- Swashbuckle 6.6
- Bootstrap and jQuery for the Razor views

## Project Structure

```
MagicVilla/
├── MagicVilla_VillaAPI/
│   ├── Controllers/
│   │   ├── UsersController.cs
│   │   ├── v1/                 # VillaAPIController, VillaNumberAPIController
│   │   └── v2/                 # VillaNumberAPIController (v2)
│   ├── Data/                   # ApplicationDbContext
│   ├── Models/                 # Villa, VillaNumber, ApplicationUser, APIResponse, Pagination
│   ├── Models/Dto/             # create, update and read DTOs
│   ├── Repository/             # generic and per-entity repositories
│   └── Migrations/
├── MagicVilla_Web/
│   ├── Controllers/            # Home, Villa, VillaNumber, Auth
│   ├── Models/                 # APIRequest, APIResponse, view models
│   ├── Services/               # BaseService, VillaService, VillaNumberService, AuthService
│   └── Views/                  # Razor views for villas, villa numbers and auth
├── MagicVilla_Utility/
│   └── SD.cs                   # API verb enum and session token key
└── MagicVilla.sln
```

## Getting Started

### Prerequisites

- .NET 8 SDK
- SQL Server or LocalDB
- Visual Studio 2022 or the .NET CLI with `dotnet-ef`

### 1. Clone

```bash
git clone https://github.com/Mahmoud-Saad-Noaman/MagicVilla.git
cd MagicVilla
```

### 2. Configure the API

`MagicVilla_VillaAPI/appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultSQLConnection": "Server=(localdb)\\MSSQLLocalDB;Database=Magic_VillaAPI;TrustServerCertificate=True;Trusted_Connection=True;MultipleActiveResultSets=true"
},
"ApiSettings": {
  "Secret": "REPLACE_WITH_A_LONG_RANDOM_SECRET_AT_LEAST_32_CHARS"
}
```

### 3. Create the database

```bash
dotnet ef database update --project MagicVilla_VillaAPI
```

### 4. Run the API

```bash
dotnet run --project MagicVilla_VillaAPI
```

Swagger: `https://localhost:<port>/swagger`, with the v1 and v2 documents listed.

### 5. Create the first admin

Register an account through `POST /api/v1/UsersAuth/register` (or through the web client's register page). The first account created gets the `admin` role, which the villa and villa number write endpoints require.

### 6. Run the web client

`MagicVilla_Web/appsettings.json` points at the API:

```json
"ServiceUrls": {
  "VillaAPI": "http://localhost:5077"
}
```

Set that to the URL your API is actually listening on, then:

```bash
dotnet run --project MagicVilla_Web
```

Log in with the account you registered. The villa create, update and delete screens only appear for the admin role.

<!-- ## Screenshots -->

<!-- TODO: add screenshot of the Swagger page with v1 and v2 -->
<!-- TODO: add screenshot of the villa list page -->
<!-- TODO: add screenshot of the villa create form -->
<!-- TODO: add screenshot of the login page -->

## Author

**Mahmoud Noaman** ([GitHub](https://github.com/Mahmoud-Saad-Noaman))

<!-- ## License -->

<!-- TODO: add a LICENSE file (MIT is a common choice) and name it here -->
