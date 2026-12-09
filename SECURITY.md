# Security Policy

## Supported Versions

Security updates are provided for:

| Branch / Version | Supported |
|---|---|
| Latest release on `master` | Yes |
| `development` branch | Yes |
| Older commits or unmaintained forks | No |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, pull requests, or discussions.**

Instead, report vulnerabilities privately through one of the following channels:

1. **GitHub Private Vulnerability Reporting:** Use the "Report a vulnerability" button in the Security tab of `https://github.com/public-intelligence/GOBID/security/advisories`.
2. **Email:** Send an encrypted or plain-text report to Melissa Muñoz at `melissa@publicintelligence.ai`.

Please include:

- A clear description of the vulnerability and its potential impact;
- Step-by-step instructions or a minimal proof of concept to reproduce the issue;
- The affected branch, commit hash, or component (`GobID-BackEnd`, `GobID-FrontEnd`, `GobID-DB`, or `IdentityHub-BackEnd`).

**Do not include real personal data (such as national ID numbers), active tokens, or third-party credentials in your report.**

## What to Expect

- **Acknowledgment:** We will acknowledge receipt of your report within **30 business days**.
- **Assessment and remediation:** Following acknowledgment, we will provide an initial technical assessment and target remediation timeline.
- **Coordinated disclosure:** We ask that you give us reasonable time to develop, verify, and publish a fix before disclosing the vulnerability publicly. With your permission, we will credit you in the security advisory once the fix is released.

## Scope

This policy covers:

- The source code in `https://github.com/public-intelligence/GOBID`, including the SQL scripts under `GobID-DB/`;
- The configuration templates and reference deployment in the repository, such as `GOBID.Api/secrets.example.json` and the files in `deploy/`.

Live instances deployed and operated by independent institutions are the responsibility of those institutions. If you discover a vulnerability affecting a specific institutional deployment, please report it to us privately and we will coordinate notification with the operating institution.

## Exposed Secrets or Credentials

Secrets are always empty strings in the repository. Their keys are listed, without values, in `GOBID.Api/secrets.example.json`.

If you discover an exposed API key, signing key, password, connection string, or other credential in the repository or its git history:

1. Report it privately using the channels above;
2. We will immediately rotate or revoke the affected credential;
3. We will remove the secret from the repository and document any required operator action.

## Production Deployment Hardening (Summary)

The [hardening checklist](docs/security.md#hardening-checklist) and the [key and secret rotation](docs/security.md#key-and-secret-rotation) procedure in the technical manual are the full reference. Operators deploying GOB-ID in production must at minimum:

- Provide every secret (`connectionStrings:default`, `Jwt:Key`, `Jwt:AppKey`, `Exceptionless:ApiKey`, `GraphMailSettings:ClientSecret`, `PdsApiSettings:M2MClientSecret`, `DmsApiSettings:clientSecret`) through environment variables or a secret store. Never commit them.
- Use a long, random, unique value for `Jwt:Key`, the master key from which each application's token signing key is derived.
- Keep **IdentityHub** on an internal network, reachable only by the GOB-ID API. It has no authentication and must never be published to the internet.
- Behind a reverse proxy, forward the client IP correctly: access policies by IP range depend on it.
- Register each application's `redirect_url` exactly as the application sends it, and limit `AllowedClientOrigins` to the web origins you operate.
- Serve the GOB-ID web application and API only over HTTPS, publish only `/api/` of the API, and block `/swagger` at the proxy.
- Keep the database server private, and connect the API with a dedicated database user that only has the permissions described in the [database README](GobID-DB/README.md).
- Enable encryption at rest on the database volumes in accordance with your institution's security standards.
