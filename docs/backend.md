# Backend (GOB-ID API)

ASP.NET Core 8 API in [`GobID-BackEnd/`](../GobID-BackEnd/README.md). It signs users in, issues and refreshes tokens, evaluates access policies and serves the administration console.

- [Solution structure](#solution-structure)
- [Request pipeline](#request-pipeline)
- [Authentication](#authentication)
- [Authorization](#authorization)
- [Endpoints](#endpoints)
- [Data access](#data-access)
- [Errors and responses](#errors-and-responses)
- [External services](#external-services)
- [Email](#email)
- [Logging and audit](#logging-and-audit)
- [How to add an endpoint](#how-to-add-an-endpoint)

## Solution structure

`API_GOBID.sln`, four projects, layered:

```
GOBID.Api/              Web layer
  Program.cs              host, optional local Key Vault for development
  Startup.cs              services and middleware pipeline
  Controllers/            one controller per resource; all inherit Base/OwnBaseController
  Middlewares/            PolicyEnforcementMiddleware, LogsAndErrorHandlerMiddleware
  Infrastructure/         Swagger options, local Key Vault secret mapping
  appsettings.json        non-secret settings; secrets are empty strings
  secrets.example.json    names of the secret keys, without values
GOBID.Aplication/       Application layer (folder name kept as is; project GOBID.Application)
  DTOs/                   request and stored-procedure result shapes
  ViewModels/             response shapes
  Interfaces/Services/    one interface per service
  Mapping/BaseMappings.cs AutoMapper profile (DTO → view model)
  Wrappers/               Response<T>, PagedResponse<T>
  Security/               OrganizationScope
  Exceptions/             ApiException, ApiValidationException
GOBID.Domain/           Entities (EF Core), one class per table
GOBID.Infrastructure/   Implementation
  Services/               business logic (AuthService, UserService, RoleService, ...)
  Data/                   PrincipalContext (EF Core) and its model configuration
  Security/               AppJwtSigningKeyResolver, SecretHasher (BCrypt)
  Configuration/          ConfigurationGuards (fail on missing required settings)
  Settings/               typed settings (Graph mail, PDS)
  Templates/Emails/       HTML email templates, copied to the output
Scripts/                ad hoc SQL (outdated; see database.md)
docs/                   notes on secret handling (local setup and rules)
```

Dependencies flow `Api → Application ← Infrastructure → Domain`; `Startup` wires everything with `AddApplicationLayer()` and `AddPersistenceInfraestructure()`.

Main packages: Microsoft.AspNetCore.Mvc.Versioning 5, Swashbuckle 6.5, Newtonsoft.Json (MVC serializer), EF Core 8 SQL Server, Dapper 2.1, AutoMapper 16, BCrypt.Net-Next 4, System.IdentityModel.Tokens.Jwt 8, Microsoft.Graph 5, Exceptionless 4, Azure.Identity.

## Request pipeline

`Startup.Configure`, in order:

1. Developer exception page.
2. Swagger and Swagger UI (`/swagger`).
3. HTTPS redirection.
4. Routing.
5. CORS: default policy with the origins in `AllowedClientOrigins`, any header and method, **with credentials** (needed for the refresh-token cookie).
6. Authentication (JWT bearer).
7. Authorization.
8. `PolicyEnforcementMiddleware`: re-evaluates the ABAC policies on every authenticated user request.
9. `LogsAndErrorHandlerMiddleware`: correlation id, request log, audit of 401/403, exception to JSON.
10. Controllers.
11. Forwarded headers (`X-Forwarded-For`, `X-Forwarded-Proto`).

> Because the forwarded-headers middleware is registered last, it has no effect in that position. Behind a reverse proxy, set `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true` (see [deployment.md](deployment.md)) and make the proxy **overwrite** `X-Forwarded-For` with the client address. The code that reads the client IP (sign-in, ABAC, audit) takes it from `X-Forwarded-For`.

> The developer exception page and Swagger are enabled in every environment. In a server, **publish only `/api/` through the proxy and block `/swagger`** (the reference proxy configuration does this).

## Authentication

### JWT bearer validation

- `ValidateIssuer` against `Jwt:Issuer`, `ValidateAudience` against `Jwt:Audience`, lifetime with zero clock skew, and signature.
- **Signing key resolution** (`AppJwtSigningKeyResolver`): every token GOB-ID issues has `kid = app:{applicationId}` and is signed with that application's key. The resolver derives the key from the `kid`; tokens without such a `kid` are checked with `Jwt:AppKey`. Derived keys are cached in memory for `Jwt:AppKeyCacheMinutes` (default 5).
- Key derivation is described in [security.md](security.md#token-signing-keys).

### Session check

`OwnBaseController` is both the base class of every controller and an action filter. For any authenticated **user** token it requires a `session_id` claim whose `user_sessions` row is active and not past its absolute expiry; otherwise it answers 401. Revoking a session from the console therefore invalidates its access tokens immediately, not only at expiry. M2M tokens (`is_service_account = "true"`) skip this check.

### Flows in `AuthService`

| Flow | Endpoint | Summary |
|---|---|---|
| Sign-in | `POST /api/v1/Auth` | Verifies the BCrypt password (`read_authenticate_user`), requires a confirmed email when confirmation is pending, lists the installations the user can enter (`read_user_org_apps`) with their ABAC result, and returns a single-use authorization code. |
| Code exchange | `POST /api/v1/Auth/token` | Validates the code (hash, not used, not expired, same `redirectUri`), evaluates ABAC for the chosen installation, computes the effective permissions (roles plus roles of the user's position), issues the access token and sets the refresh token cookie. |
| Refresh | `POST /api/v1/Auth/refresh` | Reads the `refreshToken` cookie, checks token and session, re-evaluates ABAC and rotates the refresh token. |
| Sign-out | `POST /api/v1/Auth/logout` | Revokes the refresh token and deactivates the session. |
| Forgot / reset password | `POST forgot-password`, `POST reset-password` | Emails a 30-minute reset link; always answers the same message whether or not the email exists. |
| Confirm email | `POST confirm-email` | Validates the 24-hour confirmation token and marks the email confirmed. |
| M2M token | `POST /api/v1/Auth/app/token` | Client credentials: credential id and secret (BCrypt); returns access and refresh tokens in the body. Throttled to 5 failures per IP per 15 minutes. |
| M2M refresh | `POST /api/v1/Auth/app/refresh` | Rotates the M2M refresh token, checking that credential and installation are still active. |
| Token checks | `POST app/validate`, `GET validate/{token}`, `GET personnel/{token}` | Validate a token and, for `personnel`, return the person behind it. |

Lifetimes (defaults in `appsettings.json`):

| What | Setting | Default |
|---|---|---|
| Authorization code | fixed in code | 5 minutes |
| Access token (user and M2M) | `Jwt:AccessTokenExpiryHours` | 1 hour |
| Refresh token, normal device | `Session:RefreshTokenExpiryDays` | 7 days |
| Refresh token, trusted device | `Session:TrustedDeviceExpiryDays` | 30 days |
| Session absolute expiry (trusted device) | `Session:AbsoluteExpiryDays` | 30 days |
| M2M refresh token / session | `M2M:RefreshTokenExpiryDays`, `M2M:SessionAbsoluteExpiryDays` | 30 days |
| Password reset token | `Jwt:PasswordResetTokenExpiryMinutes` | 30 minutes |
| Email confirmation token | `Jwt:EmailConfirmationTokenExpiryHours` | 24 hours |

The refresh-token cookie is `refreshToken`: `HttpOnly`, `Secure`, `SameSite=None`, 7 days.

Access token claims:

| Claim | User token | M2M token |
|---|---|---|
| `sub` | user id | credential id |
| `application_id`, `organization_application_id`, `organization_id` | ✓ | ✓ |
| `organization_name`, `organization_acronym`, `role_name`, `role_id`, `user_application_id` | ✓ (when an installation was chosen) | — |
| `person_id`, `personnel_id`, `person_full_name` | ✓ | — |
| `permissions` | JSON array of permission codes, as a string | same |
| `session_id` | ✓ | — |
| `is_service_account` | — | `"true"` |
| `gobid_logo_url` | ✓ | ✓ |

When the user signs in from a device without an existing session (same user, application, IP and user agent), GOB-ID emails a "new sign-in" notice.

## Authorization

GOB-ID has no ASP.NET authorization policies. Each action checks permission codes itself, with helpers from `OwnBaseController`:

```csharp
var permissions = await GetPermissionFromTokenAsync();
if (!permissions.Any()) return Unauthorized("No se pudo obtener el permiso desde el token.");
if (!permissions.Contains("edit_user"))
    return StatusCode(403, new Response<object>(null!, "No tienes permiso para realizar esta acción."));
```

- **User tokens:** `GetPermissionFromTokenAsync` ignores the `permissions` claim and reads the **current** effective permissions from the database (`read_user_effective_claims` for the user and the token's installation). Removing a role takes effect on the next request.
- **M2M tokens:** the permissions are read from the token claim.
- `HasPermissionOrSuperAdmin(permissions, code)` accepts the code or `super_admin`.
- **Organization scope.** A user with `admin_local` is limited to the organization in the token (`organization_id`) on the user, organization, installation and dashboard endpoints. `OrganizationScope.CanAccessOrganization` centralizes the rule for cross-organization reads (`super_admin`, same organization, or the calling application installed in the requested organization).
- **ABAC.** `PolicyEnforcementMiddleware` evaluates the user's policies on each request that carries a `user_application_id`. A denial revokes the session and answers 403 with the reason.

### Permission codes used by the API

| Area | Codes |
|---|---|
| Global | `super_admin`, `admin_local` |
| Organizations | `list_org`, `edit_organizations`, `delete_organizations` |
| Applications, access types, permissions, roles, positions | `list_applications`, `edit_applications`, `delete_applications` |
| Installations (org_app) | `list_org_app`, `edit_org_app`, `delete_org_app` |
| Users and user roles | `list_user`, `edit_user`, `delete_user` |
| User access (user_app) | `list_user_app`, `edit_user_app`, `delete_user_app` |
| Policies and policy types | `list_policy`, `edit_policy`, `delete_policy` |
| Staff | `list_personnel`, `edit_personnel` |
| IdentityHub | `list_person`, `edit_person`, `list_le`, `edit_le` |
| Machine-to-machine | `access:M2M` |

The console menu also uses view codes (`view_org`, `view_app`, ...; see [frontend.md](frontend.md#permissions-in-the-ui)). All of them are rows in `claims` for the GOB-ID application and must exist in the database (see [installation.md](installation.md#3-load-the-minimum-data)).

## Endpoints

All routes are under `/api/v1/` (URL versioning; `v1` is the only version). Swagger lists every endpoint with its schema. Summary by controller:

| Controller (route) | Purpose | Permissions |
|---|---|---|
| `Auth` | Sign-in, tokens, passwords, email confirmation, sessions | Anonymous for the flows; `super_admin` for session administration and `app-secret/{appId}` |
| `public`, `public/application/{appId}`, `public/identityHub/...` | Self-registration, application branding for the sign-in page, public lookups | Anonymous |
| `Organization` | Organizations and contacts | `list_org`, `edit_organizations`, `delete_organizations` |
| `Application` | Applications; `generate-string/{appId}` regenerates the signing value; `duplicate` | `list_applications`, `edit_applications`, `delete_applications` |
| `applications/{applicationId}/credentials` | M2M credentials | Authenticated |
| `credentials/{appCredentialId}/roles` | Roles granted to an M2M credential | Authenticated |
| `OrganizationApplication` | Installations of applications in organizations | `list_org_app`, `edit_org_app`, `delete_org_app` |
| `AccessType`, `ApplicationAccess` | Access mechanisms per installation | `*_applications` |
| `Claim` | Permission codes of an application | `*_applications` |
| `Role`, `RoleClaim` | Roles and their permissions; roles by structure or position | `*_applications` (some reads also accept M2M) |
| `User`, `UserRole` | Users, status, password, organizations, roles | `list_user`, `edit_user`, `delete_user` (some reads for M2M) |
| `UserApplication` | A user's access to installations | `*_user_app` |
| `Policy`, `PolicyType`, `UserApplicationPolicy` | ABAC policies and assignments | `*_policy` or `super_admin` |
| `Personnel` | Staff, supervisors, subordinates (used by other systems through M2M) | `list_personnel` (M2M), `edit_personnel` |
| `Position` | Positions, read from PDS | `list_applications` or `super_admin` |
| `identityHub/Person`, `identityHub/LegalEntity` | Persons and legal entities, proxied to IdentityHub; profile photos through the document service | `list_person`, `edit_person`, `list_le`, `edit_le` |
| `DashBoard` | Metrics and monthly sign-ins | Any permission; `admin_local` sees its organization |

## Data access

Two styles live side by side (see [database.md](database.md#how-the-api-reaches-the-database)):

**Stored procedures with Dapper.** The typical service (`RoleService`, `OrganizationService`, ...):

1. receives an `IDbConnection`, `IMapper` and `PrincipalContext`;
2. serializes the filter or payload to snake_case JSON (Newtonsoft `SnakeCaseNamingStrategy`);
3. calls the procedure:

   ```csharp
   var json = await _connection.QueryFirstOrDefaultAsync<string>(
       "read_roles",
       new { page_number, page_size, filter = filterJson },
       commandType: CommandType.StoredProcedure);
   ```

4. deserializes `ResultWrapper<RoleDto>` (`data`, `totalTally`, `currentPage`, `totalPages`, `pageSize`) and maps it to the view model with AutoMapper;
5. returns `Response<T>` or `PagedResponse<T>`. Page size defaults to 50, maximum 100.

**EF Core** with `PrincipalContext` (27 entity sets, configured in `Data/Configuration/ModelsConfiguration.cs`) for sessions, tokens, credentials, policies and audit.

Notes:

- `GOBID.Domain/Entities/gobIDContext.cs` is a generated context kept for reference; the API uses `PrincipalContext`.
- `connectionStrings:secondaryDb` is an optional second connection used only by `UserService` for legacy staff lookups. Leave it empty if you do not have that database.
- `ApiSettings:BaseUrl` and `ApiSettings:AuthorizationToken` configure an optional national-id lookup service used as a fallback when a person is not found. Leave them empty if not available.

## Errors and responses

Every endpoint returns the same wrapper:

```json
{ "succeeded": true, "message": "…", "errors": [], "data": { }, "statusCode": null }
```

Paged lists add `pageNumber`, `pageSize`, `totalCount` and `totalPages`.

- Services catch most errors and return `Response(message, succeeded: false)`; controllers translate it to 400, 401, 403 or 404.
- Uncaught exceptions are handled by `LogsAndErrorHandlerMiddleware`: `ApiException` and `ApiValidationException` → 400, `KeyNotFoundException` → 404, anything else → 500, always as the JSON wrapper.
- Stored procedure errors (`THROW 51000` with a JSON message) reach the service as `SqlException` and become a failed response.
- Messages are in Spanish.

## External services

| Service | Settings | Used for | Auth |
|---|---|---|---|
| **IdentityHub** | `PersonApiSettings:BaseUrl` (ends in `/api/`) | Persons and legal entities; full names in tokens and lists. Searches are split in batches of 100 ids. | None (internal network) |
| **PDS** | `PdsApiSettings:BaseUrl`, `M2MClientId`, `M2MClientSecret` (required) | Positions, organizational structure, supervisors and localities (`m2m/...` routes) | GOB-ID issues its own M2M token in-process and caches it |
| **Document service (DMS)** | `DmsApiSettings:BaseUrl`, `clientId`, `clientSecret`, `EnvironmentId` (optional) | Profile photos. If incomplete, photos are disabled and a warning is logged. | M2M token |
| **Microsoft Graph** | `GraphMailSettings:*` | Email | Client credentials of an Entra ID application with `Mail.Send` |
| **Exceptionless** | `Exceptionless:ApiKey` (optional) | Logs and errors | API key |

`PdsApiSettings:M2MClientSecret` is required at startup by `ConfigurationGuards`: if PDS is not deployed yet, set a non-empty placeholder; only the PDS screens (positions, structures, localities) will fail.

## Email

- Sent through Microsoft Graph only (`Users[FromEmail].SendMail`). `SmtpSettings` and the SMTP packages are present but not wired.
- Templates in `GOBID.Infrastructure/Templates/Emails/`, with `{{Property}}` placeholders:

| Template | When |
|---|---|
| `ConfirmEmail` | Self-registration or email confirmation pending |
| `ResetPassword` | Forgot password |
| `NewDevice` | Sign-in from a new device |
| `SendPassword` | Credentials sent to a user created by an administrator |

- Links are built from `ClientBaseUrl` (email confirmation: `{ClientBaseUrl}/verify/email?token=`) and `Frontend:BaseUrl` or `Frontend:ResetPasswordUrl` (reset: `/app/{appId}/change-password?token=`). Set them to the public URL of the GOB-ID web application.
- Sending failures are logged and do not break sign-in.
- `GET /api/v1/Auth/smtp-test` sends a test message to `FromEmail`. Keep it blocked at the proxy in servers.

## Logging and audit

- **Correlation id:** `X-Correlation-Id` is read from the request or generated, and returned in the response.
- **Request log:** method, path, status and duration of every request, sent to Exceptionless (when configured).
- **Security audit (`security_audit_logs`):** `LOGIN_SUCCESS`, `LOGIN_FAILURE`, `TOKEN_ISSUED`, `TOKEN_REFRESHED`, `TOKEN_REVOKED`, `APP_LOGIN_SUCCESS`, `APP_LOGIN_FAILURE`, `APP_TOKEN_REFRESHED`, and `AUTHZ_FAILURE` for every 401 or 403.
- **Sign-ins (`login_logs`)** and **policy evaluations (`policy_evaluation_logs`)**.
- Serilog packages are referenced but not configured; the console output is the default ASP.NET Core logger.

## How to add an endpoint

1. **Database.** If the data lives in a procedure, create or change it in `GobID-DB/procedures/` (see [database.md](database.md#changing-the-schema)). For EF-managed tables, update the entity in `GOBID.Domain/Entities` and `ModelsConfiguration.cs`.
2. **Contracts.** Add DTOs in `GOBID.Aplication/DTOs/<Area>/`, the view model in `ViewModels/<Area>/` and the map in `Mapping/BaseMappings.cs`.
3. **Service.** Add the method to the interface in `Interfaces/Services/` and implement it in `GOBID.Infrastructure/Services/`. Register new services in `GOBID.Infrastructure/ServiceExtensions.cs`.
4. **Controller.** Inherit `OwnBaseController`, route `api/v{version:apiVersion}/[controller]`, and check the permission at the start of the action:

   ```csharp
   [HttpGet("{id}")]
   public async Task<IActionResult> Get(int id)
   {
       var permissions = await GetPermissionFromTokenAsync();
       if (!permissions.Any())
           return Unauthorized("No se pudo obtener el permiso desde el token.");
       if (!permissions.Contains("list_widgets"))
           return StatusCode(403, new Response<object>(null!, "No tienes permiso para realizar esta acción."));
       // For organization-owned data, also check the organization against the token:
       // OrganizationScope.CanAccessOrganization(GetOrganizationIdFromToken(), orgId, permissions)
       return Ok(await _service.GetAsync(id));
   }
   ```

5. **Permission.** Insert the new code in `claims` for the GOB-ID application (with `is_automatic = 1` if local administrators should get it) and assign it to roles.
6. **Frontend.** Add the service, page and menu entry with the matching permission (see [frontend.md](frontend.md#how-to-add-a-new-page)).
