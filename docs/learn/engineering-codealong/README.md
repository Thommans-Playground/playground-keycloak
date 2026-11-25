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
| 1 Discovery | Codebase inventory, concept inventory, architecture overview, dependency map, roadmap, feature shortlist | **Drafted 2026-11-26, waiting for your review** |
| 2 Curriculum design | Chapter-by-chapter table of contents with prerequisites and exercises | Outline only, in the roadmap |
| 3 Pilot tutorials | Four chapters, one per track | Not started |
| 4 Review | Check the pilots against the objectives | Not started |
| 5 Expansion | The other chapters | Not started |
| 6 Verification | Every command and code block run in the sandbox | Not started |

A chapter is **drafted** when written, **verified** when every code block and command in it has been run in the sandbox
(the result is recorded at the end of the chapter), and **reviewed** when you have worked through it and signed it off.
Nothing is called tested unless it was run.

## How the course is checked against the code

- Every claim about the application points to a real file and symbol, as `path :: symbol`, the same convention as the
  term cards (ADR 0018). Line numbers move; symbols rarely do.
- Each concept is marked **Implemented** (in our code), **Foundational** (needed to understand our code, not in it) or
  **Recommended** (a better or different way, not in our code). The course never presents a Recommended idea as ours.
- The inventories were made on 2026-11-26 at commit `2a39592`.
