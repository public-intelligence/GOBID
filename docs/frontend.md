# Frontend (GOB-ID web)

Angular 20 application in [`GobID-FrontEnd/`](../GobID-FrontEnd/README.md). It serves two things from one build:

- **The sign-in pages** that every connected application redirects its users to.
- **The administration console** of GOB-ID itself, which signs in through those same pages like any other application.

- [Stack](#stack)
- [Folder structure](#folder-structure)
- [Bootstrap and providers](#bootstrap-and-providers)
- [Routes](#routes)
- [Authentication in the browser](#authentication-in-the-browser)
- [Permissions in the UI](#permissions-in-the-ui)
- [Calling the API](#calling-the-api)
- [Internationalization](#internationalization)
- [Environments and builds](#environments-and-builds)
- [Code style and tests](#code-style-and-tests)
- [How to add a new page](#how-to-add-a-new-page)

## Stack

| Concern | Library |
|---|---|
| Framework | Angular 20, standalone components, zoneless change detection (`provideZonelessChangeDetection`) |
| Styles | Tailwind CSS 4 (through `@tailwindcss/postcss`) and the styles of `@public-intelligence/ui-core` |
| Shared UI | [`@public-intelligence/ui-core`](https://github.com/public-intelligence/UICORE) 0.0.16 (admin layout, components), from GitHub Packages |
| i18n | `@jsverse/transloco` 8 |
| Tokens | `jwt-decode` 4 |
| Others | Font Awesome, `ngx-mask`, `ngx-pagination`, `ngx-image-cropper`, `toastify-js` |
| Tests | Karma and Jasmine |

`src/index.html` loads the Roboto and Poppins fonts from Google Fonts and the `toastify-js` CSS and script from the jsDelivr CDN. Networks that block those hosts need them served locally.

## Folder structure

```
GobID-FrontEnd/src/
  main.ts                  bootstrapApplication(App, appConfig)
  index.html               <base href="/">, fonts and toastify from CDN
  routes.json              SPA fallback for Azure Static Web Apps (copied as an asset, not read by code)
  environments/            environment.ts, environment.development.ts, environment.production.ts
  assets/i18n/             one JSON file per language (13)
  assets/images/           logos and default avatar
  app/
    app.config.ts          providers: router, HttpClient + interceptor, i18n, locale data
    app.routes.ts          top-level routes
    core/i18n/             Transloco setup, supported languages, LanguageService
    guards/                authGuard, loginGuard, permissionsGuard, publicAppGuard
    interceptors/          authInterceptor (Bearer token, Accept-Language, refresh on 401)
    services/              one folder per API resource + GenericHttpService, TokenDecoder, UtilsService
    adapter/               API model → view model mappers (one per resource)
    models/                TypeScript interfaces (API responses, view models, UI config)
    validators/            reactive-form validators (password strength, password match, ...)
    directives/            appCheckPermissions, appClickOutside
    components/
      shared/              form primitives: input, select, multiselect, checkbox, textarea, modal, photo-input, ...
      ui/                  composite UI: table, paginator, filter, breadcrumbs, modals, dashboard widgets, layouts
        layouts/auth       sign-in pages: <router-outlet> + footer
        layouts/main       console shell: ui-core <app-admin-layout> with the menu filtered by permissions
        layouts/panel      content container for console pages
        layouts/maintenance reusable list page: search, filters, table, paginator, create button
    modules/               one folder per feature (pages)
      auth/                login, forgot-password, change-password, register, verify-email
      dashboard/  organization/  application/  organization-application/  users/  user-app/
      role-app/   policy/        personnel/    sessions/    identity-hub/ (person, legal-entity)
      access-denied/  application-not-found/  not-found/
```

Each feature module follows the same pattern:

```
modules/organization/
  organization.routes.ts          routes of the feature (wrapped in the panel layout)
  organization.ts / .html         list page (usually built on the maintenance layout)
  config.ts                       static page config: breadcrumbs, table headers, filters, form steps
  organization-maintenance/       create / edit page
    organization-maintenance.ts / .html
    config.ts
```

`config.ts` files only hold static configuration: `breadcrumbs`, `headers()` (table columns), `filters`, `steps` (multi-step forms) and feature-specific constants (for example, the policy condition keys per policy type).

## Bootstrap and providers

`app.config.ts` registers:

- `provideRouter(routes)`;
- `provideHttpClient(withFetch(), withInterceptors([authInterceptor]))`;
- `provideI18n()` (Transloco, initial language and `LOCALE_ID`);
- `provideZonelessChangeDetection()` and `provideBrowserGlobalErrorListeners()`;
- locale data for the supported languages (`registerLocaleData`).

## Routes

Public routes (sign-in flow, no session required):

| Path | Page | Guards |
|---|---|---|
| `/app/:application-id/login` | Sign-in | `loginGuard` |
| `/app/:application-id/forgot-password` | Request a reset link | `loginGuard` |
| `/app/:application-id/change-password` | Set a new password (with `?token=`) | `loginGuard` |
| `/app/:application-id/register` | Self-registration (only for applications marked public) | `loginGuard`, `publicAppGuard` |
| `/verify/email` | Email confirmation (`?token=`) | — |
| `/application-404`, `/access-denied`, `/404` | Error pages | — |

Console routes (inside the main layout, `authGuard` on the parent):

| Path | Feature | Route permission |
|---|---|---|
| `/dashboard` | Metrics | — |
| `/organizations`, `/create`, `/edit/:id` | Organizations | `view_org` |
| `/applications`, `/create`, `/edit/:id`, `/:id/credentials` | Applications and M2M credentials | `view_app` |
| `/organization-application/...` | Applications installed per organization | `view_org_app` |
| `/role-application`, `/:orgAppId/roles` | Roles and permissions per installation | `view_user` |
| `/users`, `/create`, `/edit/:id`, `/link/:id`, `/user-policy/:id` | Users, access and policies | — |
| `/user-application`, `/:userId` | A user's applications | — |
| `/policy`, `/create`, `/edit/:id` | ABAC policies | `view_policy` |
| `/personnel`, `/create`, `/edit/:id` (lazy) | Staff | `view_personnel` |
| `/sessions` | Active sessions | — |
| `/identity-hub/person/...`, `/identity-hub/legal-entity/...` | IdentityHub lookups | `view_identity_hub` |

Unknown paths redirect to `404`.

> Route guards only shape the UI. **The API is what enforces permissions**: every console call is checked again by the GOB-ID API (see [backend.md](backend.md#authorization)). Some routes have no route permission (`/users`, `/sessions`, `/user-application`, `/dashboard`); the menu hides them and the API rejects calls the user is not allowed to make.

## Authentication in the browser

### Sign-in page (`modules/auth/auth.ts`)

1. Loads the application from `GET public/application/{application-id}` (name, public flag, `redirectUrl`). If it does not exist, it goes to `/application-404`.
2. The user enters email, password and, optionally, "trust this device".
3. `POST auth` returns an authorization `code`, the list of organization/application installations the user can enter (`userOrgApps`) and whether the password must be changed.
4. If the password must be changed, the user goes to `change-password` with a reset token.
5. If there is more than one installation, the user picks one. An installation denied by an ABAC policy (`policyAccess = false`) shows the policy message and stops.
6. Then:
   - **Another application:** the browser goes to `{redirectUrl}?code={code}&orgAppId={organizationApplicationId}`. That application's backend exchanges the code (see [integration.md](integration.md)).
   - **The console itself** (`environment.applicationId`): the page exchanges the code with `POST auth/token` and goes to `/dashboard`.

### Tokens

| What | Where |
|---|---|
| Access token (JWT) | `sessionStorage['accessToken']`. Lives only in that tab and is cleared when it closes. |
| Refresh token | HTTP-only cookie set by the API; sent with `withCredentials`. JavaScript never reads it. |
| Language | `localStorage['gobid.lang']` |

Guards:

- **`authGuard`**: allows the console if there is an access token in `sessionStorage`. It also accepts `?accessToken=` once and stores it. Without a token it sends the user to `/app/{environment.applicationId}/login`. It does not check expiry: an expired token is renewed by the interceptor on the first 401.
- **`loginGuard`**: sends an already signed-in user from the sign-in pages to `/dashboard`.
- **`permissionsGuard`**: requires *any* of the codes in `route.data.permissions`; otherwise goes to `/access-denied`.
- **`publicAppGuard`**: only lets `register` open for applications with `isPublic = true`.

`authInterceptor`:

- adds `Authorization: Bearer <access token>` and `Accept-Language: <active language>` to every request, except URLs that contain `/auth`;
- **on 401**, calls `POST auth/refresh` (cookie), stores the new access token and retries the request once; if the refresh fails it signs out;
- **on 403 caused by an access policy** (message containing "política"), signs out.

Sign-out (`POST auth/logout`) clears `sessionStorage` and returns to the console's sign-in page.

> Because GOB-ID stores its token in `sessionStorage` and clears it on sign-out, **serve GOB-ID on its own origin** (for example `gobid.example.gob.do`), never under a path of another application's domain. Two applications on the same origin share `sessionStorage`.

## Permissions in the UI

- `TokenDecoder` decodes the access token. The `permissions` claim is a **JSON string** with the array of permission codes (`JSON.parse(payload.permissions)`). Other claims it reads: `organization_id`, `organization_name`, `application_id`, `person_id`, `person_full_name`, `role_name`.
- `UtilsService.hasPermission(codes)` returns true when the user has **any** of the codes.
- The console menu (`components/ui/layouts/main/config.ts`) declares the permissions of each item and is filtered with that check:

| Menu item | Permission |
|---|---|
| Dashboard | `view_views` |
| Organizaciones | `view_org` |
| Aplicaciones | `view_app` |
| Usuarios | `view_user` |
| Personal | `view_personnel` |
| Sesiones | `super_admin` |
| Políticas | `view_policy` |
| Vinculación → Org-App / Roles-App | `view_views` → `view_org_app` / `view_user` |
| Identidad → Persona / Jurídica | `view_identity_hub` → `view_person` / `view_le` |

- Pages hide or disable actions by reading the permissions from `TokenDecoder` (for example, create and edit buttons).

## Calling the API

All HTTP calls go to `environment.apiUrl` (the GOB-ID API, `/api/v1`). The browser never calls IdentityHub or PDS directly: person and legal-entity screens use the GOB-ID API (`identityHub/Person`, `identityHub/LegalEntity`), which proxies them.

The data layer has three pieces:

1. **`GenericHttpService`** (`services/generic-service/generic.service.ts`): `findAll`, `findOne`, `post`, `put`, `patch` and `delete` over `apiUrl`, with query parameter building and optional adapters.
2. **A service per resource**, which sets its `path` and adapter. Example: `ApplicationService` uses `application`.
3. **An adapter per resource** (`adapter/*.adapter.ts`): a class with `adapt(apiItem): ViewModel` that maps the API shape to what the page uses and fills defaults.

API responses follow the backend wrapper (`models/global.ts`):

```ts
interface ServerResponse<T> {
  data: T; message: string; errors: string[]; succeeded: boolean;
  pageNumber?: number; pageSize?: number; totalCount?: number; totalPages?: number;
}
```

## Internationalization

- Transloco with 13 languages: `es` (default and fallback), `en`, `fr`, `de`, `it`, `pt`, `zh`, `ht`, `ar` (right to left), `ru`, `ja`, `ko`, `nl`.
- Initial language: the saved one (`localStorage['gobid.lang']`), then the browser's, then `es`.
- Translations live in `src/assets/i18n/<code>.json`. **Only the public pages are translated** (sign-in, password recovery, registration, email verification and the footer). The console texts are in Spanish in the templates and `config.ts` files.
- **Add a key:** add it to every `<code>.json`. A missing key falls back to Spanish.
- **Add a language:** add it to `SUPPORTED_LANGUAGES` in `core/i18n/supported-languages.ts`, create `src/assets/i18n/<code>.json` and register its locale data in `app.config.ts`.
- The interceptor sends the active language as `Accept-Language`, so API messages can follow it.

## Environments and builds

Each file in `src/environments/` has:

| Key | Meaning |
|---|---|
| `production` | Angular production flag |
| `appUrl` | Public URL of this web application |
| `apiUrl` | Base URL of the GOB-ID API, including `/api/v1` |
| `applicationId` | The `application_id` of GOB-ID itself in the database. The console signs in as this application. |

Build configurations (`angular.json`):

| Command | Environment file | Notes |
|---|---|---|
| `npm start` (`ng serve`) | `environment.development.ts` | `http://localhost:4200`, API at `https://localhost:7053/api/v1` |
| `npm run build` (`production`, the default) | `environment.ts` | No file replacement |
| `ng build --configuration production-live` | `environment.production.ts` | Placeholder `example.com` URLs: replace them for your installation |

For a new installation, either edit `environment.production.ts` and build with `production-live`, or replace `environment.ts` in the build copy (this is what the reference deployment does, see [deployment.md](deployment.md#build-the-web-application)). The output is in `dist/gobId_UI/browser/`, a static site that any web server can serve, with every unknown path falling back to `index.html`.

The application assumes it is served at the root of its domain (`<base href="/">`).

## Code style and tests

- **ESLint** (`eslint.config.js`): typescript-eslint, angular-eslint (selectors prefixed `app`) and template accessibility rules. There is no npm script; run `npx eslint "src/**/*.{ts,html}"`.
- **Prettier** with `prettier-plugin-tailwindcss`; `.editorconfig` sets 2 spaces and single quotes.
- **Tests:** `npm test` runs Karma. Only Angular's default spec exists (`app.spec.ts`), and it still expects the starter template. Adding real tests is pending.

## How to add a new page

1. Create `modules/<feature>/` with the list page, `config.ts` and, if needed, a `<feature>-maintenance/` page for create and edit.
2. Add `<feature>.routes.ts` wrapping the routes in `PanelLayoutComponent`, with `canActivate: [permissionsGuard]` and `data: { permissions: ['<code>'] }`.
3. Register the routes as children of the main layout in `app.routes.ts`.
4. Add the model in `models/`, the adapter in `adapter/` and the service in `services/` (extend or use `GenericHttpService`).
5. Add the menu item with its permission in `components/ui/layouts/main/config.ts`.
6. Make sure the API endpoint checks the same permission code: the UI check alone is not a control.
