# O3 Your sandbox and tools

> **Track:** Orientation · **Chapter:** O3 · **Level:** Beginner · **Sittings:** 1 × 30 min
>
> **Before this:** nothing · **Stage:** Reconstruct

## A. Metadata

| | |
|---|---|
| Concepts | [sandbox](../glossary.md#sandbox), [git](../glossary.md#git), [Node.js](../glossary.md#nodejs), [uv](../glossary.md#uv) |
| Real code | none: this chapter prepares the place you build in |
| You build | `~/Documents/codekhana/codealong-sandbox/` with a `.gitignore` and a first commit |
| By the end you can | create the sandbox; check that each tool is the right version; say why the sandbox is separate from `apps/` |

## B. The problem

You are going to rebuild parts of this application by hand. If you typed into `apps/`, every experiment would risk the
working application, and every mistake would show up in its tests and its git history. You need a place where breaking
things is the point.

## C. Mental model

Think of `apps/` as the finished building and the sandbox as a workshop next door. You walk over, look at a joint, go
back and make your own. You never carry a saw into the finished building, and nothing in the building depends on your
workshop.

That is why the sandbox lives **outside** this repository, with its own git history: the two cannot get tangled.

## D. Concepts

- **Sandbox root:** the folder every chapter's paths start from. When a chapter says `web/src/domain/project-name.ts`, it
  means `~/Documents/codekhana/codealong-sandbox/web/src/domain/project-name.ts`.
- **`git init`:** makes a folder a git repository, so you can commit, compare and go back.
- **`.gitignore`:** a list of files git should never track. Installed libraries and build output are big and can be
  re-created, so they stay out.
- **Node.js:** runs JavaScript and, since Node 22.18, TypeScript files directly. The web side needs it.
- **uv:** a Python tool that makes a project, installs its libraries into a private folder (`.venv`) and runs commands
  inside it (`uv run ...`). The API side needs it.

## E. Minimal example

```bash
mkdir /tmp/try && cd /tmp/try && git init && echo "hello" > note.txt && git add . && git commit -m "first"
git log --oneline
```

One folder, one commit. The sandbox is the same thing, with a name you keep.

## F. Code-along

### Step 1: check the tools

**Objective.** Make sure each tool exists and is new enough.

**Run.**

```bash
node --version
npm --version
uv --version
python3 --version
git --version
```

**Expect.** Versions at least these (yours may be newer):

```text
v24.0.0      (Node 22.18 or newer runs TypeScript directly; the repository's CI uses Node 24)
10.0.0
uv 0.5.0
Python 3.12.0
git version 2.39.0
```

**If it goes wrong.** `command not found` means the tool is not installed: `brew install node uv` on macOS. A Python
older than 3.12 does not matter much: uv can fetch its own Python later (B3.1 shows how).

### Step 2: make the sandbox root

**Objective.** Create the folder and its git history.

**Run.**

```bash
mkdir -p ~/Documents/codekhana/codealong-sandbox
cd ~/Documents/codekhana/codealong-sandbox
git init
```

**Expect.** `Initialized empty Git repository in .../codealong-sandbox/.git/`

**Why it is shaped this way.** It sits beside `playground-keycloak`, not inside it, so the two git repositories never
overlap.

### Step 3: tell git what to ignore

**File.** `.gitignore` (at the sandbox root)

```text
# .gitignore
node_modules/
.next/
next-env.d.ts
.venv/
__pycache__/
.pytest_cache/
*.tsbuildinfo
```

**What the lines mean.** `node_modules/` and `.venv/` hold installed libraries (web and API); `.next/` is Next.js build
output; `__pycache__/` and `.pytest_cache/` are Python's caches; the rest are generated files. All can be re-created
with one command, and none are yours.

**Run.**

```bash
git add .gitignore
git commit -m "O3: sandbox with a .gitignore"
git log --oneline
```

**Expect.**

```text
<hash> O3: sandbox with a .gitignore
```

### Step 4: two editor windows

Open the sandbox in your editor (`code ~/Documents/codekhana/codealong-sandbox`) and keep the repository open in a
second window. Every chapter has you look at a real file in one window and type in the other.

## G. Under the hood

`git init` creates a hidden `.git/` folder holding every version of every tracked file. `.gitignore` is read on every
`git status` and `git add`: paths that match a line are skipped. That is all a "repository" is.

## H. In our codebase

The real repository ignores the same kinds of files: see `apps/web/.gitignore` and the root `.gitignore`. The sandbox
follows the same ports rule as [05, section 3](../05-curriculum-design.md#3-the-sandbox): web on **3001**, API on
**8001**, so the real stack (3000 and 8000) and the sandbox can run at the same time.

## I. Experiments

| Change | Predict | Run | What happens and why |
|---|---|---|---|
| `mkdir node_modules && touch node_modules/x` | Will `git status` show it? | `git status` | No: `.gitignore` matches it |
| `echo hi > scratch.txt` | Will `git status` show it? | `git status` | Yes, as untracked: nothing ignores it. Delete it after |

## J. Exercise

**Task.** Add a `README.md` at the sandbox root with one line per chapter you finish, and commit it.

**Check.** `git log --oneline` shows two commits; `git status` says `nothing to commit, working tree clean`.

## K. Mistakes and debugging

| You see | Cause | Fix |
|---|---|---|
| `fatal: not a git repository` | You ran a git command outside the sandbox | `cd ~/Documents/codekhana/codealong-sandbox` |
| `git status` lists thousands of files | `.gitignore` is missing or misspelt | Check the file name starts with a dot and is at the root |

## L. Takeaways

- Build in the sandbox; read in `apps/`.
- Every path in a chapter starts at the sandbox root.
- Commit at the end of each chapter, so you can always go back.

## M. Knowledge check

1. Why does the sandbox have its own git history instead of being a folder inside `playground-keycloak`?
2. Why is `node_modules/` ignored?
3. Which ports does the sandbox use, and why not 3000 and 8000?

Answers: 1. So the two cannot get tangled: no sandbox file is ever committed to the real repository, and its mistakes
never touch the real tests. 2. It holds installed libraries that `npm install` re-creates; it is large and not yours.
3. 3001 and 8001, so the real stack and the sandbox can run at the same time.

---

**Verified:** steps 2 and 3 run in a scratch folder on 2026-11-26 (git 2.x, macOS); tool versions not checked against
the minimums on another machine.
