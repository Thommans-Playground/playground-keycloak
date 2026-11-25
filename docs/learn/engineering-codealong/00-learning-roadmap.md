# 00 Learning roadmap

The plan of the course: how it is staged, which tracks it has, every chapter in order, and the four pilot chapters
proposed for the next step. **This is a proposal for review.** Nothing below the outline has been written yet.

## 1. Three stages, and how guidance fades

| Stage | You can... | What the chapters give you |
|---|---|---|
| **1 Understand** | read the code, explain the syntax, trace a request, say why it is shaped that way | Read-only walks, "predict, then run" checkpoints, knowledge checks |
| **2 Reconstruct** | rebuild a piece by hand, with the chapter beside you | Code-alongs in small steps, each with a command and an expected result |
| **3 Apply independently** | change the code, fix a bug, build a small feature from a requirement | Exercises with acceptance criteria only; hints and solutions in separate files |

Every chapter has all three, in that order, so guidance fades **inside** each chapter, and also **across** the course:
early chapters spell out every keystroke, later ones give the objective and the test, and the last feature chapter gives
you only a requirement.

Three kinds of checkpoint appear in every chapter, marked so you can find them:

- **Predict:** say what will happen before you run it. Write your guess down first.
- **Diagnose:** a broken snippet or a failing test; find the cause before reading on.
- **Explain:** say in two sentences why the code is shaped this way.

## 2. Where you build: the sandbox

You rebuild in a **separate sandbox**, never in `apps/`. The proposal (waiting for your decision) is a folder outside
this repository, with its own git history so you can commit your progress:

```text
~/Documents/codekhana/codealong-sandbox/
  api/   a fresh uv project, the same libraries at the same versions as apps/api
  web/   a fresh Next.js 16 app, the same libraries at the same versions as apps/web
```

It uses only libraries this repository already uses, at the versions in its lock files. Installing them there is the
one setup step that needs your approval. Chapters that only read code (orientation, traces) need no sandbox.

## 3. The tracks

| Track | Folder | Covers |
|---|---|---|
| **O** Orientation | `orientation/` | Run the stack, look around, follow one request, set up the sandbox |
| **B** Backend | `backend/` | Python through the domain, use cases, FastAPI, SQLAlchemy and Alembic, JWT and Keycloak admin, composition |
| **F** Frontend | `frontend/` | TypeScript through the web domain, React, Next.js App Router, Tailwind and the design tokens, shadcn on Base UI, the BFF hexagon |
| **I** Integration | `integration/` | HTTP and JSON across the wire, one request's whole life, errors across the wire, the five workflows |
| **T** Testing and tooling | `testing-and-tooling/` | pytest, node:test, fakes and contract tests, architecture tests, Docker and CI, lint and format |
| **A** Architecture | `architecture/` | Hexagonal on both sides, DDD tactical patterns, whether each abstraction pays for itself |
| **X** Feature reconstruction | `features/` | Whole vertical slices: create a project, deactivate an account, sign in, then a new feature of your own |

Plus `exercises/` (hints and solutions, kept apart from the chapters) and `glossary.md` (short definitions that link to
the [term cards](../terms/) where one exists).

## 4. The order

Two pure starts run side by side: **Python through the API's domain** and **TypeScript through the web's domain**. The
domain is the easiest place to learn a language, because it has no framework, no database and no network: a function, a
test and nothing else. Frameworks come after, then the wire between the two sides, then whole features.

```mermaid
flowchart TB
    O["O Orientation"] --> B1["B1 Python through the domain"]
    O --> F1["F1 TypeScript through the domain"]
    B1 --> T1["T1 pytest"]
    F1 --> T2["T2 node:test"]
    T1 --> B2["B2 Use cases with fakes"]
    B2 --> B3["B3 FastAPI"]
    T2 --> F2["F2 React"]
    F2 --> F3["F3 Next.js"]
    B3 --> I1["I1-I2 HTTP and one request's life"]
    F3 --> I1
    F3 --> F4["F4 Tailwind, tokens, shadcn"]
    B3 --> B4["B4 Persistence"]
    B2 --> T3["T3-T4 Fakes, contracts, architecture tests"]
    B4 --> X1["X1 Rebuild: create a project"]
    I1 --> X1
    T3 --> A1["A1-A2 Hexagonal and DDD, named"]
    X1 --> B5["B5 and F5 Identity on both sides"]
    B5 --> X2["X2 Rebuild: deactivate an account"]
    B5 --> X3["X3 Rebuild: sign in"]
    X2 --> A3["A3 and B6: weigh the abstractions"]
    X3 --> A3
    A3 --> X4["X4 Your own feature, from a requirement"]
```

Architecture is named **after** you have written code that has the shape, not before: by A1 you will already have
written a port, a fake and an adapter, and the chapter gives the names to what you did.

## 5. Chapter outline

Times assume your daily 30-minute sitting. Each chapter is split into sittings so it can stop cleanly at the end of one.
"Rebuilds" names the real code the chapter reconstructs in the sandbox.

### O Orientation (Stage 1)

| # | Chapter | Rebuilds or reads | Sittings |
|---|---|---|---|
| O1 | Run it and look around | `docker compose up`, the five pages, the logs, the databases | 1 |
| O2 | Follow one request, read only | `GET /me` from the layout to the guard chain and back | 2 |
| O3 | Your sandbox and tools | uv, Node, the editor, running one test on each side | 1 |

### B Backend

| # | Chapter | Rebuilds | Level | Sittings |
|---|---|---|---|---|
| B1.1 | Functions, strings and your first test | `projects/domain/name.py :: clean_name` | Beginner | 2 |
| B1.2 | Exceptions that carry a code | `projects/domain/errors.py` | Beginner | 1 |
| B1.3 | Immutable objects with dataclasses | `Membership`, `Project`, `dataclasses.replace` | Beginner | 2 |
| B1.4 | Methods, properties, class methods, comprehensions | `Project.create`, `add_member`, `can_see`, `is_well_formed` | Beginner | 2 |
| B1.5 | Enums and a small state machine | `access/domain/account.py :: Status, Action, decide` | Intermediate | 2 |
| B1.6 | Type hints and Protocols | `projects/application/ports.py` | Intermediate | 1 |
| B2.1 | A use case with fakes | `ProjectsService.create`, `tests/fakes.py :: FakeProjects` | Intermediate | 2 |
| B2.2 | Order matters: authorise, check, act, record | the order inside `ProjectsService`, `authorise_member_change` | Intermediate | 1 |
| B3.1 | An app factory, one route, TestClient | a minimal `create_app` and `POST /projects` | Intermediate | 2 |
| B3.2 | Pydantic in and out | `projects/adapters/inbound/schemas.py`, `extra="forbid"` | Intermediate | 1 |
| B3.3 | From exception to status code | `projects/adapters/inbound/errors.py`, `HTTP_STATUS` | Intermediate | 1 |
| B3.4 | Dependencies: `Depends`, `yield`, closures, the guard chain | `composition/app.py :: db`, `access/adapters/inbound/http.py :: build_guards` | Advanced | 3 |
| B3.5 | Middleware in pure ASGI | `infrastructure/security_headers.py` | Advanced | 1 |
| B4.1 | Rows and mappers in SQLAlchemy 2 | `projects/adapters/outbound/sql.py :: ProjectRow, SqlProjects` | Intermediate | 2 |
| B4.2 | One session per request: flush, commit, rollback | `composition/app.py :: db`, `SqlUnitOfWork` | Intermediate | 1 |
| B4.3 | Migrations by hand with Alembic | `migrations/versions/0004_projects.py`, `env.py` | Intermediate | 2 |
| B4.4 | Races: unique keys, savepoints, row locks | `SqlProjects.add_member`, `SqlAccounts.lock_active_administrators` | Advanced | 2 |
| B5.1 | Verifying a JWT | `access/adapters/outbound/token_verifier.py`, `tests/conftest.py :: make_token` | Advanced | 2 |
| B5.2 | Calling Keycloak's admin API with httpx | `access/adapters/outbound/keycloak_admin.py`, `httpx.MockTransport` | Advanced | 2 |
| B6.1 | `create_app`, the composition root | `composition/app.py` | Advanced | 1 |
| B6.2 | Bridges between contexts | `composition/bridges.py` | Advanced | 1 |

### F Frontend

| # | Chapter | Rebuilds | Level | Sittings |
|---|---|---|---|---|
| F1.1 | Running TypeScript and your first test | `domain/project-name.ts :: looksLikeAName`, `domain/return-to.ts :: safeReturnTo` | Beginner | 2 |
| F1.2 | Object types, literal unions and `Record` | `domain/session.ts`, `domain/project-messages.ts`, the login `ERRORS` map | Beginner | 1 |
| F1.3 | Discriminated unions and narrowing | `lib/api.ts :: ApiResult`, `application/call-backend.ts` | Intermediate | 2 |
| F1.4 | Generics and utility types | `api<T>`, `domain/member-candidates.ts`, `ReturnType` in `composition.ts` | Intermediate | 1 |
| F1.5 | Promises, async/await, classes and interfaces | `application/ports.ts`, `adapters/in-memory-stores.ts` | Intermediate | 2 |
| F2.1 | JSX and components | `components/masthead.tsx`, the dashboard's `Stat`, `Row`, `Notice` | Beginner | 1 |
| F2.2 | Lists, keys, conditions, components as data | `components/projects-table.tsx`, `app-nav.tsx`, the landing page's `FEATURES` | Beginner | 1 |
| F2.3 | State and events: a form | `components/create-project-form.tsx` | Intermediate | 2 |
| F2.4 | Server and client components | where `"use client"` sits and why; what may cross the boundary | Intermediate | 1 |
| F3.1 | Files are routes: layouts, groups, pages | `app/layout.tsx`, `(public)`, `(app)` | Beginner | 1 |
| F3.2 | Data in async Server Components | `lib/api.ts :: getMe` with `cache`, `redirect`, `notFound` | Intermediate | 2 |
| F3.3 | Dynamic segments and search params | `projects/[id]/page.tsx`, `login/page.tsx` | Intermediate | 1 |
| F3.4 | Route handlers and cookies | `app/auth/*/route.ts`, `api/backend/[...path]/route.ts`, `lib/auth/session.ts` | Advanced | 2 |
| F3.5 | The request gate: `proxy.ts` | `src/proxy.ts` | Intermediate | 1 |
| F3.6 | Environment, build and config | `lib/auth/config.ts`, `next.config.ts`, `server-only`, `output: "standalone"` | Intermediate | 1 |
| F4.1 | Tailwind utilities | the `(app)` layout, cards and tables | Beginner | 2 |
| F4.2 | Design tokens: from SGDS to a utility class | `styles/sgds/*.css`, `app/globals.css` (`@theme inline`) | Intermediate | 1 |
| F4.3 | shadcn on Base UI: `cva`, `cn`, `render` | `components/ui/button.tsx`, `badge.tsx` | Intermediate | 2 |
| F4.4 | Dialogs and accessibility | `components/ui/dialog.tsx`, `remove-member-button.tsx` | Intermediate | 1 |
| F5.1 | Ports, adapters and `composition.ts` on the web | `application/ports.ts`, `composition.ts` | Advanced | 1 |
| F5.2 | Sign in, with fakes | `application/sign-in.ts`, `testing/fakes.ts` (then [UC-A1 study](../../study/UC-A1-sign-in-test-first.md)) | Advanced | 2 |
| F5.3 | Access tokens and refresh | `application/access-token.ts` | Advanced | 1 |

### I Integration

| # | Chapter | Covers | Sittings |
|---|---|---|---|
| I1 | HTTP and JSON across the wire | methods, status codes, headers, JSON both ways; the hand-mirrored types in `lib/api.ts` against the Pydantic schemas | 2 |
| I2 | One request's life: create a project | the sequence in [01, section 8](01-codebase-inventory.md#8-the-five-workflows), rebuilt thin in the sandbox and watched with `curl` and logs | 2 |
| I3 | Errors across the wire | domain exception -> status and body -> BFF -> UI message; the three body shapes | 1 |
| I4 | The five workflows, traced | sign in, see my name, create a project, decide on an account, sign out | 3 |

### T Testing and tooling

| # | Chapter | Covers | Sittings |
|---|---|---|---|
| T1 | pytest | test functions, `assert`, fixtures and `conftest.py`, `parametrize`, markers `ac`/`rule`, `-k` and `-m` | 2 |
| T2 | node:test and type stripping | `test`, `assert/strict`, why imports end in `.ts`, what Node cannot strip | 1 |
| T3 | Test doubles and contract tests | fakes, spies and stubs in `tests/fakes.py` and `testing/fakes.ts`; `adapters/store-contract.ts` | 2 |
| T4 | Architecture tests | `tests/test_architecture.py` (AST) against `architecture.test.ts` (regex) | 1 |
| T5 | Docker, the stack and CI | `docker-compose.yml`, healthchecks, `scripts/test-stack.sh`, `.github/workflows/ci.yml` | 2 |
| T6 | Lint, format, typecheck, hooks | ruff, ESLint, Prettier, `tsc --noEmit`, lefthook, `scripts/check.sh` | 1 |

### A Architecture

| # | Chapter | Covers | Sittings |
|---|---|---|---|
| A1 | Hexagonal, on both sides | the shape you have already built, named; ADR 0001 and 0010 | 1 |
| A2 | DDD tactical patterns in this code | aggregate, value object, policy, domain event, bounded context, anti-corruption layer | 2 |
| A3 | Does each abstraction pay for itself? | the same feature written flat and written hexagonal; what each costs; [04-review-findings](04-review-findings.md) | 2 |

### X Feature reconstruction

Each follows **requirement -> use case -> domain -> design -> implementation -> tests -> integration**, crossing every
layer you have learnt.

| # | Feature | Why this one | Answer key | Sittings |
|---|---|---|---|---|
| X1 | **Create a project** (UC-P1) | The cleanest full slice: form, proxy, token, route, guards, domain rules, a bridge, SQL, audit in one transaction, error messages | [UC-P1 execution log](../../execution-logs/UC-P1-create-a-project/README.md) | 6 |
| X2 | **Deactivate an account with a reason** (UC-A4) | Adds what X1 lacks: a state machine, a row lock, commit before calling Keycloak, a partial failure that is audited | the code and the UC-A4 tests | 5 |
| X3 | **Sign in** (UC-A1) | The web hexagon on its own: PKCE, state, nonce, a single-use attempt, cookies | [UC-A1 study](../../study/UC-A1-sign-in-test-first.md), [auth guide](../../AUTH-STUDY-GUIDE.md) | 4 |
| X4 | **Your own feature** (Stage 3) | A small requirement that is **not** in the application, for example "an administrator renames a project, with a reason", built from the requirement alone, in the sandbox | none: you write the tests, a review checks them | 4 |

X4 is a **Recommended** feature, not an implemented one: it exists only in your sandbox.

## 6. The shape of every chapter

Every chapter uses the same sections, so you always know where you are:

| | Section | Holds |
|---|---|---|
| A | Metadata | track and number, level, sittings, prerequisites, concepts, source files, outcomes |
| B | The problem | a real problem from this application, in plain words |
| C | Mental model | the idea before the syntax |
| D | Concepts | the syntax and conventions, every keyword explained the first time |
| E | Minimal example | the idea alone, outside our code |
| F | Code-along | our code rebuilt in small steps: objective, file, code, the lines that matter, why, command, expected result, common mistakes |
| G | Under the hood | what the language or framework does when it runs |
| H | In our codebase | the real files and symbols, and how they differ from what you built |
| I | Experiments | change one thing, predict, run, explain |
| J | Exercise | a task with acceptance criteria and a way to check it; hints and solution in `exercises/` |
| K | Mistakes and debugging | the errors you will see and how to read them |
| L | Takeaways | a few lines, no repetition |
| M | Knowledge check | three to five questions, answers in `exercises/` |

## 7. The pilot: four chapters, one thin slice

Phase 3 writes four chapters to show depth and style. The proposal is to choose them so that **together they rebuild one
thin vertical slice of "create a project"** in the sandbox. You see how the tracks meet, and the integration pilot has
something real on both sides to connect.

| Pilot | Chapter | What you end with | Why it is a good test of the format |
|---|---|---|---|
| 1 | **F1.1** Running TypeScript and your first test | `looksLikeAName` and `safeReturnTo` with tests, run by `node --test` | The very first chapter: is it slow and clear enough? It also has a built-in critical-review moment: the web counts a name's length one way and the API another (see [04, finding 1](04-review-findings.md)) |
| 2 | **F2.3** State and events: a form | a `/projects/new` page with a client form (`useState`, a controlled input, a checkbox list) posting to a stub route handler | React and Next together, the client/server boundary, the most "typing-heavy" frontend chapter |
| 3 | **B3.1** An app factory, one route, TestClient | `create_app()` with `POST /projects` on top of a small `Project` and service, tested with TestClient | A framework chapter: can it explain FastAPI's conventions (factory, decorators, status codes, `Depends`) without assuming them? Its prerequisites (B1, B2) are summarised in its section A |
| 4 | **I2** One request's life: create a project | pilot 2's form talking to pilot 3's API through a minimal BFF route that adds a header, watched with `curl` and logs | Can the course show the whole path, and what each hop adds, on code you just wrote? |

## 8. How the work is divided between agents

Phase 1 ran four read-only research agents (frontend, backend, integration, testing and tooling) in parallel; I acted as
editor (agent 6) and checked their sharper claims against the code before using them. For Phases 3 and 5 the proposal
is:

| Owner | Writes only in | Responsibility |
|---|---|---|
| Frontend author | `frontend/` | F chapters |
| Backend author | `backend/` | B chapters |
| Integration author | `integration/` | I chapters |
| Testing and tooling author | `testing-and-tooling/` | T chapters |
| Architecture author | `architecture/`, `04-review-findings.md` | A chapters, the critical review |
| Editor (this session) | `README.md`, roadmap, inventories, `glossary.md`, `features/` | Terms, prerequisites, cross-links, consistency; checks every source reference against the code |
| Verifier | the sandbox only; a "Verified" note at the end of each chapter | Types and runs every code block and command, and records what happened |

Each author writes only in its own folder, so no two agents touch one file. A chapter moves from drafted to verified
only after the verifier has run it, and to reviewed only after you have worked through it.

## 9. Decisions waiting for you

1. **Where the course lives.** Proposed: here, `docs/learn/engineering-codealong/`, committed with the repository.
2. **The sandbox.** Proposed: `~/Documents/codekhana/codealong-sandbox/`, its own git repository, same libraries and versions as `apps/`. Installing them needs your approval.
3. **The pilot set.** Proposed: F1.1, F2.3, B3.1, I2 (one thin "create a project" slice). The alternative is to pilot the first chapter of each track (F1.1, F2.1, B1.1, I1), which is gentler but shows less of how the tracks meet.
4. **The review findings.** Proposed: keep them as teaching material in [04](04-review-findings.md) only. Turning any into a fix in `apps/` is a separate decision, outside this course.
