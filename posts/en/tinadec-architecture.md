---
title: Inside the Tinadec Architecture: Four Decoupled Layers, DmaEA, and Node Bus v1
description: A technical breakdown of how the Tinadec product family separates client surfaces, cross-device node transport, an MIT-licensed governance runtime, and dual-target UI primitives.
pubDate: 2026-12-29
lang: en
category: engineering
author: Tinadec
tags: [Architecture, DmaEA, NodeBus, TinadecCore]
cover: /images/tinadec-architecture.jpg
featured: true
draft: false
---

Most multi-agent projects start by bundling the UI, conversation state, prompts, tool execution, and permission checks into a single process. That feels fast in a demo — and breaks down the moment you need cross-machine execution, restart recovery, auditable file/shell mutations, or multiple external coding agents.

Tinadec made a deliberate structural choice from day one: **the UI holds no business authority, the runtime knows nothing about pixels, the collaboration hub runs zero cloud LLMs, and every side effect must pass through one governed gate.**

This post walks through the actual four-layer architecture implemented across our repositories.

## 1. The Four-Layer Decoupled Stack

Five core repositories cooperate across four strict layers, communicating only over explicit contracts:

![Tinadec Four-Layer Decoupled Architecture](/images/arch-four-layers.jpg)

| Layer | Core Components | Responsibility Boundary | Key Contracts |
| :--- | :--- | :--- | :--- |
| **L1 · Client Surfaces** | `TinadecOffice`, `TinadecDenv`, `TinadecTerminal (TUI)` | Presentation, collaboration, and approval UX — no permission authority | `/api/v1`, OpenAPI, SSE, WebSocket |
| **L2 · Node Bus & Bridges** | `Hand` daemon, `Node Bus v1`, external CLI / ACP adapters | Connect workstations & build nodes, discover local coding agents | `Node Bus v1`, TLS, `tsnet`, CF Tunnel, ACP stdio |
| **L3 · Runtime & Governance** | `TinadecCore` (MIT), `DmaEA`, durable run engine & gates | Single source of authority: planning, dispatch, frozen manifests, checkpoints | `Microsoft.Extensions.AI` 11, `TinadecTools`, MCP |
| **L4 · Infra & UI** | `TinadecUI`, Logto OIDC / OAuth, dual-engine storage | Shared design tokens, identity, and local/cloud storage parity | `@tinadec/ui`, Go MyGo, EF Core LINQ |

Three invariants anchor these boundaries:

- **Fixed `/api/v1` contract**: `TinadecOffice` locks its public HTTP / OpenAPI / SSE / WebSocket surface at `/api/v1` with no competing `v2` or legacy aliases, allowing the desktop frontend, stateless `Elysia + Bun` gateway, and `.NET 11` runtime to ship and evolve independently.
- **Embeddable, not monolithic**: `TinadecCore` is MIT-licensed and mounts directly into custom hosts via `AddTinadecCoreHttp()` + `MapTinadecCore()`, abstracting storage over `SQLite` (`sqlite-vec`) and `PostgreSQL` (`pgvector`).
- **Detachable terminal daemon**: `TinadecTerminal`'s `Full` profile maintains its own `~/.tinadec/terminal/core-data/` SQLite database isolated from `TinadecOffice`. Detaching the `Terminal.Gui v2` frontend never interrupts active runs or the Node Bus connection.

## 2. DmaEA Dual-Layer Orchestration & Approval Gates

Letting a single agent both plan a task and immediately mutate files or run shell commands leads to drift and unchecked blast radius on long trajectories. `TinadecCore` enforces **DmaEA dual-layer orchestration**, separating the **Operation Layer** from the **Execution Layer**.

![DmaEA Governance and Execution Flow](/images/arch-dmaea-loop.jpg)

### 1. The operation layer declares tools — it never executes side effects

Each request enters through idempotent admission. A planner / supervisor decomposes the task graph, tracks spawn budgets, and **hash-freezes the tool manifest and permission envelope** for the run. Governance agents may declare capabilities, yet they never touch the filesystem or shell directly; Core owns every dispatch.

### 2. Scoped workers cross a mandatory per-call gate

Spawned workers execute inside isolated contexts and restricted capability grants. Every mutating call (file write, shell, git) pauses at a **Per-Call Gate Check** supporting three resolution paths:

- **Human approval**: inspect the exact diff or command inside `TinadecOffice` or a `TinadecDenv` channel and approve or reject;
- **Delegated reviewer gate**: route verification through a separate review policy or reviewer role;
- **Pre-authorized lease**: allow scoped, time-bounded execution with full audit trails.

Every gate enforces an anti-TOCTOU nonce and idempotency key so approved actions cannot be silently swapped or replayed.

### 3. Durable runs & restart recovery

State persists via leased checkpoints — supporting pause, resume, cancel, and recovery across process restarts. Agent, mode, and prompt revisions are pinned with ETags at admission so long-running jobs never drift mid-flight.

## 3. Local-Cloud Parity: Zero Cloud LLMs Inside Denv

Teams evaluating collaborative AI platforms usually worry about two questions: do source code and chats have to leave for a vendor cloud LLM, and do existing Claude Code / Codex / OpenCode logins get wasted behind new API bills?

`TinadecDenv` avoids both by design: **Denv itself runs zero cloud LLM services. Every AI partner is powered directly by the `TinadecOffice` or `TinadecTerminal` nodes you pair.**

![Local-Cloud Parity and Node Bus v1 Topology](/images/arch-node-bus.jpg)

### 1. Layered node profiles: `Hand` and `Full`

`TinadecTerminal` consolidates the former standalone CLI into a single `.NET 11` project with two installation profiles:

- **Layer 0 (`hand`)**: zero-Core, zero-NuGet, NativeAOT-clean minimal daemon. It auto-discovers locally signed-in coding agents (**Antigravity `agy`, Claude Code, Codex, OpenCode, Gemini CLI, Cursor CLI, GitHub Copilot CLI**, and bidirectional **ACP** agents), reusing existing logins with **zero extra LLM keys**.
- **Layer 1 (`full`)**: layers embedded `TinadecCore.Runtime` + `TinadecCore.AspNetCore` (7 DmaEA engineering modes) and a detachable `Terminal.Gui v2` TUI on top of `hand`, plus `ProviderProxyClient` to borrow a primary workstation's LLM route.

### 2. Node Bus v1: unified cross-device transport

To keep developer laptops, private build boxes, and collaboration servers connected across messy networks, `Node Bus v1` pairs an explicit protocol with an auto-reconnecting state machine:

- Binary WebSocket fast-path for real-time streams, tool traces, and inline approvals
- Built-in Tailscale (`tsnet`) and Cloudflare Tunnel fallback
- WebRTC / P2P direct signaling
- Header-only bearer authentication (URL query tokens are forbidden)

The self-hosted server (`denv-selfhost`) ships as a single `Go 1.27+` binary with embedded Web PWA and admin console, supporting SQLite out of the box and PostgreSQL in production — usable either via the hosted cloud (`denv.lincube.top`) or self-hosted with zero seat caps.

### 3. Non-overridable safety boundaries

Alongside three presets (`self-hand`, `personal-peer`, `team-shared`, plus optional `--strict`), the sandboxed tool host enforces hard guards that upper layers cannot bypass:

- Workspace containment with path-traversal and symlink/junction escape refusal;
- `.git` metadata and `.tinadec` internal storage write protection, plus refusal of broad targets (disk root, `$HOME`, OS system dirs);
- Sensitive credential environment stripping before spawning child CLIs or native PTY sessions;
- Guest zero-visibility isolation.

## 4. Dual-Target Visual Consistency with `TinadecUI`

To keep Web, desktop workbench, and pure Go native apps aligned under one Monochrome Zinc design language, `TinadecUI` maintains both implementations in a single repository:

- **`vue/` (`@tinadec/ui`)**: `Vue 3.6`, `Tailwind CSS v4`, and `reka-ui`, bundling the `TinadecUIE` layout and spatial canvas engine;
- **`mygo/` (`github.com/Tinadec/TinadecUI/mygo`)**: pure `Go 1.27` native components built with `CGO_ENABLED=0`.

At the interaction layer, `TinadecOffice` streams **OpenUI Lang** directly inside replies to render live status dashboards, comparison tables, flowcharts, and diff approval controls, while `TinadecDenv` unifies foldable threads, Kanban / Table / Gantt work items (GitHub / CNB / Gitee / GitLab), and a **CRDT** multiplayer spatial canvas.

## 5. Summary

Rather than collapsing everything into one monolith, Tinadec holds three engineering lines:

1. **Contracts before implementation** — `/api/v1`, `Node Bus v1`, OpenAPI, and ACP keep every surface replaceable;
2. **Governance before autonomy** — DmaEA separation, hash-frozen manifests, approval gates, and checkpoints keep long runs auditable and recoverable;
3. **Local and cloud parity** — data and compute stay on your own servers and workstations, switching smoothly between hosted cloud and single-binary self-hosting.

Explore the repositories:

- [TinadecCore (MIT)](https://github.com/Tinadec/TinadecCore)
- [TinadecOffice](https://github.com/Tinadec/TinadecOffice)
- [TinadecDenv](https://github.com/Tinadec/TinadecDenv)
- [TinadecTerminal](https://github.com/Tinadec/TinadecTerminal)
- [TinadecUI](https://github.com/Tinadec/TinadecUI)
