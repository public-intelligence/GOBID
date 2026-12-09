# Contributing to GOB-ID

Thank you for your interest in contributing to **GOB-ID**. GOB-ID is maintained by the **Center for Public Intelligence (CPI)** and licensed under the [Apache License, Version 2.0](LICENSE).

## Before You Start

- **Discuss large changes first:** Open a GitHub issue to discuss new features, architectural changes, database schema changes, or changes to the sign-in flow before writing code. Every connected application depends on that flow.
- **Code of Conduct:** All contributors and maintainers are expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md).
- **Security vulnerabilities:** Do **not** report security issues in public GitHub issues. Follow the private reporting process in [SECURITY.md](SECURITY.md).

## Development Setup

Follow the [installation guide](docs/installation.md). It covers the prerequisites, every dependency with its version, both databases with their minimum data, both APIs, the web application and the first sign-in. In short, you need:

- .NET 8 SDK (GOB-ID API) and .NET 10 SDK (IdentityHub), with `dotnet-ef`;
- Node.js 22 and npm;
- PostgreSQL 17 (default), or SQL Server 2019 or later with Full-Text Search.

Every package installs from public registries; no private credentials are needed. The [technical manual](docs/README.md) explains the architecture, configuration, database, security and integration in detail.

## Contribution Workflow

1. **Fork and branch:** Fork the repository and create a feature or fix branch from `development`.
2. **Keep changes focused:** Write clear, cohesive commits. Add automated tests where you can (see step 8).
3. **Sign off your commits (DCO):** Include a `Signed-off-by` line in every commit message (`git commit -s`).
4. **Database changes:**
   - GOB-ID schema changes go to [`GobID-DB/`](GobID-DB/README.md): one file per table or stored procedure, for every supported database. Keep `install.sql` in dependency order.
   - IdentityHub schema changes go through EF Core migrations in `IdentityHub-BackEnd/application/`.
5. **Documentation:** When a change affects settings, the database, permissions, the API or the deployment, update the matching chapter of the [technical manual](docs/README.md) in the same pull request.
6. **Interface text:** The web application uses Transloco. When you add or change interface text, update the key in every language file under `GobID-FrontEnd/src/assets/i18n/`. All files share the same keys.
7. **Secrets:** A secret is always an empty string in the repository. Never put a secret value in `appsettings*.json`, not even a temporary or example one. To document a new secret, add its key, without a value, to `GOBID.Api/secrets.example.json`.
8. **Build and test:**
   ```bash
   cd GobID-BackEnd && dotnet build
   cd IdentityHub-BackEnd && dotnet build
   cd GobID-FrontEnd && npm run build && npm test
   ```
   GOB-ID does not have a meaningful automated test suite yet: the GOB-ID API and IdentityHub have no test projects, and the web application only has Angular's default spec. Contributions that add tests are especially welcome. In the pull request, describe how you tested your change manually (for example, the sign-in flow of a test application).
9. **Open a pull request:** Target the `development` branch. `master` receives reviewed, approved releases from `development`.

## Security and Data Hygiene

**Never commit** any of the following to the repository:

- Real API keys, passwords, connection strings, JWT signing keys, certificates, or local secret files;
- Real personal data, such as names, national ID or passport numbers, tax IDs, email addresses, IP addresses or photos;
- Unauthorized references to institutional deployments, customer names, or environment URLs.

## Licensing and Ownership of Contributions

All contributions to GOB-ID are licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE)). By submitting a pull request, you agree that your contribution is offered under the terms of Section 5 of the Apache License 2.0.

### Developer Certificate of Origin (DCO)

Every commit must include a `Signed-off-by` trailer (`git commit -s`) certifying that you have the right to submit the work under the project's license, in accordance with the [Developer Certificate of Origin v1.1](https://developercertificate.org/):

```text
Signed-off-by: Your Name <your.email@example.com>
```

## Pull Request Review

Every pull request is reviewed by a project maintainer before merging into `development`.

- **Maintainers:** Rainier Mallol and José Cid (see [MAINTAINERS.md](MAINTAINERS.md))
- **Expected response time:** We aim to provide an initial review or triage response within **30 days**.
- **General inquiries:** Melissa Muñoz (`melissa@publicintelligence.ai`)
