# 03 Concept dependency map

What you need to know before what. An arrow `A --> B` means "learn A before B". The chapter ids are the ones in the
[roadmap](00-learning-roadmap.md#5-chapter-outline). Three maps, one per side and one where they meet, so that no single
picture is too big to read.

## The backend

The Python language comes first, through the domain, because the domain needs nothing else. Each framework then adds
one layer around it, in the same order a request meets them from the inside out.

```mermaid
flowchart TB
    PY1["B1.1 functions, strings, first test"] --> PY2["B1.2 exceptions with a code"]
    PY1 --> PY3["B1.3 frozen dataclasses"]
    PY3 --> PY4["B1.4 methods, properties, class methods"]
    PY2 --> PY4
    PY4 --> PY5["B1.5 enums, state machine"]
    PY4 --> PY6["B1.6 type hints, Protocols"]
    PY6 --> UC1["B2.1 use case with fakes"]
    UC1 --> UC2["B2.2 order: authorise, check, act, record"]
    UC1 --> FA1["B3.1 app factory, route, TestClient"]
    FA1 --> FA2["B3.2 Pydantic in and out"]
    PY2 --> FA3["B3.3 exception to status"]
    FA2 --> FA3
    FA3 --> FA4["B3.4 Depends, yield, closures, guards"]
    FA4 --> FA5["B3.5 ASGI middleware"]
    PY3 --> DB1["B4.1 rows and mappers"]
    FA4 --> DB2["B4.2 session per request"]
    DB1 --> DB2
    DB2 --> DB3["B4.3 Alembic"]
    DB2 --> DB4["B4.4 races and locks"]
    FA4 --> ID1["B5.1 verify a JWT"]
    ID1 --> ID2["B5.2 Keycloak admin with httpx"]
    DB2 --> CO1["B6.1 create_app"]
    ID2 --> CO1
    CO1 --> CO2["B6.2 bridges between contexts"]
```

The two long routes are worth noticing. You can reach a working endpoint (B3.1) after only six short chapters, but the
dependency chain behind `Depends` (B3.4) needs closures and generators, which is why it comes later than a typical
FastAPI tutorial would put it.

## The frontend

TypeScript first, through the web's pure helpers; React next, without Next.js; then what Next.js adds on top. Styling
can be learnt any time after JSX, and the BFF hexagon needs everything before it.

```mermaid
flowchart TB
    TS1["F1.1 run TS, first test"] --> TS2["F1.2 object types, literal unions, Record"]
    TS2 --> TS3["F1.3 discriminated unions, narrowing"]
    TS3 --> TS4["F1.4 generics, utility types"]
    TS2 --> TS5["F1.5 promises, classes, interfaces"]
    TS2 --> R1["F2.1 JSX and components"]
    R1 --> R2["F2.2 lists, keys, conditions"]
    R2 --> R3["F2.3 state and events: a form"]
    TS5 --> R4["F2.4 server and client components"]
    R3 --> R4
    R4 --> N1["F3.1 layouts, groups, pages"]
    N1 --> N2["F3.2 data in async Server Components"]
    TS3 --> N2
    N2 --> N3["F3.3 dynamic segments, search params"]
    N2 --> N4["F3.4 route handlers and cookies"]
    N4 --> N5["F3.5 proxy.ts"]
    N4 --> N6["F3.6 env, build, config"]
    R1 --> S1["F4.1 Tailwind utilities"]
    S1 --> S2["F4.2 design tokens"]
    S2 --> S3["F4.3 shadcn: cva, cn, render"]
    R3 --> S4["F4.4 dialogs, accessibility"]
    S3 --> S4
    TS5 --> H1["F5.1 web ports and composition"]
    N4 --> H1
    H1 --> H2["F5.2 sign in with fakes"]
    H2 --> H3["F5.3 tokens and refresh"]
```

## Where the two sides meet

The integration chapters need both sides up to their first framework chapter, and the feature reconstructions need the
integration chapters. Testing and architecture chapters hang off the code they test or name.

```mermaid
flowchart LR
    B3["B3 FastAPI"] --> I1["I1 HTTP and JSON"]
    F3["F3 Next.js"] --> I1
    I1 --> I2["I2 one request's life"]
    I2 --> I3["I3 errors across the wire"]
    B4["B4 persistence"] --> X1["X1 create a project"]
    I3 --> X1
    X1 --> I4["I4 five workflows traced"]
    B5["B5 identity on the API"] --> X2["X2 deactivate an account"]
    I4 --> X2
    F5["F5 BFF hexagon"] --> X3["X3 sign in"]
    I4 --> X3
    T3["T3 fakes, contracts"] --> A1["A1 hexagonal, named"]
    T4["T4 architecture tests"] --> A1
    A1 --> A2["A2 DDD patterns"]
    X2 --> A3["A3 weigh the abstractions"]
    X3 --> A3
    A2 --> A3
    A3 --> X4["X4 your own feature"]
```

## Prerequisites from outside the code

Some chapters lean on ideas the repository already explains. Read the card when the chapter links it, not in advance.

| Chapter | Needs | From |
|---|---|---|
| B5.1, F3.4, F5.2 | JWT, JWKS, issuer and audience, PKCE, state and nonce, session cookie | [term cards](../terms/) |
| I2, F5.1 | BFF, composition root, ports and adapters | [term cards](../terms/) |
| X3 | The whole sign-in story | [Auth study guide](../../AUTH-STUDY-GUIDE.md), parts 0 and 1 |
| X1 | The use case, its criteria and design | [UC-P1](../../usecases/UC-P1-create-a-project.md) |
| X2 | The use case and decision 9 (commit before Keycloak) | [UC-A4](../../usecases/UC-A4-approve-deactivate-and-reinstate-an-account.md), [ADR 0009](../../adr/0009-commit-before-keycloak-and-lock-administrators.md) |
