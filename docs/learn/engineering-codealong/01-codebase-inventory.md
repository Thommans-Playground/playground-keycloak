# 01 Codebase inventory

What the application is made of, checked against the repository on 2026-11-26 (commit `2a39592`). Versions are the ones
installed by the lock files (`apps/web/package-lock.json`, `apps/api/uv.lock`), not the ranges in the manifests.

## 1. The system in one picture

Four running parts and three stores. The browser only ever talks to the web app; it never holds a token.

```mermaid
flowchart LR
    B["Browser"] -->|"pages, form posts, fetch /api/backend/*<br/>cookie: playground_session"| W["Web app<br/>Next.js 16, the BFF<br/>:3000"]
    W -->|"OIDC: authorize, token, refresh, logout"| K["Keycloak 26<br/>realm playground<br/>:8080"]
    W -->|"HTTP + Bearer access token"| A["API<br/>FastAPI<br/>:8000"]
    A -->|"JWKS: public keys"| K
    A -->|"Admin REST: disable, enable, end sessions"| K
    A --> PG[("api-db<br/>PostgreSQL 17")]
    W --> R[("Redis<br/>sessions, login attempts<br/>optional")]
    K --> KDB[("keycloak-db<br/>PostgreSQL")]
```

Read it as three conversations: the browser and the web app (cookies only), the web app and Keycloak (sign in and
tokens), the web app and the API (one bearer token per request). The [auth study guide, part 0](../../AUTH-STUDY-GUIDE.md)
tells the same story from the identity side.

## 2. Technologies and versions

### Web (`apps/web`)

| Technology | Version | Role here |
|---|---|---|
| Node.js | 24 in Docker and CI (26 on this machine) | Runs Next and the tests; strips TypeScript types itself |
| TypeScript | 5.9.3 | `strict`, path alias `@/*`, `.ts` extensions in imports |
| Next.js | 16.4.6 | App Router, route handlers, `proxy.ts`, `output: "standalone"` |
| React / React DOM | 19.3.0 | Server Components by default, a few client components with `useState` |
| Tailwind CSS | 4.3.3 | CSS-first config in `globals.css`, no `tailwind.config` file, loaded by a Turbopack rule |
| SGDS tokens | copied CSS files | `src/styles/sgds/*.css`: the design system as CSS variables only |
| shadcn | 4.23.0 (CLI), style `base-nova` | Components copied into `src/components/ui/`, built on **Base UI**, not Radix |
| @base-ui/react | 1.9.0 | Dialog, `useRender`, `mergeProps` |
| class-variance-authority | 0.7.1 | Variants for Button, Badge, Alert |
| cn | 0.5.2 | The class-name merge helper (re-exported by `src/lib/utils.ts`) |
| lucide-react | 1.73.0 | Icons |
| openid-client | 6.9.0 | OIDC with Keycloak: discovery, PKCE, code grant, refresh |
| redis | 6.3.1 | Session and login-attempt stores when `REDIS_URL` is set |
| sonner, next-themes, tw-animate-css | 2.0.8, 0.4.6, 1.4.0 | Installed; `sonner` and `next-themes` are **not used** (see section 6) |
| ESLint, Prettier | 9, 3.10 | `next/core-web-vitals` + TypeScript rules; `printWidth: 120` |
| Test runner | `node --test` | Built into Node; no Jest, no Vitest |

### API (`apps/api`)

| Technology | Version | Role here |
|---|---|---|
| Python | requires 3.12+, runs 3.13 in Docker | |
| uv | unpinned | Package and environment manager (`uv sync`, `uv run`) |
| FastAPI / Starlette | 0.163.1 / 1.10.0 | Routes, `Depends`, exception handlers, middleware |
| Pydantic / pydantic-settings | 2.14.3 / 2.16.3 | Request and response models; `Settings` from the environment |
| SQLAlchemy | 2.1.8 | ORM with `DeclarativeBase`, `Mapped`, `mapped_column`; sync sessions |
| Alembic | 1.20.1 | Migrations, all written by hand |
| psycopg | 3.3.9 | PostgreSQL driver (`postgresql+psycopg://`) |
| PyJWT (with crypto) | 2.15.1 | Access token verification against Keycloak's JWKS |
| httpx | 0.28.1 | Sync HTTP client to the Keycloak admin API |
| uvicorn | 0.54.0 | ASGI server, started as a factory |
| pytest, ruff | 8+, 0.17+ | Tests; lint and format |

### Platform

| Piece | Where |
|---|---|
| Docker Compose | `docker-compose.yml` (whole stack) includes `keycloak-config/docker-compose.yml` |
| Keycloak 26.4 and the `playground` realm | `keycloak-config/realm/playground-realm.json`, imported at start |
| GitHub Actions | `.github/workflows/ci.yml`: `api`, `web`, `traceability` in parallel, then `stack` |
| lefthook | `lefthook.yml`: format staged files before a commit |
| Scripts | `scripts/check.sh` (the one definition of green), `scripts/test-stack.sh` (fresh isolated stack) |

Each local piece has an AWS counterpart (CLAUDE.md): PostgreSQL to RDS, Redis to ElastiCache, Keycloak to ECS Fargate,
stdout logs to CloudWatch. The course mentions it where it changes how the code is written, and no more.

## 3. Repository map (what the course covers)

```text
apps/
  api/
    app/
      access/      accounts, roles, status, sign-in guard, Keycloak admin   (bounded context)
      audit/       the append-only audit trail                                (bounded context)
      projects/    projects and their members                                 (bounded context)
        domain/        pure rules: no framework, no database
        application/   use cases (service.py) and the ports they need (ports.py)
        adapters/
          inbound/     HTTP routes, Pydantic schemas, error -> status map
          outbound/    SQLAlchemy, Keycloak, JWT verifier
      composition/ app.py (the composition root), bridges.py (between contexts)
      infrastructure/ settings, the declarative Base, start-up role check, security headers, security log
      main.py      one line: re-exports create_app
    migrations/    Alembic, 0001 to 0004
    tests/         unit (SQLite), PostgreSQL-only, integration/ (real stack)
  web/
    src/
      app/         Next.js routes: (public) and (app) groups, auth/ and api/backend/ route handlers
      components/  page pieces; ui/ holds the shadcn components
      domain/      pure rules (return-to, session, project-name, messages...)
      application/ use cases (sign-in, sign-out, access-token, call-backend) and ports.ts
      adapters/    Keycloak (openid-client), in-memory and Redis stores, fetch to the API, security log
      composition.ts  the one place that picks the adapters
      lib/         api.ts (typed server-side API calls), auth/ (env, cookies), utils.ts
      proxy.ts     the request gate (Next 16's name for middleware)
      testing/     fakes and the real-stack test driver
      acceptance/  *.it.ts end-to-end tests over HTTP
keycloak-config/   compose file and realm export (phase 2: its own repository)
```

Not in scope of this course: `tools/vbench/`, `.claude/` (the process harness), and `docs/` beyond the links above.

## 4. Architecture: the same shape on both sides

Both the API and the web app's server side are **ports and adapters** (hexagonal). The rule is the same on both: the
centre (domain and use cases) imports nothing from the outside; the outside is reached through a port (an interface the
centre owns), and one file, the **composition root**, decides which adapter answers each port. Term cards:
[ports and adapters](../terms/ports-and-adapters.md), [composition root](../terms/composition-root.md).

### The API, one bounded context

```mermaid
flowchart TB
    subgraph IN["adapters/inbound"]
        H["http.py<br/>routes, guards"]
        S["schemas.py<br/>Pydantic in and out"]
        E["errors.py<br/>error -> status"]
    end
    subgraph APP["application"]
        SV["service.py<br/>use cases"]
        P["ports.py<br/>Protocols"]
    end
    subgraph DOM["domain"]
        D["aggregates, value objects,<br/>rules, errors"]
    end
    subgraph OUT["adapters/outbound"]
        SQL["sql.py<br/>SQLAlchemy"]
        KC["keycloak_admin.py<br/>token_verifier.py"]
    end
    C["composition/app.py<br/>create_app"]
    H --> SV
    SV --> D
    SV --> P
    SQL -. "satisfies" .-> P
    KC -. "satisfies" .-> P
    C --> H
    C --> SQL
    C --> KC
```

Solid arrows are imports. Dotted arrows are "has the same shape as": a Python `Protocol` is matched by shape, so
`SqlProjects` never imports or inherits `ProjectRepository`. `tests/test_architecture.py` parses every file and fails if
an arrow points the wrong way.

### Three contexts, joined only in composition

```mermaid
flowchart LR
    PR["projects"] -->|"AccountStatus, People ports"| BR["composition/bridges.py"]
    PR -->|"AuditLog port"| BR
    AC["access"] -->|"AuditLog port"| BR
    BR -->|"calls AccessService"| AC
    BR -->|"calls AuditService"| AU["audit"]
```

No context imports another. When Projects needs to know whether an account is active, it asks its own `AccountStatus`
port; `AccountStatusBridge` answers it by calling Access. This is an anti-corruption layer in the DDD sense (ADR 0010).

### The web app's server side (the BFF)

```mermaid
flowchart TB
    subgraph EDGE["Next.js edge: thin"]
        PG["pages and layouts<br/>(Server Components)"]
        RH["route handlers<br/>auth/login, callback, logout<br/>api/backend/[...path]"]
        CC["client components<br/>forms, dialogs"]
    end
    CO["composition.ts<br/>app()"]
    subgraph CORE["application + domain"]
        UC["sign-in, sign-out,<br/>access-token, call-backend"]
        PO["ports.ts"]
        DM["domain/*<br/>pure helpers"]
    end
    subgraph AD["adapters"]
        KI["KeycloakIdentityProvider"]
        ST["InMemory / Redis stores"]
        FB["FetchBackendApi"]
    end
    CC -->|"fetch /api/backend/..."| RH
    PG --> CO
    RH --> CO
    CO --> UC
    UC --> PO
    UC --> DM
    CO --> KI
    CO --> ST
    CO --> FB
```

Pages and components stay thin and have no ports of their own (CLAUDE.md). `src/architecture.test.ts` checks the import
rules with a regular expression (the API uses a real parser; chapter T4 compares the two).

## 5. Bounded contexts at a glance

| Context | Aggregate and values | Rules (ids from the tests) | Ports | Use cases |
|---|---|---|---|---|
| **access** | `Account` (frozen dataclass), `Role`, `Status`, `Action` (StrEnum) | RULE-A1 always an administrator, A2 not yourself, A3 a change needs a reason, A5 first administrator from setup | `IdentityProvider`, `AccountRepository`, `UnitOfWork`, `AuditLog`, `SecurityLog`, `TokenVerifier` | `account_for`, `active_among`, `people`, `list_accounts`, `change` |
| **audit** | `AuditEntry`, `Person`, `Kind` | RULE-L1 never changed or deleted, L2 the database sets the time, L3 each fact its own entry, L4 names as they were | `AuditEntries`, `SecurityLog` | `record`, `read` |
| **projects** | `Project` with `Membership` inside; `clean_name`; policies `can_see`, `is_well_formed` | RULE-P4 only members and administrators see inside | `ProjectRepository`, `AccountStatus`, `People`, `AuditLog`, `SecurityLog` | `create`, `list_projects`, `open_project`, `add_member`, `remove_member` |

## 6. Notably absent

Knowing what is **not** used matters as much: it tells you which tutorials on the web will not match this code.

| Not used | What the code does instead |
|---|---|
| Server Actions, `useActionState`, `useFormStatus` | Client components call `fetch("/api/backend/...")`, then `router.refresh()` |
| `useEffect`, `useRef`, `useMemo`, React Context, Suspense, `loading.tsx`, `error.tsx` | Data is fetched in async Server Components |
| zod, react-hook-form, SWR, React Query | Hand-written `useState` forms; `api<T>()` casts JSON to a type |
| Radix UI, `asChild` | Base UI and its `render` prop |
| Dark mode at runtime | A `dark` variant is declared, but `day.css` says `color-scheme: only light` and nothing sets `.dark` |
| Sonner toasts | `ui/sonner.tsx` exists; `<Toaster>` is never mounted |
| `async def` routes, async SQLAlchemy, async httpx | Every route is a plain `def`, run in FastAPI's thread pool |
| `app.dependency_overrides` | Tests pass fakes into `create_app(...)` |
| `Annotated[..., Depends()]` | `x: T = Depends(f)` (ruff rule B008 is switched off for it) |
| `relationship()` in SQLAlchemy, autogenerated migrations | Memberships loaded with one `IN` query; migrations written by hand |
| `unittest.mock` / `MagicMock` for behaviour | Hand-written fakes, real local HTTP servers, `httpx.MockTransport` |
| A shared API contract (OpenAPI client, codegen) | TypeScript types in `src/lib/api.ts` written by hand to mirror Pydantic |

## 7. HTTP surface

### API endpoints

| Method | Path | Who | Answers |
|---|---|---|---|
| GET | `/health` | anyone | 200 |
| GET | `/me` | any signed-in account, pending included | 200, 401, 403 deactivated |
| GET | `/accounts?status=` | administrator | 200, 401, 403, 422 |
| POST | `/accounts/{id}/approve\|deactivate\|reinstate\|promote\|demote` | administrator, body `{reason}` | 200, 401, 403, 404, 409, 422, 502 |
| GET | `/audit` | administrator | 200, 401, 403 |
| POST | `/projects` | administrator, body `{name, members}` | 201, 401, 403, 422 |
| GET | `/projects` | active account (all for an administrator) | 200, 401, 403 |
| GET | `/projects/{id}` | member or administrator | 200, 401, 403, 404 |
| POST | `/projects/{id}/members` | administrator, body `{account_id}` | 200, 401, 403, 404, 422 |
| DELETE | `/projects/{id}/members/{account_id}` | administrator | 200, 401, 403, 404, 422 |

### Web routes

| Route | Kind | Does |
|---|---|---|
| `/`, `/login` | pages, `(public)` | landing; sign-in card with error messages |
| `/dashboard`, `/projects`, `/projects/new`, `/projects/[id]`, `/admin/accounts` | pages, `(app)` | the signed-in application |
| `GET /auth/login`, `GET /auth/callback`, `POST /auth/logout` | route handlers | OIDC sign in and sign out |
| `GET\|POST\|DELETE /api/backend/[...path]` | route handler | the BFF proxy: adds the bearer token, forwards to the API |
| `src/proxy.ts` | proxy | sends a visitor with no session cookie on `/dashboard` or `/admin` to sign in |

## 8. The five workflows

All five are built. Each becomes a traced walk in the integration track and, for three of them, a reconstruction.

| Workflow | Path through the code (short) | Use case |
|---|---|---|
| Sign in | `/auth/login` -> `startLogin` -> Keycloak -> `/auth/callback` -> `finishLogin` -> session in store -> cookie | [UC-A1](../../usecases/UC-A1-sign-in.md) |
| See my name and role | `(app)/layout` and `dashboard/page` -> `getMe` -> `callBackend` -> `GET /me` -> guard chain -> `account_for` | [UC-A5](../../usecases/UC-A5-view-my-name-and-role.md) |
| Create a project | `CreateProjectForm` -> `POST /api/backend/projects` -> `POST /projects` -> `ProjectsService.create` -> SQL + audit, one transaction | [UC-P1](../../usecases/UC-P1-create-a-project.md) |
| Decide on an account | `AccountsTable` -> `POST /api/backend/accounts/{id}/deactivate` -> `AccessService.change` -> lock, commit, then Keycloak | [UC-A4](../../usecases/UC-A4-approve-deactivate-and-reinstate-an-account.md) |
| Sign out | `<form method="post" action="/auth/logout">` -> `signOut` -> 303 to Keycloak end-session | [UC-A2](../../usecases/UC-A2-sign-out.md) |

The create-project request, from click to row:

```mermaid
sequenceDiagram
    participant U as Browser (CreateProjectForm)
    participant R as Web: /api/backend/[...path]
    participant T as Web: callBackend + accessTokenFor
    participant A as API: POST /projects
    participant S as ProjectsService.create
    participant D as Database
    U->>R: POST /api/backend/projects {name, members} + session cookie
    R->>T: forward(method, path, body)
    T->>T: session from store; refresh token if near expiry
    T->>A: POST /projects + Authorization: Bearer
    A->>A: guard chain: token, account, active
    A->>S: authorise_creation, then create(caller, name, members)
    S->>S: Project.create: clean_name, cap 50, uuid4
    S->>D: active_among(members) via the Access bridge
    S->>D: insert project, memberships, audit entry
    A-->>R: 201 ProjectOut (commit with the request)
    R-->>U: 201, same body
    U->>U: router.push(/projects/{id})
```
