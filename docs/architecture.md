# Architecture

GOB-ID is the shared identity and access layer for government applications: one sign-on, one administration of organizations, users, roles, permissions and access policies, reused by every connected system.

- [Components](#components)
- [Context](#context)
- [Main flows](#main-flows)
- [Design decisions](#design-decisions)
- [Technology summary](#technology-summary)
- [Known limitations](#known-limitations)

## Components

| Component | Folder | Technology | Responsibility |
|---|---|---|---|
| GOB-ID web | `GobID-FrontEnd/` | Angular 20 | Sign-in pages for every application; administration console |
| GOB-ID API | `GobID-BackEnd/` | ASP.NET Core 8 | Authentication, tokens, sessions, RBAC and ABAC, administration API |
| GOB-ID database | `GobID-DB/` | SQL Server (scripts and stored procedures) | Organizations, applications, users, roles, permissions, policies, sessions, audit |
| IdentityHub API | `IdentityHub-BackEnd/` | ASP.NET Core 10, EF Core | Shared registry of persons and legal entities |
| IdentityHub database | `IdentityHub-BackEnd/application/Migrations` | SQL Server (EF Core migrations) | Persons and legal entities |

External systems: **PDS** (organizational structure, positions, localities), a **document service** (profile photos), **Microsoft Graph** (email) and **Exceptionless** (error tracking), all optional except PDS for the staff and position screens.

## Context

```mermaid
flowchart LR
    user([User's browser])
    subgraph clients[Client applications]
      bf[Bot Factory]
      pds[PDS]
      other[Other systems]
    end
    subgraph gobid[GOB-ID platform]
      web[GOB-ID web<br/>sign-in + console]
      api[GOB-ID API<br/>.NET 8]
      db[(GOB-ID DB)]
      ih[IdentityHub API<br/>.NET 10<br/>internal only]
      ihdb[(IdentityHub DB)]
    end
    msgraph[Microsoft Graph]

    user -- signs in --> web
    user -- uses --> clients
    clients -- redirect to sign-in --> web
    clients -- code exchange, refresh, M2M --> api
    web -- /api/v1 --> api
    api --> db
    api --> ih --> ihdb
    api <-- M2M --> pds
    api --> msgraph
```

## Main flows

### Sign-in of a client application (authorization code)

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant C as Client app (backend)
    participant W as GOB-ID web
    participant A as GOB-ID API
    B->>C: open the application
    C-->>B: redirect to {web}/app/{applicationId}/login
    B->>W: sign-in page
    W->>A: GET public/application/{applicationId}
    B->>W: email + password
    W->>A: POST Auth (credentials, applicationId)
    A-->>W: code + installations the user can enter (+ ABAC result)
    W-->>B: redirect to {redirect_url}?code=…&orgAppId=…
    B->>C: callback with code
    C->>A: POST Auth/token {code, redirectUri, organizationApplicationId}
    A-->>C: accessToken (JWT, 1 h) + refresh token cookie
    C->>C: validate JWT with the application secret, read permissions
```

### Request to the GOB-ID API

```mermaid
sequenceDiagram
    participant W as Console / client
    participant M as Middlewares
    participant K as Controller
    participant D as Database
    W->>M: Bearer token
    M->>M: JWT signature (per-application key), issuer, audience, expiry
    M->>D: ABAC policies of the user's access
    M->>K: allowed
    K->>D: session active?
    K->>D: effective permissions of the user in the installation
    K->>D: stored procedure / EF query
    K-->>W: { succeeded, data, ... }
```

### Machine to machine

A service authenticates with a credential (id and secret) at `POST Auth/app/token` and calls APIs with the M2M token; the token carries the permissions granted to that credential in one installation. GOB-ID itself uses this flow to call PDS, and PDS to call GOB-ID.

## Design decisions

| Decision | Why |
|---|---|
| **Authorization code flow** with a code bound to the registered `redirect_url` | The password never reaches client applications; tokens are issued to the client's backend, not through the browser's URL. |
| **One signing key per application**, derived from a master key (HS256) | Each application validates its tokens locally without a call to GOB-ID and without being able to forge another application's tokens. No key storage per application. |
| **Session check and live permissions** on every GOB-ID API request | Revoking a session or a role takes effect immediately in the administration API. |
| **ABAC on every request and refresh** | Policies by IP range and time window apply during the session, not only at sign-in. |
| **Organization → installation → roles** model | The same application can have different roles and users in each institution; tokens carry the chosen organization. |
| **Stored procedures** for most business data | Inherited from the original design: logic and paging close to the data, JSON in and out. New tables managed only by the API use EF Core. |
| **IdentityHub as a separate service** | One registry of persons and legal entities reused across systems, independent of who has accounts. |
| **Refresh token in an HttpOnly cookie**, access token in `sessionStorage` | The long-lived token is not readable by scripts; the access token is per tab and short-lived. |

## Technology summary

| Layer | Stack |
|---|---|
| Web | Angular 20 (standalone, zoneless), Tailwind CSS 4, `@public-intelligence/ui-core`, Transloco (13 languages for public pages) |
| API | ASP.NET Core 8, API versioning, Swagger, JWT bearer (HS256), Dapper + EF Core 8, AutoMapper, BCrypt, Microsoft Graph, Exceptionless |
| IdentityHub | ASP.NET Core 10, EF Core 10 with migrations, OpenAPI + Scalar, health checks |
| Data | SQL Server 2019+ or Azure SQL |
| Hosting (reference) | Docker images behind an nginx TLS proxy (see [deployment.md](deployment.md)) |

## Known limitations

These are part of the current design and are documented so operators can plan around them:

- **IdentityHub has no authentication.** It must stay on an internal network (see [security.md](security.md#network-exposure)).
- **Symmetric tokens (HS256).** Client applications receive a secret, not a public key; anyone holding an application's secret can create tokens for that application. Asymmetric signing (RS256/ES256 with a JWKS endpoint) would remove that.
- **No automated tests** in the repository yet.
- **Console texts are in Spanish only;** public pages are translated.
- **The forwarded-headers middleware is placed last** in the pipeline: behind a proxy, enable it with `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true`.
- **Swagger and the detailed error page are enabled in every environment:** the proxy must publish only `/api/` and block `/swagger`.
- **Email is Microsoft Graph only;** SMTP packages are present but not wired.
- **The GOB-ID application id is fixed** (`DF7FF72A-5321-F111-B7F2-6045BDB142AD`) in `upsert_organization` and in the web environment files.
