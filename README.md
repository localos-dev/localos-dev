# LocalOS

**The AI operating system that runs entirely in your browser, offline, with no cloud, no telemetry, and no setup.**

Open [localos.xyz/app](https://localos.xyz/app) in any modern browser. Download a model once. Chat, write code, and build projects entirely offline from that point forward.

---

## What LocalOS does

LocalOS brings a full AI workspace into the browser with zero installation:

- Chat with local language models that never leave your device
- Write and run code in a built-in editor
- Manage projects with a persistent knowledge base
- Work air-gap compatible after the initial model download
- No accounts, no API keys, no telemetry

---

## Architecture

```mermaid
graph TD
    Browser["Browser (LocalOS App)"]
    WebLLM["WebLLM Engine (in-browser inference)"]
    IDB["Browser Storage (models + knowledge)"]
    API["API Server (Express)"]
    SQLite["SQLite Database"]
    FS["Project File System"]

    Browser --> WebLLM
    Browser --> IDB
    Browser --> API
    WebLLM --> IDB
    API --> SQLite
    API --> FS

    subgraph Client ["Client (your machine - browser)"]
        Browser
        WebLLM
        IDB
    end

    subgraph Server ["Server (self-hosted, optional)"]
        API
        SQLite
        FS
    end
```

```mermaid
sequenceDiagram
    participant User
    participant App as LocalOS App
    participant Engine as WebLLM Engine
    participant Store as Browser Storage

    User->>App: opens localos.xyz/app
    App->>Store: check for cached model
    alt model not cached
        App->>Engine: download model (one time, internet required)
        Engine->>Store: cache model weights
    end
    User->>App: sends message
    App->>Engine: run inference
    Engine-->>App: stream tokens (fully offline)
    App-->>User: display response
```

---

## Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 7, Tailwind CSS 4, Framer Motion |
| Routing | Wouter |
| In-browser AI | WebLLM (MLC-AI) |
| API server | Express 5, Node.js 24 |
| Database | SQLite via better-sqlite3 and Drizzle ORM |
| API contract | OpenAPI 3.1, Orval codegen (React Query hooks and Zod schemas) |
| Language | TypeScript 5.9 throughout |
| Package manager | pnpm workspaces (monorepo) |

---

## Repositories

| Repo | Description |
|---|---|
| [localos](https://github.com/localos-dev/localos) | Core app: API server, workspace UI, shared libraries |
| [localos-site](https://github.com/localos-dev/localos-site) | Marketing site and landing page source |
| [localos-docs](https://github.com/localos-dev/localos-docs) | Documentation source |
| [localos-models](https://github.com/localos-dev/localos-models) | Community model catalog |

---

## Monorepo layout

```
localos/
  api-server/          Express API, SQLite, project file system
  app/                 React frontend, WebLLM inference, workspace UI
  lib/
    api-spec/          OpenAPI 3.1 spec (source of truth)
    api-client-react/  Generated React Query hooks
    api-zod/           Generated Zod validation schemas
    db/                Drizzle ORM schema and SQLite initialization
  scripts/             Developer utilities
```

---

## Data flow

```mermaid
flowchart LR
    A["User types message"] --> B["LocalOS App"]
    B --> C{"Model cached?"}
    C -- yes --> D["WebLLM Engine"]
    C -- no --> E["Download model"]
    E --> D
    D --> F["Stream tokens to UI"]
    B --> G["Save message to SQLite via API"]
    G --> H["Project knowledge base"]
```

---

## Privacy model

LocalOS is designed so your data never leaves your machine:

- Language model weights are cached in browser storage after one download
- All inference runs locally inside the browser via WebLLM
- The API server runs on your own machine and writes only to a local SQLite file
- No analytics, no crash reporting, no external calls after model download
- Air-gap compatible: disconnect from the internet after the first model download and LocalOS continues to work fully

---

## Links

- Website: [localos.xyz](https://localos.xyz)
- Documentation: [localos.xyz/docs](https://localos.xyz/docs)
- X: [x.com/localos_xyz](https://x.com/localos_xyz)

---

LocalOS is open source and self-hostable. Contributions welcome.
