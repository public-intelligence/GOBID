# GOB-ID technical manual

Technical documentation of GOB-ID and IdentityHub for the teams that develop, deploy, operate, audit or integrate with them. It does not cover end-user operation of the console.

| Chapter | For | Content |
|---|---|---|
| [Architecture](architecture.md) | Everyone | Components, context, main flows, design decisions, known limitations |
| [Installation](installation.md) | Developers | Local environment step by step, first data and first sign-in |
| [Configuration](configuration.md) | Developers, operators | Every setting of the API, IdentityHub and web, and which values must agree |
| [Backend](backend.md) | Developers | API structure, pipeline, authentication and authorization, endpoints, data access, errors, integrations |
| [Frontend](frontend.md) | Developers | Angular structure, routes, guards, tokens in the browser, permissions, i18n, builds |
| [Database](database.md) | Developers, DBAs | Domain model, tables by area, stored procedures, schema changes, operations |
| [IdentityHub](identityhub.md) | Developers, operators | Person and legal-entity registry: endpoints, model, migrations |
| [Security](security.md) | Architects, security, operators | Trust boundaries, keys, tokens, sessions, access control, secrets, hardening checklist, rotation |
| [Integration](integration.md) | Teams of client applications | Registering an application, sign-in, token validation, refresh, M2M |
| [Deployment runbook](deployment.md) | Operators | Docker deployment behind a TLS proxy, verification, updates, rollback, backups, monitoring, troubleshooting |

Deployment reference files are in [`../deploy`](../deploy). Project READMEs: [API](../GobID-BackEnd/README.md), [web](../GobID-FrontEnd/README.md), [database](../GobID-DB/README.md), [IdentityHub](../IdentityHub-BackEnd/README.md).

## Quick facts

| | |
|---|---|
| GOB-ID application id | `DF7FF72A-5321-F111-B7F2-6045BDB142AD` |
| API base path | `/api/v1/` |
| Local ports | API `https://localhost:7053` / `http://localhost:5053`, IdentityHub `http://localhost:5135`, web `http://localhost:4200` |
| Token | JWT HS256, 1 hour, `kid = app:{applicationId}`, permissions in the `permissions` claim as a JSON string |
| Sign-in URL for an application | `{GOB-ID web}/app/{applicationId}/login` |
| Code exchange | `POST /api/v1/Auth/token` |
| M2M token | `POST /api/v1/Auth/app/token` |

## Keeping this manual current

Update the chapter in the same pull request as the change it describes: new settings in [configuration.md](configuration.md), new tables or procedures in [database.md](database.md), new permission codes in [backend.md](backend.md#permission-codes-used-by-the-api) and in the seed script of [installation.md](installation.md#3-load-the-minimum-data), and new deployment steps in [deployment.md](deployment.md).
