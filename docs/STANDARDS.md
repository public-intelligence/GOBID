# Open Standards and Best Practices

This document lists the open technical standards, specifications, and software-engineering practices followed by **GOB-ID**, along with verifiable repository evidence. It supports DPGA Indicator 8 (Adherence to Standards and Best Practices).

## 1. Adopted Standards and Practices (Verified in Repository)

| Standard or practice | Specification / Reference | Evidence in repository |
|---|---|---|
| **OpenAPI Specification** | <https://spec.openapis.org/oas/latest.html> | GOB-ID API documented with Swagger (`GobID-BackEnd/GOBID.Api/Startup.cs`, served at `/swagger`); IdentityHub with OpenAPI and Scalar (`IdentityHub-BackEnd/IdentityHub/Program.cs`) |
| **JSON Web Token (JWT, RFC 7519)** | <https://www.rfc-editor.org/rfc/rfc7519> | Access tokens, email confirmation tokens and password reset tokens (`GobID-BackEnd/GOBID.Infrastructure/Services/AuthService.cs`) |
| **HMAC (RFC 2104) with SHA-256** | <https://www.rfc-editor.org/rfc/rfc2104> | Token signatures (HS256) and per-application signing keys derived from a master secret (`GOBID.Infrastructure/Security/AppJwtSigningKeyResolver.cs`) |
| **SHA-256 (FIPS 180-4)** | <https://csrc.nist.gov/pubs/fips/180-4/upd1/final> | Authorization codes and refresh tokens are stored only as hashes (`AuthService.cs`) |
| **bcrypt password hashing** | <https://www.usenix.org/legacy/events/usenix99/provos/provos.pdf> | User passwords and machine-to-machine client secrets, work factor 12 (`UserService.cs`, `ApplicationCredentialService.cs`, `Security/SecretHasher.cs`) |
| **Role-based and attribute-based access control** | NIST SP 800-162 (ABAC): <https://csrc.nist.gov/pubs/sp/800/162/upd2/final> | Roles and permissions per application installation; policies by IP range and time window evaluated at sign-in, refresh and on every request |
| **Versioned REST API** | <https://github.com/dotnet/aspnet-api-versioning> | URL versioning (`/api/v1/...`) configured in `Startup.cs` |
| **Health checks** | <https://learn.microsoft.com/aspnet/core/host-and-deploy/health-checks> | IdentityHub exposes `/health` (`IdentityHub-BackEnd/IdentityHub/Program.cs`) |
| **Internationalization** | <https://jsverse.gitbook.io/transloco> | Sign-in and account pages translated into 13 languages with the same keys (`GobID-FrontEnd/src/assets/i18n/`) |
| **Apache License 2.0 / SPDX** | <https://spdx.org/licenses/Apache-2.0.html> | Root [`LICENSE`](../LICENSE), [`NOTICE`](../NOTICE), and `"license": "Apache-2.0"` in `GobID-FrontEnd/package.json` |
| **Contributor Covenant (v2.1)** | <https://www.contributor-covenant.org/version/2/1/code_of_conduct/> | Adopted in [`CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md) |
| **Developer Certificate of Origin (v1.1)** | <https://developercertificate.org/> | Adopted in [`CONTRIBUTING.md`](../CONTRIBUTING.md) |
| **OCI Containers / Docker Compose** | <https://opencontainers.org/> | Reference deployment with Dockerfiles, Docker Compose and an nginx proxy in [`deploy/`](../deploy), described in the [deployment runbook](deployment.md) |
| **Technical documentation kept with the code** | N/A | [Technical manual](README.md) in `docs/`, updated in the same pull request as the change it describes |

## 2. Standards Under Adoption or Pending Verification

| Standard or practice | Specification / Reference | Current status |
|---|---|---|
| **OAuth 2.0 (RFC 6749) & OpenID Connect** | <https://www.rfc-editor.org/rfc/rfc6749> · <https://openid.net/specs/openid-connect-core-1_0.html> | GOB-ID uses its own authorization-code exchange (`POST /api/v1/Auth/token`). It does not expose the standard OpenID Connect endpoints (discovery and JWKS), so applications need GOB-ID-specific code to sign in |
| **Automated testing and continuous integration** | N/A | The GOB-ID API and IdentityHub have no test projects, and there is no CI workflow in the repository |
| **Semantic Versioning (SemVer 2.0.0) and Keep a Changelog** | <https://semver.org/> · <https://keepachangelog.com/en/1.1.0/> | There are no tagged releases and no `CHANGELOG.md` |
| **WCAG 2.2 (Accessibility)** | <https://www.w3.org/TR/WCAG22/> | The sign-in pages and administration console have not been audited |
| **OWASP ASVS** | <https://owasp.org/www-project-application-security-verification-standard/> | Several controls are implemented (hashing, token rotation, RBAC and ABAC, throttling, secrets outside the repository), but no formal assessment has been completed |
| **CycloneDX / SPDX SBOM** | <https://cyclonedx.org/> · <https://spdx.dev/> | No software bill of materials is generated; the license inventory is in [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md) |

## 3. Principles for Digital Development

GOB-ID follows the nine [Principles for Digital Development](https://digitalprinciples.org/), as updated in 2024.

| Principle | How GOB-ID applies it | Evidence |
|---|---|---|
| **Understand the existing ecosystem** | Existing government systems connect to GOB-ID through a documented sign-in flow instead of being rebuilt, and IdentityHub reuses official registries of persons and legal entities. | [`docs/integration.md`](integration.md), [`docs/identityhub.md`](identityhub.md) |
| **Share, reuse, and improve** | Open source under Apache 2.0. Every application reuses one sign-on instead of building its own. Anyone can propose improvements through public pull requests. | [`LICENSE`](../LICENSE), [`CONTRIBUTING.md`](../CONTRIBUTING.md) |
| **Design with people** | Administrators manage organizations, applications, users, roles and policies from a console, without programming. The user manual is organized around their jobs to be done. | User manual ([English](User_Manual_GOB-ID.pdf) · [Español](Manual_Usuario_GOB-ID.pdf)) |
| **Design for inclusion** | The sign-in and account pages are available in 13 languages, and public applications let people create their own account with their identity document. | `GobID-FrontEnd/src/assets/i18n/`, [`docs/USE_CASES.md`](USE_CASES.md) (UC-08) |
| **Build for sustainability** | Institutions run it on their own infrastructure, on an open database, with a documented reference deployment, and the technical manual is updated together with the code. | [`docs/deployment.md`](deployment.md), [`docs/PLATFORM_INDEPENDENCE.md`](PLATFORM_INDEPENDENCE.md) |
| **Establish people-first data practices** | Identity, institutional relationship and permissions are kept apart; passwords and secrets are stored only as hashes; the data inventory states what is collected and why. | [`docs/DATA_INVENTORY.md`](DATA_INVENTORY.md), [`PRIVACY.md`](../PRIVACY.md) |
| **Create open and transparent practices** | Public repository and technical manual. Sign-ins, security events, access-policy decisions and administrative changes are logged. | [`docs/security.md`](security.md#audit-and-monitoring), [`docs/database.md`](database.md) |
| **Anticipate and mitigate harms** | Short-lived and rotating tokens, per-application signing keys, access policies by IP and time window, throttling of failed sign-ins, session revocation and a hardening checklist for operators. | [`docs/security.md`](security.md), [`SECURITY.md`](../SECURITY.md) |
| **Use evidence to improve outcomes** | The dashboard shows monthly sign-ins and accesses, and the session list shows who signed in, from where and to which application. | User manual |

## 4. Relationship to the GovOS architecture

GOB-ID is the shared identity layer of GovOS, the open digital public infrastructure described in the vision paper [*The Operative Republic*](https://publicintelligence.ai/govos). GovOS follows a Federated Bounded-Context Microservices with Centralized Orchestration (FeBMO) architecture: each institution keeps ownership of its systems and data, while shared services connect them. GOB-ID applies that architecture as follows:

- **Shared identity.** Every GovOS application, such as Bot Factory and PDS, relies on one sign-on instead of building its own.
- **Three questions kept apart.** *Who you are* (IdentityHub), *where you work* (organizations and staff) and *what you can do* (roles and permissions per application) stay consistent across the ecosystem.
- **Institutions keep control.** Each organization installs the applications it uses and decides roles and access policies for its own users.
- **Reuse of official sources.** IdentityHub looks up persons and legal entities without replacing the legal responsibilities of the institutions that own those registries.
