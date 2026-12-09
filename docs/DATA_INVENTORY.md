# GOB-ID Data Inventory and Technical Safeguards

This document maps the personal, operational, and secret data handled by the **GOB-ID** software (the GOB-ID API, the GOB-ID web application, and IdentityHub), where each item resides in the codebase, how it is protected, and its current retention behavior. It supports the [Privacy Policy](../PRIVACY.md) and DPGA Indicator 9a (Data Privacy and Security). The [security chapter](security.md) of the technical manual explains trust boundaries, keys, tokens, secrets and the hardening checklist in more detail.

## 1. Data Inventory

| Data category | Where it lives | Personal data? | Purpose | Technical protections | Retention |
|---|---|---|---|---|---|
| **User accounts** | `users` table (`GobID-DB/tables/users.sql`) | Yes (email, phone number, link to a person record, admission and discharge dates) | Sign-in and account administration | Passwords stored only as BCrypt hashes (work factor 12); administration endpoints protected by the permissions in the caller's token; administrators can require a password change at first sign-in | Until an administrator deactivates or deletes the account; deletion is logical (`deleted_at`) |
| **Email confirmation and password reset tokens** | `users.email_confirmation_token`, `users.password_reset_token` | Linked to a user | Confirming an email address and resetting a password | Signed JWTs with expiry (24 hours for confirmation, 30 minutes for password reset) | Stored in the user row until replaced |
| **Person records** | IdentityHub `Person` model (`IdentityHub-BackEnd/domain/Models/Person.cs`) | Yes (first and last name, national ID or passport number, birth date, gender, email, phone number, profile photo reference) | Shared registry that identifies who a user is across institutions | IdentityHub runs on an internal network reachable only by the GOB-ID API; lookups from the GOB-ID API require an authenticated administrator (see [`SECURITY.md`](../SECURITY.md)) | The API has no deletion endpoint; records remain until a database administrator removes them |
| **Profile photos** | Stored in the GovOS document service (DMS) through a machine-to-machine credential; IdentityHub keeps only the document ID (`ProfilePhotoId`) | Yes (image of a person) | Showing who a user is in the administration console | Upload and download go through authenticated GOB-ID API endpoints | Governed by the document service |
| **Legal entities** | IdentityHub `LegalEntity` model (`IdentityHub-BackEnd/domain/Models/LegalEntity.cs`) | No (organizations); may include contact email and phone | Identifying institutions and companies by tax ID | Same as person records | Same as person records |
| **Organization contacts** | `organization_contacts` table | Yes (name, position, email and phone of institutional contacts) | Contact points for each organization | Administration endpoints protected by permissions | Until an administrator removes the contact |
| **Staff records** | `personnel` table | Yes (link between a person, a position, an organization and a locality) | Roles that follow a position in the organizational structure | Administration endpoints protected by permissions | Until an administrator removes the record |
| **Sessions** | `user_sessions` table | Yes (IP address, user agent, trusted-device flag, timestamps) | Session continuity, revocation and security review | Absolute session expiry of 30 days; revocation timestamps | Rows remain after expiry or revocation; no automated purge |
| **Authorization codes and refresh tokens** | `authorization_codes`, `refresh_tokens` tables | Linked to a user | Code exchange at sign-in and token renewal | Stored only as SHA-256 hashes; codes are single-use and valid for 5 minutes; refresh tokens rotate on every renewal and expire after 7 days (30 days on trusted devices) | Rows remain after use or expiry; no automated purge |
| **Sign-in and security logs** | `login_logs`, `security_audit_logs`, `policy_evaluation_logs` tables | Yes (user ID, IP address, user agent; failed sign-ins record the identifier that was typed) | Accountability, detection of failed sign-ins, and review of access-policy decisions | Written by the API; available to database administrators | No automated purge |
| **Change logs** | `change_logs` table, written by the stored procedures in `GobID-DB/procedures/` | Possibly (before and after copies of changed records, such as organization contacts, user roles and user applications, plus the actor ID) | Traceability of administrative changes | Stored in the GOB-ID database | No automated purge |
| **Machine-to-machine credentials** | `application_credentials` table | Not personal; sensitive secret | Letting a service obtain a token without a user | Client secrets stored only as BCrypt hashes and shown once, at creation; default expiry of 90 days (maximum 365); revocation and rotation | Until revoked or expired |
| **Token signing keys** | Not stored; derived at runtime (`GOBID.Infrastructure/Security/AppJwtSigningKeyResolver.cs`) | Not personal; sensitive secret | Signing and validating each application's tokens | Each application's key is derived with HMAC-SHA256 from the `Jwt:Key` master secret, which is supplied through environment variables or a secret store and is never committed | Not applicable |
| **Outgoing email** | Sent through the configured email service (Microsoft Graph, optional) | Yes (recipient address; password reset links; for new users, the initial password) | Account creation and password recovery | Reset links expire after 30 minutes | Not stored by GOB-ID beyond the user record; the email provider's retention applies |

## 2. Technical Safeguards

- **Password and secret hashing:** User passwords and machine-to-machine client secrets are hashed with BCrypt (work factor 12). Authorization codes and refresh tokens are stored only as SHA-256 hashes.
- **Short-lived, rotating tokens:** Access tokens (JWT) expire after 1 hour. Authorization codes are single-use and expire after 5 minutes. Refresh tokens rotate on every renewal.
- **Per-application signing keys:** Each application validates tokens with its own key, derived from the master secret with HMAC-SHA256, so one application's key cannot validate another application's tokens.
- **Role-based access control (RBAC):** Administration endpoints check the permissions carried in the caller's token.
- **Attribute-based access control (ABAC):** Policies by IP range or time window are evaluated at sign-in, on each token refresh, and on every request to the GOB-ID API.
- **Throttling of failed sign-ins:** Repeated failed sign-ins, for users and for machine-to-machine credentials, are rejected for a period after too many attempts from the same IP address.
- **Secrets outside the repository:** Every secret is an empty string in the repository. Operators supply them through .NET user secrets (local development), environment variables, or a secret store.
- **Transport and origin controls:** HTTPS redirection is enabled, and browser requests are limited to the origins listed in `AllowedClientOrigins`.
- **Logical deletion of accounts:** Deleting a user account marks it as deleted and inactive (`delete_user_account`), which keeps the audit trail consistent.

## 3. Known Gaps

- **Automated data retention and deletion:** The software does not yet delete expired sessions, used authorization codes, expired refresh tokens, or old log entries. Deploying institutions must apply their own retention periods through scheduled database maintenance.
- **Deletion on request:** Deleting a user account is logical, and IdentityHub has no deletion endpoint. Permanently deleting or anonymizing a person's data on request currently requires a database administrator.
- **Multi-factor authentication:** The audit log defines MFA event types, but multi-factor authentication is not implemented.
- **Initial password by email:** The welcome email for a new user includes the initial password. Institutions should keep the "change password at first sign-in" option enabled.
- **Encryption at rest:** Disk or volume encryption for the database is a deployment-layer responsibility.
