# Platform Independence and Open Alternatives

This document maps every external or proprietary dependency in **GOB-ID**, its implementation in the repository, the open-source alternative, and how to switch to it. It supports DPGA Indicator 4 (Platform Independence) and the IDB Code for Development requirement that tools can run without components under private or commercial licenses.

GOB-ID's own source code (GOB-ID API, GOB-ID web application, database scripts and IdentityHub) is licensed under the **Apache License 2.0**. **No closed component is mandatory:** GOB-ID runs end to end on open components, and every proprietary service is optional.

## 1. Component Inventory

| Component | Default in the open stack | Optional proprietary alternative | How to switch | Status |
|---|---|---|---|---|
| **GOB-ID database** | **PostgreSQL 17** (PostgreSQL License), with the scripts and stored procedures in `GobID-DB/` | SQL Server 2019 or later, or Azure SQL Database | Database provider and connection string in the API settings | **Done** |
| **IdentityHub database and search** | **PostgreSQL 17** with its built-in full-text search | SQL Server with Full-Text Search | Database provider and connection string in the IdentityHub settings; each provider has its own EF Core migrations | **Done** |
| **Object mapping library** | **AutoMapper 14** (MIT) | — | — | **Done** |
| **Frontend UI components** | `@public-intelligence/ui-core` (Apache-2.0), published on the public npm registry | — | — | **Done** |
| **Email** (confirmation, password recovery, new device) | Optional. Without an email service, sign-in works and the emails are not sent | Microsoft Graph (Microsoft 365) | `GraphMailSettings` in the API settings | **Optional.** An SMTP option is planned. |
| **Error tracking** | Optional. **Exceptionless** (Apache-2.0) can be self-hosted | — | `Exceptionless` settings | **Optional** |
| **Secrets** | Environment variables or any secret store; .NET user secrets in development | Azure Key Vault | Configuration only | **Optional** |
| **Organizational structure (PDS)** | GovOS PDS module | — | `PdsApiSettings` | **Optional** (only for the staff and position screens) |
| **Profile photos (document service)** | GovOS document service (DMS) | — | `DmsApiSettings` | **Optional** |
| **Reverse proxy and containers** | **nginx** (BSD-2-Clause) and Docker Compose, in `deploy/` | — | — | **Done** |

## 2. Open-Stack Configuration

The reference deployment in [`deploy/`](../deploy) runs GOB-ID with open components only: PostgreSQL for both databases, the .NET runtime (MIT), the Angular web application served by nginx, and no proprietary services. Steps are in the [installation guide](installation.md) and the [deployment runbook](deployment.md).

## 3. What Changes When an Optional Service Is Missing

| Missing service | Effect |
|---|---|
| Email | Sign-in, tokens and administration work. Confirmation, password recovery and new-device emails are not sent. |
| PDS | The staff and position screens show errors; everything else works. |
| Document service | Profile photos are disabled. |
| Exceptionless | Errors are not sent to error tracking; they still appear in the API logs. |
