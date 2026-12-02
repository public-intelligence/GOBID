# Security

How GOB-ID protects identities, tokens and secrets, and what an installation must do to keep it that way. For the code, see [backend.md](backend.md#authentication); for the server setup, [deployment.md](deployment.md).

- [Trust boundaries](#trust-boundaries)
- [Credentials and secrets at rest](#credentials-and-secrets-at-rest)
- [Token signing keys](#token-signing-keys)
- [Tokens, sessions and revocation](#tokens-sessions-and-revocation)
- [Access control](#access-control)
- [Machine-to-machine credentials](#machine-to-machine-credentials)
- [Configuration secrets](#configuration-secrets)
- [Network exposure](#network-exposure)
- [Hardening checklist](#hardening-checklist)
- [Key and secret rotation](#key-and-secret-rotation)
- [Audit and monitoring](#audit-and-monitoring)
- [Personal data](#personal-data)

## Trust boundaries

```
 Internet ──HTTPS──▶ Reverse proxy (TLS, overwrites X-Forwarded-For, blocks /swagger and test endpoints)
                        ├──▶ GOB-ID web (static files)
                        └──▶ GOB-ID API  /api/
 Internal network:
   GOB-ID API ──▶ SQL Server (GOB-ID database)
   GOB-ID API ──▶ IdentityHub API ──▶ SQL Server (IdentityHub database)     ← no authentication: never public
   GOB-ID API ⇄ PDS API (M2M tokens)
   GOB-ID API ──▶ Microsoft Graph (email), Exceptionless (optional)
```

- **Public:** the web application and the GOB-ID API (`/api/`). Every connected application and browser needs them.
- **Internal only:** IdentityHub, the databases, and the API's own documentation (`/swagger`).

## Credentials and secrets at rest

| What | How it is stored |
|---|---|
| User passwords | BCrypt hash (`users.user_password`) |
| M2M client secrets | BCrypt hash, work factor 12 (`application_credentials.client_secret_hash`); the clear secret is shown once, at creation |
| Authorization codes | SHA-256 hash (`authorization_codes.code_hash`), single use, 5 minutes |
| Refresh tokens | SHA-256 hash (`refresh_tokens.token_hash`) |
| Application signing keys | Not stored: derived on demand (next section) |
| Configuration secrets | Never in the repository: user secrets locally, environment variables or a secret store in servers |

Passwords set through the reset flow must contain upper and lower case letters, a digit and a special character (validated in the web application).

## Token signing keys

All tokens are **HS256** (shared secret). Each application has its own key, so an application can validate the tokens GOB-ID issues for it without being able to validate, or forge, another application's tokens:

```
key(app) = HMAC-SHA256( key = Jwt:Key,
                        data = "{Jwt:Issuer}|{Jwt:Audience}|app:{applicationId}|str:{applications.random_string}" )
```

- Tokens carry `kid = app:{applicationId}`; the API resolves the key from it.
- `Jwt:Key` is the **master key**. Whoever has it can derive the key of every application. Treat it as the most sensitive secret of the installation.
- An application gets its key (base64url) from `GET /api/v1/Auth/app-secret/{applicationId}`, which requires `super_admin`. Deliver it to the application's operators through a secure channel; it goes into the application's secret store, never into its repository.
- Email confirmation tokens use a separate derivation (`"email_confirm|{iss}|{aud}|user:{userId}"`) with the same master key.
- `Jwt:AppKey` (base64url) is the fallback key for tokens without an application `kid`.

## Tokens, sessions and revocation

| Artifact | Lifetime | Where it lives |
|---|---|---|
| Authorization code | 5 minutes, single use, bound to the registered `redirect_url` | Query string, once |
| Access token | 1 hour (`Jwt:AccessTokenExpiryHours`), no clock skew | GOB-ID web: `sessionStorage`. Client applications: their backend. |
| User refresh token | 7 days, or 30 on a trusted device; rotated on every use | `HttpOnly`, `Secure`, `SameSite=None` cookie |
| M2M refresh token | 30 days; rotated on every use | Body of the token response; the client's secret store |
| Session (`user_sessions`) | Absolute expiry: 7 days, or 30 on a trusted device | Database |

- **Every user request checks the session.** The API rejects a user token whose session was revoked or has expired, even if the token itself is still valid. Administrators can revoke one session, all the sessions of an application, or all sessions (`DELETE /api/v1/Auth/sessions...`, `super_admin`).
- **Permissions are read live.** For user tokens, the API reads the effective permissions from the database on every request instead of trusting the `permissions` claim. Removing a role takes effect immediately in GOB-ID. Client applications that read the claim see the change at the next refresh.
- **New-device notice.** A sign-in from a device without a session emails the user.

## Access control

- **RBAC.** Permissions are codes owned by an application (`claims`). Roles group them inside one installation of an application in one organization. A user's effective permissions are the union of the active permissions of their active roles, plus those of roles tied to their position (PDS).
- **Organization scope.** Tokens are issued for one installation and carry `organization_id`. `admin_local` administrators are limited to their organization; `super_admin` is global. Grant `super_admin` only to the platform operators.
- **ABAC.** Policies of type `IP_RANGE` (inclusive IPv4 range) and `TIME_WINDOW` (start and end time, time zone, optional days of the week; windows may cross midnight), with effect `ALLOW` or `DENY`:
  - no policies assigned → allowed;
  - any matching `DENY` → denied;
  - if there are `ALLOW` policies, at least one must match;
  - evaluated at sign-in (per installation), at code exchange, on each refresh and on every API request; a denial during a request revokes the session.
  - Every evaluation is logged in `policy_evaluation_logs`.
- **IP-based rules depend on the proxy.** The API takes the client address from `X-Forwarded-For`. The proxy must overwrite that header with the real client address; otherwise a client could send its own value.

## Machine-to-machine credentials

- A credential belongs to one application and is granted a role, with chosen permissions, in one installation (`application_credentials`, `application_roles`, `application_role_claims`).
- Tokens are requested with the credential id and secret (`POST /api/v1/Auth/app/token`); 5 failures from the same IP in 15 minutes block further attempts for that window.
- Credentials can expire (`expires_at`) and be revoked from the console; refresh checks that the credential and the installation are still active.
- **Grant the minimum permissions** a service needs. Do not grant `super_admin` or administration permissions to M2M credentials.
- Record each credential's owner and expiry, and rotate it before it expires: create the new one, deploy it, then revoke the old one.

## Configuration secrets

The API has seven secret settings. In the repository they are always empty strings; [`GobID-BackEnd/docs/secrets-rules.md`](../GobID-BackEnd/docs/secrets-rules.md) has the rules the team follows.

| Setting | What breaks if it leaks |
|---|---|
| `Jwt:Key` | Every application's signing key can be derived: tokens can be forged for any application. |
| `Jwt:AppKey` | Tokens without an application `kid` can be forged. |
| `connectionStrings:default` | Full access to the GOB-ID database. |
| `GraphMailSettings:ClientSecret` | Mail can be sent as the configured mailbox. |
| `PdsApiSettings:M2MClientSecret` | PDS can be called with GOB-ID's M2M permissions. |
| `DmsApiSettings:clientSecret` | The document service can be called as GOB-ID. |
| `Exceptionless:ApiKey` | Fake events can be sent to the error tracker. |

Plus, for IdentityHub, `ConnectionStrings:DefaultConnection`.

Rules:

1. Never write a secret value in `appsettings*.json`, a script, a pipeline or a chat. Document a new key in `secrets.example.json` without value.
2. Locally, use .NET user secrets (`GobID-BackEnd/docs/local-setup.md`). In servers, environment variables in a file readable only by the service account (`chmod 600`) or a secret store such as Azure Key Vault.
3. Generate new keys for every installation. Never reuse the keys of another environment.
4. Give each environment its own database login with only the permissions the API needs (read, write, execute), not `db_owner` or `sa`.

Generating keys:

```bash
openssl rand -base64 64                                  # Jwt:Key
openssl rand -base64 48 | tr '+/' '-_' | tr -d '='       # Jwt:AppKey (base64url)
```

## Network exposure

| Component | Exposure |
|---|---|
| Reverse proxy | 80 (redirect only) and 443 |
| GOB-ID web | Through the proxy |
| GOB-ID API | Through the proxy, path `/api/` only |
| IdentityHub API | Internal network only. **No public name or port.** |
| SQL Server | Internal network or firewall allow-list of the API hosts |
| `/swagger`, `/api/v1/Auth/smtp-test` | Blocked at the proxy |
| IdentityHub `/openapi`, `/scalar` | Only in Development; never public |

Serve GOB-ID on **its own host name** (for example `gobid.example.gob.do`), not under a path of another application: the web application keeps its token in `sessionStorage`, which is shared by everything on the same origin.

## Hardening checklist

Before going live:

- [ ] New `Jwt:Key` and `Jwt:AppKey` for this installation; `Jwt:Issuer` set to the public URL of GOB-ID and `Jwt:Audience` agreed with the client applications.
- [ ] Secrets only in environment files with `600` permissions or a secret store.
- [ ] Database logins with least privilege; `sa` disabled or with a strong password and not used by applications.
- [ ] Reverse proxy with TLS 1.2+, `X-Forwarded-For` **overwritten** with the client address, `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true` on the API.
- [ ] Only `/api/` of the API published; `/swagger` and `/api/v1/Auth/smtp-test` blocked.
- [ ] IdentityHub reachable only from the API (and other trusted backends).
- [ ] `AllowedClientOrigins` limited to the GOB-ID web URL (and the origins that really call the API from a browser).
- [ ] Every application's `redirect_url` registered exactly, with HTTPS.
- [ ] `super_admin` granted only to platform operators; default or test accounts removed; administrators with strong passwords.
- [ ] Consider rate limiting the sign-in endpoints at the proxy (`/api/v1/Auth`, `forgot-password`).
- [ ] Email configured (Graph) so password recovery, confirmation and new-device notices work.
- [ ] Backups of both databases scheduled and a restore tested.
- [ ] Firewall: SSH and RDP not open to the internet.

## Key and secret rotation

| Rotate | Effect | Steps |
|---|---|---|
| `Jwt:Key`, `Jwt:Issuer` or `Jwt:Audience` | **Changes every application's key.** All tokens become invalid. | Plan a window; change it; get each application's new key from `app-secret` and update every client; users sign in again. |
| An application's `random_string` (`Application/generate-string/{appId}`) | Changes that application's key only | Update that application's secret right after. |
| `Jwt:AppKey` | Tokens without an application `kid` become invalid | Change and restart. |
| M2M credential | — | Create new, deploy, revoke old. |
| Database password | — | Change the login, update the connection string, restart. |
| Graph client secret | Email stops until updated | Create a new secret in Entra ID before the old one expires. |

The API caches derived keys for `Jwt:AppKeyCacheMinutes` (5 by default): restart the API after rotating, or wait for the cache to expire.

## Audit and monitoring

- `security_audit_logs`: sign-in success and failure, token issue, refresh and revocation, M2M sign-ins, and every 401 or 403 (`AUTHZ_FAILURE`), with IP and user agent.
- `login_logs`, `policy_evaluation_logs` and `change_logs` (before and after JSON of administrative changes).
- Every response carries `X-Correlation-Id`; send it with support requests.
- Watch for bursts of `LOGIN_FAILURE` or `APP_LOGIN_FAILURE` from one IP, `AUTHZ_FAILURE` spikes, and new `super_admin` grants.

## Personal data

GOB-ID and IdentityHub process personal data: names, national id numbers, birth dates, emails, phone numbers, photos (through the document service), IP addresses and user agents. Apply the data protection rules of your institution:

- restrict who can read the databases and their backups;
- define retention for logs and sessions (see [database.md](database.md#operations));
- treat copies of production data used for testing as production.

## Reporting a vulnerability

Do not open a public issue or pull request describing a vulnerability. Report it privately to the maintainers of the repository (the copyright holders in the [README](../README.md#license)).
