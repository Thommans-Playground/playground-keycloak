# 05 Curriculum design

Phase 2 of the course: the conventions every chapter follows, the sandbox every chapter builds in, the full table of
contents with an outcome and an exercise for each chapter, and the plan for the feature reconstructions. The
[roadmap](00-learning-roadmap.md) says *what* and *in which order*; this file says *how*.

## 1. Writing conventions

These hold for every chapter, whoever writes it.

**Voice.** Plain English, short sentences, second person ("you type", "you will see"). Technical words are fine; each is
explained the first time the course uses it, then linked back to rather than explained again. The
[glossary](glossary.md) lists them and says which chapter explains each.

**Code blocks.** Every block has a language (`python`, `ts`, `tsx`, `bash`, `json`, `text`). A block you are meant to
type starts with a comment naming the file, relative to the sandbox root:

```python
# api/app/projects/domain/name.py
```

A block shown only to read (real code from `apps/`, or a variation) says so in the sentence before it, and its comment
names the real file: `# apps/api/app/projects/domain/name.py (read only)`.

**Steps.** A code-along step always has the same parts, in order: **Objective**, **File**, the code, **What the lines
mean**, **Why it is shaped this way**, **Run**, **Expect** (the exact output, or the part that matters), **If it goes
wrong**. A step adds one idea. If a step needs two ideas, it is two steps.

**Checkpoints.** Three kinds, as Obsidian callouts (they show as quotes on GitHub):

```text
> [!question] Predict
> What will `len("é")` print? Write your answer down, then run it.

> [!bug] Diagnose
> This test fails. Find out why before reading on.

> [!example] Explain
> In two sentences: why does the name rule live in the domain and not in the route?
```

The answer to a Predict or Diagnose comes *after* a line that says "Answer below", never in the same callout.

**Checkpoints of code.** When a file is finished for the chapter, the chapter shows it whole once under
"Checkpoint: the file so far", so you can recover from a mistake. You type it step by step first.

**Comparing with the real code.** Section H quotes the real file (read only) and lists, as a table, every difference
between what you built and what is in `apps/`, and why the real one differs.

**Exercises.** Section J gives a task, acceptance criteria, and a command whose output proves it. Hints and a reference
solution live in `exercises/<chapter id>.md`, under separate headings, so you can open one hint at a time. Knowledge
check answers live there too.

**Claims about the code.** Use `path :: symbol`. Never state that the application does something without having read
it. Mark anything not in our code as *not in our code* (Foundational or Recommended).

**Verified note.** Every chapter ends with a note saying what was run, with what versions, and when; or that it has not
been run yet.

**Size.** A chapter is one to three 30-minute sittings. Its metadata says how many, and its section F marks each
"End of sitting" point, where it is safe to stop.

## 2. The chapter template

Every chapter is a copy of [_chapter-template.md](_chapter-template.md): sections A to M, the same headings in the same
order.

## 3. The sandbox

All building happens in one folder outside this repository, with its own git history:

```text
~/Documents/codekhana/codealong-sandbox/        (call it the sandbox root)
  .git/
  .gitignore
  web/        TypeScript, then Next.js       made in F1.1, Next added in F2.3
  api/        Python, then FastAPI           made in B1.1 (B3.1 recaps it)
```

| Rule | Why |
|---|---|
| The sandbox never imports from `apps/` and `apps/` never sees the sandbox | You rebuild; you do not copy-wire |
| Same libraries, same versions as `apps/` (from the lock files) | What you learn matches what you read |
| Web on port **3001**, API on port **8001** | The real stack uses 3000 and 8000; both can run at once |
| Commit at the end of each chapter: `git commit -m "F1.1 done"` | You can always go back to a known state |
| Run commands from the folder each step names (`web/` or `api/`) | Paths in the chapters are relative to the sandbox root |

### The thin slice the pilots build

The four pilot chapters rebuild one thin "create a project" slice, and they meet at these exact names and shapes. Later
chapters thicken each piece toward the real code.

**Web (`web/`)**

| File | Made in | Contents |
|---|---|---|
| `web/package.json` | F1.1, extended in F2.3 | `"private": true`, `"type": "module"`, script `test`: `node --test "src/**/*.test.ts"`; F2.3 adds `dev`, `build`, `start` and the dependencies |
| `web/src/domain/project-name.ts` | F1.1 | `export function looksLikeAName(name: string): boolean` |
| `web/src/domain/return-to.ts` | F1.1 | `export function safeReturnTo(raw: string \| null \| undefined): string` |
| `web/src/domain/*.test.ts` | F1.1 | tests with `node:test` and `node:assert/strict` |
| `web/src/app/layout.tsx` | F2.3 | minimal root layout |
| `web/src/app/projects/new/page.tsx` | F2.3 | Server Component that passes a fixed list of member choices to the form |
| `web/src/components/create-project-form.tsx` | F2.3 | `"use client"`; `useState` for name, members, error, busy; posts to `/api/backend/projects` |
| `web/src/app/projects/[id]/page.tsx` | F2.3 | shows the new project's id (explained fully in F3.3) |
| `web/src/app/api/backend/projects/route.ts` | F2.3 | a **stub** POST handler answering 201 with a made-up project; deleted in I2 |
| `web/src/app/api/backend/[...path]/route.ts` | I2 | the real forwarder to the API, adding the token header |

**API (`api/`)**

| File | Made in | Contents |
|---|---|---|
| `api/pyproject.toml` | B1.1 (recapped in B3.1) | a uv project; FastAPI, uvicorn, httpx, pytest at the repo's versions |
| `api/app/projects/domain/errors.py` | B1.2 (recapped) | `ProjectsError` with a class attribute `code`; `InvalidProjectName` |
| `api/app/projects/domain/name.py` | B1.1 (recapped) | `clean_name(name: str) -> str` |
| `api/app/projects/domain/project.py` | B1.3, B1.4 (recapped) | frozen `Project` with `create(caller_id, name, member_ids)` |
| `api/app/projects/application/service.py` | B2.1 (recapped) | `ProjectsService` with an in-memory repository |
| `api/app/main.py` | B3.1 | `create_app()` factory; `POST /projects` |
| `api/tests/test_api.py` | B3.1 | TestClient tests |

**The wire between them**

| | Shape |
|---|---|
| Request | `POST /projects` with JSON `{"name": "Alpha", "members": ["acc-maya"]}`; `members` optional, default `[]`; unknown fields refused |
| Success | `201` with `{"id": "<uuid4>", "name": "Alpha", "created_by": "acc-ada", "members": ["acc-maya"]}` |
| Bad name | `422` with `{"detail": {"code": "invalid_project_name", "message": "A project name has 1 to 100 characters."}}` (the Projects shape in the real API) |
| Caller | B3.1: a dependency returns a fixed administrator `acc-ada`. I2: that dependency requires the header `Authorization: Bearer sandbox-token` and answers 401 `{"detail": {"code": "missing_token", ...}}` without it. The web forwarder adds the header; the browser never sees it |
| Addresses | API `http://localhost:8001`; web `http://localhost:3001`; the web reads the API address from `API_URL` |

These are deliberate simplifications of the real code (members are ids, not `{id, name}`; no database; no Keycloak);
each chapter's section H names them.

## 4. Table of contents

Every chapter, with what you can do after it and the exercise that proves it. **Pilot** marks the four chapters written
in Phase 3. Sources and levels are in the [roadmap](00-learning-roadmap.md#5-chapter-outline).

### O Orientation

| # | Chapter | After it you can | Exercise (how it is checked) |
|---|---|---|---|
| O1 | Run it and look around | start the stack, sign in as each seeded user, find each service's logs | List the five containers and what each one is for (compare with [01](01-codebase-inventory.md)) |
| O2 | Follow one request, read only | name every file `GET /me` passes through, in order | Draw the path on paper; check it against the chapter's sequence diagram |
| O3 | Your sandbox and tools (written) | create the sandbox, check the tool versions, run a command in each folder | `git log` in the sandbox shows the first commit |

### B Backend

| # | Chapter | After it you can | Exercise (how it is checked) |
|---|---|---|---|
| B1.1 | Functions, strings and your first test | write a pure function and a pytest test for it; explain code points | Write `clean_description` (0 to 500 characters, no control characters) test first; `pytest` passes |
| B1.2 | Exceptions that carry a code | design an exception hierarchy a web layer can map | Add `ProjectArchived`; a test asserts its `code` |
| B1.3 | Immutable objects with dataclasses | use frozen dataclasses and `replace` | Add `Project.rename`; the old object is unchanged (test) |
| B1.4 | Methods, properties, class methods, comprehensions | write a named constructor that refuses bad input | `Project.create` removes duplicates in order (test with `["b","a","b"]`) |
| B1.5 | Enums and a small state machine | model allowed transitions as data and a function | Add `Status.archived` and its rules; a table-driven test covers each pair |
| B1.6 | Type hints and Protocols | define a port and two classes that fit it without inheriting | Write `Clock` and `FixedClock`; a test uses `FixedClock` |
| B2.1 | A use case with fakes | test a use case with an in-memory fake | `ProjectsService.create` refuses an inactive member; the fake records nothing |
| B2.2 | Order matters | explain why authorisation comes before validation | Reorder two checks, find the test that fails, put them back |
| B3.1 | An app factory, one route, TestClient (**pilot**) | serve a use case over HTTP and test it in process | `GET /projects` returns what was created; TestClient test passes |
| B3.2 | Pydantic in and out | shape and validate requests and answers | A request with an extra field gets 422; test |
| B3.3 | From exception to status code | map domain errors to statuses in one place | Map `ProjectArchived` to 409; test |
| B3.4 | Dependencies and the guard chain | build a chain of `Depends`, use `yield` for a resource | Add a guard that refuses a caller who is not active; test the 403 |
| B3.5 | ASGI middleware | add headers to every answer, errors included | Add `Permissions-Policy`; test on a 404 |
| B4.1 | Rows and mappers | map rows to domain objects and back | `SqlProjects.by_id` round-trips a project on SQLite |
| B4.2 | One session per request | commit or roll back a request as one unit | Force the audit write to fail; the project row is not there (test) |
| B4.3 | Alembic by hand | write and test a migration | Add `projects.description`; the migration test passes |
| B4.4 | Races and locks | explain and test a lost race | Explain, in writing, the savepoint in `SqlProjects.add_member`; a reviewer checks it |
| B5.1 | Verifying a JWT | check signature, issuer, audience and expiry | A test with an expired token gets 401 |
| B5.2 | Keycloak admin with httpx | call an HTTP API and test it with `MockTransport` | A test proves the token is fetched once for two calls |
| B6.1 | `create_app`, the composition root | wire real or fake adapters in one place | Swap the in-memory repository for SQL by changing one line |
| B6.2 | Bridges between contexts | translate between two contexts without coupling them | Write a bridge from a new `notes` context to Audit |

### F Frontend

| # | Chapter | After it you can | Exercise (how it is checked) |
|---|---|---|---|
| F1.1 | Running TypeScript and your first test (**pilot**) | write typed functions and `node --test` tests; explain UTF-16 length | Write `looksLikeAReason` (3 letters to 500 characters); tests pass |
| F1.2 | Object types, literal unions, `Record` | type data and make the compiler find missing cases | Add a message to `projectRefusalMessage` for a new code; `tsc` checks it |
| F1.3 | Discriminated unions and narrowing | model results that can fail and narrow them | Write `describe(result: ApiResult<Project>)`; tests for each branch |
| F1.4 | Generics and utility types | write a generic function that keeps the caller's type | Write `byId<T extends {id: string}>(items: T[])`; tests |
| F1.5 | Promises, classes, interfaces | implement an interface with an async class | Write `InMemorySessionStore`; the store contract passes |
| F2.1 | JSX and components | write components with props and children | Build `<Notice tone="warning">`; it renders in the page |
| F2.2 | Lists, keys, conditions | render lists and role-gated parts | An empty state for the projects table |
| F2.3 | State and events: a form (**pilot**) | build a controlled form that posts JSON | Add a "select all" checkbox; manual check list in the chapter |
| F2.4 | Server and client components | decide where `"use client"` goes and what may cross it | Move one piece to the server; the build passes |
| F3.1 | Layouts, groups, pages | structure routes with layouts and groups | Add `(public)/about` with its own layout |
| F3.2 | Data in async Server Components | fetch on the server, dedupe, redirect, 404 | Count API calls with and without `cache` |
| F3.3 | Dynamic segments, search params | read `params` and `searchParams` | Add `/projects/[id]/settings` |
| F3.4 | Route handlers and cookies | write handlers that set and read cookies | Add `GET /auth/me` that answers from the session |
| F3.5 | `proxy.ts` | gate requests before a page runs | Add `/projects` to the matcher; check the redirect with `curl -I` |
| F3.6 | Env, build, config | read env at run time, keep server code server-only | Add a header in `next.config.ts` and its test |
| F4.1 | Tailwind utilities | lay out and style with utilities | Restyle the form to match the real page |
| F4.2 | Design tokens | trace and add a token | Add `--color-success`; use `bg-success` |
| F4.3 | shadcn on Base UI | read and extend a shadcn component | Add a `success` Badge variant |
| F4.4 | Dialogs and accessibility | build a confirm dialog that is keyboard-safe | A confirm-before-approve dialog; keyboard check list |
| F5.1 | Web ports and composition | add a port and an adapter on the web | Add a `Clock` port; tests use a fixed clock |
| F5.2 | Sign in with fakes | test the sign-in use case without Keycloak | A test for a replayed callback |
| F5.3 | Tokens and refresh | share one refresh between callers | A test proves two callers cause one refresh |

### I Integration

| # | Chapter | After it you can | Exercise (how it is checked) |
|---|---|---|---|
| I1 | HTTP and JSON | read any request and answer with `curl -i` and the browser tools | List every field that differs between `lib/api.ts` and the schemas |
| I2 | One request's life (**pilot**) | connect a form to an API through a BFF and trace each hop | Show the 401 the API gives without the BFF, and the 201 through it |
| I3 | Errors across the wire | follow an error from domain to screen | Make the form show the right message for each of three codes |
| I4 | Five workflows, traced | trace any workflow in the real application | Trace sign out yourself; compare with the chapter |

### T Testing and tooling

| # | Chapter | After it you can | Exercise (how it is checked) |
|---|---|---|---|
| T1 | pytest | use fixtures, parametrize and markers | Parametrize the bad-name tests; run them with `-k` |
| T2 | node:test and type stripping | run and organise web tests; know what Node cannot strip | Add an `enum`, see `npm test` fail, explain |
| T3 | Fakes and contract tests | keep a fake honest with a shared contract | Write a contract suite for the projects repository |
| T4 | Architecture tests | write a boundary test | Write one for the sandbox's `domain/` |
| T5 | Docker, the stack, CI | read and change compose and CI files | Add a healthcheck for `/health` |
| T6 | Lint, format, typecheck, hooks | run every gate locally and read its output | `scripts/check.sh fast` passes on a change you made |

### A Architecture

| # | Chapter | After it you can | Exercise (how it is checked) |
|---|---|---|---|
| A1 | Hexagonal, named | name each part of what you built | Label every sandbox file with its layer |
| A2 | DDD tactical patterns | spot aggregates, value objects, policies and events | Classify ten real classes; compare with the answer |
| A3 | Weigh the abstractions | argue for and against each abstraction | A one-page note on [04](04-review-findings.md) items 21 to 26 |

## 5. Feature reconstruction plan

Each feature walks **requirement -> use case -> domain -> design -> implementation -> tests -> integration**, and each
step has a deliverable in the sandbox.

| Step | X1 Create a project | X2 Deactivate an account | X3 Sign in | X4 Your own feature |
|---|---|---|---|---|
| Requirement | read FR rows behind UC-P1 | read FR rows behind UC-A4 | read FR rows behind UC-A1 | **write** one: for example, rename a project with a reason |
| Use case | read [UC-P1](../../usecases/UC-P1-create-a-project.md), list its criteria | read [UC-A4](../../usecases/UC-A4-approve-deactivate-and-reinstate-an-account.md) | read [UC-A1](../../usecases/UC-A1-sign-in.md) | **write** the flow and three criteria |
| Domain | `Project`, `clean_name`, the cap of 50 | `Account`, `decide`, `clean_reason` | `LoginAttempt`, `safeReturnTo`, `Session` | your rule, test first |
| Design | sequence diagram, the ports | lock, then commit, then Keycloak (ADR 0009) | the web hexagon | **draw** the sequence |
| Implementation | service, route, SQL, audit bridge, form | service, guard, Keycloak adapter, table and dialog | use cases, Keycloak adapter, route handlers | all layers |
| Tests | domain, service with fakes, API | the order of calls with a spy | replay, expiry, wrong state | yours |
| Integration | through the BFF, error messages | the partial-failure path shown to the admin (finding 6) | the callback error shown (finding 7) | through the BFF |
| Answer key | [UC-P1 execution log](../../execution-logs/UC-P1-create-a-project/README.md) | the real code and its tests | [UC-A1 study](../../study/UC-A1-sign-in-test-first.md) | a review, not a key |

## 6. Folder layout of the course

```text
docs/learn/engineering-codealong/
  README.md  00-...  01-...  02-...  03-...  04-...  05-...  glossary.md  _chapter-template.md
  orientation/          O chapters
  backend/              B chapters, one folder per group: B1-python/, B2-use-cases/, B3-fastapi/ ...
  frontend/             F chapters: F1-typescript/, F2-react/, F3-nextjs/ ...
  integration/          I chapters
  testing-and-tooling/  T chapters
  architecture/         A chapters
  features/             X chapters
  exercises/            <chapter id>.md: hints, solutions, knowledge check answers
```

File names are `<id>-<short-title>.md`, for example `frontend/F1-typescript/F1.1-running-typescript-and-your-first-test.md`.
