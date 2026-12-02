# Configuration reference

Every setting of the GOB-ID API, IdentityHub and the web application. 🔒 marks secrets: they are empty in the repository and must come from user secrets (local) or environment variables / a secret store (servers).

As environment variables, `:` becomes `__` and array items use their index: `Jwt:Key` → `Jwt__Key`, `AllowedClientOrigins:0` → `AllowedClientOrigins__0`.

- [GOB-ID API](#gob-id-api)
- [IdentityHub API](#identityhub-api)
- [GOB-ID web](#gob-id-web)
- [Values that must agree](#values-that-must-agree)
- [Example environment file](#example-environment-file)

## GOB-ID API

File: `GobID-BackEnd/GOBID.Api/appsettings.json`. "Required" means the API does not start, or the feature fails, without it.

### Host

| Setting | Required | Description |
|---|---|---|
| `ASPNETCORE_ENVIRONMENT` | | `Production` in servers. `Development` turns on the optional local Key Vault loader. |
| `ASPNETCORE_HTTP_PORTS` | | Port inside a container, for example `8080`. |
| `ASPNETCORE_FORWARDEDHEADERS_ENABLED` | Behind a proxy | `true`: use `X-Forwarded-For` and `X-Forwarded-Proto` from the proxy. |
| `TZ` | | Server time zone, for example `America/Santo_Domingo`. Time-window policies use the zone set in each policy. |

### Database

| Setting | Required | Description |
|---|---|---|
| 🔒 `connectionStrings:default` | Yes | GOB-ID database. Example: `Server=sql.internal,1433;Database=GOBID;User Id=gobid_api;Password=...;TrustServerCertificate=True;Encrypt=True` |
| 🔒 `connectionStrings:secondaryDb` | No | Optional legacy staff database used by a few user lookups. Leave empty. |

### Tokens

| Setting | Required | Default | Description |
|---|---|---|---|
| 🔒 `Jwt:Key` | Yes | | Master key from which each application's signing key is derived. |
| 🔒 `Jwt:AppKey` | Yes | | Base64url key for tokens without an application `kid`. |
| `Jwt:Issuer` | Yes | (development URL) | `iss` of every token. Use the public URL of GOB-ID, for example `https://gobid.example.gob.do`. |
| `Jwt:Audience` | Yes | `gobid-users` | `aud` of every token. |
| `Jwt:AccessTokenExpiryHours` | | `1` | Access token lifetime. |
| `Jwt:PasswordResetTokenExpiryMinutes` | | `30` | Reset link lifetime. |
| `Jwt:EmailConfirmationTokenExpiryHours` | | `24` | Confirmation link lifetime. |
| `Jwt:AppKeyCacheMinutes` | | `5` | Cache of derived application keys. |

Changing `Jwt:Key`, `Jwt:Issuer` or `Jwt:Audience` changes every application's secret (see [security.md](security.md#key-and-secret-rotation)).

### Sessions

| Setting | Default | Description |
|---|---|---|
| `Session:RefreshTokenExpiryDays` | `7` | Refresh token and session on a normal device |
| `Session:TrustedDeviceExpiryDays` | `30` | Refresh token on a trusted device |
| `Session:AbsoluteExpiryDays` | `30` | Session on a trusted device |
| `M2M:RefreshTokenExpiryDays` | `30` | M2M refresh token |
| `M2M:SessionAbsoluteExpiryDays` | `30` | M2M session |
| `M2M:DefaultCredentialExpiryDays`, `M2M:MaxCredentialExpiryDays` | `90`, `365` | Present in the file; the credential expiry is set per credential in the console |

### Web application and CORS

| Setting | Required | Description |
|---|---|---|
| `AllowedClientOrigins` | Yes | Array of browser origins allowed to call the API with credentials: the GOB-ID web URL. |
| `ClientBaseUrl` | Yes | Public URL of the GOB-ID web; used in email confirmation links. |
| `Frontend:BaseUrl` | | Public URL of the GOB-ID web for reset-password links (takes precedence). |
| `Frontend:ResetPasswordUrl` | | Same purpose, used when `Frontend:BaseUrl` is not set. |
| `GOBIDLogoUrl` | | Logo URL included in tokens (`gobid_logo_url`). |
| `App:ApplicationId` | | Not used by the code. |

### Email (Microsoft Graph)

| Setting | Required | Description |
|---|---|---|
| `GraphMailSettings:TenantId` | Yes (section) | Entra ID tenant |
| `GraphMailSettings:ClientId` | Yes (section) | Entra ID application with the `Mail.Send` application permission |
| 🔒 `GraphMailSettings:ClientSecret` | For email | Client secret of that application |
| `GraphMailSettings:FromEmail` | For email | Mailbox that sends |
| `GraphMailSettings:FromName` | | Display name |

Without valid values, sending fails and is logged; sign-in keeps working, but confirmation, password recovery and new-device emails are not delivered.

### Connected services

| Setting | Required | Description |
|---|---|---|
| `PersonApiSettings:BaseUrl` | Yes | IdentityHub, ending in `/api/`, for example `http://identityhub-api:8080/api/` |
| `PdsApiSettings:BaseUrl` | Yes | PDS API, for example `http://pds-api:8080/` |
| `PdsApiSettings:M2MClientId` | Yes | GOB-ID's M2M credential id for PDS |
| 🔒 `PdsApiSettings:M2MClientSecret` | Yes | Its secret. **Must not be empty** (startup check); use a placeholder until PDS exists. |
| `DmsApiSettings:BaseUrl`, `clientId`, `EnvironmentId` | No | Document service for profile photos |
| 🔒 `DmsApiSettings:clientSecret` | No | Its secret. If any DMS value is missing, photos are disabled. |
| `ApiSettings:BaseUrl`, 🔒 `ApiSettings:AuthorizationToken` | No | Optional national-id lookup service. Leave empty. |

### Monitoring

| Setting | Required | Description |
|---|---|---|
| 🔒 `Exceptionless:ApiKey` | No | Exceptionless project key. Empty disables sending. |
| `Logging:LogLevel:*` | | Standard ASP.NET Core log levels |

### Local development only

| Setting | Description |
|---|---|
| `KeyVault:LocalUri` | In Development, loads the seven secrets from Azure Key Vault with your `az login` identity (`Infrastructure/SecretosDelVaultLocal.cs` maps the vault names). User secrets and environment variables still win. |

## IdentityHub API

File: `IdentityHub-BackEnd/IdentityHub/appsettings.json`.

| Setting | Required | Description |
|---|---|---|
| 🔒 `ConnectionStrings:DefaultConnection` | Yes | IdentityHub database |
| `ASPNETCORE_ENVIRONMENT` | | `Production` in servers (hides OpenAPI and Scalar) |
| `ASPNETCORE_HTTP_PORTS` | | Port inside a container |
| `KeyVault:LocalUri` | | Optional, Development only |

## GOB-ID web

Build-time values in `GobID-FrontEnd/src/environments/*.ts` (see [frontend.md](frontend.md#environments-and-builds)):

| Key | Example |
|---|---|
| `appUrl` | `https://gobid.example.gob.do` |
| `apiUrl` | `https://gobid.example.gob.do/api/v1` |
| `applicationId` | `DF7FF72A-5321-F111-B7F2-6045BDB142AD` (GOB-ID itself) |

They are compiled into the bundle: changing them requires a new build.

## Values that must agree

| These | Must match |
|---|---|
| Web `apiUrl` | Public URL of the API + `/api/v1` |
| Web `appUrl` | API `ClientBaseUrl`, `Frontend:BaseUrl`, an entry of `AllowedClientOrigins`, and the `redirect_url` of the GOB-ID application in the database |
| Web `applicationId` | `application_id` of the GOB-ID application in `applications` (the id `upsert_organization` installs) |
| API `Jwt:Issuer` and `Jwt:Audience` | What every client application validates (`iss`, `aud`) |
| Each client's `redirect_url` in the database | The `redirectUri` that client sends to `/Auth/token` |
| API `PdsApiSettings:M2MClientId/Secret` | An active M2M credential of GOB-ID with access to PDS |

## Example environment file

`gobid-api.env` for a container (values are placeholders):

```dotenv
ASPNETCORE_ENVIRONMENT=Production
ASPNETCORE_HTTP_PORTS=8080
ASPNETCORE_FORWARDEDHEADERS_ENABLED=true
TZ=America/Santo_Domingo

connectionStrings__default=Server=sql.internal,1433;Database=GOBID;User Id=gobid_api;Password=<secret>;Encrypt=True;TrustServerCertificate=True
connectionStrings__secondaryDb=

Jwt__Key=<secret>
Jwt__AppKey=<secret>
Jwt__Issuer=https://gobid.example.gob.do
Jwt__Audience=gobid-users

ClientBaseUrl=https://gobid.example.gob.do
Frontend__BaseUrl=https://gobid.example.gob.do
Frontend__ResetPasswordUrl=https://gobid.example.gob.do
AllowedClientOrigins__0=https://gobid.example.gob.do

GraphMailSettings__TenantId=<tenant id>
GraphMailSettings__ClientId=<client id>
GraphMailSettings__ClientSecret=<secret>
GraphMailSettings__FromEmail=no-reply@example.gob.do

PersonApiSettings__BaseUrl=http://identityhub-api:8080/api/
PdsApiSettings__BaseUrl=http://pds-api:8080/
PdsApiSettings__M2MClientId=<credential id>
PdsApiSettings__M2MClientSecret=<secret or placeholder>

DmsApiSettings__BaseUrl=
DmsApiSettings__clientId=
DmsApiSettings__clientSecret=
DmsApiSettings__EnvironmentId=
ApiSettings__BaseUrl=
ApiSettings__AuthorizationToken=
Exceptionless__ApiKey=
```

A copy of this template is in [`deploy/gobid-api.env.example`](../deploy/gobid-api.env.example).
