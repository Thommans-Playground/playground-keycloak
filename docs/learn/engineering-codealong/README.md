# Engineering code-along: rebuild the playground by hand

This folder is a course. You learn to read, write, debug and extend this application by rebuilding it, piece by piece, in a
separate sandbox. The real code in `apps/` is the reference you compare against. You never change it as part of the course.

It sits **under** the material the repo already has, and does not repeat it:

| Already here | What it teaches | How this course uses it |
|---|---|---|
| [Term cards](../terms/) | One idea each (PKCE, JWT, BFF, composition root...) tied to real code | Linked the first time a term comes up, never re-explained |
| [Auth study guide](../../AUTH-STUDY-GUIDE.md) | How sign in works, in depth | The theory behind the identity chapters |
| [UC-P1 execution log](../../execution-logs/UC-P1-create-a-project/README.md) | How "create a project" was built, test first, for a fluent reader | The answer key for the first feature reconstruction |
| [docs/study/](../../study/) | Sign in and sign out, test first | Read after the web track |

What is new here is the layer underneath: the **language and framework skills** (Python, TypeScript, React, Next.js,
FastAPI, SQLAlchemy, Tailwind, shadcn), taught slowly enough to type, and the habit of **judging** the code, not only
reproducing it.

## Start here

1. [00-learning-roadmap.md](00-learning-roadmap.md): the stages, the tracks, every chapter in order, and the pilot plan.
2. [01-codebase-inventory.md](01-codebase-inventory.md): what the application is made of, with exact versions, and how the parts connect.
3. [02-concept-inventory.md](02-concept-inventory.md): every concept worth teaching, where it lives in the code, and which chapter teaches it.
4. [03-concept-dependency-map.md](03-concept-dependency-map.md): what you need to know before what.
5. [04-review-findings.md](04-review-findings.md): things in the code worth questioning, found while surveying it. Read them after the chapter that teaches the code, not before.

## Progress index

| Phase | Deliverable | State |
|---|---|---|
| 1 Discovery | [Codebase](01-codebase-inventory.md) and [concept](02-concept-inventory.md) inventories, [dependency map](03-concept-dependency-map.md), [roadmap](00-learning-roadmap.md), [review findings](04-review-findings.md) | Done 2026-11-26 |
| 2 Curriculum design | [Conventions, sandbox contract, table of contents, feature plan](05-curriculum-design.md), [chapter template](_chapter-template.md), [glossary](glossary.md) | Done 2026-11-26, waiting for your review |
| 3 Pilot tutorials | The four chapters below, plus O3 | Drafted and verified 2026-11-26, waiting for you to work through them |
| 4 Review | You work through the pilots; we adjust the format | Next |
| 5 Expansion | The other chapters | Not started |
| 6 Verification | Every chapter run in the sandbox | Running alongside 3 and 5 |

### Chapters

| Chapter | State |
|---|---|
| [O3 Your sandbox and tools](orientation/O3-your-sandbox-and-tools.md) | Verified |
| [F1.1 Running TypeScript and your first test](frontend/F1-typescript/F1.1-running-typescript-and-your-first-test.md) (pilot 1) | Verified |
| [F2.3 State and events: a form](frontend/F2-react/F2.3-state-and-events-a-form.md) (pilot 2) | Verified, except steps that need a browser click |
| [B3.1 An app factory, one route, TestClient](backend/B3-fastapi/B3.1-an-app-factory-one-route-and-testclient.md) (pilot 3) | Verified |
| [I2 One request's life: create a project](integration/I2-one-requests-life.md) (pilot 4) | Verified, except steps that need a browser click |

The four pilots were also checked **together**: B3.1's end state with I2's changes, and F2.3's end state with I2's
forwarder, assembled from the chapter text and run end to end (7 API tests pass; the web builds and type-checks; a
request with no token gets 401 from the API and 201 through the forwarder).

Suggested order for the pilots: O3, F1.1, B3.1, F2.3, I2. The roadmap's full order puts other chapters between them;
for the pilots, each chapter's section A recaps what it needs.

A chapter is **drafted** when written, **verified** when every code block and command in it has been run in the sandbox
(the result is recorded at the end of the chapter), and **reviewed** when you have worked through it and signed it off.
Nothing is called tested unless it was run.

## How the course is checked against the code

- Every claim about the application points to a real file and symbol, as `path :: symbol`, the same convention as the
  term cards (ADR 0018). Line numbers move; symbols rarely do.
- Each concept is marked **Implemented** (in our code), **Foundational** (needed to understand our code, not in it) or
  **Recommended** (a better or different way, not in our code). The course never presents a Recommended idea as ours.
- The inventories were made on 2026-11-26 at commit `2a39592`.
