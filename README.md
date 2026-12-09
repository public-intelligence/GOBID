# GOB-ID (GovID)

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

*Léelo en español: [README.es.md](README.es.md)*

Open-source shared identity and access control platform for government applications (GovID). Many applications share a single sign-on and a common administration of users, institutions, roles, permissions and access policies. GOB-ID is the identity layer of [GovOS](https://publicintelligence.ai/govos), the open-source digital public infrastructure developed by the Center for Public Intelligence (CPI).

- [Description and context](#description-and-context)
- [Overview](#overview)
- [Documentation](#documentation)
- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [How an application signs in](#how-an-application-signs-in)
- [Testing](#testing)
- [Deployment notes](#deployment-notes)
- [Contributing](#contributing)
- [Third-party software](#third-party-software)
- [Authors](#authors)
- [License](#license)
- [Additional resources](#additional-resources)
- [Vision](#vision)

## Description and context

GOB-ID is an open-source identity and access platform for government applications. It gives every application one shared sign-on and a common way to manage users, institutions, roles, permissions and access policies.

**What it does.** Applications send people to GOB-ID to sign in and receive a token with the person's organization, application and permissions. Administrators register each application once, decide by role what each person can do in it, limit access by IP range or time window, and see and revoke active sessions. Services without a person use machine-to-machine credentials. Alongside it, IdentityHub provides person and legal-entity lookups.

**Context.** GOB-ID is developed and maintained by the Center for Public Intelligence (CPI), a non-profit research and implementation lab based in Santo Domingo, Dominican Republic, as the shared identity layer of GovOS, an open digital public infrastructure for government services described in the vision paper *The Operative Republic*. It was first built for government services in the Dominican Republic and can be deployed by any government.

**Challenges it addresses.**

- **A new password for every system.** Each government system no longer builds its own sign-in; people use one account across applications.
- **Scattered permissions.** GOB-ID keeps *who you are*, *where you work* and *what you can do* apart, so permissions stay consistent across applications.
- **Access control.** Policies, roles and sessions are managed in one place, and sessions can be revoked when an account is compromised.

## Overview

- **Single sign-on.** Applications send users to GOB-ID to sign in and receive a token that carries the user's organization, application and permissions.
- **Organizations and applications.**
  - Each institution is an organization.
  - Each application is installed per organization.
  - A user only reaches the applications of the organizations they have access to.
- **Role-based access control (RBAC).** Roles belong to an application installed in an organization. Their permissions are the application's own codes. Roles can also follow a position in the organizational structure (PDS).
- **Attribute-based access control (ABAC).** Policies by IP range or time window, evaluated at sign-in, on each refresh and on every request to the GOB-ID API.
- **Machine-to-machine (M2M).** Credentials, bound to an application installation, that let a service obtain a token without a user.
- **Administration console.** It manages organizations, applications and their credentials, users, roles, permissions, policies, sessions and staff.
- **IdentityHub.** Person and legal-entity lookups, a shared registry that GOB-ID uses to identify people.

## Documentation

The technical manual is in [`docs/`](docs/README.md):

| Chapter | Content |
|---|---|
| [Architecture](docs/architecture.md) | Components, flows, design decisions and known limitations |
| [Installation](docs/installation.md) | Local environment step by step, including the minimum data and the first administrator |
| [Configuration](docs/configuration.md) | Every setting of the API, IdentityHub and the web application |
| [Backend](docs/backend.md) | API structure, authentication, authorization, endpoints, data access |
| [Frontend](docs/frontend.md) | Angular structure, routes, guards, permissions, i18n, builds |
| [Database](docs/database.md) | Domain model, tables, stored procedures, schema changes |
| [IdentityHub](docs/identityhub.md) | Person and legal-entity registry |
| [Security](docs/security.md) | Keys, tokens, sessions, access control, secrets, hardening checklist |
| [Integration](docs/integration.md) | How a client application signs in and validates tokens; M2M |
| [Deployment runbook](docs/deployment.md) | Docker deployment, verification, updates, rollback, backups, troubleshooting |

## Architecture

```
 Applications (Bot Factory, PDS, ...) ──redirect──▶ GOB-ID web (Angular): sign-in pages and administration console
        │                                               │
        │  POST /api/v1/Auth/token (code exchange)       ▼
        └─────────────────────────────────────▶ GOB-ID API (.NET 8) ───▶ PostgreSQL or SQL Server: GOB-ID database
                                                        │                (tables and stored procedures, GobID-DB/)
                                                        ├──▶ IdentityHub API (.NET 10) ───▶ PostgreSQL or SQL Server: IdentityHub database
                                                        ├──▶ PDS (positions and localities, M2M)
                                                        └──▶ Email (Microsoft Graph, optional), error tracking (Exceptionless, optional)
```

## Repository structure

| Folder | Description | Stack |
|---|---|---|
| [`GobID-BackEnd/`](GobID-BackEnd/README.md) | GOB-ID API: authentication, authorization, tokens and administration | .NET 8 |
| [`GobID-FrontEnd/`](GobID-FrontEnd/README.md) | Sign-in pages and administration console | Angular 20 |
| [`GobID-DB/`](GobID-DB/README.md) | SQL scripts that create the GOB-ID database structure (no data) | PostgreSQL and SQL Server |
| [`IdentityHub-BackEnd/`](IdentityHub-BackEnd/README.md) | IdentityHub API: person and legal-entity lookups | .NET 10 |
| [`docs/`](docs/README.md) | Technical manual, use cases, user manuals, standards, platform independence and data inventory | Markdown and PDF |
| [`deploy/`](deploy) | Reference deployment: Dockerfiles, Docker Compose, nginx proxy, settings templates | Docker |

## Tech stack

| Component | Stack |
|---|---|
| GOB-ID API | ASP.NET Core 8, EF Core and Dapper over stored procedures (PostgreSQL or SQL Server), JWT (HS256), BCrypt, FluentValidation, AutoMapper 14, Swagger, optional Exceptionless and Microsoft Graph for email |
| GOB-ID web | Angular 20, Tailwind CSS 4, `@public-intelligence/ui-core` (public npm, Apache-2.0), Karma and Jasmine |
| IdentityHub API | ASP.NET Core 10, EF Core with migrations, OpenAPI and Scalar |
| Databases | PostgreSQL 17 (default) or SQL Server 2019 or later: one database for GOB-ID and one for IdentityHub |

## Getting started

### Prerequisites

- .NET 8 SDK (GOB-ID API) and .NET 10 SDK (IdentityHub)
- Node.js 22 and npm
- PostgreSQL 17 (default), or SQL Server 2019 or later with Full-Text Search
- No private credentials: every package installs from public registries (NuGet and npm)

The full list of dependencies, with their versions, is in the [installation guide](docs/installation.md#dependencies).

### Steps

1. **GOB-ID database.**
   - Create an empty database and run [`GobID-DB/install.sql`](GobID-DB/README.md).
   - Then load the minimum data: catalogs, the GOB-ID application and its permissions, and a first administrator. The [installation guide](docs/installation.md#3-load-the-minimum-data) has a ready script.
2. **IdentityHub database.** From `IdentityHub-BackEnd/`:

   ```bash
   dotnet ef database update --project application --startup-project IdentityHub
   ```

3. **GOB-ID API.**
   - Set the secrets with .NET user secrets. The keys are in [`GOBID.Api/secrets.example.json`](GobID-BackEnd/GOBID.Api/secrets.example.json).
   - Run `dotnet run --project GOBID.Api` from `GobID-BackEnd/`. It listens on `http://localhost:5053` and serves Swagger at `/swagger`.
4. **IdentityHub API.** Run `dotnet run --project IdentityHub` from `IdentityHub-BackEnd/`. It listens on `http://localhost:5135`.
5. **GOB-ID web.**
   - Run `npm ci && npm start` from `GobID-FrontEnd/`. It opens on `http://localhost:4200`.

The [installation guide](docs/installation.md) has every step in detail, and each project README has the details of its configuration.

## How an application signs in

1. **Registration.** A GOB-ID administrator registers the application with its `redirect_url`, installs it in one or more organizations and defines its permissions and roles.
2. **Redirect.** The application sends the user to `{GOB-ID web}/app/{applicationId}/login`.
3. **Return.** After the user signs in, GOB-ID sends them back to the `redirect_url` with an authorization `code` (valid for 5 minutes) and the chosen `orgAppId`.
4. **Code exchange.** The application's backend calls `POST /api/v1/Auth/token` with `code`, `organizationApplicationId` (the `orgAppId` it received) and the same `redirectUri`. It receives:
   - an access token (JWT, 1 hour) with the user, organization, application installation, permissions and session;
   - a rotating refresh token, which is renewed at `POST /api/v1/Auth/refresh`.
5. **Validation.** The application validates tokens with its own application secret: the key id is `app:{applicationId}`.

Services without a user use their M2M credential at `POST /api/v1/Auth/app/token`. The [integration guide](docs/integration.md) has the details and examples.

## Testing

There is no meaningful automated test suite in this repository yet. GobID-FrontEnd only has Angular's default spec (`cd GobID-FrontEnd && npm test`), and the GOB-ID API and IdentityHub have no test projects.

## Deployment notes

- **Secrets** are empty strings in the repository. In a server, provide them through environment variables or a secret store. Never commit them.
- **IdentityHub has no authentication.** Keep it on an internal network, reachable only by the GOB-ID API.
- **Behind a reverse proxy,** forward the client IP correctly: ABAC policies by IP range depend on it.
- **Publish only `/api/` of the API** through the proxy and block `/swagger`.
- **Every application** that signs in through GOB-ID needs its `redirect_url` registered exactly as it sends it.

The [deployment runbook](docs/deployment.md) covers a full installation with Docker, and [`docs/security.md`](docs/security.md#hardening-checklist) has the hardening checklist.

## Contributing

Contributions are welcome. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request. Everyone who participates follows the [Code of Conduct](CODE_OF_CONDUCT.md). Report security issues privately, as described in [`SECURITY.md`](SECURITY.md). Who maintains the project and how reports are handled is in [`MAINTAINERS.md`](MAINTAINERS.md). In short:

- Work in a branch from `development` and open a pull request against it. `master` receives approved versions.
- Database changes go to [`GobID-DB/`](GobID-DB/README.md): one file per table or stored procedure, and keep `install.sql` in dependency order.
- Update the [technical manual](docs/README.md) in the same pull request when a change affects settings, the database, permissions, the API or the deployment.

## Third-party software

GOB-ID depends on third-party packages that keep their own licenses. The full inventory, with each package, its version, its license and whether it is compatible with Apache 2.0, is in [`docs/THIRD_PARTY_LICENSES.md`](docs/THIRD_PARTY_LICENSES.md). Every library is open source; AutoMapper is pinned to version 14, the last one under the MIT license. Optional external services (Microsoft Graph for email, Exceptionless, Azure Key Vault) are listed in [`docs/PLATFORM_INDEPENDENCE.md`](docs/PLATFORM_INDEPENDENCE.md).

## Authors

GOB-ID and IdentityHub are developed and maintained by the **Center for Public Intelligence (CPI)**. They were designed and built with the participation of:

| Name | Role |
|---|---|
| Rainier Mallol | Software Architecture Design |
| José Ant. Cid Troncoso | Lead Engineer |
| Angel Peña | Engineer |
| Frailin Ogando | Engineer |
| Cristian Jimenez | Engineer |

Maintainers: Rainier Mallol and José Cid. See [`MAINTAINERS.md`](MAINTAINERS.md).

This list recognizes participation in the design and development of GOB-ID and IdentityHub. It does not grant any copyright, ownership, license or other legal right in the software or its name. All rights belong exclusively to the copyright holders listed under [License](#license).

## License

Copyright 2026 Rainier Christopher Domingo Mallol Cotes, Jean Antonio Garcia Periche and Melissa Michelle Muñoz Suro, co-founders of the Center for Public Intelligence (CPI).

Licensed under the [Apache License, Version 2.0](LICENSE). See [`NOTICE`](NOTICE).

## Additional resources

- User manual: [English](docs/User_Manual_GOB-ID.pdf) · [Español](docs/Manual_Usuario_GOB-ID.pdf)
- [Use cases](docs/USE_CASES.md)
- [Technical manual](docs/README.md): architecture, installation, configuration, security, integration and deployment
- [GovID product page](https://publicintelligence.ai/gob-id)
- [Evidence for the Digital Public Goods Standard and the IDB Code for Development catalog](https://publicintelligence.ai/gob-id/dpg)
- [GovOS, the open-source digital public infrastructure by CPI](https://publicintelligence.ai/govos)
- [GovOS solution overview](docs/GovOS_Solution_Overview.pdf)
- [Third-party licenses](docs/THIRD_PARTY_LICENSES.md) · [Platform independence](docs/PLATFORM_INDEPENDENCE.md) · [Data inventory](docs/DATA_INVENTORY.md) · [Data extraction](docs/DATA_EXTRACTION.md) · [Open standards](docs/STANDARDS.md) · [Privacy](PRIVACY.md)

## Vision

> *“Modern cross-institutional services require trusted identity, permissions, and discoverability.”*
>
> — ***Rainier Mallol***, *The Operative Republic*

GOB-ID follows the software architecture and best practices of the vision paper [*The Operative Republic: Building an Operating System for Dominican Government Services*](https://publicintelligence.ai/govos), by Rainier Mallol.

The paper argues that the next phase of public-sector modernization will be defined less by portals and more by **Digital Public Infrastructure**: shared, interoperable capabilities that many institutions can reuse instead of rebuilding. Its architecture, **Federated Bounded-Context Microservices with Centralized Orchestration (FeBMO)**, lets each institution retain ownership of its systems and data, while shared identity, workflow governance, audit trails and service standards bring them together as one coherent service environment. Each system is designed to create value on its own and to become more powerful when connected to the others.

GOB-ID is the shared identity layer of that architecture. It provides authentication, authorization, role-based (RBAC) and attribute-based (ABAC) access control, and an application catalogue shared across subscribed institutions, so every application relies on one single sign-on instead of building its own. Its model keeps three questions apart, *who you are*, *where you work* and *what you can do*, so identity, institutional relationships and application permissions stay consistent across the whole ecosystem. Alongside it, **IdentityHub** provides person and company lookups, in line with the paper's intent to reuse official sources of truth without replacing the legal responsibilities of the institutions that own them.

*Built to help move government services from fragmented coordination to structured execution.*
