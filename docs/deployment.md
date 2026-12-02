# Deployment runbook

How to deploy GOB-ID and IdentityHub on a Linux server with Docker, behind a TLS reverse proxy, and how to update, back up and roll back. The files referenced are in [`deploy/`](../deploy). They follow the layout of a verified staging installation; adapt names, sizes and the database location to your environment.

- [Target architecture](#target-architecture)
- [Requirements](#requirements)
- [1. Prepare the host](#1-prepare-the-host)
- [2. Databases](#2-databases)
- [3. Configuration](#3-configuration)
- [Build the web application](#build-the-web-application)
- [4. Build the images](#4-build-the-images)
- [5. Start](#5-start)
- [6. Reverse proxy and certificate](#6-reverse-proxy-and-certificate)
- [7. Verify](#7-verify)
- [8. First administrator and applications](#8-first-administrator-and-applications)
- [Updating](#updating)
- [Rollback](#rollback)
- [Backups](#backups)
- [Monitoring](#monitoring)
- [Troubleshooting](#troubleshooting)
- [Other hosting options](#other-hosting-options)

## Target architecture

```
                    Internet
                       │ 443 (80 → 301)
              ┌────────▼─────────┐
              │  reverse proxy   │  TLS · overwrites X-Forwarded-For · blocks /swagger and smtp-test
              └───┬──────────┬───┘
        /         │          │  /api/                       network "edge"
        ┌─────────▼──┐  ┌────▼──────────┐
        │ gobid-web  │  │  gobid-api    │──────────────┐
        │ nginx :80  │  │  .NET 8 :8080 │              │ network "internal"
        └────────────┘  └──┬─────────┬──┘     ┌────────▼────────┐
                           │         │        │ identityhub-api │  no authentication:
                           │         │        │ .NET 10 :8080   │  never on "edge"
                           │         │        └────────┬────────┘
                           ▼         ▼                 ▼
                SQL Server: GOB-ID DB        SQL Server: IdentityHub DB
                (+ PDS API, Graph, DMS, Exceptionless as configured)
```

One host name for GOB-ID (for example `gobid.example.gob.do`): the web at `/` and the API at `/api/`. Same origin for both, so the refresh cookie and CORS are simple.

## Requirements

| Item | Minimum |
|---|---|
| Host | Linux x64 (Ubuntu 22.04/24.04 tested), 2 vCPU, 4 GB RAM (+4 GB swap for builds), 30 GB disk |
| Docker | Engine 24+ with the Compose plugin 2.24+ and BuildKit |
| SQL Server | 2019+ (or Azure SQL) reachable from the host on 1433; Full-Text Search for IdentityHub |
| DNS | An `A` record for the GOB-ID host name pointing to the host |
| Firewall | 80 and 443 open to the users; SSH only from administration networks |
| Outbound | NuGet, npm and GitHub Packages (build), Microsoft Graph (email) |
| GitHub token | `read:packages`, for `@public-intelligence/ui-core` |

## 1. Prepare the host

```bash
# Docker logs rotation and address pools that do not collide with your networks (adjust ranges)
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json >/dev/null <<'EOF'
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "50m", "max-file": "5" },
  "default-address-pools": [ { "base": "10.98.0.0/16", "size": 24 } ]
}
EOF
# Docker Engine and Compose from Docker's repository: https://docs.docker.com/engine/install/ubuntu/
sudo usermod -aG docker "$USER"

# Code
git clone https://github.com/public-intelligence/GOBID.git ~/gobid
cd ~/gobid && git checkout master
```

## 2. Databases

On the SQL Server:

1. **GOB-ID:** create the database, run `GobID-DB/install.sql`, create the API login with least privilege and load the minimum data. The steps and the seed script are in [installation.md](installation.md#2-gob-id-database). In the seed script, set `@webUrl` to the public URL (`https://gobid.example.gob.do`).
2. **IdentityHub:** create the database and its login, then apply the migrations. Without the .NET SDK on the server, generate an idempotent script in a container and run it with `sqlcmd`:

   ```bash
   docker run --rm -v "$PWD/IdentityHub-BackEnd:/src" -w /src \
     -e ConnectionStrings__DefaultConnection="Server=unused;Database=unused" \
     mcr.microsoft.com/dotnet/sdk:10.0 sh -c '
       dotnet tool install --global dotnet-ef >/dev/null && export PATH="$PATH:/root/.dotnet/tools" &&
       dotnet ef migrations script --idempotent --project application --startup-project IdentityHub -o /src/identityhub-migrations.sql'
   sqlcmd -S <sql host> -U <admin> -C -d IdentityHub -i IdentityHub-BackEnd/identityhub-migrations.sql
   rm IdentityHub-BackEnd/identityhub-migrations.sql
   ```

3. Take a first backup of both databases.

## 3. Configuration

```bash
cd ~/gobid/deploy
cp .env.example .env                                   # GOBID_PUBLIC_URL, tags
cp gobid-api.env.example gobid-api.env                 # API settings and secrets
cp identityhub-api.env.example identityhub-api.env     # IdentityHub connection string
chmod 600 .env gobid-api.env identityhub-api.env
```

Fill them following [configuration.md](configuration.md). At least:

- `connectionStrings__default`, `Jwt__Key`, `Jwt__AppKey` (new for this installation);
- `Jwt__Issuer`, `ClientBaseUrl`, `Frontend__*` and `AllowedClientOrigins__0` with the public URL;
- `PdsApiSettings__*` (or the placeholder secret if PDS is not deployed);
- `GraphMailSettings__*` if email is available;
- the IdentityHub connection string.

These files are ignored by git (`deploy/*.env`). Keep a copy in your institution's secret store.

## Build the web application

The web bundle has its URLs compiled in. `Dockerfile.web` writes `src/environments/environment.ts` from the build arguments:

| Build argument | Value |
|---|---|
| `APP_URL` | `GOBID_PUBLIC_URL`, for example `https://gobid.example.gob.do` |
| `API_URL` | `GOBID_PUBLIC_URL` + `/api/v1` |
| `APPLICATION_ID` | GOB-ID's `application_id` (default `DF7FF72A-5321-F111-B7F2-6045BDB142AD`) |

It installs `@public-intelligence/ui-core` from GitHub Packages with the `npmrc` build secret (by default `~/.npmrc` of the user running the build, or `NPMRC_PATH` in `deploy/.env`). The token is not stored in the image.

## 4. Build the images

```bash
cd ~/gobid/deploy
export GOBID_TAG=$(git rev-parse --short HEAD) IH_TAG=$(git rev-parse --short HEAD)
docker compose build
docker images | grep -E 'gobid|identityhub'
```

Tag images with the commit, so you always know what is running and can return to the previous one. Record the tag in `deploy/.env`.

## 5. Start

```bash
docker compose up -d                     # gobid-api, gobid-web, identityhub-api
docker compose ps
docker compose logs -f gobid-api         # wait for "Now listening on: http://[::]:8080"
```

The API connects to the database on the first request, not at startup: a wrong connection string shows up in the next step.

## 6. Reverse proxy and certificate

**Option A: bundled proxy.** Put the certificate in `deploy/certs/` (`fullchain.pem`, `privkey.pem`), replace the host name in `deploy/proxy/gobid.conf`, then:

```bash
docker compose --profile proxy up -d
```

With Let's Encrypt (port 80 must reach the host):

```bash
sudo certbot certonly --standalone -d gobid.example.gob.do \
  --pre-hook  "docker compose -f $HOME/gobid/deploy/docker-compose.yml --profile proxy stop proxy" \
  --deploy-hook "cp /etc/letsencrypt/live/gobid.example.gob.do/*.pem $HOME/gobid/deploy/certs/" \
  --post-hook "docker compose -f $HOME/gobid/deploy/docker-compose.yml --profile proxy start proxy"
```

**Option B: your own proxy** (nginx, Apache, a load balancer, a WAF). Reproduce `deploy/proxy/gobid.conf`:

- `/api/` → `127.0.0.1:30011`, everything else → `127.0.0.1:30010`;
- overwrite `X-Forwarded-For` with the client address and send `X-Forwarded-Proto: https`;
- block `/swagger` and `/api/v1/Auth/smtp-test`;
- allow bodies of 10 MB (profile photos).

If a CDN or WAF sits in front of the proxy, make the proxy set `X-Forwarded-For` from the CDN's client-address header (for example `CF-Connecting-IP`) and accept traffic only from the CDN ranges; otherwise IP policies and audit see the CDN's addresses.

## 7. Verify

| Check | Expected |
|---|---|
| `docker compose ps` | Three services (four with the proxy) `running` |
| `curl -s http://127.0.0.1:30011/api/v1/public/application/DF7FF72A-5321-F111-B7F2-6045BDB142AD` | JSON with the GOB-ID application and its `redirectUrl` (database OK) |
| `curl -s http://127.0.0.1:30012/health` | `Healthy` (IdentityHub and its database) |
| `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:30010/app/DF7FF72A-5321-F111-B7F2-6045BDB142AD/login` | `200` |
| `docker compose exec gobid-api ls /app/Templates/Emails` | Four email templates |
| `curl -sI http://gobid.example.gob.do` | `301` to HTTPS |
| `https://gobid.example.gob.do/` in a browser | Sign-in page, valid certificate |
| `https://gobid.example.gob.do/swagger/index.html` | `404` |
| `sudo ss -ltnp \| grep -E ':3001[0-2] '` | Only on `127.0.0.1` |
| From another machine: port of IdentityHub | Not reachable |

## 8. First administrator and applications

1. Sign in at `https://gobid.example.gob.do` with the administrator from the seed script and change the password.
2. Register the organizations that will use the platform (each one gets GOB-ID installed and a local administrator role automatically).
3. Register each client application and its permissions, roles and users, and hand its secret to its operators (see [integration.md](integration.md)).
4. If PDS is deployed, create GOB-ID's M2M credential for PDS and PDS's credential for GOB-ID, put them in the `.env` files, and recreate the containers (`docker compose up -d --force-recreate gobid-api`).

## Updating

```bash
cd ~/gobid
git fetch && git checkout <release tag or commit>
# 1. Read the release notes: database changes come as scripts attached to the pull request.
# 2. Back up the databases (see below) and apply the database changes, if any.
cd deploy
export GOBID_TAG=$(git rev-parse --short HEAD) IH_TAG=$(git rev-parse --short HEAD)
docker compose build
docker compose up -d          # recreates only the services whose image changed
```

Then repeat the checks of step 7. Write the new tags in `deploy/.env`.

- IdentityHub schema changes: generate the idempotent migration script as in step 2 and run it before starting the new image.
- Changing `GOBID_PUBLIC_URL` requires rebuilding `gobid-web`.
- Changing `Jwt__Key`, `Jwt__Issuer` or `Jwt__Audience` invalidates every application's secret (see [security.md](security.md#key-and-secret-rotation)).

## Rollback

Images stay on the host until removed:

```bash
cd ~/gobid/deploy
GOBID_TAG=<previous tag> IH_TAG=<previous tag> docker compose up -d --no-build
```

If the release changed the database, restore the backup taken before it (`RESTORE DATABASE ... WITH REPLACE`) **only** if the old code cannot work with the new schema: a restore loses the sign-ins, sessions and changes made since the backup.

Clean old images once a release is stable: `docker image prune` or `docker rmi gobid-api:<tag>`.

## Backups

| What | How | When |
|---|---|---|
| GOB-ID database | `BACKUP DATABASE ... WITH COMPRESSION, CHECKSUM`, plus log backups if in full recovery | Daily full; before every update |
| IdentityHub database | Same | Daily full; before every update |
| `deploy/*.env` | In the institution's secret store | On every change |
| Certificates | Renewed by certbot; nothing to back up if it can re-issue | — |

```sql
BACKUP DATABASE [GOBID] TO DISK = N'/var/opt/mssql/backup/GOBID_full.bak'
  WITH COPY_ONLY, COMPRESSION, CHECKSUM, INIT;
```

Copy backups off the database server and **test a restore** periodically.

## Monitoring

| Signal | Where |
|---|---|
| Container state and restarts | `docker compose ps`, `docker events` |
| API logs | `docker compose logs gobid-api` (rotated by Docker), and Exceptionless if `Exceptionless__ApiKey` is set |
| IdentityHub health | `GET /health` on `127.0.0.1:30012` |
| API availability | `GET /api/v1/public/application/{GOB-ID application id}` through the public URL |
| Security events | `security_audit_logs` (failed sign-ins, `AUTHZ_FAILURE`), `login_logs` |
| Certificate expiry | `sudo certbot certificates`; `certbot renew --dry-run` |
| Disk | Docker images and logs, SQL Server data and backups |

## Troubleshooting

| Symptom | Check |
|---|---|
| `gobid-api` restarts at startup | `docker compose logs gobid-api`: an empty required setting (`Jwt__AppKey`, `PdsApiSettings__M2MClientSecret`, `AllowedClientOrigins__0`) |
| 500 on every request | Connection string or database login; SQL Server reachable from the container (`docker compose exec gobid-api` has no tools: test from the host with `sqlcmd`) |
| Sign-in page shows "application not found" | The GOB-ID application row is missing, or the web was built with another `APPLICATION_ID` or `API_URL` |
| Signed in, then back to the login page | Refresh cookie rejected: the site must be HTTPS; check `AllowedClientOrigins__0` equals the public URL exactly |
| Client application rejects the token | Its issuer, audience and secret: `Jwt__Issuer` must match character by character; get the secret again after any key change |
| A client application gets 401 on code exchange | Its `redirectUri` differs from the registered `redirect_url`, or the code was used or is older than 5 minutes |
| IP policies deny everyone, or audit shows the proxy IP | The proxy does not overwrite `X-Forwarded-For`, or `ASPNETCORE_FORWARDEDHEADERS_ENABLED` is not `true` |
| No emails | `GraphMailSettings__*`; the Entra ID application needs the `Mail.Send` application permission with admin consent. Errors appear in the API log. |
| Person screens fail | `identityhub-api` health; `PersonApiSettings__BaseUrl=http://identityhub-api:8080/api/` |
| Positions or localities fail | PDS not deployed or the M2M credential is wrong |
| Build of `gobid-web` fails at `npm ci` with 401/404 | The `npmrc` secret has no valid GitHub token with `read:packages` |
| Time-window policies off by hours | The policy's time zone; `TZ` of the container |

## Other hosting options

The images and settings are the same on other platforms:

- **Azure App Service:** one Web App for the API (container or code), one for IdentityHub with access restrictions (VNet integration, no public access), and the web bundle on Static Web Apps or Storage static website (`src/routes.json` provides the SPA fallback for Static Web Apps). Put secrets in Key Vault and reference them from App Settings with the exact setting names; see [`GobID-BackEnd/docs/secrets-rules.md`](../GobID-BackEnd/docs/secrets-rules.md).
- **Kubernetes:** one Deployment per image, IdentityHub as a `ClusterIP` service only, secrets as Kubernetes Secrets or a CSI secret store, and an Ingress with the same rules as `deploy/proxy/gobid.conf`.
- **IIS on Windows:** publish the APIs with `dotnet publish -c Release` and the ASP.NET Core Hosting Bundle; serve the web bundle as a static site with URL Rewrite falling back to `index.html`.
