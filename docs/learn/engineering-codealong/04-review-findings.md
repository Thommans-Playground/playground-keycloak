# 04 Review findings: things worth questioning

While surveying the code for this course, a few things stood out: small bugs, inconsistencies, unused scaffolding and
abstractions worth weighing. They are listed here as **teaching material**, for success criterion 10 of the course:
reviewing generated code critically instead of accepting it.

Two rules for this file:

- **Learn the code first.** Each finding names the chapter that teaches the code it is about. Read the finding after
  that chapter, not before; it makes more sense once you have rebuilt the thing.
- **Nothing here changes `apps/`.** A finding becomes a fix only if you decide so, separately, through the usual
  process (a requirement or criterion, a failing test, then the change). Some may turn out to be deliberate.

**Checked** means read in the code at commit `2a39592` by the editor, not only reported by a research agent.
**To run** means the behaviour can only be settled by running it; the chapter includes the experiment.

## Bugs and inconsistencies

| # | Finding | Where | Why it matters | State | Chapter |
|---|---|---|---|---|---|
| 1 | **The web and the API measure a name differently.** The web's hint counts `name.trim().length`, which in JavaScript is UTF-16 code units; the API counts `len()`, which in Python is code points. An emoji is 2 units in JavaScript and 1 in Python, so a 60-emoji name is refused by the form and would be accepted by the API. | `apps/web/src/domain/project-name.ts :: looksLikeAName`, `apps/api/app/projects/domain/name.py :: clean_name` | The same rule written twice drifts; strings are not "just characters" | Checked, and **confirmed by running** in F1.1: 60 rockets measure 120 in JavaScript, 60 in Python. AC-91 says "counted in Unicode characters", the API's way | F1.1, B1.1 |
| 2 | **A rule runs before the check that guards it.** `change()` calls `decide(action, actor, target, ...)` before `if not actor or not actor.is_active_administrator`. If the actor's row vanished, `decide` could touch `actor.id` on `None` and fail with a 500 instead of the intended refusal. The guard chain makes this rare. | `apps/api/app/access/application/service.py :: AccessService.change` | Order of checks is part of correctness | Checked | B2.2, X2 |
| 3 | **The ORM and the database disagree on the key.** The `MembershipRow` mapper declares `(project_id, account_id)` as its primary key through `__mapper_args__`, but migration 0004 gives the table only a unique constraint, no primary key. | `apps/api/app/projects/adapters/outbound/sql.py :: MembershipRow`, `migrations/versions/0004_projects.py` | What SQLAlchemy believes and what PostgreSQL enforces should match | Checked | B4.1, B4.3 |
| 4 | **Three shapes of error body.** Access errors answer `{code, message}`; guards, Audit and Projects answer `{detail: {code, message}}`; FastAPI's own validation answers `{detail: [...]}`. The web reads `code ?? detail.code` in some places and the other way round in others. | `access/adapters/inbound/errors.py`, `projects/adapters/inbound/errors.py`, `apps/web/src/lib/api.ts`, `components/create-project-form.tsx` | A contract should have one shape | Checked | I3 |
| 5 | **The hand-written TypeScript types have drifted** from the Pydantic schemas: `AuditEntry` has no `kind` or `details`, and there is no type for `keycloak_updated`. `api<T>()` casts the JSON (`body as T`) without checking it. | `apps/web/src/lib/api.ts`, `apps/api/app/*/adapters/inbound/schemas.py` | Types that are only asserted are only hopes | Checked | I1 |
| 6 | **A failed Keycloak update is never shown.** A deactivation answers `keycloak_updated: false` when Keycloak could not be told (AC-58), but no web code reads that field. | `apps/web/src/components/accounts-table.tsx` (grep finds no `keycloak_updated`) | A partial failure the administrator should see is silent | Checked | X2 |
| 7 | **Sign-in errors from the callback are lost.** A failed callback redirects to `/?error=...`, and the landing page does not read `error`. Only `/login?error=` shows a message. | `apps/web/src/app/auth/callback/route.ts`, `app/(public)/page.tsx` | The person sees nothing when sign in fails | Checked | F3.4, X3 |
| 8 | **A network failure leaves the form stuck.** The client mutations do not wrap `fetch` in `try`/`catch`; if the request itself fails, `busy` stays `true` and the error is unhandled. | `components/create-project-form.tsx`, `add-member-form.tsx`, `remove-member-button.tsx`, `accounts-table.tsx` | The unhappy path of a `Promise` | Checked | F2.3 |
| 9 | **The request gate and the layout disagree.** `proxy.ts` matches `/dashboard` and `/admin` but not `/projects` (those pages guard themselves), and the `(app)` layout always sends people back to `/dashboard` after sign in, whatever page they were on. | `apps/web/src/proxy.ts`, `app/(app)/layout.tsx` | Two guards, two behaviours | Checked | F3.5 |
| 10 | **A Base UI button rendered as a link** without `nativeButton={false}`; Base UI warns about it in development. Other pages use `buttonVariants()` on the link instead: two ways to do one thing. | `app/(app)/projects/page.tsx` | Library contracts; consistency | Checked | F4.3 |

## Behaviour to settle by running

| # | Question | Where | Experiment | Chapter |
|---|---|---|---|---|
| 11 | Does the request's database commit (in the `yield` dependency `db`) happen before or after the response is sent, with FastAPI 0.163? If after, a 201 could go out for a commit that then fails. | `apps/api/app/composition/app.py :: db` | Make the commit fail in the sandbox, watch the status code | B3.4, B4.2 |
| 12 | Does a non-administrator who sends a body that is not a JSON object get 403 (as AC-93 intends) or 422? The route takes `raw: dict = Body()`, which FastAPI validates before the handler runs. | `apps/api/app/projects/adapters/inbound/http.py :: create_project` | Send `[]` as a non-administrator. Partly settled in the I2 sandbox: FastAPI resolves dependencies before it reports body errors, so a caller with no token gets 401 first. But the real administrator check runs *inside* the route, after FastAPI has checked the body, so an active non-administrator likely gets 422. Still to run against `apps/` | B3.2 |

## Found while writing the pilot chapters

| # | Finding | Where | State | Chapter |
|---|---|---|---|---|
| 27 | JavaScript's `.trim()` and Python's `.strip()` remove different characters (U+FEFF is trimmed only by JavaScript; `\x1c` to `\x1f` only by Python), a second small drift between the two name rules | `domain/project-name.ts`, `projects/domain/name.py` | Run in F1.1 | F1.1 |
| 28 | The form's `maxLength={100}` counts UTF-16 units on the untrimmed text, a third way of measuring the same name | `components/create-project-form.tsx` | Checked | F2.3 |
| 29 | The real forwarder builds `new NextResponse(result.body, ...)`; with a `204` answer and an empty body that throws. No real endpoint answers 204 today, so it is latent | `app/api/backend/[...path]/route.ts` | Observed in the I2 sandbox, not run against `apps/` | I2 |
| 30 | Starlette 1.10 warns that `TestClient` over `httpx` is deprecated in favour of `httpx2`; the real API suite prints the warning | `apps/api/pyproject.toml`, every TestClient test | Run (the real AC-93 tests: 6 passed, 1 warning) | B3.1 |

## Scaffolding that is not used

| # | Finding | Where | Chapter |
|---|---|---|---|
| 13 | Sonner is installed and `ui/sonner.tsx` exists, but `<Toaster>` is never mounted and `toast()` never called; `next-themes` is only imported there. | `apps/web/src/components/ui/sonner.tsx` | F4.2 |
| 14 | A `dark` variant and `dark:` classes exist, but `day.css` sets `color-scheme: only light` and nothing applies `.dark`. | `app/globals.css`, `styles/sgds/day.css` | F4.2 |
| 15 | The API's lifespan only `yield`s: the engine is never disposed and the Keycloak admin `httpx.Client` is never closed. | `composition/app.py :: lifespan`, `access/adapters/outbound/keycloak_admin.py` | B3.4 |

## Tooling

| # | Finding | Where | Chapter |
|---|---|---|---|
| 16 | `tsconfig.json` does not set `erasableSyntaxOnly`, so `tsc` would accept an `enum` that `node --test` cannot run. The code avoids them by habit only. | `apps/web/tsconfig.json` | T2 |
| 17 | The TypeScript architecture test reads imports with a regular expression, so it can match text inside a comment and miss `require()`; the Python one parses the code. | `apps/web/src/architecture.test.ts`, `apps/api/tests/test_architecture.py` | T4 |
| 18 | `scripts/test-stack.sh` re-implements part of the gate instead of calling `scripts/check.sh`, and the tests of `scripts/` itself are run by neither CI nor `check.sh` (reported; confirm in the chapter). | `scripts/` | T5 |
| 19 | The API image copies `uv` from `ghcr.io/astral-sh/uv:latest`, an unpinned tag, beside a `--frozen` install. | `apps/api/Dockerfile` | T5 |
| 20 | The Keycloak admin client caches its token in two fields with no lock, while sync routes run in a thread pool. Two refreshes at once are harmless here, but racy. | `access/adapters/outbound/keycloak_admin.py :: KeycloakAdmin` | B5.2 |

## Abstractions to weigh (not defects)

These are design choices, several recorded in ADRs. Chapter A3 weighs each against a flatter alternative; the point is
to be able to defend or question them, not to assume either answer.

| # | Choice | Cost | What it buys | Where |
|---|---|---|---|---|
| 21 | Ports and adapters inside a Next.js app | Three layers before the first page; more files | The sign-in rules are tested without Keycloak; Redis or memory is one line in `composition.ts` | `apps/web/src/application/`, ADR 0001 |
| 22 | No shared kernel: three identical `SecurityLog` Protocols, two `Caller` classes, three copies of the error-handler pattern | Duplication | Contexts can change without each other (ADR 0010) | `*/application/ports.py`, `*/domain/caller.py` |
| 23 | Routes made in a loop from an enum; guards as a set of closures | Harder to read and to search for | Less repetition | `access/adapters/inbound/http.py` |
| 24 | A raw body validated by hand after the role check | Weaker OpenAPI schema | A non-administrator learns nothing about validation (AC-93) | `projects/adapters/inbound/http.py` |
| 25 | Hand-written forms with `useState` and `fetch`, the same block four times | Repetition, no shared error handling | No extra library; explicit | `apps/web/src/components/*` |
| 26 | Bare `str` for ids and actions in the domain | Mixing two kinds of id is not caught | Simplicity | `*/application/ports.py` |
