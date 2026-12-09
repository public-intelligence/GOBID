# Third-Party Licenses

This inventory lists the third-party software that **GOB-ID** depends on, with its version and license, and whether the license is compatible with the project's Apache License 2.0. It supports the IDB Code for Development requirement that third-party licenses are listed and verified, and DPGA Indicator 2 (Open Licensing).

Exact versions are pinned in the `.csproj` files and in `GobID-FrontEnd/package-lock.json`. Transitive .NET dependencies can be listed with `dotnet list package --include-transitive`.

## 1. Summary

- Every library is distributed under an open-source license compatible with Apache 2.0, mostly MIT, Apache 2.0 and BSD.
- **AutoMapper** is pinned to version 14, the last one under the MIT license (version 15 and later use the RPL-1.5 or a commercial license).
- **Font Awesome icons** (CC-BY-4.0 for the icons, MIT for the code) keep their attribution inside the package files.
- **lightningcss** (MPL-2.0) is used unmodified to build the styles.
- **No proprietary component is required.** SQL Server, Microsoft Graph and Azure Key Vault are optional alternatives (see [`PLATFORM_INDEPENDENCE.md`](PLATFORM_INDEPENDENCE.md)).

## 2. Optional components with non-open licenses

| Component | License | Open default |
|---|---|---|
| SQL Server 2019 or later, or Azure SQL Database | Proprietary (Microsoft EULA) | PostgreSQL 17 |
| Microsoft Graph (email) | Commercial service (Microsoft 365) | Optional; sign-in works without email |
| Azure Key Vault | Commercial service | Environment variables or any secret store |

## 3. GOB-ID API and IdentityHub (.NET, direct dependencies)

| Package | Version | License | Project | Note |
|---|---|---|---|---|
| AutoMapper | 14.0.0 | MIT | API and IdentityHub |  |
| Azure.Extensions.AspNetCore.Configuration.Secrets | 1.3.2 | MIT | API and IdentityHub | Optional (local development) |
| Azure.Identity | 1.19.0 / 1.14.2 | MIT | API and IdentityHub | Optional (local development) |
| BCrypt.Net-Next | 4.0.3 | MIT | API |  |
| BouncyCastle.Cryptography | 2.7.0 | MIT | API | Declared, not used in code |
| Dapper | 2.0.123 / 2.1.66 | Apache-2.0 | API |  |
| Exceptionless, Exceptionless.AspNetCore | 4.8.0 | Apache-2.0 | API |  |
| FluentEmail.Core, FluentEmail.Smtp | 3.0.2 | MIT | API | Declared, not used in code |
| FluentValidation.AspNetCore, FluentValidation.DependencyInjectionExtensions | 11.2.1 | Apache-2.0 | API |  |
| MailKit | 4.18.0 | MIT | API | Declared, not used in code |
| Microsoft.AspNetCore.Authentication.JwtBearer | 6.0.9 | MIT | API |  |
| Microsoft.AspNetCore.Http, Microsoft.AspNetCore.Http.Extensions | 2.3.11 | Apache-2.0 | IdentityHub |  |
| Microsoft.AspNetCore.Mvc.NewtonsoftJson | 6.0.8 | MIT | API |  |
| Microsoft.AspNetCore.Mvc.Versioning, .ApiExplorer | 5.0.0 | MIT | API |  |
| Microsoft.AspNetCore.OpenApi | 10.0.10 | MIT | IdentityHub |  |
| Microsoft.EntityFrameworkCore, .Design | 8.0.0 / 10.0.10 | MIT | API and IdentityHub |  |
| Npgsql.EntityFrameworkCore.PostgreSQL | See .csproj | PostgreSQL | API and IdentityHub | PostgreSQL (default) |
| Npgsql | See .csproj | PostgreSQL | API | PostgreSQL (default), with Dapper |
| Microsoft.EntityFrameworkCore.SqlServer | 8.0.0 / 10.0.10 | MIT | API and IdentityHub | SQL Server option |
| Microsoft.Extensions.Configuration.UserSecrets | 6.0.1 | MIT | API |  |
| Microsoft.Extensions.DependencyInjection.Abstractions | 10.0.10 | MIT | IdentityHub |  |
| Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore | 10.0.10 | MIT | IdentityHub |  |
| Microsoft.Graph | 5.103.0 | MIT | API | Client library for the optional email service |
| Microsoft.IdentityModel.Tokens, .Protocols.OpenIdConnect | 8.15.0 | MIT | API |  |
| Newtonsoft.Json | 13.0.1 | MIT | API |  |
| Portable.BouncyCastle | 1.9.0 | MIT | API | Declared, not used in code |
| Scalar.AspNetCore | 2.16.15 | MIT | IdentityHub |  |
| Serilog, Serilog.Extensions.Hosting, Serilog.Settings.Configuration, Serilog.Sinks.ApplicationInsights, Serilog.Sinks.Console | 2.11.0 to 5.0.0 | Apache-2.0 | API | Declared, not used in code |
| Swashbuckle.AspNetCore, .Annotations | 6.5.0 / 6.4.0 | MIT | API |  |
| System.Data.SqlClient | 4.9.0 | MIT | API | Declared, not used in code |
| System.IdentityModel.Tokens.Jwt | 8.15.0 / 7.1.2 | MIT | API |  |

All are compatible with Apache 2.0.

## 4. GOB-ID web (npm, packages that are part of the application)

88 packages are part of the application build. Development-only packages (Angular CLI, TypeScript, ESLint, Karma, Jasmine and others) are MIT or Apache-2.0 and are listed in `GobID-FrontEnd/package-lock.json`.

| Package | Version | License |
|---|---|---|
| @alloc/quick-lru | 5.2.0 | MIT |
| @ampproject/remapping | 2.3.0 | Apache-2.0 |
| @angular/common | 20.0.5 | MIT |
| @angular/compiler | 20.0.5 | MIT |
| @angular/core | 20.0.5 | MIT |
| @angular/forms | 20.0.5 | MIT |
| @angular/platform-browser | 20.0.5 | MIT |
| @angular/router | 20.0.5 | MIT |
| @babel/code-frame | 7.27.1 | MIT |
| @babel/helper-validator-identifier | 7.27.1 | MIT |
| @fortawesome/angular-fontawesome | 2.0.1 | MIT |
| @fortawesome/fontawesome-common-types | 6.7.2 | MIT |
| @fortawesome/fontawesome-svg-core | 6.7.2 | MIT |
| @fortawesome/free-regular-svg-icons | 6.7.2 | (CC-BY-4.0 AND MIT) |
| @fortawesome/free-solid-svg-icons | 6.7.2 | (CC-BY-4.0 AND MIT) |
| @isaacs/fs-minipass | 4.0.1 | ISC |
| @jridgewell/gen-mapping | 0.3.11 | MIT |
| @jridgewell/resolve-uri | 3.1.2 | MIT |
| @jridgewell/sourcemap-codec | 1.5.3 | MIT |
| @jridgewell/trace-mapping | 0.3.28 | MIT |
| @jsverse/transloco | 8.4.0 | MIT |
| @jsverse/transloco-utils | 8.4.0 | MIT |
| @jsverse/utils | 1.0.0-beta.5 | MIT |
| @public-intelligence/ui-core | 0.0.16 | Apache-2.0 |
| @tailwindcss/node | 4.1.11 | MIT |
| @tailwindcss/oxide | 4.1.11 | MIT |
| @tailwindcss/oxide-android-arm64 | 4.1.11 | MIT |
| @tailwindcss/oxide-darwin-arm64 | 4.1.11 | MIT |
| @tailwindcss/oxide-darwin-x64 | 4.1.11 | MIT |
| @tailwindcss/oxide-freebsd-x64 | 4.1.11 | MIT |
| @tailwindcss/oxide-linux-arm-gnueabihf | 4.1.11 | MIT |
| @tailwindcss/oxide-linux-arm64-gnu | 4.1.11 | MIT |
| @tailwindcss/oxide-linux-arm64-musl | 4.1.11 | MIT |
| @tailwindcss/oxide-linux-x64-gnu | 4.1.11 | MIT |
| @tailwindcss/oxide-linux-x64-musl | 4.1.11 | MIT |
| @tailwindcss/oxide-wasm32-wasi | 4.1.11 | MIT |
| @tailwindcss/oxide-win32-arm64-msvc | 4.1.11 | MIT |
| @tailwindcss/oxide-win32-x64-msvc | 4.1.11 | MIT |
| @tailwindcss/postcss | 4.1.11 | MIT |
| argparse | 2.0.1 | Python-2.0 |
| callsites | 3.1.0 | MIT |
| chownr | 3.0.0 | BlueOak-1.0.0 |
| cosmiconfig | 8.3.6 | MIT |
| detect-libc | 2.0.4 | Apache-2.0 |
| enhanced-resolve | 5.18.2 | MIT |
| error-ex | 1.3.4 | MIT |
| graceful-fs | 4.2.11 | ISC |
| import-fresh | 3.3.1 | MIT |
| is-arrayish | 0.2.1 | MIT |
| jiti | 2.4.2 | MIT |
| js-tokens | 4.0.0 | MIT |
| js-yaml | 4.3.2 | MIT |
| json-parse-even-better-errors | 2.3.1 | MIT |
| jwt-decode | 4.0.0 | MIT |
| lightningcss | 1.30.1 | MPL-2.0 |
| lightningcss-darwin-arm64 | 1.30.1 | MPL-2.0 |
| lightningcss-darwin-x64 | 1.30.1 | MPL-2.0 |
| lightningcss-freebsd-x64 | 1.30.1 | MPL-2.0 |
| lightningcss-linux-arm-gnueabihf | 1.30.1 | MPL-2.0 |
| lightningcss-linux-arm64-gnu | 1.30.1 | MPL-2.0 |
| lightningcss-linux-arm64-musl | 1.30.1 | MPL-2.0 |
| lightningcss-linux-x64-gnu | 1.30.1 | MPL-2.0 |
| lightningcss-linux-x64-musl | 1.30.1 | MPL-2.0 |
| lightningcss-win32-arm64-msvc | 1.30.1 | MPL-2.0 |
| lightningcss-win32-x64-msvc | 1.30.1 | MPL-2.0 |
| lines-and-columns | 1.2.4 | MIT |
| magic-string | 0.30.17 | MIT |
| minipass | 7.1.2 | ISC |
| minizlib | 3.0.2 | MIT |
| mkdirp | 3.0.1 | MIT |
| nanoid | 3.3.11 | MIT |
| ngx-image-cropper | 9.1.6 | MIT |
| ngx-mask | 19.0.7 | MIT |
| ngx-pagination | 6.0.3 | MIT |
| parent-module | 1.0.1 | MIT |
| parse-json | 5.2.0 | MIT |
| path-type | 4.0.0 | MIT |
| picocolors | 1.1.1 | ISC |
| postcss | 8.5.6 | MIT |
| resolve-from | 4.0.0 | MIT |
| rxjs | 7.8.2 | Apache-2.0 |
| source-map-js | 1.2.1 | BSD-3-Clause |
| tailwindcss | 4.1.11 | MIT |
| tapable | 2.2.2 | MIT |
| tar | 7.4.3 | ISC |
| toastify-js | 1.12.0 | MIT |
| tslib | 2.8.1 | 0BSD |
| yallist | 5.0.0 | BlueOak-1.0.0 |

## 5. Container images (`deploy/`)

| Image | Version | License |
|---|---|---|
| PostgreSQL | 17 | PostgreSQL License |
| .NET SDK and ASP.NET runtime | 8.0 and 10.0 | MIT |
| node | 22-alpine | MIT |
| nginx | 1.27-alpine | BSD-2-Clause |
