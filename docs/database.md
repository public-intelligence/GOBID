# Database

GOB-ID uses two SQL Server databases:

| Database | Owner | Schema managed by |
|---|---|---|
| GOB-ID | GOB-ID API | SQL scripts in [`GobID-DB/`](../GobID-DB/README.md): 29 tables and 54 stored procedures |
| IdentityHub | IdentityHub API | EF Core migrations in `IdentityHub-BackEnd/application/Migrations` (see [identityhub.md](identityhub.md)) |

This chapter covers the GOB-ID database. To create it, follow [installation.md](installation.md#2-gob-id-database).

- [Conventions](#conventions)
- [Domain model](#domain-model)
- [Tables by area](#tables-by-area)
- [Stored procedures](#stored-procedures)
- [How the API reaches the database](#how-the-api-reaches-the-database)
- [Changing the schema](#changing-the-schema)
- [Operations](#operations)

## Conventions

- **Names** are `snake_case`, in English, in the `dbo` schema.
- **Keys.**
  - Catalog and configuration tables use `INT IDENTITY` keys (`organizations`, `roles`, `claims`, `organization_applications`).
  - People, applications, sessions and tokens use `UNIQUEIDENTIFIER` keys, most with `NEWSEQUENTIALID()` (`users`, `applications`, `user_sessions`, `refresh_tokens`).
- **Soft state.** Almost every table has `is_active`. Some also have `deleted_at` and `deleted_by` (`applications`, `organizations`, `users`). Most `delete_*` procedures deactivate rows instead of removing them; only `delete_organization_contact` and `delete_role_claim` remove rows.
- **Audit columns.** Most tables carry `created_at`, `created_by`, `updated_at` and `updated_by`.
- **Optimistic concurrency.** `applications`, `organizations`, `organization_applications`, `policies`, `user_applications` and `users` have a `row_version` (`ROWVERSION`) column.
- **Secrets are never stored in clear text.** Passwords and M2M client secrets are BCrypt hashes. Authorization codes and refresh tokens are stored as hashes (`code_hash`, `token_hash`).

## Domain model

GOB-ID keeps three questions apart: *who you are* (user and person), *where you work* (organization) and *what you can do* (roles and permissions inside one application installed in one organization).

```
                    ┌──────────────┐          ┌──────────────────┐
                    │ organizations│          │   applications   │  (GUID application_id, code,
                    └──────┬───────┘          └────────┬─────────┘   redirect_url, random_string)
                           │ 1..n                 1..n │
                           ▼                           ▼
                    ┌──────────────────────────────────────────┐
                    │        organization_applications         │  "application installed in an
                    │   (organization_id, application_id)      │   organization" = org_app
                    └───┬───────────────┬──────────────────┬───┘
                        │               │                  │
                        ▼               ▼                  ▼
                 ┌────────────┐  ┌──────────────────┐  ┌────────────────────┐
                 │   roles    │  │ user_applications│  │ application_access │
                 └─────┬──────┘  │ (user ↔ org_app) │  └────────────────────┘
                       │         └────────┬─────────┘
           role_claims │                  │ user_roles
                       ▼                  ▼
                 ┌────────────┐     (user_application_id, role_id)
                 │   claims   │  permission codes, owned by one application
                 └────────────┘

 users.personnel_id ──▶ person in IdentityHub;  users.person_position_id ──▶ personnel (position)
 users ──▶ user_organizations (organizations the user belongs to)
 policies ──▶ policy_conditions;  user_application_policies (user_application ↔ policy)
```

Key ideas:

- **An organization** is an institution. An **application** is a system that signs in through GOB-ID (Bot Factory, PDS, GOB-ID itself).
- **An org_app** (`organization_applications`) is one application installed in one organization. Almost everything that grants access hangs from it: roles, user access, access types, sign-in logs. Tokens carry it as `organization_application_id`.
- **A permission** is a row in `claims`. Its `code` (for example `list_user`) belongs to one application (`claims.application_id`), and is unique per application. `is_automatic = 1` marks the permissions a local administrator receives automatically.
- **A role** belongs to one org_app and groups permissions through `role_claims`. It can follow a position in the organizational structure (`roles.position_id`, from PDS). `is_system_role` marks roles created by the platform.
- **A user's access** to an application in an organization is a row in `user_applications` (unique per user and org_app). The user's roles there are in `user_roles`.
- **Effective permissions** are the distinct active `claims.code` of the active roles of the user's active `user_applications` row for the org_app. The procedure `read_user_effective_claims` computes them, and they are written into the access token.

## Tables by area

### Organizations and applications

| Table | Purpose |
|---|---|
| `organizations` | Institutions. `legal_entity_id` points to the legal entity in IdentityHub. |
| `organization_contacts` | Contact people of an organization. |
| `organization_ui_customizations` | Name/value pairs to customize the UI per organization. |
| `applications` | Registered applications: `code` (unique), `redirect_url`, `is_public` and `random_string`, the per-application value used to derive its signing key (see [security.md](security.md#token-signing-keys)). |
| `organization_applications` | Application installed in an organization (unique per pair). |
| `access_types` | Catalog of access mechanisms of an application. |
| `application_access` | Access types enabled for an org_app, with optional `configuration_json`. |

### Users, roles and permissions

| Table | Purpose |
|---|---|
| `users` | Accounts: email, BCrypt password, `must_change_password`, email confirmation (`email_confirmed`, `email_confirmation_token`), reset token and `is_external` (self-registered). `personnel_id` holds the id of the **person in IdentityHub** (despite its name, it is not a foreign key to `personnel`); `person_position_id` points to the user's row in `personnel`. |
| `personnel` | A person (`person_id`, stored in IdentityHub) working in an organization, with optional position, nominal position and locality (ids from PDS). |
| `user_organizations` | Organizations a user belongs to, with the email and position used there. |
| `user_applications` | A user's access to an org_app. `is_application_admin` marks the application's administrators. |
| `claims` | Permission codes of each application. |
| `roles` | Roles of an org_app. |
| `role_claims` | Permissions of a role. |
| `user_roles` | Roles of a user's access. |
| `application_credentials` | Machine-to-machine (M2M) credentials of an application: `client_secret_hash` (BCrypt), expiry, revocation and rotation. |
| `application_roles`, `application_role_claims` | Roles and permissions granted to an M2M credential in an org_app. |

### Access policies (ABAC)

| Table | Purpose |
|---|---|
| `policy_types` | Catalog: `IP_RANGE` and `TIME_WINDOW` are the types the API evaluates. |
| `policies` | A policy of an organization, with an `effect`: `ALLOW` or `DENY`. |
| `policy_conditions` | Key/value conditions of a policy (deleted with the policy, `ON DELETE CASCADE`). |
| `user_application_policies` | Policies assigned to a user's access. |
| `policy_evaluation_logs` | Every evaluation: result, reason, IP and user agent. |

### Sessions and tokens

| Table | Purpose |
|---|---|
| `user_sessions` | One row per signed-in device and application (or per M2M credential): IP, user agent, `is_trusted`, last activity, absolute expiry and revocation. |
| `authorization_codes` | Single-use codes returned to the application after sign-in (hash, redirect URI, expiry, `is_used`). |
| `refresh_tokens` | Hashed, rotating refresh tokens: `replaced_by` chains each token to the next one; `is_revoked` and `expires_at` end them. |

### Audit

| Table | Purpose |
|---|---|
| `login_logs` | Sign-in attempts per organization and org_app, with IP, headers and result. |
| `security_audit_logs` | Security events (`event_type`, user, application, IP, user agent, details, success). |
| `change_logs` | Before and after JSON of changes made by the stored procedures, with rollback flags. |

## Stored procedures

The 54 procedures in `GobID-DB/procedures/` hold most of the business reads and writes. Their names say what they do:

| Prefix | Use | Examples |
|---|---|---|
| `read_*` | Queries, usually paginated | `read_roles`, `read_user_accounts`, `read_user_effective_claims`, `read_user_org_context` |
| `upsert_*` | Create or update in one call | `upsert_organization`, `upsert_role`, `upsert_user_account` |
| `delete_*` | Deactivate or delete | `delete_role`, `delete_user_application` |
| `update_*`, `create_*`, `confirm_*` | Specific operations | `update_user_password`, `create_login_log`, `confirm_user_email` |

Two calling styles exist:

- **JSON payload.** The procedure takes `@payload nvarchar(max)` with a JSON object and, for reads, returns a JSON document (sometimes through `@result nvarchar(max) OUTPUT`). Example: `read_user_effective_claims` takes `{"user_id": "...", "organization_application_id": 12}` and returns `{"meta": {...}, "claims": [{"claim_code": "..."}]}`.
- **Pagination and filter.** List procedures take `@page_number`, `@page_size` and an optional `@filter` JSON, for example `read_roles` with `{"organization_application_id": 12, "is_active": 1}`.

Errors are raised with `THROW 51000` and a JSON message. The API turns them into error responses (see [backend.md](backend.md#errors-and-responses)).

Procedures with business rules worth knowing:

- **`upsert_organization`**: when it creates an organization, it installs the GOB-ID application in it (`application_id` `DF7FF72A-5321-F111-B7F2-6045BDB142AD`) and creates a local administrator role ("Administrador local") with the GOB-ID permissions marked `is_automatic = 1`.
- **`upsert_generate_string`**: regenerates an application's `random_string`. **This changes the application's signing key**, so every client of that application must be updated with the new secret.
- **`read_authenticate_user`**: reads what the sign-in needs about a user.
- **`read_user_org_context`** and **`read_user_org_apps`**: the organizations and applications a user can choose after signing in.

## How the API reaches the database

The API uses the connection string `connectionStrings:default`, with two data access styles side by side:

- **Dapper** calls the stored procedures, injected as an `IDbConnection` in each service. Organizations, applications, installations, access types, permissions, roles, user access and the dashboard work this way.
- **EF Core** (`PrincipalContext`) handles the tables the services manage directly: sessions, refresh tokens, authorization codes, M2M credentials and their roles, policies, staff and the audit logs.
- `AuthService` and `UserService` use both.

The database user of the API needs to read and write all tables and to execute the procedures, for example `db_datareader`, `db_datawriter` and `GRANT EXECUTE ON SCHEMA::dbo`. The scripts create no logins or users.

See [backend.md](backend.md#data-access) for the code side.

## Changing the schema

There are no migrations for the GOB-ID database: the scripts are the source of truth.

1. Make the change in a development database.
2. Update the matching file in `GobID-DB/tables/` or `GobID-DB/procedures/`, one file per object.
3. For a new table, add it to `install.sql` after the tables it references.
4. Write the change as an idempotent script (`IF NOT EXISTS ... ALTER TABLE ...`, `CREATE OR ALTER PROCEDURE`) to apply it to existing databases, and attach it to the pull request.
5. If the change affects the API, change the entity in `GOBID.Domain/Entities`, its configuration in `GOBID.Infrastructure/Data/Configuration/ModelsConfiguration.cs`, or the DTO a procedure returns, in the same pull request.

> `GobID-BackEnd/Scripts/alter_users_email_confirmation.sql` is an old ad hoc script. The column it widens already has 2048 characters in `GobID-DB/tables/users.sql`, and the procedure it creates is older than the current one. **Do not run it** on a database created from `GobID-DB/`.

To regenerate the scripts from a working database, see [Regenerating the scripts](../GobID-DB/README.md#regenerating-the-scripts).

## Operations

- **Backups.** Schedule full and log backups of both databases. GOB-ID data is small but critical: without it nobody signs in to any connected application.
- **Before any change,** take a copy-only backup:

  ```sql
  BACKUP DATABASE [GOBID] TO DISK = N'/var/opt/mssql/backup/GOBID_before_change.bak'
    WITH COPY_ONLY, CHECKSUM, COMPRESSION, INIT;
  ```

- **Growth.** `login_logs`, `security_audit_logs`, `policy_evaluation_logs`, `change_logs`, `refresh_tokens`, `authorization_codes` and `user_sessions` grow with use. Plan a retention job that archives or deletes old rows (expired codes and tokens, revoked sessions, logs beyond the retention period your institution requires).
- **Personal data.** `users`, `personnel`, `user_organizations` and the logs hold personal data (emails, IPs, user agents). Treat backups and copies accordingly.
