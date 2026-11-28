# Glossary

Short definitions of the words the course uses, with the chapter that explains each properly. Where the repository has a
[term card](../terms/) (a longer explanation tied to the code), it is linked. Chapters not yet written are named by id.

## Tools and setup

### Sandbox
The folder outside this repository where you rebuild the application. Explained in [O3](orientation/O3-your-sandbox-and-tools.md).

### Git
Keeps every version of your files so you can commit, compare and go back. Explained in [O3](orientation/O3-your-sandbox-and-tools.md).

### Node.js
Runs JavaScript outside a browser, and TypeScript directly by stripping the types first. F1.1, T2.

### npm
Node's package manager: installs libraries into `node_modules/` from `package.json`. F2.3.

### uv
Python's project and package manager here: makes `.venv/`, installs libraries, runs commands with `uv run`. B3.1.

## TypeScript and JavaScript

### Type annotation
`name: string`: what a value must be. TypeScript checks it; Node throws it away before running. F1.1.

### Type inference
TypeScript working out a type you did not write. F1.1.

### Union and literal types
`"user" | "administrator"`: one of a fixed set of values. F1.2.

### Discriminated union
A union whose members share a tag field (`ok`, `kind`) so code can tell them apart. F1.3.

### Narrowing
TypeScript knowing a more precise type inside an `if` that checked it. F1.3.

### Generic
A type with a parameter, `<T>`, filled in by the caller. F1.4.

### Promise, async, await
A value that arrives later; `await` waits for it inside an `async` function. F1.5, F2.3.

### Type stripping
Node removing type annotations so the rest runs as JavaScript; it cannot remove `enum` or parameter properties. F1.1, T2.

## React and Next.js

### Component
A function that returns JSX: a piece of UI. F2.1.

### JSX / TSX
HTML-like syntax inside TypeScript that becomes function calls. F2.1, F2.3.

### Props
The inputs a component receives from its parent. F2.1.

### State, `useState`
Values a component remembers between renders; changing them re-renders it. F2.3.

### Controlled input
An input whose value comes from state and changes only through `onChange`. F2.3.

### Server Component
A component that runs only on the server; the default in the App Router. F2.3 (briefly), F2.4.

### Client Component, `"use client"`
A component that also runs in the browser, so it can use state and events. F2.3, F2.4.

### App Router
Next.js routing where folders under `app/` are URLs and special files (`page.tsx`, `layout.tsx`, `route.ts`) play roles. F2.3, F3.1.

### Route handler
A `route.ts` file that answers HTTP methods with code instead of a page. F2.3, F3.4, I2.

### Catch-all segment
`[...path]` in a folder name: matches any number of URL parts. I2, F3.3.

### Proxy (`proxy.ts`)
Next.js 16's name for middleware: code that runs before a route. F3.5.

## Styling

### Utility class
A class that does one thing (`p-4`, `flex`), the Tailwind way. F4.1.

### Design token
A named value (a colour, a radius) as a CSS variable, shared by everything. F4.2.

### Variant (`cva`)
A named style option of a component, such as `variant="destructive"`. F4.3.

## Python and FastAPI

### Dataclass
A class whose fields are declared and whose `__init__` is written for you; `frozen=True` makes it unchangeable. B1.3.

### Protocol
A Python type that says which methods an object must have, matched by shape, not by inheritance. B1.6.

### Decorator
`@something` above a function: wraps or registers it. B3.1.

### App factory
A function that builds and returns the application, so each test can build its own. B3.1.

### Path operation
A function registered for a method and path, such as `@app.post("/projects")`. B3.1.

### Pydantic model
A class that validates and converts data, used for request and response bodies. B3.1, B3.2.

### Dependency (`Depends`)
A function FastAPI calls for you and whose result it passes to the route. B3.1, B3.4.

### Exception handler
A function that turns a raised exception into an HTTP answer. B3.1, B3.3.

### TestClient
Sends HTTP requests to the app in the same process, without a server. B3.1, T1.

## HTTP and integration

### Status code
The number at the start of an answer: 2xx worked, 4xx your request was refused, 5xx the server failed. I1, I2.

### Header
A named line of an HTTP request or answer, such as `Content-Type` or `Authorization`. I2.

### Bearer token
`Authorization: Bearer <token>`: whoever holds the token may use it, so it must not leak. I2. Card: [access, ID and refresh tokens](../terms/access-id-and-refresh-tokens.md).

### BFF (backend for frontend)
The web app's server side, which keeps tokens and calls the API for the browser. I2. Card: [BFF](../terms/bff.md).

### Contract
The agreed shape of requests and answers between two sides. I1.

## Architecture

### Domain
The pure rules of the application, with no framework, database or network. B1, F1.

### Use case
One thing a person can do (create a project), written as an application service. B2.1.

### Port
An interface the centre of the application owns and the outside implements. B1.6, F1.5. Card: [ports and adapters](../terms/ports-and-adapters.md).

### Adapter
The code that implements a port with a real technology (SQL, Keycloak, Redis). B4.1, F5.1. Card: [ports and adapters](../terms/ports-and-adapters.md).

### Composition root
The one place that chooses the adapters and wires them in. B3.1 (in miniature), B6.1, F5.1. Card: [composition root](../terms/composition-root.md).

### Fake
A working, in-memory stand-in for an adapter, used in tests. B2.1, T3.

### Aggregate
A cluster of objects changed together as one, with one entry point (`Project` with its memberships). A2.

### Bounded context
A part of the application with its own model and words (access, audit, projects). A2, B6.2.
