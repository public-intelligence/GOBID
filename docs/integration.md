# Integrating an application with GOB-ID

How a government application signs its users in with GOB-ID, validates their tokens and, if it needs to, calls other services as itself (machine to machine). Bot Factory and PDS integrate this way.

- [Concepts](#concepts)
- [1. Register the application](#1-register-the-application)
- [2. Send the user to GOB-ID](#2-send-the-user-to-gob-id)
- [3. Exchange the code](#3-exchange-the-code)
- [4. Validate tokens](#4-validate-tokens)
- [5. Refresh and sign out](#5-refresh-and-sign-out)
- [Machine-to-machine (M2M)](#machine-to-machine-m2m)
- [Checklist](#checklist)

## Concepts

| Term | Meaning |
|---|---|
| Application | Your system, registered in GOB-ID with an `application_id` (GUID) and a `redirect_url` |
| Installation (org_app) | Your application enabled in one organization; identified by `organizationApplicationId` (integer) |
| Permission | A code your application defines (for example `bot:admin`) and checks |
| Role | A set of permissions, per installation, assigned to users |

## 1. Register the application

A GOB-ID administrator, in the console:

1. **Applications → create** your application, with its `redirect_url`: the URL of your application that receives the user back, for example `https://myapp.example.gob.do/auth/callback`. It must match **exactly** what your backend sends in step 3.
2. **Permissions:** create the codes your application checks.
3. **Installations:** enable the application in each organization that uses it.
4. **Roles:** create roles in each installation and assign permissions to them.
5. **Users:** give users access to the installation and assign roles.
6. Get the **application secret** (the key to validate tokens) with `GET /api/v1/Auth/app-secret/{applicationId}` (requires `super_admin`) and hand it to your operators through a secure channel.

Mark the application **public** only if anyone may self-register to it (`/app/{applicationId}/register`).

## 2. Send the user to GOB-ID

Redirect the browser to:

```
{GOB-ID web}/app/{applicationId}/login
```

The user signs in, chooses the organization if they have more than one installation, and GOB-ID redirects to:

```
{redirect_url}?code={code}&orgAppId={organizationApplicationId}
```

The `code` is valid for **5 minutes** and **only once**.

## 3. Exchange the code

From your **backend** (never from the browser):

```http
POST {GOB-ID API}/api/v1/Auth/token
Content-Type: application/json

{
  "code": "<code>",
  "redirectUri": "<the registered redirect_url>",
  "organizationApplicationId": <orgAppId>
}
```

Response `200`:

```json
{ "accessToken": "<JWT>", "mustChangePassword": false }
```

The response also sets the refresh token in a `Set-Cookie: refreshToken=...` header (`HttpOnly`, `Secure`, `SameSite=None`). Keep it on your backend to renew the session.

Errors: `401` invalid, used or expired code, or different `redirectUri`; `403` an access policy denies the user.

## 4. Validate tokens

Validate the JWT locally with your application secret:

| Check | Value |
|---|---|
| Algorithm | HS256 |
| Key | Your application secret, **base64url-decoded** |
| `kid` header | `app:{your applicationId}` |
| `iss` | GOB-ID's `Jwt:Issuer`, character by character (usually its public URL) |
| `aud` | GOB-ID's `Jwt:Audience` (default `gobid-users`) |
| `exp` | Not expired (GOB-ID uses no clock skew) |
| `application_id` | Your `applicationId` |

Claims you can use:

| Claim | Content |
|---|---|
| `sub` | User id |
| `organization_id`, `organization_name`, `organization_acronym` | Organization chosen at sign-in |
| `organization_application_id` | Installation |
| `permissions` | **A string containing a JSON array**, for example `"[\"bot:admin\",\"bot:chat\"]"`. Parse it before use. |
| `role_name`, `role_id` | Main role |
| `person_id`, `person_full_name`, `personnel_id` | Person (IdentityHub) and staff record |
| `session_id` | GOB-ID session |

Example in ASP.NET Core:

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.TokenValidationParameters = new TokenValidationParameters
        {
            ValidIssuer = config["GobId:Issuer"],
            ValidAudience = config["GobId:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(Base64UrlEncoder.DecodeBytes(config["GobId:AppSecret"])),
            ClockSkew = TimeSpan.Zero
        };
    });
```

If you prefer not to hold the key, `GET /api/v1/Auth/validate/{token}` asks GOB-ID to validate a user token.

## 5. Refresh and sign out

- **Refresh** before or when the access token expires (1 hour):

  ```http
  POST {GOB-ID API}/api/v1/Auth/refresh
  Cookie: refreshToken=<refresh token>
  ```

  Returns a new `accessToken` and **a new refresh token cookie** (rotation): always keep the newest one. A `401` means the session ended or was revoked; a `403`, that an access policy now denies it. In both cases send the user to sign in again.

- **Sign out:** `POST {GOB-ID API}/api/v1/Auth/logout` with the same cookie revokes the session in GOB-ID. Then clear your own session.

Access policies (IP range, time window) are applied again on every refresh, so a user can lose access in the middle of a session.

## Machine-to-machine (M2M)

For services that call GOB-ID or other GOB-ID-protected APIs without a user (for example, PDS reading staff from GOB-ID):

1. An administrator creates a **credential** for your application (**Applications → credentials**), chooses the installation and the permissions, and copies the secret: it is shown **only once**.
2. Request a token:

   ```http
   POST {GOB-ID API}/api/v1/Auth/app/token
   Content-Type: application/json

   { "clientId": "<credential id>", "clientSecret": "<secret>" }
   ```

   ```json
   { "accessToken": "<JWT>", "refreshToken": "<token>", "tokenType": "Bearer", "expiresIn": 3600 }
   ```

3. Call the API with `Authorization: Bearer <accessToken>`. Cache the token until shortly before it expires.
4. Renew with `POST /api/v1/Auth/app/refresh` and body `{ "refreshToken": "<token>" }` (rotating), or request a new token.

M2M tokens carry `is_service_account: "true"`, `application_id`, `organization_application_id`, `organization_id` and `permissions`, and are signed with the same application key as user tokens. Endpoints meant for M2M require `access:M2M` plus the specific permission (for example `list_personnel`).

## Checklist

- [ ] `redirect_url` registered exactly (scheme, host, path; no trailing differences).
- [ ] Code exchanged from the backend, with the same `redirectUri`.
- [ ] Token validated with HS256, your application secret, issuer and audience.
- [ ] `permissions` parsed as JSON before checking codes.
- [ ] Refresh token kept server-side and replaced on every refresh.
- [ ] Application secret and M2M secrets stored in a secret store, never in the repository.
- [ ] If GOB-ID's `Jwt:Key`, `Jwt:Issuer` or `Jwt:Audience` change, the application secret must be requested again.
