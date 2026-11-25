# 02 Concept inventory

Every concept worth teaching, where it lives in the code, what you need first, and which chapter teaches it. Made on
2026-11-26 at commit `2a39592`.

**Status:** **Impl** = implemented in our code. **Found** = foundational: needed to understand our code, but not in it
(or scaffolded and unused). **Rec** = recommended: a different or better way, not in our code; taught only as a
comparison. **Level:** B beginner, I intermediate, A advanced. **Chapter:** the ids in the
[roadmap](00-learning-roadmap.md#5-chapter-outline).

Sources are `path :: symbol`. API paths are under `apps/api/app/`, web paths under `apps/web/src/`, unless written in full.

## 1. Python language

| Concept | Purpose here | Source | Prereqs | Level | Status | Chapter | Exercise |
|---|---|---|---|---|---|---|---|
| Modules, packages, `__init__.py`, absolute imports | Every folder is a package; relative imports are forbidden by the architecture test | `projects/domain/`, `tests/test_architecture.py` | none | B | Impl | B1.1 | Create `app/notes/domain/` and import from it |
| Functions, `str.strip`, `len`, comparison chains `1 <= n <= 100` | The name rule | `projects/domain/name.py :: clean_name` | none | B | Impl | B1.1 | Rebuild `clean_name` test first |
| `unicodedata.category`, `frozenset`, `chr`, `range` | Refuse control and direction characters | `name.py :: BIDIRECTIONAL` | functions | I | Impl | B1.1 | Explain why a name with U+202E is dangerous |
| Exceptions: class hierarchy, class attribute `code`, `raise` | A refusal carries a machine code the HTTP layer maps | `projects/domain/errors.py :: ProjectsError` | classes | B | Impl | B1.2 | Add `ProjectArchived` |
| Raising a class (`raise ProjectNotFound`) | Shorthand Python allows when `__init__` needs no argument | `projects/application/service.py :: _visible` | exceptions | B | Impl | B1.2 | Explain why it works |
| `raise ... from exc` and `from None` | Keep or hide the cause in a traceback | `access/adapters/outbound/token_verifier.py`, `projects/adapters/inbound/http.py` | exceptions | I | Impl | B3.3 | Compare two tracebacks |
| `@dataclass(frozen=True)` | Entities, value objects, events and DTOs that cannot change | `projects/domain/project.py :: Project, Membership` | classes | B | Impl | B1.3 | Assign a field and read `FrozenInstanceError` |
| `dataclasses.replace` | A changed copy of an immutable aggregate | `Project.add_member`, `Project.remove_member` | dataclass | B | Impl | B1.3 | Write `Project.rename` |
| Tuples as immutable defaults `tuple[X, ...] = ()` | A list default would be shared and mutable | `Project.memberships` | dataclass | B | Impl | B1.3 | Explain why `= []` is refused |
| `@property`, `@classmethod`, `@staticmethod` | Derived state; named constructors; helpers on the class | `Project.members`, `Project.create`, `ProjectsService.authorise_creation` | classes | B | Impl | B1.4 | Add `Project.size` |
| Comprehensions, generator expressions, `dict.fromkeys` | Build sets and maps; remove duplicates keeping order | `Project.create`, `ProjectsService._views` | loops | B | Impl | B1.4 | Rewrite one as a loop |
| `uuid.uuid4`, `uuid.UUID` canonical check | Random ids that reveal nothing; refuse malformed ids | `project.py :: is_well_formed` | functions | B | Impl | B1.4 | Feed it an upper-case UUID |
| `enum.StrEnum` | Roles, statuses, actions, kinds stored as text | `access/domain/account.py :: Role, Status, Action` | classes | B | Impl | B1.5 | Add `Status.archived`, see what breaks |
| A state machine as a function | Which action is allowed from which status | `account.py :: decide` | enums | I | Impl | B1.5 | Draw its state diagram |
| Type hints: `X \| None`, `list[str]`, `dict[...]`, `tuple[...]` | Documented and checked shapes | everywhere | functions | B | Impl | B1.6 | — |
| `typing.Protocol` | Ports matched by shape, never inherited | `projects/application/ports.py` | type hints | I | Impl | B1.6 | Write `Clock(Protocol)` and two classes that fit it |
| String forward references `"Project"` | A name used before it exists, or shadowed in a class body | `Project.create`, `access/application/ports.py` | type hints | I | Impl | B1.6 | Remove the quotes, explain the error |
| Keyword-only parameters `*`, default lambdas | Force a name at the call; an injectable clock | `access/application/service.py :: AccessService.__init__` | functions | I | Impl | B2.1 | Pass a fixed clock in a test |
| Closures and factory functions | Build functions that remember values | `access/adapters/inbound/http.py :: build_guards`, `_change` | functions | A | Impl | B3.4 | Write `make_counter()` |
| Generators and `yield` | The request's session: open, give, commit or roll back | `composition/app.py :: db` | functions | I | Impl | B3.4 | Add a print before and after `yield` |
| Context managers `with` | Close sessions and connections whatever happens | `composition/app.py`, `infrastructure/role_check.py` | exceptions | I | Impl | B4.2 | — |
| `@asynccontextmanager` lifespan | Start-up and shut-down hook; here it does nothing | `composition/app.py :: lifespan` | generators | I | Found | B3.4 | Dispose the engine after `yield` |
| `functools.lru_cache` | Read the settings once | `infrastructure/config.py :: get_settings` | decorators | B | Impl | B3.1 | — |
| Naive UTC datetimes | Times without a zone; the web adds `Z` by hand | `access/application/service.py :: _utc_now` | datetime | I | Impl | I1 | Discuss the trade-off |
| `typing.Literal`, `NewType` | Would type `action: str` and bare `str` ids | — | type hints | I | Rec | B1.6 | Type `ProjectEvent.action` as a `Literal` |

## 2. FastAPI and Pydantic

| Concept | Purpose here | Source | Prereqs | Level | Status | Chapter | Exercise |
|---|---|---|---|---|---|---|---|
| App factory, started with `uvicorn --factory` | Tests build the app with fakes | `main.py`, `composition/app.py :: create_app` | functions | I | Impl | B3.1 | Start the app from the factory |
| `APIRouter` built by a function, `include_router` | Each context brings its routes | `projects/adapters/inbound/http.py :: build_router` | closures | I | Impl | B3.1 | Add `GET /projects/count` |
| Path and query parameters, enum-typed query | `{project_id}`, `?status=` validated for free | `access/adapters/inbound/http.py` | type hints | B | Impl | B3.1 | Send `?status=nope`, read the 422 |
| `def` routes (not `async def`) | Sync database and httpx calls run in a thread pool | every `http.py` | functions | I | Impl | B3.1 | Explain why `async def` would block here |
| `status_code=201`, `response_model`, `response_model_exclude_none` | Shape and status of the answer | `projects/.../http.py`, `access/.../http.py` | Pydantic | B | Impl | B3.2 | — |
| `BaseModel`, `ConfigDict(extra="forbid")`, `model_validate`, `model_dump` | Request and response DTOs; refuse unknown fields | `projects/adapters/inbound/schemas.py` | classes | B | Impl | B3.2 | Send an extra field |
| Raw body validated by hand after the role check | A non-administrator learns nothing about validation (AC-93) | `projects/adapters/inbound/http.py :: create_project` | Pydantic | A | Impl | B3.2 | Compare with a typed body parameter |
| `BaseSettings` from the environment and `.env` | Configuration | `infrastructure/config.py :: Settings` | classes | B | Impl | B3.1 | Add a setting |
| `@app.exception_handler` and an error-to-status map | One place decides each status | `projects/adapters/inbound/errors.py :: register_error_handlers` | exceptions | I | Impl | B3.3 | Map a new error to 409 |
| `HTTPException` with a dict `detail` and headers | The guards' 401 and 403 | `access/.../http.py :: build_guards` | exceptions | I | Impl | B3.4 | — |
| `Depends` chains, one dependency cached per request | Session, services, guards | `composition/app.py`, `build_guards` | closures | A | Impl | B3.4 | Draw the dependency graph |
| `request.state` | Remember who called, for the log | `build_guards` | — | I | Impl | B3.4 | — |
| `add_api_route` in a loop | Five routes from one enum | `access/.../http.py :: build_router` | enums, closures | A | Impl | B3.4 | Write the five routes out by hand, compare |
| Pure ASGI middleware | Security headers on every answer, errors included | `infrastructure/security_headers.py :: SecurityHeaders` | async | A | Impl | B3.5 | Add a header |
| `TestClient` | Real HTTP through the app, in process | `tests/conftest.py :: client` | pytest | B | Impl | B3.1, T1 | — |
| `app.dependency_overrides` | The usual way to swap dependencies in tests | — | `Depends` | I | Found | B3.4 | Write one test both ways |
| `Annotated[T, Depends(f)]` | The newer style of declaring a dependency | — | `Depends` | I | Rec | B3.4 | — |

## 3. Persistence

| Concept | Purpose here | Source | Prereqs | Level | Status | Chapter | Exercise |
|---|---|---|---|---|---|---|---|
| `DeclarativeBase`, `Mapped`, `mapped_column` | Table rows as classes | `infrastructure/db.py :: Base`, `projects/adapters/outbound/sql.py :: ProjectRow` | classes | I | Impl | B4.1 | Map a `notes` table |
| Rows separate from domain objects, `_to_domain` mappers | The domain stays pure | `access/adapters/outbound/sql.py`, `SqlProjects` | dataclass | I | Impl | B4.1 | Map a row to a `Project` |
| `select().where().order_by()`, `scalars`, `in_` | Queries | `SqlProjects.list_for_member` | SQL | I | Impl | B4.1 | Write `list_created_by` |
| One `IN` query instead of N queries | Load all memberships at once | `SqlProjects` (no `relationship()`) | queries | I | Impl | B4.1 | Count queries with `echo=True` |
| `create_engine`, `sessionmaker`, `expire_on_commit=False` | Connections and sessions | `composition/app.py` | — | I | Impl | B4.2 | — |
| `flush` against `commit`, rollback on error | One transaction per request | `composition/app.py :: db`, `SqlUnitOfWork` | context managers | I | Impl | B4.2 | Prove a failed audit write rolls the project back |
| Server defaults `func.now()`, `Identity(always=True)` | The database sets times and ids (RULE-L2) | `audit/adapters/outbound/sql.py` | — | I | Impl | B4.3 | — |
| Alembic revision, `upgrade`, `downgrade`, `op.create_table` | Schema changes, written by hand | `migrations/versions/0004_projects.py` | SQL | I | Impl | B4.3 | Write a migration for one column |
| Column grants and a least-privilege role | The API cannot change the audit trail | migrations 0002 to 0004, `infrastructure/role_check.py` | SQL | A | Impl | B4.3 | Read the grants, predict what an UPDATE does |
| Unique constraint, savepoint `begin_nested`, `IntegrityError` | Two requests add the same member at once (AC-90) | `SqlProjects.add_member` | transactions | A | Impl | B4.4 | — |
| Row lock `with_for_update` | Never lose the last administrator (AC-62) | `SqlAccounts.lock_active_administrators` | transactions | A | Impl | B4.4, X2 | — |
| SQLite in tests, PostgreSQL for real | Fast tests; some behaviour only on PostgreSQL | `tests/conftest.py`, `tests/safety.py` | — | I | Impl | T1 | Run both, diff what is skipped |

## 4. Identity on both sides

The theory is in the [auth study guide](../../AUTH-STUDY-GUIDE.md) and the [term cards](../terms/); these rows are the code.

| Concept | Purpose here | Source | Prereqs | Level | Status | Chapter | Exercise |
|---|---|---|---|---|---|---|---|
| JWT verification: RS256, `iss`, `aud`, required claims | Trust the token's who | `access/adapters/outbound/token_verifier.py :: JwtTokenVerifier` | [JWT](../terms/jwt.md), [issuer and audience](../terms/issuer-and-audience.md) | A | Impl | B5.1 | Test an expired token |
| JWKS with `PyJWKClient`; a key made in the test | Keycloak's public keys | `token_verifier.py :: from_jwks`, `tests/conftest.py :: make_token` | [JWKS](../terms/jwks.md) | A | Impl | B5.1 | — |
| httpx client, client-credentials token cached with a margin | The API's own login to Keycloak | `access/adapters/outbound/keycloak_admin.py :: KeycloakAdmin` | [service account](../terms/service-account-and-client-credentials.md) | A | Impl | B5.2 | — |
| `httpx.MockTransport` | Test HTTP calls without a server | `tests/test_adapters_keycloak_admin.py` | httpx | I | Impl | B5.2 | — |
| OIDC with openid-client: discovery, PKCE, state, nonce | Sign in on the web | `adapters/keycloak-identity-provider.ts` | [PKCE](../terms/pkce.md), [state and nonce](../terms/state-and-nonce.md) | A | Impl | F5.2, X3 | — |
| Single-use login attempt (`take`) | A callback works once | `application/ports.ts :: LoginAttemptStore`, `adapters/redis-stores.ts` (`GETDEL`) | promises | A | Impl | F5.2 | — |
| Session cookie attributes | HttpOnly, SameSite=Lax, Secure on https | `lib/auth/session.ts :: cookieOptions` | [session cookie](../terms/session-cookie.md), [CSRF and SameSite](../terms/csrf-and-samesite.md) | I | Impl | F3.4 | Read the cookie in the browser tools |
| Refresh shared between concurrent requests | One refresh per session, per process | `application/access-token.ts :: makeAccessToken` | promises, `Map` | A | Impl | F5.3 | — |
| Open-redirect guard | Only local paths after sign in | `domain/return-to.ts :: safeReturnTo` | [open redirect](../terms/open-redirect.md) | B | Impl | F1.1 | Add a case it must refuse |

## 5. TypeScript

| Concept | Purpose here | Source | Prereqs | Level | Status | Chapter | Exercise |
|---|---|---|---|---|---|---|---|
| `const`, functions, arrow functions, template strings, `export` | Pure helpers | `domain/project-name.ts`, `domain/return-to.ts` | none | B | Impl | F1.1 | Rebuild `looksLikeAName` |
| String `.length` counts UTF-16 units | Why emoji names are measured differently from Python | `domain/project-name.ts` against `name.py` | strings | I | Impl | F1.1 | Predict both lengths of a name |
| Type annotations and inference | What to write and what TypeScript works out | everywhere | none | B | Impl | F1.1 | Remove an annotation, hover |
| `type` aliases for object shapes; optional `?` | API data shapes | `lib/api.ts :: Account, Project` | objects | B | Impl | F1.2 | Type a JSON sample |
| String-literal unions instead of `enum` | Roles, statuses, results | `lib/api.ts :: Account.role`, `ports.ts :: SecurityEvent.result` | types | B | Impl | F1.2 | Add a status, follow the errors |
| `Record<K, V>` | Lookup maps that must cover every key | `components/accounts-table.tsx :: NEEDS_REASON`, `login/page.tsx :: ERRORS` | unions | I | Impl | F1.2 | Drop a key, read the error |
| `?.`, `??`, `??=` | Missing values | `lib/api.ts :: api`, `composition.ts :: app` | objects | B | Impl | F1.2 | Rewrite without them |
| Discriminated unions and narrowing | Results tagged `ok` or `kind` | `lib/api.ts :: ApiResult`, `application/call-backend.ts` | unions | I | Impl | F1.3 | Write `match(result)` |
| `never` and narrowing after `redirect()` | Why `me.data` is safe after the guard | `app/(app)/admin/accounts/page.tsx` | narrowing | I | Impl | F1.3 | Explain it |
| Type predicate `e is X` | Recognise an error across bundles | `application/sign-in.ts` | narrowing | A | Impl | F1.3 | Write `isApiError` |
| Generics `<T>` and a constrained `<A extends ...>` | Typed API calls; keep the caller's richer type | `lib/api.ts :: api`, `domain/member-candidates.ts` | functions | I | Impl | F1.4 | Hover the result of `api<Project[]>` |
| `ReturnType`, indexed access, `ComponentProps` | Types derived from other types | `composition.ts`, `components/ui/button.tsx` | generics | I | Impl | F1.4 | — |
| `as`, `as const`, `as unknown as` | Assertions; where they hide mistakes | `lib/auth/session.ts`, `composition.ts`, `lib/api.ts` (`body as T`) | types | I | Impl | F1.4, I1 | Remove `as const`, read the error |
| Promises, `async`/`await`, `Promise.all` | Server data and I/O | `app/(app)/admin/accounts/page.tsx` | functions | I | Impl | F1.5 | Run two awaits in parallel |
| `interface`, `class ... implements`, private fields | Ports and adapters | `application/ports.ts`, `adapters/in-memory-stores.ts` | objects | I | Impl | F1.5 | Write a store |
| Getters for lazy configuration | Read env at run time, not build time | `lib/auth/config.ts :: env` | objects | I | Impl | F3.6 | Add `get appName()` |
| `import type`, path alias `@/*`, `.ts` extensions | Modules | `tsconfig.json`, everywhere | modules | B | Impl | F1.1, T2 | — |
| Erasable syntax only (no `enum`, no parameter properties) | Node strips types but cannot compile those | the absence in `src/`; `tsconfig.json` | modules | A | Impl (by habit) | T2 | Add an `enum`, run `npm test` |
| `satisfies` | Check a value against a type without widening it | — | types | I | Rec | F1.2 | Rewrite `ERRORS` with it |
| Runtime validation of API answers (for example zod) | `body as T` trusts the API blindly | — | generics | I | Rec | I1 | — |

## 6. React

| Concept | Purpose here | Source | Prereqs | Level | Status | Chapter | Exercise |
|---|---|---|---|---|---|---|---|
| Function components, JSX, `className` | Every piece of UI | `components/masthead.tsx` | F1.1 | B | Impl | F2.1 | Rebuild the masthead |
| Props, destructuring, `children`, `ReactNode` | Pass data and content down | the dashboard's `Stat`, `Row`, `Notice` | objects | B | Impl | F2.1 | Write `<Notice>` |
| Compound components | `Card`, `CardHeader`, `CardContent`... | `components/ui/card.tsx` | props | B | Impl | F2.1, F4.3 | Build a card with a footer |
| Lists with `key`, `&&` and ternaries, fragments | Tables, role-gated parts | `components/projects-table.tsx`, `app/(app)/layout.tsx` | arrays | B | Impl | F2.2 | Add an empty state |
| Components as data (`icon: Icon`) | Nav and feature lists | `components/app-nav.tsx`, `app/(public)/page.tsx :: FEATURES` | objects | I | Impl | F2.2 | Add a nav item |
| `useState`, controlled inputs, functional updates | Form state | `components/create-project-form.tsx` | events | B | Impl | F2.3 | Add "select all" |
| Event handlers, `preventDefault` | Submit, click, change | `create-project-form.tsx` | functions | B | Impl | F2.3 | Submit on Enter in `AddMemberForm` |
| Server Components (async, default) | Pages fetch on the server | every `page.tsx` | promises | I | Impl | F2.4 | Make the masthead async |
| `"use client"` and what may cross it | Small interactive islands with trimmed props | `components/*-form.tsx`, `projects/[id]/page.tsx` | props | I | Impl | F2.4 | Pass a `Date`, read the warning |
| `cache()` from React | Ask the API for `me` once per request | `lib/api.ts :: getMe` | Server Components | A | Impl | F3.2 | Count calls with and without it |
| A shared custom hook | The busy/error/fetch/refresh block is written four times | the four client mutation components | hooks | I | Rec | F2.3 | Extract `useMutation` |
| Server Actions with `useActionState` | Next's own way to post a form | — | Next | I | Rec | F2.3 | Rebuild one form that way, compare |
| `useEffect`, Context, Suspense | Common elsewhere, absent here | — | hooks | I | Found | F2.4 | — |

## 7. Next.js 16

| Concept | Purpose here | Source | Prereqs | Level | Status | Chapter | Exercise |
|---|---|---|---|---|---|---|---|
| Root layout, `metadata`, `next/font` | The HTML shell | `app/layout.tsx` | F2.1 | B | Impl | F3.1 | Add a title template |
| Route groups `(public)`, `(app)` and nested layouts | Two shells, same URL space | `app/(public)/layout.tsx`, `app/(app)/layout.tsx` | layouts | I | Impl | F3.1 | Add `(public)/about` |
| `redirect()`, `notFound()`, `not-found.tsx` | Guards and a 404 that hides existence | `app/(app)/projects/[id]/page.tsx` | Server Components | I | Impl | F3.2 | — |
| `cookies()` makes a page dynamic | No caching of personal pages | `lib/auth/session.ts :: currentSessionId` | async | I | Impl | F3.2 | — |
| Dynamic `[id]`, catch-all `[...path]`, `params` and `searchParams` as Promises | URLs with data | `projects/[id]/page.tsx`, `login/page.tsx`, `api/backend/[...path]/route.ts` | async | I | Impl | F3.3 | Add `/projects/[id]/settings` |
| `PageProps<"/route">` from `next typegen` | Typed params | `login/page.tsx` | generics | I | Impl | F3.3 | Retype `projects/[id]` with it |
| Route handlers, `NextResponse`, cookies set and deleted | Sign in, callback, logout, the proxy | `app/auth/*/route.ts` | HTTP | I | Impl | F3.4 | Add `GET /auth/me` |
| `export { forward as GET, forward as POST }` | One function, several methods | `api/backend/[...path]/route.ts` | modules | I | Impl | F3.4 | Allow PUT, update its test |
| 303 against 307 | Redirect after a POST | `app/auth/logout/route.ts` | HTTP | I | Impl | F3.4, I1 | Explain the difference |
| `proxy.ts` with a `matcher` | Fast cookie gate before a page runs | `src/proxy.ts` | HTTP | I | Impl | F3.5 | Add `/projects/:path*` |
| `useRouter().push/refresh`, `usePathname`, `Link` | Client navigation, re-fetch after a change | `app-nav.tsx`, `create-project-form.tsx` | client components | I | Impl | F2.3, F3.2 | — |
| `import "server-only"` | Fail the build if client code imports server code | `lib/api.ts`, `composition.ts` | modules | I | Impl | F3.6 | Import `getMe` in a client component |
| `next.config.ts`: standalone, headers, no powered-by | Docker image and security headers | `apps/web/next.config.ts` | — | I | Impl | F3.6 | Add `Permissions-Policy` and its test |
| A singleton on `globalThis` | Build the wiring once, keep it across dev reloads | `composition.ts :: app` | modules | A | Impl | F5.1 | — |
| `fetch(..., { cache: "no-store" })` | Never cache API or OIDC calls | `adapters/fetch-backend-api.ts` | fetch | I | Impl | F3.2 | — |

## 8. Styling, design tokens and shadcn

| Concept | Purpose here | Source | Prereqs | Level | Status | Chapter | Exercise |
|---|---|---|---|---|---|---|---|
| Utility classes: spacing, flex, grid, type, colour | All styling | `app/(app)/layout.tsx`, `components/ui/card.tsx` | HTML | B | Impl | F4.1 | Restyle the masthead |
| Responsive and state variants `sm:`, `hover:`, `data-[...]`, `has-*`, `group/...` | Layout and states without custom CSS | `components/ui/button.tsx`, `card.tsx` | utilities | I | Impl | F4.1 | — |
| CSS-first config: `@import "tailwindcss"`, `@theme inline` | Turn CSS variables into utilities | `app/globals.css` | CSS variables | I | Impl | F4.2 | Add `--color-success`, use `bg-success` |
| The token chain | `bg-primary` -> `--primary` -> `--sgds-primary-surface-default` -> a hex | `globals.css`, `styles/sgds/day.css`, `root.css` | CSS variables | I | Impl | F4.2 | Trace `text-muted-foreground` |
| SGDS tokens: primitive palette, semantic tokens, type scale | The government design system as variables | `styles/sgds/*.css` | CSS | I | Impl (colour and radius mapped; type scale not) | F4.2 | — |
| `@layer base`, `@apply` | Global defaults | `globals.css` | CSS | B | Impl | F4.2 | — |
| shadcn: source copied in, style `base-nova` | Components you own and may edit | `components.json`, `components/ui/` | React | I | Impl | F4.3 | `npx shadcn add input`, compare |
| `cva` variants with `VariantProps` | Button, Badge, Alert variants | `components/ui/button.tsx :: buttonVariants` | generics | I | Impl | F4.3 | Add a `success` Badge |
| `cn` | Join classes and resolve conflicts | `lib/utils.ts` | — | B | Impl | F4.3 | Predict `cn("px-2", "px-4")` |
| Base UI `render` prop (not Radix `asChild`) | Render a Button as a Link | `components/ui/badge.tsx`, `app/(app)/projects/page.tsx` | props | A | Impl | F4.3 | Render a Badge as a link |
| `buttonVariants()` on a Link | A link that looks like a button, the other way | `app/(public)/page.tsx` | cva | B | Impl | F4.3 | Compare with `render` |
| `data-slot` attributes | Styling hooks between parts | `components/ui/*` | CSS selectors | I | Impl | F4.3 | — |
| Base UI Dialog: Root, Portal, Backdrop, Popup, controlled `open` | Confirm and reason prompts | `components/ui/dialog.tsx`, `remove-member-button.tsx` | `useState` | I | Impl | F4.4 | Add a confirm-before-approve dialog |
| lucide icons with `aria-hidden` | Decorative icons | `components/masthead.tsx` | JSX | B | Impl | F2.1 | — |
| Dark mode and toasts | Declared or installed, never used | `globals.css` (`@custom-variant dark`), `ui/sonner.tsx` | — | I | Found | F4.2 | Mount `<Toaster>` and toast on success |

## 9. Integration

| Concept | Purpose here | Source | Prereqs | Level | Status | Chapter | Exercise |
|---|---|---|---|---|---|---|---|
| HTTP methods, status codes, headers, JSON | The wire between every part | [01, section 7](01-codebase-inventory.md#7-http-surface) | none | B | Found | I1 | `curl -i` each endpoint |
| The BFF proxy: forward method, path, query, body; add the token | The browser never holds a token | `app/api/backend/[...path]/route.ts`, `application/call-backend.ts` | [BFF](../terms/bff.md) | I | Impl | I2 | Trace one call with logs |
| Hand-mirrored contracts | TS types copied from Pydantic by hand; they have drifted | `lib/api.ts` against `*/adapters/inbound/schemas.py` | types | I | Impl | I1 | Find the fields that differ |
| Errors across the wire, three body shapes | Code at the top, under `detail`, or FastAPI's list | `access/.../errors.py`, `projects/.../errors.py`, `domain/project-messages.ts` | exceptions | I | Impl | I3 | Make each shape happen |
| One transaction per request across contexts | A project and its audit entry commit together | `composition/app.py`, `composition/bridges.py` | B4.2 | A | Impl | I2, X1 | — |
| Security headers on both sides | Browser protection | `next.config.ts`, `infrastructure/security_headers.py` | HTTP | I | Impl | I1 | Compare both sets with `curl -I` |
| A generated or shared contract (OpenAPI client) | Types that cannot drift | — | I1 | A | Rec | I1 | — |

## 10. Testing and tooling

| Concept | Purpose here | Source | Prereqs | Level | Status | Chapter | Exercise |
|---|---|---|---|---|---|---|---|
| pytest: functions, `assert`, `-k`, `-q` | The API tests | `apps/api/tests/` | B1.1 | B | Impl | T1 | — |
| Fixtures, `conftest.py`, `yield` fixtures, scopes | Shared setup and teardown | `tests/conftest.py :: client, admin` | functions | I | Impl | T1 | Draw the fixture graph of `admin` |
| `parametrize` | One test, many inputs | `tests/test_projects_api.py` | decorators | B | Impl | T1 | Add a bad-name case |
| Markers `ac`, `rule`; `-m AC_30` | Tie tests to criteria and rules | `pyproject.toml`, `conftest.py :: pytest_collection_modifyitems` | decorators | I | Impl | T1 | Run one criterion's tests |
| `monkeypatch` | Environment, clocks, forced failures | `tests/test_projects_members_api.py` | fixtures | I | Impl | T1 | Force a rollback |
| `node --test`, `node:assert/strict` | The web tests, no test library | `apps/web/package.json`, `*.test.ts` | F1.1 | B | Impl | T2 | Run one file |
| Fakes, spies, stubs (no mocks) | Test use cases without the outside | `tests/fakes.py`, `testing/fakes.ts` | ports | I | Impl | T3, B2.1 | Write `FakeClock` |
| Contract tests: one suite, two adapters | Keep the fake honest | `adapters/store-contract.ts` | interfaces | I | Impl | T3 | Port the idea to `FakeProjects` and `SqlProjects` |
| Architecture tests, AST against regex | Fail when a boundary is crossed | `tests/test_architecture.py`, `src/architecture.test.ts` | imports | A | Impl | T4 | Break a boundary, read the failure |
| Migration tests: models match migrations | No schema drift | `tests/test_migrations.py` | B4.3 | A | Impl | B4.3 | Add a column without a migration |
| Acceptance tests over HTTP against a real stack | Criteria proved end to end | `src/acceptance/*.it.ts`, `testing/stack.ts` | everything | A | Impl | T5, X1 | Assert the session cookie is HttpOnly |
| Docker Compose, healthchecks, `depends_on` | The local stack | `docker-compose.yml` | — | I | Impl | O1, T5 | Add a healthcheck for `/health` |
| CI jobs and their order | The gate on GitHub | `.github/workflows/ci.yml` | T1, T2 | I | Impl | T5 | Explain `needs:` |
| ruff, ESLint, Prettier, `tsc --noEmit`, lefthook, `check.sh` | Format, lint, type gate, one definition of green | `pyproject.toml`, `eslint.config.mjs`, `lefthook.yml`, `scripts/check.sh` | — | B | Impl | T6 | Run `scripts/check.sh fast` |
| A static type checker for Python (pyright or mypy) | Would check fakes against their Protocols | — | B1.6 | I | Rec | T3 | — |

## 11. Architecture and design

| Concept | Purpose here | Source | Prereqs | Level | Status | Chapter |
|---|---|---|---|---|---|---|
| Separation of concerns, dependency inversion | The centre owns the interfaces, the edge implements them | `*/application/ports.py`, `src/application/ports.ts` | B1.6, F1.5 | I | Impl | A1 |
| Ports and adapters (hexagonal) | Swap the database, Keycloak or the store without touching rules | both apps; ADR 0001, 0010 | A1 | I | Impl | A1 |
| Composition root, manual dependency injection | One place wires everything; no DI library | `composition/app.py`, `src/composition.ts` | closures | I | Impl | B6.1, F5.1 |
| Aggregate, entity, value object | Consistency boundary; identity; equality by value | `Project`, `Membership`, `Person` | B1.3 | I | Impl | A2 |
| Domain policy as a function | A rule with a name | `can_see`, `decide`, `clean_reason` | B1.4 | I | Impl | A2 |
| Domain event as data | What happened, passed to a port | `ProjectEvent`, `AccountEvent` | dataclass | I | Impl | A2 |
| Bounded contexts and an anti-corruption layer | No context imports another; bridges translate | `composition/bridges.py` | A1 | A | Impl | B6.2, A2 |
| Repository and unit of work | Persistence behind a port; commit in one place | `ProjectRepository`, `SqlUnitOfWork` | B4.2 | I | Impl | A2 |
| Factory method | A valid aggregate or a refusal | `Project.create`, `new_account` | B1.4 | B | Impl | A2 |
| Duplication over coupling | Three `SecurityLog` Protocols, two `Caller` classes | `*/application/ports.py`, `*/domain/caller.py` | A1 | A | Impl | A3 |
| The same feature written flat | What hexagonal costs and buys | — | A1 | I | Rec | A3 |
