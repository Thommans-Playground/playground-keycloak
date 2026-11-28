# I2 One request's life: create a project

> **Track:** Integration · **Chapter:** I2 · **Level:** Intermediate · **Sittings:** 2 × 30 min
>
> **Before this:** F1.1, F2.3 and B3.1 (I1 helps but is not required: this chapter explains the HTTP it uses) · **Stage:** Understand -> Reconstruct -> Apply

## A. Metadata

| | |
|---|---|
| Concepts | HTTP request and response, `curl -i`, the browser's Network tab, the [BFF](../../terms/bff.md), a catch-all route handler, `Authorization: Bearer`, a 401 with `WWW-Authenticate`, one log line per hop (see the [glossary](../glossary.md)) |
| Real code | `apps/web/src/app/api/backend/[...path]/route.ts :: forward`, `apps/web/src/application/call-backend.ts :: makeCallBackend`, `apps/web/src/adapters/fetch-backend-api.ts :: FetchBackendApi.request`, `apps/web/src/domain/proxy-methods.ts :: PROXY_METHODS`, `apps/api/app/access/adapters/inbound/http.py :: build_guards` (all read only) |
| You build | `api/app/main.py` (the caller dependency), `api/tests/test_api.py`, `web/src/app/api/backend/[...path]/route.ts`; you delete `web/src/app/api/backend/projects/route.ts` |
| By the end you can | read any request and answer with `curl -i` and the Network tab; make the API refuse a call with no token (401) and prove it with a test; forward a browser request through the BFF to the API, adding the token the browser never sees; follow one click through three logs and say what each hop added or removed |

## B. The problem

At the end of F2.3 your form works, but it talks to a liar. `POST /api/backend/projects` is a stub: it answers 201 with
a made-up project whatever you send, even a blank name. At the end of B3.1 your API works too, but it trusts everyone:
anyone who can reach port 8001 is the administrator `acc-ada`.

The real application solves both at once with one rule from CLAUDE.md: **the browser never sees a token**. The browser
talks only to the web server, with a cookie. The web server (the [BFF](../../terms/bff.md), backend for frontend) looks
up the person's access token and calls the API with it. The API refuses any call without a valid token.

In this chapter you build the sandbox version of that wire. The API starts asking "who are you?" (and refuses with 401
when there is no answer), and the web server stops pretending and forwards the request, adding the answer. One click
then crosses three programs, and you will see it pass each one.

## C. Mental model

Think of a hotel. You (the browser) carry a room key card (the [session cookie](../../terms/session-cookie.md)). The key
card is just a number; it says nothing about you. When you want something from the kitchen (the API), you do not walk
into the kitchen: you ask the front desk (the BFF). The front desk looks up your room, writes the room's authorisation
on the order slip (the access token), and sends the order to the kitchen. The kitchen only accepts slips with an
authorisation on them. You never hold the authorisation, so nobody can pick your pocket for it.

Where the analogy stops being true: in this chapter the front desk does not look anything up. It writes the same fixed
authorisation, `sandbox-token`, on every slip, for whoever asks. That is a deliberate simplification: sessions arrive in
F3.4 and F5.2, a real signed token in B5.1. Section G says what that means for security.

The flow you will have at the end of the chapter:

```mermaid
sequenceDiagram
    participant B as Browser (CreateProjectForm)
    participant W as Web :3001 /api/backend/[...path]
    participant A as API :8001 POST /projects
    B->>W: POST /api/backend/projects {name, members}
    W->>W: path ["projects"] -> http://localhost:8001/projects
    W->>A: POST /projects + Authorization: Bearer sandbox-token
    A->>A: current_caller(): header present and right? else 401
    A->>A: clean_name, Project.create
    A-->>W: 201 {id, name, created_by, members} (or 422, 401)
    W-->>B: same status, same body, Content-Type
    B->>B: router.push(/projects/{id}) or show the message
```

Compare it with the real flow in [01, section 8](../01-codebase-inventory.md#8-the-five-workflows): the shape is the
same; the real one has two more participants in the middle (the session store and the token refresh) and a database at
the end.

## D. Concepts

**An HTTP request** has four parts. A *method* (`GET` reads, `POST` creates, `DELETE` removes), a *path* (`/projects`),
*headers* (name: value pairs that describe the request, such as `Content-Type: application/json` or
`Authorization: Bearer sandbox-token`), and an optional *body* (the bytes after the headers, here JSON). **An HTTP
response** has a *status* (a number and a short phrase: `201 Created`, `401 Unauthorized`, `422 Unprocessable Entity`),
headers and a body. That is the whole wire; everything else is built on it. (Internet standard, RFC 9110.)

**`curl`** sends one request from the terminal. The flags this chapter uses:

| Flag | Means |
|---|---|
| `-i` | include the response's status line and headers in the output, not only the body |
| `-X POST` | the method (without it, `curl` sends `GET`, or `POST` when there is a `-d`) |
| `-H "Name: value"` | add a request header; repeat it for more |
| `-d '...'` | the request body, sent as is. Single quotes keep the shell away from the `"` inside |
| `-s` | silent: no progress bar (used once, inside a command substitution) |

**The Network tab.** In Chrome, View > Developer > Developer Tools (Option-Command-I on a Mac), then the Network tab.
Every request the page makes appears as a row. Click one: *Headers* shows the method, URL, status and both sets of
headers; *Payload* shows the request body; *Response* shows the response body. Tick *Preserve log* so a navigation does
not clear the list. (Browser tooling; Firefox and Safari have the same tab under the same name.)

**Environment variables in Next.js.** `process.env.API_URL` reads a variable from the server's environment. In a route
handler it is read when the code runs, on the server, and never reaches the browser (only names starting `NEXT_PUBLIC_`
are copied into browser code, at build time). `next dev` also loads `web/.env.local` if it exists and prints
`- Environments: .env.local` when it does. (Next.js convention; see the repo's copy of the docs,
`apps/web/node_modules/next/dist/docs/01-app/02-guides/environment-variables.md`.)

**A catch-all route handler.** A folder named `[...path]` matches one or more URL segments. A file
`app/api/backend/[...path]/route.ts` answers `/api/backend/projects` with `path = ["projects"]` and
`/api/backend/projects/abc` with `path = ["projects", "abc"]`. Next decodes each segment for you, so `%2F` arrives as
`/` inside one segment. (Next.js convention.)

**`params` is a Promise.** In Next 16 a route handler receives `(request, ctx)`, and `ctx.params` is a Promise of the
segments. You must `await ctx.params` before using it; reading `.path` straight off the Promise gives `undefined`. (Next
15 and later; the docs table shows `app/blog/[...slug]/route.js` -> `Promise<{ slug: ['1', '2'] }>`.)

**Reading and returning bodies.** `await request.text()` reads the request body as a string, unparsed: a forwarder does
not need to understand JSON to pass it on. `new Response(body, { status, headers })` builds an answer by hand, where
`Response.json(value, { status })` is the shortcut when you have an object. Both are the Web standard `Request` and
`Response` that Next route handlers use. (Web standard.)

**Forwarding with `fetch`.** On the server, `fetch(url, { method, headers, body })` sends a request and gives back a
`Response`; `await res.text()` reads its body, `res.status` its status, `res.headers.get("content-type")` one header.
`fetch` throws (rejects) only when no answer arrives at all, for example when nothing listens on the port. A 401 or 422
is an answer, not an error. `cache: "no-store"` tells Next never to reuse a stored answer. (Web standard, plus Next's
`cache` option.)

**`Authorization: Bearer <token>`.** The standard header for "here is my proof". *Bearer* means "whoever holds this
token may use it", which is exactly why it must not sit where a script in the page could read it. See
[access, ID and refresh tokens](../../terms/access-id-and-refresh-tokens.md). (Internet standard, RFC 6750.)

**FastAPI `Header(default=None)`.** A parameter `authorization: str | None = Header(default=None)` asks FastAPI for the
`Authorization` request header (it turns the underscore-free name into the header name and ignores case), or `None`
when the header is missing. (FastAPI convention.)

**`HTTPException` with a dict detail.** `raise HTTPException(401, {"code": ..., "message": ...}, headers={...})` stops
the request. FastAPI answers with the status, the headers you gave, and the body `{"detail": <your dict>}`. That is
where the `{"detail": {"code", "message"}}` shape of the contract comes from. A 401 should carry
`WWW-Authenticate: Bearer`, which tells the caller which kind of proof is wanted (RFC 9110 requires it on a 401).
(FastAPI convention; the shape is our decision, the same as the real guards.)

**uvicorn's access log.** Each request uvicorn serves prints one line:
`INFO:     127.0.0.1:50873 - "POST /projects HTTP/1.1" 201 Created`: who called (address and port), the request line,
the status. It is on by default.

**One log line per hop, with a request id.** `console.log` in a route handler prints in the terminal that runs
`npm run dev`, not in the browser. If each request gets a short random id (`crypto.randomUUID().slice(0, 8)`), the lines
of one request can be picked out of many. (Our own habit for this chapter; *not in our code*: the real application has
no request id. Recommended practice is to send it on to the next hop in a header such as `X-Request-Id`.)

## E. Minimal example

A route handler that forwards nothing: it shows you what it received. It is a throwaway, outside the slice; if you try
it, delete the folder afterwards.

```ts
// web/src/app/api/echo/[...path]/route.ts (a throwaway: delete it afterwards)
export async function POST(request: Request, ctx: { params: Promise<{ path: string[] }> }) {
  const { path } = await ctx.params;
  const body = await request.text();
  const contentType = request.headers.get("content-type");
  return Response.json({ method: request.method, path, contentType, body }, { status: 201 });
}
```

```bash
curl -i -X POST http://localhost:3001/api/echo/projects/a%2Fb -H "Content-Type: application/json" -d '{"name": "Alpha"}'
```

```text
HTTP/1.1 201 Created
content-type: application/json
...

{"method":"POST","path":["projects","a/b"],"contentType":"application/json","body":"{\"name\": \"Alpha\"}"}
```

Everything this chapter's forwarder needs is in those five lines: the segments (already decoded: `a%2Fb` became
`a/b`), the method, the body as a plain string, and the content type.

## F. Code-along

### Before you start: the start state

This chapter starts where F2.3 and B3.1 end. Check that you have these files (the contract is in
[05, section 3](../05-curriculum-design.md#the-thin-slice-the-pilots-build)):

```text
web/
  package.json                          dev, build, start, test scripts; next 16.4.6, react 19.3.0
  src/domain/project-name.ts            looksLikeAName
  src/app/layout.tsx
  src/app/projects/new/page.tsx         passes fixed member choices to the form
  src/app/projects/[id]/page.tsx        shows the new project's id
  src/components/create-project-form.tsx  "use client"; posts JSON to /api/backend/projects
  src/app/api/backend/projects/route.ts   the STUB: 201 with a made-up project
api/
  pyproject.toml
  app/projects/domain/errors.py, name.py, project.py
  app/projects/application/service.py
  app/main.py                           create_app(); POST /projects; a caller dependency returning "acc-ada"
  tests/test_api.py                     TestClient tests
```

Commit whatever is uncommitted, so you can come back here:

```bash
# from the sandbox root
git status
git add -A && git commit -m "before I2"
```

Each server gets its own terminal tab (Command-T in Terminal), because each keeps running:

```bash
# tab 1, in api/
uv run uvicorn app.main:create_app --factory --port 8001
```

```bash
# tab 2, in web/
npm run dev
```

The web must answer on port 3001 (F2.3 set that in the `dev` script; if yours says plain `next dev`, run
`npm run dev -- -p 3001`). Keep a third tab for `curl`.

### Step 1: Look at the request you already have

**Objective.** See the four parts of the form's request, first in the browser, then with `curl`.

**File.** None: you change nothing.

**Run.** In the browser, open `http://localhost:3001/projects/new`, open the Network tab, type `Alpha`, tick a member,
click Create. Click the `projects` row. Then, in the third tab, send the same request yourself:

```bash
curl -i -X POST http://localhost:3001/api/backend/projects -H "Content-Type: application/json" -d '{"name": "Alpha", "members": ["acc-maya"]}'
```

**Expect.** In the Network tab (not run in a browser for this chapter; look for these values): Request Method `POST`,
Request URL `http://localhost:3001/api/backend/projects`, Status Code `201 Created`, request header
`Content-Type: application/json`, Payload `{"name":"Alpha","members":["acc-maya"]}`. From `curl`:

```text
HTTP/1.1 201 Created
Vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch, Accept-Encoding
content-type: application/json
Date: Thu, 26 Nov 2026 00:03:41 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Transfer-Encoding: chunked

{"id":"35ba484d-66b7-4395-b624-124176b8fdc6","name":"Alpha","created_by":"acc-ada","members":["acc-maya"]}
```

And in tab 2, the web server's own line for it:

```text
 POST /api/backend/projects 201 in 49ms (next.js: 42ms, application-code: 7ms)
```

Your id, date and times differ.

**What the lines mean.** The first line is the status. The lines up to the blank line are response headers (`Vary` and
`Connection` are added by Next and Node; ignore them). After the blank line is the body. Tab 1 (the API) printed
nothing: the request never left the web server.

**Why it is shaped this way.** `curl -i` and the Network tab show the same thing: the wire. When the UI and the API
disagree, the wire is where you look first.

**If it goes wrong.** `curl: (7) Failed to connect`: the web server is not running, or not on 3001 (read tab 2's
`Local:` line). `405 Method Not Allowed`: you left out `-X POST` and `-d`, so `curl` sent a `GET`, which the stub does not
export.

> [!question] Predict
> Send the stub a blank name: `-d '{"name": "   "}'`. What status comes back?

Answer below.

```text
HTTP/1.1 201 Created
...
{"id":"d0647999-6481-4828-bf21-1fc120b46c62","name":"   ","created_by":"acc-ada","members":[]}
```

The stub accepts anything. The form's own check (`looksLikeAName`) would never send a blank name, but `curl` is not the
form. Only the API can enforce the rule, and only once the request really reaches it.

The flow you have now, and the flow you are building:

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as Web :3001
    participant A as API :8001
    Note over B,W: now
    B->>W: POST /api/backend/projects
    W-->>B: 201 made-up project (stub)
    Note over B,A: by the end of this chapter
    B->>W: POST /api/backend/projects
    W->>A: POST /projects + Authorization: Bearer sandbox-token
    A-->>W: 201, 401 or 422
    W-->>B: the same status and body
```

### Step 2: A failing test: no token, no project

**Objective.** Write down, as a test, that the API refuses a call with no `Authorization` header.

**File.** `api/tests/test_api.py` (add at the end).

```python
# api/tests/test_api.py (add at the end)


def test_without_a_token_answers_401():
    client = TestClient(create_app())  # no headers: like a browser calling the API directly
    res = client.post("/projects", json={"name": "Alpha"})
    assert res.status_code == 401
    assert res.json() == {"detail": {"code": "missing_token", "message": "Sign in first."}}
    assert res.headers["www-authenticate"] == "Bearer"
```

**What the lines mean.** A `TestClient` with no extra headers, so the request has no `Authorization`. Three
assertions: the status, the exact body (the contract's shape), and the `WWW-Authenticate` header. `res.headers` ignores
case, so `"www-authenticate"` finds it.

**Why it is shaped this way.** The test first, as everywhere in this course: it proves the API does not yet refuse, so
when it passes you know your change did it.

**Run.**

```bash
# in api/
uv run pytest -q
```

**Expect.**

```text
E       assert 201 == 401
E        +  where 201 = <Response [201 Created]>.status_code
1 failed, 1 warning in 0.10s
```

That is the new test only; the B3.1 tests still pass (your count of passed tests depends on how many B3.1 left you).
The warning is Starlette saying its `TestClient` will move from `httpx` to `httpx2`; it is harmless here.

**If it goes wrong.** `NameError: TestClient` or `create_app`: the imports at the top of the file are B3.1's; keep them.

### Step 3: The caller dependency asks for the token

**Objective.** Make B3.1's caller dependency read the `Authorization` header, answer 401 without the right one, and
return `acc-ada` with it.

**File.** `api/app/main.py`. Two changes: the `fastapi` import line, and the caller dependency.

```python
# api/app/main.py (change the fastapi import: add Header and HTTPException)
from fastapi import Depends, FastAPI, Header, HTTPException, Request
```

```python
# api/app/main.py (replace B3.1's caller dependency)
SANDBOX_TOKEN = "sandbox-token"  # I2: a fixed token; B5.1 replaces it with a verified JWT


def current_caller(authorization: str | None = Header(default=None)) -> str:
    """The person calling. I2: only a request that carries the sandbox token gets one."""
    scheme, _, token = (authorization or "").partition(" ")
    bearer = {"WWW-Authenticate": "Bearer"}
    if scheme.lower() != "bearer" or not token:
        raise HTTPException(401, {"code": "missing_token", "message": "Sign in first."}, headers=bearer)
    if token != SANDBOX_TOKEN:
        raise HTTPException(401, {"code": "invalid_token", "message": "The token is not valid."}, headers=bearer)
    return "acc-ada"
```

This replaces B3.1's `current_caller`, which only returned `"acc-ada"`. The routes that use it
(`Depends(current_caller)`) do not change at all.

**What the lines mean.** `Header(default=None)` hands you the header's value, or `None`. `(authorization or "")` turns
`None` into an empty string so the next call works either way. `.partition(" ")` splits `"Bearer sandbox-token"` at the
first space into `("Bearer", " ", "sandbox-token")`; the `_` throws the middle away. The first `if` catches a missing
header, a header with another scheme (`Basic ...`) and `Bearer` with nothing after it. The second catches a wrong
token, with its own code, as the real guards do.

**Why it is shaped this way.** It mirrors the real `principal` guard in
`apps/api/app/access/adapters/inbound/http.py :: build_guards` almost line for line (section H). The token check is a
string comparison only because this is the sandbox; B5.1 swaps it for real verification of a signed token. Putting it
in the dependency means every route that already says `Depends(current_caller)` is protected without touching the route.

**Run.**

```bash
# in api/
uv run pytest -q
```

> [!question] Predict
> The new test should pass now. What happens to B3.1's tests?

Answer below.

**Expect.**

```text
FAILED tests/test_api.py::test_create_answers_201 - assert 401 == 201
FAILED tests/test_api.py::test_bad_name_answers_422 - assert 401 == 422
2 failed, 1 warning in 0.12s
```

(Your test names are B3.1's; the new test passes and is not listed.) Every old test sends no header, so every old test
now gets 401. The change is right; the tests describe the old contract.

**If it goes wrong.** `NameError: name 'Header' is not defined`: the import line. A test still gets 201: the route does
not use `Depends(current_caller)`, or you edited a copy of the function the route does not use.

### Step 4: The tests send the token

**Objective.** Make the B3.1 tests call as the BFF will, and pin down the wrong-token case.

**File.** `api/tests/test_api.py`.

```python
# api/tests/test_api.py (under the imports)
AUTH = {"Authorization": "Bearer sandbox-token"}  # I2: what the web forwarder adds
```

Then, in every B3.1 test that makes a client, change `TestClient(create_app())` to
`TestClient(create_app(), headers=AUTH)`. Leave the Step 2 test without headers. Add one more test:

```python
# api/tests/test_api.py (add at the end)


def test_with_a_wrong_token_answers_401():
    client = TestClient(create_app(), headers={"Authorization": "Bearer guess"})
    res = client.post("/projects", json={"name": "Alpha"})
    assert res.status_code == 401
    assert res.json()["detail"]["code"] == "invalid_token"
```

**What the lines mean.** `headers=` on the `TestClient` adds those headers to every request that client sends, so you
change one line per client, not one per call.

**Why it is shaped this way.** Two refusals, two tests: a missing header and a wrong token are different mistakes, and
the real API tells them apart (`missing_token`, `invalid_token`).

**Run.**

```bash
# in api/
uv run pytest -v
```

**Expect.**

```text
tests/test_api.py::test_create_answers_201 PASSED                        [ 25%]
tests/test_api.py::test_bad_name_answers_422 PASSED                      [ 50%]
tests/test_api.py::test_without_a_token_answers_401 PASSED               [ 75%]
tests/test_api.py::test_with_a_wrong_token_answers_401 PASSED            [100%]
========================= 4 passed, 1 warning in 0.10s =========================
```

(With your B3.1 test names and count.)

**If it goes wrong.** A B3.1 test still fails with 401: it builds its client somewhere you did not change (a fixture, a
helper); add `headers=AUTH` there.

### Step 5: Curl the API directly

**Objective.** See the 401 and the 201 on the wire, and the access log line for each.

**Run.** The server in tab 1 still runs the old code (it was started without `--reload`). Press Control-C in tab 1 and
start it again with the same command. Then, in the third tab:

```bash
curl -i -X POST http://localhost:8001/projects -H "Content-Type: application/json" -d '{"name": "Alpha", "members": ["acc-maya"]}'
```

```bash
curl -i -X POST http://localhost:8001/projects -H "Authorization: Bearer sandbox-token" -H "Content-Type: application/json" -d '{"name": "Alpha", "members": ["acc-maya"]}'
```

**Expect.**

```text
HTTP/1.1 401 Unauthorized
date: Thu, 26 Nov 2026 00:04:08 GMT
server: uvicorn
www-authenticate: Bearer
content-length: 62
content-type: application/json

{"detail":{"code":"missing_token","message":"Sign in first."}}
```

```text
HTTP/1.1 201 Created
date: Thu, 26 Nov 2026 00:04:08 GMT
server: uvicorn
content-length: 106
content-type: application/json

{"id":"3b2b61fc-46d8-4f6d-bd52-b7b2f6e08c79","name":"Alpha","created_by":"acc-ada","members":["acc-maya"]}
```

And in tab 1:

```text
INFO:     127.0.0.1:50864 - "POST /projects HTTP/1.1" 401 Unauthorized
INFO:     127.0.0.1:50866 - "POST /projects HTTP/1.1" 201 Created
```

**What the lines mean.** The same request twice; the only difference is one header, and it decides the status. Note
`www-authenticate: Bearer` on the 401 only.

**Why it is shaped this way.** This is the chapter's exercise from the table of contents: the 401 the API gives without
the BFF. Anyone who reaches the API with no token gets nothing.

**If it goes wrong.** Still 201 without the header: the server was not restarted. `Address already in use`: the old
server is still running in another tab.

> [!question] Predict
> No token, and a body with a field the API refuses: `-d '{"name": "Alpha", "colour": "red"}'`. 401 or 422?

Answer below.

```text
HTTP/1.1 401 Unauthorized
...
{"detail":{"code":"missing_token","message":"Sign in first."}}
```

FastAPI runs the dependencies (your `current_caller`) before it reports body errors, so a stranger learns nothing about what a
valid body looks like. The real API cares about the same order (AC-93, and [04](../04-review-findings.md) finding 12).

*End of sitting 1.* Commit: `git add -A && git commit -m "I2: API asks for a token"`.

### Step 6: Delete the stub

**Objective.** Remove the stub, and see what the browser gets with nothing there.

**File.** Delete `web/src/app/api/backend/projects/route.ts` (and its folder, now empty).

```bash
# in web/
rm -r src/app/api/backend/projects
```

> [!question] Predict
> Send the Step 1 `curl` again. What status, and what kind of body?

Answer below.

**Run.**

```bash
curl -s -o /dev/null -w "%{http_code} %{content_type}\n" -X POST http://localhost:3001/api/backend/projects -H "Content-Type: application/json" -d '{"name": "Alpha"}'
```

(`-o /dev/null` throws the body away; `-w` prints just the status and content type.)

**Expect.**

```text
404 text/html; charset=utf-8
```

**What the lines mean.** No route matches, so Next answers with its 404 page, in HTML. A `fetch` in the form would get
a 404 whose body is not JSON.

**Why it is shaped this way.** One idea per step: you see the hole before you fill it.

**If it goes wrong.** Still 201: the dev server had not noticed; wait a second and retry, or restart `npm run dev`.

### Step 7: A catch-all forwarder

**Objective.** Forward any `GET` or `POST` under `/api/backend/` to the API, unchanged. No token yet.

**File.** `web/src/app/api/backend/[...path]/route.ts` (new; the folder name has the square brackets and three dots).

```ts
// web/src/app/api/backend/[...path]/route.ts
// The BFF forwarder: the browser calls /api/backend/<path>, this server calls the API at /<path>.
const API_URL = process.env.API_URL ?? "http://localhost:8001";

async function forward(request: Request, ctx: { params: Promise<{ path: string[] }> }) {
  const { path } = await ctx.params;
  const target = `${API_URL}/${path.map(encodeURIComponent).join("/")}`;
  const hasBody = request.method !== "GET";

  const res = await fetch(target, {
    method: request.method,
    headers: hasBody ? { "Content-Type": request.headers.get("content-type") ?? "application/json" } : {},
    body: hasBody ? await request.text() : undefined,
    cache: "no-store",
  });

  return new Response(await res.text(), {
    status: res.status,
    headers: { "Content-Type": res.headers.get("content-type") ?? "application/json" },
  });
}

export { forward as GET, forward as POST };
```

```bash
# in web/ (optional: the code's default is already this)
echo "API_URL=http://localhost:8001" > .env.local
```

**What the lines mean.**

- `process.env.API_URL ?? "http://localhost:8001"`: the API's address from the environment, or the sandbox default.
  `??` uses the right side only when the left is `null` or `undefined`.
- `await ctx.params` then `path`: the segments after `/api/backend/`, for example `["projects"]`.
- `path.map(encodeURIComponent).join("/")`: Next decoded each segment; this encodes each one again, so a `/` or `?`
  inside a segment stays inside it (Experiment 4 shows what happens otherwise).
- `hasBody`: a `GET` may not carry a body (`fetch` throws if you give it one), so only other methods forward it.
- `await request.text()`: the body, as the browser sent it, unparsed.
- The `Content-Type` is passed on so the API knows the body is JSON.
- `new Response(await res.text(), { status, headers })`: the API's body and status, back to the browser, with its
  content type. Every other header of the API's answer is dropped.
- `export { forward as GET, forward as POST }`: one function, exported under two names. Next calls the export whose name
  is the request's method; any other method gets 405 from Next itself.

**Why it is shaped this way.** A forwarder should be dumb: it does not parse JSON, does not know about projects, and
passes the status through unchanged. Then the API stays the one place the rules live, and a new API route needs no new
web code. One function exported twice is the real code's pattern too (section H).

**Run.** Next picks up the new file without a restart. Send the Step 1 request again:

```bash
curl -i -X POST http://localhost:3001/api/backend/projects -H "Content-Type: application/json" -d '{"name": "Alpha", "members": ["acc-maya"]}'
```

> [!question] Predict
> What comes back? Think about which program answers.

Answer below.

**Expect.**

```text
HTTP/1.1 401 Unauthorized
Vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch, Accept-Encoding
content-type: application/json
Date: Thu, 26 Nov 2026 00:04:49 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Transfer-Encoding: chunked

{"detail":{"code":"missing_token","message":"Sign in first."}}
```

Tab 1 (API) prints `"POST /projects HTTP/1.1" 401 Unauthorized`, and tab 2 (web) prints
`POST /api/backend/projects 401 in 54ms`. The forwarder works: the request reached the API, and the API's refusal came
back unchanged. Two details: the headers are Next's (`Vary`, `Transfer-Encoding`), not uvicorn's; and
`www-authenticate` is gone, because the forwarder copies only the content type.

**If it goes wrong.** `500` and `TypeError: Cannot read properties of undefined (reading 'map')` in tab 2: you forgot
`await` before `ctx.params`. `500` and `fetch failed` with `ECONNREFUSED`: the API is not running, or `API_URL` points
at the wrong port. Still `404`: check the folder name is exactly `[...path]`.

### Step 8: Add the token

**Objective.** The forwarder adds `Authorization: Bearer sandbox-token`; the browser never sends it.

**File.** `web/src/app/api/backend/[...path]/route.ts`: one constant, and the `headers` of the `fetch`.

```ts
// web/src/app/api/backend/[...path]/route.ts (under API_URL)
const TOKEN = "sandbox-token"; // I2 only: the real BFF looks the person's token up in their session
```

```ts
// web/src/app/api/backend/[...path]/route.ts (replace the headers line inside fetch)
    headers: {
      Authorization: `Bearer ${TOKEN}`,
      ...(hasBody ? { "Content-Type": request.headers.get("content-type") ?? "application/json" } : {}),
    },
```

**What the lines mean.** The header is now always sent. `...(cond ? {...} : {})` spreads either the content-type entry or
nothing into the object, so a `GET` gets only `Authorization`.

**Why it is shaped this way.** The token is added on the server, after the browser's request has arrived. Nothing the
browser sends or receives contains it. Read the [BFF card](../../terms/bff.md) now if you have not: "Where is the access
token while you are signed in?"

**Run.**

```bash
curl -i -X POST http://localhost:3001/api/backend/projects -H "Content-Type: application/json" -d '{"name": "Alpha", "members": ["acc-maya"]}'
```

**Expect.**

```text
HTTP/1.1 201 Created
Vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch, Accept-Encoding
content-type: application/json
Date: Thu, 26 Nov 2026 00:04:19 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Transfer-Encoding: chunked

{"id":"fb4689b3-a550-4289-b45b-4c0aa9ca77a7","name":"Alpha","created_by":"acc-ada","members":["acc-maya"]}
```

This is the other half of the chapter's exercise: the 201 through the BFF.

**If it goes wrong.** `401` with `invalid_token`: a typo in `TOKEN` (it must equal the API's `SANDBOX_TOKEN`). `401` with
`missing_token`: the `Authorization` line is outside the `headers` object.

### Step 9: One log line per hop

**Objective.** Follow one request through all three logs.

**File.** `web/src/app/api/backend/[...path]/route.ts`: three lines.

```ts
// web/src/app/api/backend/[...path]/route.ts (after the hasBody line)
  const id = crypto.randomUUID().slice(0, 8);
  console.log(`[bff ${id}] ${request.method} ${target}`);
```

```ts
// web/src/app/api/backend/[...path]/route.ts (just before the return)
  console.log(`[bff ${id}] <- ${res.status}`);
```

**What the lines mean.** `crypto.randomUUID()` is built into Node and the browser; eight characters are plenty to tell
requests apart by eye. The first line says what is about to be sent and where; the second, what came back.

**Why it is shaped this way.** A log line on the way out and on the way back brackets the hop: if you see the first and
not the second, the API never answered.

**Run.** The same `curl` as Step 8, then the blank-name one:

```bash
curl -i -X POST http://localhost:3001/api/backend/projects -H "Content-Type: application/json" -d '{"name": "   "}'
```

**Expect.** The blank name, end to end:

```text
HTTP/1.1 422 Unprocessable Entity
Vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch, Accept-Encoding
content-type: application/json
Date: Thu, 26 Nov 2026 00:04:19 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Transfer-Encoding: chunked

{"detail":{"code":"invalid_project_name","message":"A project name has 1 to 100 characters."}}
```

Tab 2 (web), both requests:

```text
[bff 69a333d0] POST http://localhost:8001/projects
[bff 69a333d0] <- 201
 POST /api/backend/projects 201 in 174ms (next.js: 163ms, application-code: 11ms)
[bff 84eb23a0] POST http://localhost:8001/projects
[bff 84eb23a0] <- 422
 POST /api/backend/projects 422 in 4ms (next.js: 1.1ms, application-code: 3ms)
```

Tab 1 (API):

```text
INFO:     127.0.0.1:50873 - "POST /projects HTTP/1.1" 201 Created
INFO:     127.0.0.1:50873 - "POST /projects HTTP/1.1" 422 Unprocessable Content
```

**What the lines mean.** Read one request across: the browser's request is the last line of the group in tab 2 (Next
prints it when the answer is sent), your two `[bff ...]` lines come before it, and the API's line sits between them in
time. The same status at every hop. (uvicorn and Node print different phrases for 422; the number is what counts.)

**If it goes wrong.** No `[bff` lines: you are looking at tab 1, or the file did not save. They appear in the terminal,
never in the browser's console, because the route handler runs on the server.

> [!example] Explain
> In two sentences: which hop refused the blank name, and how did the browser learn the reason?

### Step 10: The form, end to end

**Objective.** Use the real form, and see a refusal from the API reach the screen.

**File.** None for the happy path.

**Run.** In the browser (not run in a browser for this chapter), with the Network tab open, create `Alpha` with one
member.

**Expect.** The page moves to `/projects/<id>` showing the new id. In the Network tab, the `projects` row is `201` and
its Response is the API's JSON. In the Headers panel, look for `Authorization`: it is not there, in the request or the
response. Tab 2 and tab 1 each show the request as in Step 9.

A blank name never reaches the API from the form: F2.3's `looksLikeAName` keeps the button disabled. That is right
(the form's check is for the person, the API's is the rule), but it means you need a name the form allows and the API
refuses to see the API's message on screen. Make one for a minute: in `api/app/projects/domain/name.py`, change the
lower bound `1` to `5`, restart tab 1, and create `Abc`. The form now gets the 422 from Step 9 (with the same message,
which still says 1 to 100) and shows the refusal F2.3 wired for a not-ok answer. **Put the `1` back and restart.**

**What the lines mean.** The form changed nothing and works against the real API: it was always written against the
contract, and the stub only pretended to be the API.

**If it goes wrong.** The page goes to `/projects/undefined`: the forwarder is returning a fixed status (see Experiment
3). No message on a refusal: open the 422 row's Response; if the body is right, the problem is in the form (I3 is about
exactly this).

### Step 11: When the API is down

**Objective.** Decide what the browser gets when the API does not answer at all.

> [!question] Predict
> Stop the API (Control-C in tab 1) and send the Step 8 `curl`. What status?

Answer below.

**Run.**

```bash
curl -i -X POST http://localhost:3001/api/backend/projects -H "Content-Type: application/json" -d '{"name": "Alpha"}'
```

**Expect.**

```text
HTTP/1.1 500 Internal Server Error
vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch
Date: Thu, 26 Nov 2026 00:04:29 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Transfer-Encoding: chunked

```

and in tab 2 (trimmed):

```text
[bff 39d0ca02] POST http://localhost:8001/projects
⨯ [TypeError: fetch failed] {
  [cause]: AggregateError:
    code: 'ECONNREFUSED',
 ...
 POST /api/backend/projects 500 in 19ms (next.js: 9ms, application-code: 10ms)
```

`fetch` rejected, nothing caught it, and Next answered a bare 500 with an empty body. The `<- ` line never printed.
Now catch it.

**File.** `web/src/app/api/backend/[...path]/route.ts`: wrap the `fetch`.

```ts
// web/src/app/api/backend/[...path]/route.ts (replace "const res = await fetch(...);")
  let res: Response;
  try {
    res = await fetch(target, {
      method: request.method,
      headers: {
        Authorization: `Bearer ${TOKEN}`,
        ...(hasBody ? { "Content-Type": request.headers.get("content-type") ?? "application/json" } : {}),
      },
      body: hasBody ? await request.text() : undefined,
      cache: "no-store",
    });
  } catch {
    console.log(`[bff ${id}] API unreachable`);
    return Response.json({ code: "api_unreachable", message: "The API is not reachable." }, { status: 502 });
  }
```

**What the lines mean.** `let res: Response;` declares the variable outside the `try` so the code after it can use it.
`catch` with no variable catches anything `fetch` throws. `502 Bad Gateway` is the status for "I am a go-between and the
server behind me failed".

**Why it is shaped this way.** It copies the real forwarder, body shape included: `{"code": "api_unreachable", ...}`,
with the code at the top, not under `detail`. That is a second error shape on one wire, which is
[04](../04-review-findings.md) finding 4; I3 deals with it. Leave it as the real code has it.

**Run.** The same `curl`, API still stopped.

**Expect.**

```text
HTTP/1.1 502 Bad Gateway
Vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch, Accept-Encoding
content-type: application/json
Date: Thu, 26 Nov 2026 00:04:26 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Transfer-Encoding: chunked

{"code":"api_unreachable","message":"The API is not reachable."}
```

```text
[bff 569421c4] POST http://localhost:8001/projects
[bff 569421c4] API unreachable
 POST /api/backend/projects 502 in 7ms (next.js: 2ms, application-code: 5ms)
```

**What the form does.** (Not run in a browser.) In both cases the form's own `fetch` to `/api/backend/projects`
*succeeds*: the web server answered, with 500 or 502. So the form takes its not-ok branch, finds no code it knows, and
shows its fallback message; `busy` is reset. [04](../04-review-findings.md) finding 8 is a different failure: the
*browser's* `fetch` rejecting because the web server itself is gone. Try that: stop tab 2 with the page still open and
click Create. The button stays busy and the Console shows `TypeError: Failed to fetch`, because nothing in the form
catches the rejection. F2.3's form, like the real one, has no `try`/`catch` around its `fetch`.

**If it goes wrong.** Still 500: the `catch` does not wrap the `fetch`, or the file did not save.

Start the API again in tab 1 before you go on.

*End of sitting 2.* Commit: `git add -A && git commit -m "I2 done"`.

### Checkpoint: the files so far

```ts
// web/src/app/api/backend/[...path]/route.ts
// The BFF forwarder: the browser calls /api/backend/<path>, this server calls the API at /<path>.
const API_URL = process.env.API_URL ?? "http://localhost:8001";
const TOKEN = "sandbox-token"; // I2 only: the real BFF looks the person's token up in their session

async function forward(request: Request, ctx: { params: Promise<{ path: string[] }> }) {
  const { path } = await ctx.params;
  const target = `${API_URL}/${path.map(encodeURIComponent).join("/")}`;
  const hasBody = request.method !== "GET";
  const id = crypto.randomUUID().slice(0, 8);
  console.log(`[bff ${id}] ${request.method} ${target}`);

  let res: Response;
  try {
    res = await fetch(target, {
      method: request.method,
      headers: {
        Authorization: `Bearer ${TOKEN}`,
        ...(hasBody ? { "Content-Type": request.headers.get("content-type") ?? "application/json" } : {}),
      },
      body: hasBody ? await request.text() : undefined,
      cache: "no-store",
    });
  } catch {
    console.log(`[bff ${id}] API unreachable`);
    return Response.json({ code: "api_unreachable", message: "The API is not reachable." }, { status: 502 });
  }

  console.log(`[bff ${id}] <- ${res.status}`);
  return new Response(await res.text(), {
    status: res.status,
    headers: { "Content-Type": res.headers.get("content-type") ?? "application/json" },
  });
}

export { forward as GET, forward as POST };
```

The parts of `api/app/main.py` this chapter changed (the rest is B3.1's):

```python
# api/app/main.py (the parts I2 changed)
from fastapi import Depends, FastAPI, Header, HTTPException, Request

SANDBOX_TOKEN = "sandbox-token"  # I2: a fixed token; B5.1 replaces it with a verified JWT


def current_caller(authorization: str | None = Header(default=None)) -> str:
    """The person calling. I2: only a request that carries the sandbox token gets one."""
    scheme, _, token = (authorization or "").partition(" ")
    bearer = {"WWW-Authenticate": "Bearer"}
    if scheme.lower() != "bearer" or not token:
        raise HTTPException(401, {"code": "missing_token", "message": "Sign in first."}, headers=bearer)
    if token != SANDBOX_TOKEN:
        raise HTTPException(401, {"code": "invalid_token", "message": "The token is not valid."}, headers=bearer)
    return "acc-ada"
```

The parts of `api/tests/test_api.py` this chapter added: the `AUTH` constant, `headers=AUTH` on B3.1's clients, and the
two tests `test_without_a_token_answers_401` and `test_with_a_wrong_token_answers_401` (Steps 2 and 4).

## G. Under the hood

**What each hop adds and removes.**

| Hop | Arrives with | Leaves with | Added | Removed |
|---|---|---|---|---|
| Browser -> web | `POST /api/backend/projects`, `Content-Type`, body, the browser's own headers (cookies, `User-Agent`, `Accept`...) | | | |
| Web -> API | | `POST /projects`, `Authorization`, `Content-Type`, the same body | the `Authorization` header; the API's address | the `/api/backend` prefix; every browser header except the content type, **cookies included** |
| API -> web | `201`/`401`/`422`, uvicorn's headers (`server`, `content-length`, `www-authenticate`...), body | | | |
| Web -> browser | | the same status, the same body, `Content-Type`, Next's own headers | Next's `Vary`, `Transfer-Encoding` | every API header except the content type (`www-authenticate` too) |

The status passes through untouched at every hop. That is the forwarder's whole contract: the browser should get the
answer it would have got from the API, minus the API's private details.

**Why the browser never sees the token.** The token exists only in two places: a constant on the web server and the
header of a request that goes from the web server to the API. Neither is in the browser's memory, the page's
JavaScript, or a cookie. In the real application the same is true with a real token, which is the point of the
[BFF](../../terms/bff.md): a script injected into the page has no token to steal. It can still ask the BFF to act (the
card calls this "riding"), which is why the real BFF only acts for a request that brings a valid
[session cookie](../../terms/session-cookie.md).

**What that means in the sandbox.** The sandbox BFF checks no cookie. Anyone who can reach port 3001 is `acc-ada`,
exactly as anyone who could reach 8001 was in B3.1: you have moved the open door from the API to the web, not closed
it. That is acceptable only because the sandbox runs on your laptop; it is the gap F3.4 (sessions) and B5.1 (real
tokens) close.

**What the real BFF adds on top**, in the order a request meets it (section H quotes the code):

1. **The session.** `currentSessionId()` reads the `playground_session` cookie; with no session, the BFF answers 401
   `no_session` and calls nothing.
2. **The real token, refreshed when needed.** `accessTokenFor` looks the session up in the store and, if the access
   token is about to expire, refreshes it with Keycloak, once for all requests that arrive together
   (`apps/web/src/application/access-token.ts :: makeAccessToken`). F5.3 rebuilds this.
3. **A list of methods.** `PROXY_METHODS` is `GET`, `POST`, `DELETE`; `PUT` and `PATCH` get 405 on purpose (ADR 0016),
   and a test keeps the list and the exports together.
4. **Query strings.** It forwards `request.nextUrl.search`; yours drops `?status=pending` (the exercise file has this
   as a "going further" task).
5. **A 502 mapping in the use case**, not in the route: the adapter throws, `callBackend` catches and returns
   `{ kind: "unreachable" }`, and the route turns that into the 502.

**Two details from Step 5 and Step 9.** Two smaller things happened along the way. FastAPI resolved `current_caller` before reporting the bad
body, so a refusal of *who* beats a refusal of *what*. And uvicorn printed `422 Unprocessable Content` where Node
printed `422 Unprocessable Entity`: the phrase was renamed in RFC 9110; programs read the number, never the phrase.

**Path segments.** Next decodes `a%2Fb` to the one segment `a/b` (section E). If the forwarder joined segments without
encoding them again, a segment `a?x=1` would become the path `/projects/a` and the query `x=1` at the API. With
`encodeURIComponent`, the API receives `/projects/a%3Fx%3D1` and the segment stays one segment.

## H. In our codebase

The real forwarder, read only:

```ts
// apps/web/src/app/api/backend/[...path]/route.ts (read only)
import { NextResponse, type NextRequest } from "next/server";
import { app } from "@/composition";
import { currentSessionId } from "@/lib/auth/session";
import { methodHasBody } from "@/domain/proxy-methods";

// The browser talks to this route with its cookie. The access token is added in the use case and goes no further.
async function forward(request: NextRequest, ctx: { params: Promise<{ path: string[] }> }) {
  const { path } = await ctx.params;
  const hasBody = methodHasBody(request.method);
  const sessionId = await currentSessionId();
  const result = await app().callBackend(sessionId, {
    method: request.method,
    path: path.map(encodeURIComponent).join("/"),
    search: request.nextUrl.search,
    body: hasBody ? await request.text() : undefined,
    contentType: hasBody ? (request.headers.get("content-type") ?? "application/json") : undefined,
  });

  if (result.kind === "no_session") {
    return NextResponse.json({ code: "no_session", message: "Sign in first." }, { status: 401 });
  }
  if (result.kind === "unreachable") {
    return NextResponse.json({ code: "api_unreachable", message: "The API is not reachable." }, { status: 502 });
  }
  return new NextResponse(result.body, { status: result.status, headers: { "Content-Type": result.contentType } });
}

// The methods are listed in domain/proxy-methods.ts (a test keeps the two together). PUT and PATCH stay 405.
export { forward as GET, forward as POST, forward as DELETE };
```

The use case it calls, and the adapter that does the `fetch`, read only:

```ts
// apps/web/src/application/call-backend.ts (read only)
export function makeCallBackend(deps: {
  accessTokenFor: (sessionId: string | undefined) => Promise<string | null>;
  backend: BackendApi;
}) {
  return async function callBackend(sessionId: string | undefined, req: BackendRequest): Promise<BackendResult> {
    const token = await deps.accessTokenFor(sessionId);
    if (!token) return { kind: "no_session" };
    try {
      return { kind: "response", ...(await deps.backend.request(req, token)) };
    } catch {
      return { kind: "unreachable" };
    }
  };
}
```

```ts
// apps/web/src/adapters/fetch-backend-api.ts (read only)
  async request(req: BackendRequest, accessToken: string) {
    const hasBody = req.body !== undefined;
    const res = await fetch(`${this.apiUrl}/${req.path}${req.search ?? ""}`, {
      method: req.method,
      headers: {
        Authorization: `Bearer ${accessToken}`,
        ...(hasBody ? { "Content-Type": req.contentType ?? "application/json" } : {}),
      },
      body: req.body,
      cache: "no-store",
    });
    return {
      status: res.status,
      body: await res.text(),
      contentType: res.headers.get("content-type") ?? "application/json",
    };
  }
```

And the API side, the guard your `current_caller` mirrors, read only:

```python
# apps/api/app/access/adapters/inbound/http.py :: build_guards (read only, an excerpt)
    def principal(authorization: str | None = Header(default=None)) -> Principal:
        scheme, _, token = (authorization or "").partition(" ")
        bearer = {"headers": {"WWW-Authenticate": "Bearer"}}
        if scheme.lower() != "bearer" or not token:
            raise refuse(401, "missing_token", "Sign in first.", **bearer)
        try:
            return verifier.verify(token)
        except InvalidToken:
            raise refuse(401, "invalid_token", "The token is not valid.", **bearer) from None
```

| What you built | What the real code does | Why it differs |
|---|---|---|
| One file does everything: build the URL, add the token, `fetch`, map errors | Three layers: the route (`forward`), the use case (`callBackend`), the adapter (`FetchBackendApi`), wired in `composition.ts` | The real use case is tested with a fake backend and a fake token source, without HTTP ([ports and adapters](../../terms/ports-and-adapters.md)); F5.1 rebuilds that split |
| `TOKEN = "sandbox-token"` for everyone | `accessTokenFor(sessionId)`: the token from the person's session, refreshed when close to expiry | No sessions or Keycloak in the sandbox yet (F3.4, F5.3) |
| No session check | 401 `no_session` without a session, and no call to the API | Same reason; this is the gap section G names |
| `hasBody = method !== "GET"` | `methodHasBody`: not `GET`, `HEAD` or `DELETE`, in `domain/proxy-methods.ts` | A pure rule with its own test; the exercise makes you meet `DELETE` |
| Exports `GET`, `POST` | Exports `GET`, `POST`, `DELETE`; `PROXY_METHODS` lists them and a test checks the two agree | No `DELETE` route yet; the exercise adds it |
| Drops the query string | Forwards `request.nextUrl.search` | No sandbox route takes a query yet |
| `process.env.API_URL ?? "http://localhost:8001"` | `env.apiUrl` in `lib/auth/config.ts` throws `Missing environment variable API_URL` | The real app should fail loudly when misconfigured, not guess an address; the sandbox default saves you a setup step |
| `try`/`catch` in the route | The use case catches and returns `{ kind: "unreachable" }`; the route maps it | Errors as values the use case can test |
| `console.log` with a request id | No request log in the BFF | A teaching aid; *not in our code* |
| `current_caller`: a string comparison, returns `"acc-ada"` | `principal` verifies a signed JWT, then the chain loads the account and refuses pending, deactivated and non-administrators | B5.1 (verification), B3.4 (the guard chain) |
| `HTTPException(...)` raised directly | `refuse(...)` writes one line to the security log, then returns the exception | Every refusal is logged (the [security log](../../terms/security-log.md)); B3.4 |

Three things the real wire has that this chapter only points at:

- **The error bodies have three shapes** (`{code, message}` from Access and from the BFF's own 401 and 502,
  `{detail: {code, message}}` from guards and Projects, FastAPI's `{detail: [...]}` list), and the web reads them in
  different orders. You met two of them in Step 11. [04](../04-review-findings.md) finding 4; chapter I3.
- **The TypeScript types are copied from the Pydantic schemas by hand and have drifted.** Your forwarder never looks
  inside the body, so it cannot drift; the code that reads the body can. [04](../04-review-findings.md) finding 5;
  chapter I1.
- **A 204 would break the real forwarder too.** `new Response("", { status: 204 })` throws in Node: a 204 must have a
  `null` body. The real route passes `result.body` (`""` for an empty answer) straight in. No real endpoint answers 204
  today ([01, section 7](../01-codebase-inventory.md#7-http-surface)), so this is latent, not live; you will meet it in the
  exercise. (Observed in the sandbox; not run against `apps/`.)

## I. Experiments

Make each change, run the `curl`, then undo it.

| Change | Predict | Run | What happens and why |
|---|---|---|---|
| 1. `const { path } = ctx.params as any;` (no `await`) | | Step 8's `curl` | `500`; tab 2: `TypeError: Cannot read properties of undefined (reading 'map')`. `ctx.params` is a Promise, and a Promise has no `path`. Without `as any`, `tsc` would have refused the line; the dev server does not type-check, so it runs and fails |
| 2. Delete the `"Content-Type"` entry from the `fetch` headers | | Step 8's `curl` | `422` with `{"detail":[{"type":"model_attributes_type","loc":["body"],"msg":"Input should be a valid dictionary or object to extract fields from","input":"{\"name\": \"Alpha\"}"}]}`. With a string body and no type, `fetch` sends `text/plain;charset=UTF-8`, so FastAPI does not parse JSON and sees a string where it wanted an object. Note the third error shape (a list under `detail`) |
| 3. `status: 200` instead of `status: res.status` | | Step 9's blank-name `curl` | `HTTP/1.1 200 OK` with the `invalid_project_name` body. The form would take its success branch, find no `id`, and go to `/projects/undefined` (not run in a browser). Status is part of the message |
| 4. `path.join("/")` without `encodeURIComponent`, with the exercise's `DELETE` in place | | `curl -X DELETE "http://localhost:3001/api/backend/projects/a%3Fx=1"` | tab 2: `[bff ...] DELETE http://localhost:8001/projects/a?x=1`; tab 1: `"DELETE /projects/a?x=1 HTTP/1.1" 404`. The one segment `a?x=1` became the path `/projects/a` and a query. With encoding: `/projects/a%3Fx%3D1` |
| 5. Send the token from the browser side: `curl ... -H "Authorization: Bearer stolen"` to `/api/backend/projects` | | Step 8's `curl` plus that header | `201`. The forwarder ignores the browser's `Authorization` and sets its own. Now imagine the opposite design, where the page holds the token and sends it: any script in the page (an injected one, a compromised library) could read it and use it from anywhere, until it expires. That is the attack the BFF exists to remove |

> [!example] Explain
> Experiment 5 got a 201 with a "stolen" token. Is that a hole in the BFF? Say what the real BFF checks that the sandbox
> does not, and why that check, not the `Authorization` header, is what stands between a stranger and the API.

## J. Exercise

**Task.** Add a second round trip: delete a project. On the API, `DELETE /projects/{project_id}` answers `204 No
Content` with no body when the project existed, and `404` with
`{"detail": {"code": "project_not_found", "message": "This project is not available."}}` when it did not. It uses the
same `current_caller` dependency. On the web, the forwarder forwards `DELETE`.

**Acceptance criteria.**

1. A `TestClient` test creates a project, deletes it (204), deletes it again (404 with `project_not_found`).
2. A `TestClient` test shows `DELETE` without a token answers 401.
3. The forwarder exports `DELETE`, and sends no body and no `Content-Type` for it.
4. Through the BFF, the first delete answers `204` and the second `404`, and tab 2 shows no error.
5. `PUT` to `/api/backend/projects` still answers 405.

**Check.**

```bash
# in api/
uv run pytest -q
# expect: all passed (two more than before)
```

```bash
# from any folder, both servers running
ID=$(curl -s -X POST http://localhost:3001/api/backend/projects -H "Content-Type: application/json" -d '{"name": "Doomed"}' | python3 -c 'import sys, json; print(json.load(sys.stdin)["id"])')
curl -i -X DELETE http://localhost:3001/api/backend/projects/$ID
curl -i -X DELETE http://localhost:3001/api/backend/projects/$ID
curl -i -X DELETE http://localhost:8001/projects/$ID
curl -i -X PUT http://localhost:3001/api/backend/projects
# expect: 204 No Content, then 404 with project_not_found, then 401 missing_token (straight to the API), then 405
```

(`$(...)` runs the command inside and puts its output there; the Python one-liner pulls the `id` out of the JSON.)

Hints and a solution: [exercises/I2.md](../exercises/I2.md).

## K. Mistakes and debugging

| You see | Cause | Fix |
|---|---|---|
| `404` with an HTML body from `/api/backend/...` | the folder is not exactly `app/api/backend/[...path]/`, or the file is not `route.ts` | rename; three dots inside square brackets |
| `405 Method Not Allowed` with an empty body | Next: the method is not exported from `route.ts` | add it to the `export { ... }` line |
| `tsc` says `Cannot find module '.../api/backend/projects/route.js'` after you deleted the stub | Next's generated types in `.next/` still list the old route | start `npm run dev` once (it regenerates them), or delete `.next/` |
| `405` with `{"detail":"Method Not Allowed"}` | the API: the forwarder worked but the API has no such route (for example `GET /projects` before you add one) | add the route on the API, or call the right method |
| `500`, `Cannot read properties of undefined (reading 'map')` | `ctx.params` not awaited | `const { path } = await ctx.params;` |
| `500` or `502`, tab 2 shows `ECONNREFUSED` | the API is not running, or `API_URL` points at the wrong port | start tab 1; check `.env.local` and restart `npm run dev` after changing it |
| `TypeError: Request with GET/HEAD method cannot have body` | a body passed to `fetch` for `GET` | only pass `body` when `hasBody` |
| `401 missing_token` through the BFF | the `Authorization` header is not set, or set outside `headers` | Step 8 |
| `401 invalid_token` | the web's `TOKEN` and the API's `SANDBOX_TOKEN` differ | make them equal |
| `422` with a `model_attributes_type` list | the `Content-Type` was not forwarded | Experiment 2 |
| `TypeError: Response constructor: Invalid response status code 204` | a 204 answer built with a non-null body | the exercise's hint 3 |
| The API still behaves as before your change | uvicorn without `--reload` keeps the old code | Control-C and start it again |
| Old tests fail with `401` after Step 3 | they send no header | `headers=AUTH` (Step 4) |

## L. Takeaways

- An HTTP exchange is a method, a path, headers and a body one way, and a status, headers and a body the other.
  `curl -i` and the Network tab show you exactly that; look there first.
- The API decides who you are from the `Authorization` header, and refuses with 401, a code, and `WWW-Authenticate`
  when it is missing. A test pins that down before the code exists.
- A BFF forwarder is deliberately dumb: method, path, body and content type in; status, body and content type out. It
  adds the token and passes the status through.
- The browser holds a cookie, never the token. In the sandbox the BFF checks no cookie, so the door has moved, not
  closed; sessions and real tokens close it later.
- `fetch` rejects only when no answer arrives. Catch that at the BFF (502), and remember the browser's own `fetch` can
  reject too (finding 8).

## M. Knowledge check

1. Name the four parts of an HTTP request, and give the value of each for the form's create request.
2. In Step 7, before the token was added, the browser got a 401. Which program decided that, and how can you tell from
   the logs?
3. Why does the forwarder use `request.text()` and not `request.json()`?
4. Which headers does the browser receive from the API's answer, and why is `www-authenticate` not one of them?
5. What does `await ctx.params` give you for `DELETE /api/backend/projects/abc`?
6. The API is down. What does the BFF answer, what does the form show, and how is that different from finding 8?
7. A teammate proposes putting the access token in `localStorage` so the page can call the API directly and skip the
   BFF hop. Give one reason against it.

Answers: [exercises/I2.md](../exercises/I2.md#knowledge-check).

---

**Verified:** 2026-11-26, on macOS (Darwin 25.6), in a replica of the sandbox built from the contract in
[05, section 3](../05-curriculum-design.md#the-thin-slice-the-pilots-build) (the F2.3 and B3.1 chapters were being
written at the same time, so the start-state files were written from the contract, not from those chapters). Versions:
Next.js 16.4.6, React 19.3.0, Node 26.9.0; Python 3.13.15, FastAPI 0.163.1, Starlette 1.10.0, Pydantic 2.14.3, uvicorn
0.54.0, httpx 0.28.1. Run: every `pytest` in Steps 2 to 4 (red, then the two failures, then 4 passed); the API under
uvicorn and the web under `next dev`; every `curl` in sections E, F and I and in the exercise's check, including the
`.env.local` load, the 404 after deleting the stub, the 401 through the tokenless forwarder, the 500 and then the 502
with the API stopped, all five experiments, and the exercise's reference solution (204, 404, 401, and the 204 crash
before the fix); `tsc --noEmit` on the finished web folder after `next typegen` (no errors). The servers ran on ports
3101 and 8101 because 3001 was in use on the verifying machine; the outputs above show 3001 and 8001, otherwise as
printed. `node_modules` was a symlink to the repo's, which Turbopack refuses, so `next dev --webpack` was used; with your
own `npm install` the default Turbopack is fine. Ids, dates, client ports and timings vary. **Not run:** anything in a
browser (Steps 1, 10 and the form side of Step 11 are described from the code, not observed), the temporary
`name.py` change in Step 10, the "going further" task in the exercise file, and `uv run` itself (the repo's `.venv`
Python was called directly with `-m uvicorn` and `-m pytest`).
