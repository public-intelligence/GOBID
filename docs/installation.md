# Installation (development environment)

How to get GOB-ID running on a workstation: both databases, both APIs and the web application, with a first administrator. For servers, see [deployment.md](deployment.md); most steps are the same.

- [Prerequisites](#prerequisites)
- [Dependencies](#dependencies)
- [1. Get the code](#1-get-the-code)
- [2. GOB-ID database](#2-gob-id-database)
- [3. Load the minimum data](#3-load-the-minimum-data)
- [4. IdentityHub database](#4-identityhub-database)
- [5. GOB-ID API](#5-gob-id-api)
- [6. IdentityHub API](#6-identityhub-api)
- [7. GOB-ID web](#7-gob-id-web)
- [8. First sign-in](#8-first-sign-in)
- [Troubleshooting](#troubleshooting)

## Prerequisites

| Tool | Version | For |
|---|---|---|
| .NET SDK | 8 | GOB-ID API |
| .NET SDK | 10 | IdentityHub API |
| `dotnet-ef` | 10 | IdentityHub migrations (`dotnet tool install --global dotnet-ef`) |
| Node.js and npm | 22 | Web application |
| SQL Server | 2019 or later (Developer or Express is fine), or Azure SQL Database. **With Full-Text Search** for IdentityHub. | Databases |
| `sqlcmd` | | Running `install.sql` |

SQL Server in Docker works well for development:

```bash
docker run -d --name gobid-sql -p 1433:1433 \
  -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD='<a strong password>' \
  mcr.microsoft.com/mssql/server:2022-latest
```

> The official SQL Server Linux image does not include Full-Text Search. For IdentityHub, either install the `mssql-server-fts` package in a custom image or use a Windows / VM installation with the feature.

## Dependencies

### Operating system

GOB-ID and IdentityHub build on Windows, macOS and Linux. The commands in this guide are written for a Bash shell; on Windows, use Git Bash or WSL. With SQL Server, IdentityHub needs Full-Text Search, which the official SQL Server Linux container image does not include; PostgreSQL has full-text search built in.

### Build tools

| Tool | Version | Needed for |
|---|---|---|
| .NET SDK | 8 | GOB-ID API |
| .NET SDK | 10 | IdentityHub API |
| `dotnet-ef` | 10 | IdentityHub migrations |
| Node.js and npm | 22 | GOB-ID web |
| `psql` (PostgreSQL) or `sqlcmd` (SQL Server) | Any | Running the `GobID-DB` install script |
| OpenSSL, and `htpasswd` or Python with `bcrypt` | Any | Generating keys and the first password hash |
| Docker Engine and Docker Compose | Compose v2 | Reference deployment in `deploy/` (optional for development) |

### External dependencies

| Dependency | Version | Purpose | Required |
|---|---|---|---|
| PostgreSQL | 17 | GOB-ID and IdentityHub databases | Yes (default) |
| SQL Server or Azure SQL Database | 2019 or later, with Full-Text Search | Alternative database | No |
| PDS | Current release | Organizational structure, positions and localities | Only for the staff and position screens |
| Document service | Current release | Profile photos | No |
| Microsoft Graph | v1.0 API (`Microsoft.Graph` 5.103.0) | Email: confirmation, password recovery, new device | No: without it, emails are not sent |
| Exceptionless | `Exceptionless` 4.8.0 client | Error tracking | No |
| Azure Key Vault | `Azure.Identity` 1.19.0 | Secrets in local development | No |

### Internal dependencies

| Dependency | Version | Purpose |
|---|---|---|
| IdentityHub | In this repository | Person and legal-entity lookups used by the GOB-ID API |
| `@public-intelligence/ui-core` | 0.0.16 (public npm, Apache-2.0) | CPI interface components used by the GOB-ID web |
| `GobID-DB` scripts | In this repository | Structure of the GOB-ID database |

### Main libraries

| Application | Library | Version |
|---|---|---|
| GOB-ID API | ASP.NET Core and Entity Framework Core | 8.0 |
| GOB-ID API | Dapper | 2.1.66 |
| GOB-ID API | FluentValidation | 11.2.1 |
| GOB-ID API | AutoMapper | 14.0.0 |
| GOB-ID API | BCrypt.Net-Next | 4.0.3 |
| GOB-ID API | Microsoft.IdentityModel and System.IdentityModel.Tokens.Jwt | 8.15.0 |
| GOB-ID API | Swashbuckle (Swagger) | 6.5.0 |
| IdentityHub | ASP.NET Core and Entity Framework Core | 10.0.10 |
| IdentityHub | Scalar | 2.16.15 |
| GOB-ID web | Angular | 20.0 |
| GOB-ID web | Transloco | 8.4.0 |
| GOB-ID web | Tailwind CSS | 4.1.11 |
| GOB-ID web | RxJS | 7.8.2 |

The full list, with licenses, is in [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md). Exact versions are pinned in the `.csproj` files and in `GobID-FrontEnd/package-lock.json`.

### Build and run the tests

| Application | Folder | Build | Tests |
|---|---|---|---|
| GOB-ID API | `GobID-BackEnd` | `dotnet build` | No test project yet |
| IdentityHub | `IdentityHub-BackEnd` | `dotnet build` | No test project yet |
| GOB-ID web | `GobID-FrontEnd` | `npm ci`, `npm run build` | `npm test` (Angular's default spec only) |

## 1. Get the code

```bash
git clone https://github.com/public-intelligence/GOBID.git
cd GOBID
git checkout development
```

## 2. GOB-ID database

```bash
sqlcmd -S localhost -U sa -C -Q "CREATE DATABASE [GOBID]"
cd GobID-DB
sqlcmd -S localhost -U sa -C -d GOBID -i install.sql      # must run from GobID-DB/
cd ..
```

`install.sql` creates 29 tables and 54 stored procedures and stops at the first error. Details: [`GobID-DB/README.md`](../GobID-DB/README.md).

Create a login for the API instead of using `sa`:

```sql
CREATE LOGIN gobid_api WITH PASSWORD = '<password>';
USE [GOBID];
CREATE USER gobid_api FOR LOGIN gobid_api;
ALTER ROLE db_datareader ADD MEMBER gobid_api;
ALTER ROLE db_datawriter ADD MEMBER gobid_api;
GRANT EXECUTE ON SCHEMA::dbo TO gobid_api;
```

## 3. Load the minimum data

The database is empty. Before anyone can sign in it needs: the catalogs, the GOB-ID application and its permissions, an organization with GOB-ID installed, an administrator role and a user.

1. **Generate a BCrypt hash** for the first password (it will be changed at the first sign-in):

   ```bash
   htpasswd -bnBC 12 "" '<temporary password>' | tr -d ':\n'; echo      # apache2-utils
   # or: python3 -c "import bcrypt; print(bcrypt.hashpw(b'<temporary password>', bcrypt.gensalt(12)).decode())"
   ```

2. **Run this script** after replacing the three values at the top. It runs in a transaction and stops at the first error.

```sql
USE [GOBID];
SET XACT_ABORT ON;
SET NOCOUNT ON;

DECLARE @adminEmail nvarchar(320) = N'admin@example.gob.do';      -- first administrator
DECLARE @adminHash  nvarchar(128) = N'<BCrypt hash>';             -- from step 1
DECLARE @webUrl     nvarchar(255) = N'http://localhost:4200';     -- GOB-ID web URL (appUrl)

-- The GOB-ID application id is fixed: upsert_organization and the web application use it.
DECLARE @gobId uniqueidentifier = 'DF7FF72A-5321-F111-B7F2-6045BDB142AD';

BEGIN TRAN;

-- Catalogs
INSERT dbo.policy_types (name, description, is_active) VALUES
  ('IP_RANGE',    'Allow or deny by IPv4 range',       1),
  ('TIME_WINDOW', 'Allow or deny by time and weekday', 1);
INSERT dbo.access_types (access_type_name, access_type_description) VALUES
  (N'Web', N'Browser sign-in through GOB-ID');

-- GOB-ID itself. random_string seeds its token signing key: it must not be empty.
INSERT dbo.applications (application_id, application_name, code, redirect_url, application_description,
                         random_string, is_public)
VALUES (@gobId, N'GOB-ID', N'GOBID', @webUrl, N'Identity and access administration',
        SUBSTRING(CONVERT(nvarchar(40), NEWID()), 1, 12), 0);

-- Permissions of GOB-ID. is_automatic = 1: granted to the local administrator of every new organization.
INSERT dbo.claims (application_id, code, claim_name, is_automatic) VALUES
  (@gobId, N'super_admin',          N'Platform administrator',        0),
  (@gobId, N'admin_local',          N'Organization administrator',    1),
  (@gobId, N'view_views',           N'See the dashboard and links',   1),
  (@gobId, N'view_org',             N'See organizations',             1),
  (@gobId, N'list_org',             N'List organizations',            1),
  (@gobId, N'edit_organizations',   N'Edit organizations',            0),
  (@gobId, N'delete_organizations', N'Delete organizations',          0),
  (@gobId, N'view_app',             N'See applications',              0),
  (@gobId, N'list_applications',    N'List applications and roles',   1),
  (@gobId, N'edit_applications',    N'Edit applications and roles',   1),
  (@gobId, N'delete_applications',  N'Delete applications and roles', 1),
  (@gobId, N'view_org_app',         N'See installations',             1),
  (@gobId, N'list_org_app',         N'List installations',            1),
  (@gobId, N'edit_org_app',         N'Edit installations',            0),
  (@gobId, N'delete_org_app',       N'Delete installations',          0),
  (@gobId, N'view_user',            N'See users and roles',           1),
  (@gobId, N'list_user',            N'List users',                    1),
  (@gobId, N'edit_user',            N'Edit users',                    1),
  (@gobId, N'delete_user',          N'Delete users',                  1),
  (@gobId, N'list_user_app',        N'List user access',              1),
  (@gobId, N'edit_user_app',        N'Edit user access',              1),
  (@gobId, N'delete_user_app',      N'Delete user access',            1),
  (@gobId, N'view_policy',          N'See policies',                  1),
  (@gobId, N'list_policy',          N'List policies',                 1),
  (@gobId, N'edit_policy',          N'Edit policies',                 1),
  (@gobId, N'delete_policy',        N'Delete policies',               1),
  (@gobId, N'view_personnel',       N'See staff',                     1),
  (@gobId, N'list_personnel',       N'List staff',                    1),
  (@gobId, N'edit_personnel',       N'Edit staff',                    1),
  (@gobId, N'view_identity_hub',    N'See IdentityHub',               1),
  (@gobId, N'view_person',          N'See persons',                   1),
  (@gobId, N'list_person',          N'List persons',                  1),
  (@gobId, N'edit_person',          N'Edit persons',                  1),
  (@gobId, N'view_le',              N'See legal entities',            1),
  (@gobId, N'list_le',              N'List legal entities',           1),
  (@gobId, N'edit_le',              N'Edit legal entities',           1),
  (@gobId, N'access:M2M',           N'Machine-to-machine access',     0);

-- First organization with GOB-ID installed
DECLARE @org int, @orgApp int, @role int;
INSERT dbo.organizations (organization_name, acronym) VALUES (N'Platform operator', N'OPS');
SET @org = SCOPE_IDENTITY();
INSERT dbo.organization_applications (organization_id, application_id, is_active) VALUES (@org, @gobId, 1);
SET @orgApp = SCOPE_IDENTITY();

-- Platform administrator role: every human permission
INSERT dbo.roles (role_name, role_description, organization_application_id, is_system_role)
VALUES (N'Super administrador', N'Platform administrator', @orgApp, 1);
SET @role = SCOPE_IDENTITY();
INSERT dbo.role_claims (role_id, claim_id)
SELECT @role, claim_id FROM dbo.claims WHERE application_id = @gobId AND code <> N'access:M2M';

-- First user (must change the password at the first sign-in)
DECLARE @u TABLE (user_id uniqueidentifier);
INSERT dbo.users (personnel_id, email, user_password, must_change_password, is_active, email_confirmed, is_external)
OUTPUT inserted.user_id INTO @u
VALUES (NEWID(), @adminEmail, @adminHash, 1, 1, 1, 0);
DECLARE @user uniqueidentifier = (SELECT user_id FROM @u);

INSERT dbo.user_organizations (organization_id, user_id, email) VALUES (@org, @user, @adminEmail);

DECLARE @ua TABLE (user_application_id uniqueidentifier);
INSERT dbo.user_applications (user_id, organization_application_id, is_application_admin, is_active)
OUTPUT inserted.user_application_id INTO @ua
VALUES (@user, @orgApp, 1, 1);
INSERT dbo.user_roles (user_application_id, role_id)
SELECT user_application_id, @role FROM @ua;

COMMIT;
SELECT @org AS organization_id, @orgApp AS organization_application_id, @user AS user_id;
```

Notes:

- `users.personnel_id` holds the id of the user's **person in IdentityHub**. The script uses a new id that does not exist there, so the token has no full name. To link a real person, create it in IdentityHub first and use its id.
- Adjust `is_automatic` to decide what a local administrator gets in each new organization.
- The permission names are free text; the codes must stay as listed because the API and the console check them.

## 4. IdentityHub database

```bash
sqlcmd -S localhost -U sa -C -Q "CREATE DATABASE [IdentityHub]"
cd IdentityHub-BackEnd
dotnet user-secrets set --project IdentityHub "ConnectionStrings:DefaultConnection" \
  "Server=localhost;Database=IdentityHub;User Id=sa;Password=<password>;TrustServerCertificate=True"
dotnet ef database update --project application --startup-project IdentityHub
cd ..
```

## 5. GOB-ID API

1. Generate keys (see [security.md](security.md#configuration-secrets)) and set the secrets:

   ```bash
   cd GobID-BackEnd
   P=GOBID.Api
   dotnet user-secrets set --project $P "connectionStrings:default" "Server=localhost;Database=GOBID;User Id=gobid_api;Password=<password>;TrustServerCertificate=True"
   dotnet user-secrets set --project $P "Jwt:Key"    "$(openssl rand -base64 64)"
   dotnet user-secrets set --project $P "Jwt:AppKey" "$(openssl rand -base64 48 | tr '+/' '-_' | tr -d '=')"
   dotnet user-secrets set --project $P "Jwt:Issuer" "http://localhost:5053"
   dotnet user-secrets set --project $P "PersonApiSettings:BaseUrl" "http://localhost:5135/api/"
   dotnet user-secrets set --project $P "PdsApiSettings:BaseUrl" "http://localhost:5000/"
   dotnet user-secrets set --project $P "PdsApiSettings:M2MClientSecret" "not-configured"
   dotnet user-secrets set --project $P "DmsApiSettings:clientId" ""
   ```

   The last three let the API start without the services it connects to, which are not part of this repository:

   - **PDS** (organizational structure, positions and localities). The staff and position screens show errors until a PDS is connected.
   - **Document service** (profile photos). Without it, photos are disabled.

   Email is also optional: without Microsoft Graph settings, sign-in works, but confirmation, password recovery and new-device emails are not sent (see [configuration.md](configuration.md)). To load several values at once from a JSON file, see [`GobID-BackEnd/docs/local-setup.md`](../GobID-BackEnd/docs/local-setup.md).

2. Run it:

   ```bash
   dotnet run --project GOBID.Api      # https://localhost:7053 and http://localhost:5053
   ```

   Swagger: `https://localhost:7053/swagger`.

3. Check it reaches the database:

   ```bash
   curl -k https://localhost:7053/api/v1/public/application/DF7FF72A-5321-F111-B7F2-6045BDB142AD
   ```

   It returns the GOB-ID application as JSON.

## 6. IdentityHub API

```bash
cd IdentityHub-BackEnd
dotnet run --project IdentityHub --launch-profile http     # http://localhost:5135
curl http://localhost:5135/health                            # Healthy
```

## 7. GOB-ID web

1. `@public-intelligence/ui-core` installs from the public npm registry; no token is needed.

2. Check `src/environments/environment.development.ts`:
   - `apiUrl`: `https://localhost:7053/api/v1`;
   - `appUrl`: `http://localhost:4200`;
   - `applicationId`: **`DF7FF72A-5321-F111-B7F2-6045BDB142AD`**, the id loaded in step 3. (The file in the repository may carry another id from the original development database; use the one in your database and do not commit the change if it is only local.)

3. Install and run:

   ```bash
   cd GobID-FrontEnd
   npm ci
   npm start            # http://localhost:4200
   ```

The browser must trust the API's development certificate: run `dotnet dev-certs https --trust` once, or open `https://localhost:7053/swagger` and accept it.

## 8. First sign-in

1. Open `http://localhost:4200`. It redirects to `/app/DF7FF72A-5321-F111-B7F2-6045BDB142AD/login`.
2. Sign in with the email and temporary password of step 3.
3. Set a new password when asked.
4. The console opens on the dashboard with every menu option.

From there, register the other applications, organizations and users from the console (see [integration.md](integration.md)).

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| API stops at startup with a configuration error | A required value is empty: `Jwt:AppKey`, `PdsApiSettings:M2MClientSecret`, `AllowedClientOrigins` or the connection string. |
| `application-404` on the sign-in page | Web `applicationId` does not exist in `applications`, or the API is not reachable (check `apiUrl` and the certificate). |
| "No se pudo obtener el string Key" / `random_string` empty | The application row has no `random_string`. Set one (or call `Application/generate-string/{appId}`). |
| Sign-in fails for a correct password | User inactive, no active `user_applications` row for an active installation of that application, or email not confirmed. |
| CORS error in the browser | The web origin is not in `AllowedClientOrigins`. |
| After sign-in, back to the login page | The refresh cookie is not stored: API and web must be on HTTPS in servers (`Secure`, `SameSite=None`), and the origin must be allowed with credentials. |
| Person and legal-entity screens fail | IdentityHub not running or `PersonApiSettings:BaseUrl` wrong (must end in `/api/`). |
| `install.sql` cannot find a file | It was not run from the `GobID-DB` folder, or SQLCMD mode is off in the editor. |
