# IdentityHub

ASP.NET Core 10 API in [`IdentityHub-BackEnd/`](../IdentityHub-BackEnd/README.md). It is a shared registry of **persons** (by national id, *cédula*) and **legal entities** (by tax id, *RNC*). GOB-ID uses it to identify the person behind a user; its data is not separated by organization.

> **IdentityHub has no authentication.** Every endpoint, including those that create and modify records, is anonymous. Run it only on an internal network reachable by the GOB-ID API (and other trusted backends), never published to the internet. The browser never calls it: the GOB-ID console reaches it through the GOB-ID API.

- [Solution structure](#solution-structure)
- [Endpoints](#endpoints)
- [Data model](#data-model)
- [Patterns in the code](#patterns-in-the-code)
- [Database and migrations](#database-and-migrations)
- [Configuration](#configuration)
- [Run](#run)

## Solution structure

```
IdentityHub-BackEnd/
  IdentityHub.sln
  IdentityHub/            Web API: Program.cs, controllers, route slugify transformer, local Key Vault loader
  IdentityHub.Service/    Services (PersonServices, LegalEntityServices, PaginationService) and AutoMapper profile
  application/            EF Core: IdentityHubDbContext, generic repository, unit of work, interceptors, migrations
  domain/                 Models (Person, LegalEntity), DTOs, enums and the Result / HttpResult types
```

All projects target `net10.0`. Main packages: EF Core SQL Server 10, AutoMapper 16, `Microsoft.AspNetCore.OpenApi` and `Scalar.AspNetCore`, EF Core health checks.

## Endpoints

Routes are lowercase and not versioned.

| Method | Path | Description |
|---|---|---|
| GET | `/api/person?pageNumber&pageSize&search&status` | Paged list. `search` matches the start of first name, last name or id number, accent- and case-insensitive. |
| GET | `/api/person/{id}` | Person by id |
| GET | `/api/person/cedula/{cedula}` | Person by national id number (404 if missing) |
| POST | `/api/person` | Create (id number and email must be unique) |
| PATCH | `/api/person/{id}` | Partial update |
| PATCH | `/api/person/{id}/profile-photo` | Set `ProfilePhotoId` (the photo itself lives in the document service) |
| POST | `/api/person/bulk` | Persons by a list of ids (body: `Guid[]`) |
| POST | `/api/person/search?searchTerm&pageNumber&pageSize` | Search, optionally restricted to a list of ids (body: `Guid[]`) |
| GET | `/api/organization?pageNumber&pageSize&search&status` | Paged list of legal entities |
| GET | `/api/organization/{id}` | Legal entity by id |
| GET | `/api/organization/rnc/{identificationNumber}` | Legal entity by RNC |
| POST | `/api/organization` | Create (legal name, social name and RNC must be unique) |
| PATCH | `/api/organization/{id}` | Partial update |
| GET | `/health` | Health check, including the database |

There are no delete endpoints.

**Pagination.** Lists return only the items in the body. The paging data is in headers: `X-Current-Page`, `X-Page-Size`, `X-Page-Count`, `X-Total` and `Link` (`first`, `last`, `next`, `prev`). Defaults: page 1, 20 items.

**Errors** return the status code with `{ "title": "...", "detail": { "<field>": ["..."] } }`.

## Data model

| Table | Entity | Fields |
|---|---|---|
| `persons` | `Person` | `Id`, `FirstName`, `LastName`, `IdentificationNumber` (unique), `Birthdate`, `Email` (unique), `EmailConfirmed`, `PhoneNumber`, `PhoneNumberConfirmed`, `IsExternal`, `Gender`, `Status`, `ProfilePhotoId` |
| `legalentities` | `LegalEntity` | `Id`, `LegalName`, `SocialName`, `IdentificationNumber` (RNC), `Email`, `PhoneNumber`, `Type`, `StatusDGII`, `Status` (names, RNC and email unique) |

- Enums are stored as integers and serialized as strings in JSON: `Status` = `Suspended` (0), `Active` (1), `Inactive` (2); `Gender` = `Male` (0), `Female` (1), `Other` (2).
- The model uses the accent- and case-insensitive collation `SQL_Latin1_General_CP1_CI_AI`.
- GOB-ID links to these records by id: `users.personnel_id` and `personnel.person_id` hold a person id, and `organizations.legal_entity_id` a legal-entity id.

## Patterns in the code

- **Controller → service → repository.** Controllers call `IPersonServices` or `IOrganizationServices`; services use `IRepository<T>` (`GenericRepository<T>` over EF Core) and AutoMapper.
- **Result types.** Services return `IHttpResult<T>`: success with a value, or failure with a status code and an `ErrorDto`. Controllers translate it into the HTTP response.
- **Partial updates.** `PATCH` maps only the fields sent (null and blank values are ignored).
- **Unit of work.** `IUnitOfWork<IdentityHubDbContext>` exposes explicit transactions; repositories currently save directly.
- **Soft delete.** `SoftDeleteInterceptor` and `ISoftDeletable` exist but no entity uses them yet.

Some DTOs in `domain/DTOs` (area types, organizational structures, positions, personnel positions, user organizations), `WeatherForecast.cs` and `IdentityHub.http` are leftovers from the project template or earlier designs; no endpoint uses them.

## Database and migrations

The schema is managed with EF Core migrations in `application/Migrations` (15 migrations, March to July 2026). The API **does not** apply migrations on startup.

```bash
dotnet tool install --global dotnet-ef        # once
cd IdentityHub-BackEnd
dotnet ef database update --project application --startup-project IdentityHub
```

To change the model: edit the entity and its configuration in `IdentityHubDbContext`, then

```bash
dotnet ef migrations add <Name> --project application --startup-project IdentityHub
```

For servers without the SDK, generate an idempotent script (`dotnet ef migrations script --idempotent`) or a migration bundle (`dotnet ef migrations bundle`) and run it with a backup taken first.

The migration `AddFullTextSearchToPersons` creates a full-text catalog and index on `persons` (first name, last name, id number). **The SQL Server instance needs the Full-Text Search feature installed.** The current search code does not use it yet.

## Configuration

`IdentityHub/appsettings.json`:

| Key | Description |
|---|---|
| `ConnectionStrings:DefaultConnection` | **Secret.** SQL Server connection string. The API refuses to start without it. |
| `AllowedClientOrigins` | CORS origins list (the CORS middleware is not enabled in the pipeline; server-to-server calls do not need it). |
| `Jwt:*`, `ClientBaseUrl` | Present in the file but not read by the code. |

- Locally, set the connection string with user secrets (`dotnet user-secrets set --project IdentityHub "ConnectionStrings:DefaultConnection" "<connection string>"`).
- In a server, use the environment variable `ConnectionStrings__DefaultConnection` or a secret store.
- Optionally, in Development only, the API can read the connection string from Azure Key Vault when `KeyVault:LocalUri` is set in user secrets (`SecretosDelVaultLocal.cs` maps the vault secret `identityhub-sql-defaultconnection`).

## Run

```bash
cd IdentityHub-BackEnd
dotnet run --project IdentityHub      # http://localhost:5135 (https://localhost:7246)
```

In Development it serves the OpenAPI document at `/openapi/v1.json` and an interactive reference at `/scalar/v1`. Outside Development, neither is published.

Point the GOB-ID API to it with `PersonApiSettings:BaseUrl` (for example `http://localhost:5135/api/`).
