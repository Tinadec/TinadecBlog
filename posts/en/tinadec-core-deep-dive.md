---
title: Deep Dive into TinadecCore: An MIT-Licensed .NET 11 Agent Runtime
description: Inside TinadecCore’s 27-module NuGet boundary, reflection-free explicit registration, announce-before-authorize ToolDispatcher pipeline, storage isolation, and real performance benchmarks.
pubDate: 2026-12-29
lang: en
category: engineering
author: Tinadec
tags: [TinadecCore, Runtime, DotNet11, Governance]
cover: /images/tinadec-core-deep-dive.jpg
featured: true
draft: false
---

In our previous post, [Inside the Tinadec Architecture](/en/blog/tinadec-architecture/), we walked through the four-layer split across the Tinadec product family. This post zooms all the way into the heart of Layer 3 — **TinadecCore**, our independent `.NET 11` agent runtime (Tinadec Harness) built directly on `Microsoft.Extensions.AI 11` and published under the **MIT license**.

There is no third-party agent-framework fork underneath. Every authority over permissions, approvals, checkpoints, and tool side effects lives here; `TinadecOffice`, `TinadecTerminal` (`Full` profile), and the standalone `Api` container host are all consumers of the same core.

## 1. 27 Packable MIT Modules — Zero Reflection Scanning

As runtime frameworks grow, many drift toward assembly-scanning plugin magic that obscures dependency graphs, destabilizes startup order, and hurts AOT/trimming. `TinadecCore` takes the opposite stance: **every module registers explicitly, with zero reflection scanning.**

![TinadecCore 27-Module Topology and NuGet Boundary](/images/core-module-map.jpg)

The repository comprises **27 packable MIT modules**, separated cleanly into two tiers:

- **4 discoverable public NuGet packages (`0.1.0-preview.1`)**:
  - `TinadecCore.Contracts`: HTTP DTOs, event envelopes, and provider-neutral types;
  - `TinadecCore.Abstractions`: core ports, `IModuleRegistrar`, and `ITinadecCoreBuilder`;
  - `TinadecCore.Runtime`: the full composition root;
  - `TinadecCore.AspNetCore`: mountable HTTP layer (`AddTinadecCoreHttp()` / `MapTinadecCore()`) for any host.
- **23 unlisted implementation packages**: covering `DmaEA`, `Governance`, `LoopGuard`, `AgentConfiguration`, `AgentGraph`, `Lifecycle`, `Tools`, `Context`, `Skills`, `Models`, `Persistence`, `Memory`, `VectorStore`, `Tenancy`, `Companion`, `Exploration`, `TinaChat`, `Peers`, `AcpServer`, and dual SQLite / PostgreSQL migration assemblies — restored from the same feed without polluting the stable public API surface.

Every business module implements the concise contract in `Abstractions/IModuleRegistrar.cs`:

```csharp
public interface IModuleRegistrar
{
    string ModuleId { get; }
    void Register(ITinadecCoreBuilder builder);
}
```

Each module publishes a `ModuleDescriptor` (`ModuleId`, `Dependencies`, `Capabilities`, `HarnessPrimitives`) into the harness manifest, backed by 5 test suites including `TinadecCore.Architecture.Tests` to guard module boundaries.

## 2. The `DmaEA` Engine & Single Write Path for Graph Editing

`TinadecCore/DmaEA/` hosts the orchestration engine. `FullDuplexRunEngine` is partitioned cleanly across partial files: `Planning`, `ToolExecution`, `ReviewAndCloseout`, `Space`, `Teammates`, `Worktrees`, and `BoardAndOrg`.

Three deliberate constraints keep long runs predictable:

- **Frozen at admission**: `RunFreezeGate` and `FrozenRunConfiguration` pin model routes, tool-manifest hashes, ETag revisions for Agent / Mode / Prompt configs, and `SpaceRunOptions` at admission time. Edits made mid-flight never mutate an active run.
- **One write path for topology editing**: both HTTP endpoints and model-invoked `tinadec_*` configuration tools delegate to `IAgentTopologyService` in `AgentConfiguration/AgentTopologyService.cs`. Draft edits, `GraphValidation`, and publish transitions share one implementation — eliminating divergent snapshot paths.
- **Token totals do not define task convergence**: `ContextPolicy.DefaultTokenBudget` bounds the packing window and compaction threshold; cumulative spend limits default to `0` (disabled). Runaway loops are caught by repeated tool calls, consecutive errors, empty turns, and `max_tool_calls` inside `LoopGuard`.

## 3. Announce Before Authorize: The `ToolDispatcher` Pipeline

If a tool call fails authorization before emitting any event, timelines and audit logs silently lose *what* the model tried to do. `Tools/ToolDispatcher.cs` enforces a two-phase **announce-before-authorize** pipeline:

![ToolDispatcher Announce-Before-Authorize and Redaction Pipeline](/images/core-tool-pipeline.jpg)

1. **Persist and announce first**: once the execution row is durable, Core immediately emits `tool.execution.requested` *before* calling `AuthorizeAsync`, attaching only a redacted summary from `ApprovalEvidenceProjector` — never raw arguments.
2. **External-world mutations require human gates**: 10 browser action tools (`browser_navigate`, `browser_click`, `browser_type`, `browser_batch`, etc.) join file/shell writes inside `DefaultHumanOnlyTools` and `DefaultDelegationBlockedTools`. Only the four read-only tools (`snapshot` / `tabs_list` / `wait` / `screenshot`) auto-approve.
3. **Never replay unsafe timeouts**: `ToolDispatcher` marks a call `retryable` only when `RetrySafety == "safe"`, preventing accidental replays of clicks or external side effects after a timeout.
4. **Unified redaction on previews**: `ToolResultPreviewProjector` backs `GET /api/v1/tool-executions/{id}/preview` with a strict **1–64 KiB (default 16 KiB) UTF-8 response budget** (never splitting surrogate pairs), drops secret keys at arbitrary JSON depth, and withholds credential-shaped paths (`.env*`, `*.pem`, `id_rsa*`, `.npmrc`, `credentials*`) across previews, search matches, and diffs.

Core virtual tools (`CoreVirtualToolPolicy`) — `load_skill`, `tinadec_*` config tools, `update_correction_trace`, plan ledger, and spatial canvas tools — all flow through the same frozen manifest and `ToolDispatcher`, with `tinadec_inspect` marked low-risk read-only and all 5 write tools requiring approval.

## 4. Storage Scope Isolation & Measured Performance Engineering

`TinadecCore` serves both multi-folder local workspaces and multi-tenant servers through a single EF Core LINQ surface supporting **SQLite (`sqlite-vec`)** and **PostgreSQL (`pgvector`)**.

![Storage Scope Isolation and Measured Benchmarks](/images/core-storage-isolation.jpg)

Three strict scope boundaries stay isolated:

- **User scope**: owns `models.toml`, DPAPI / AES-GCM secret references, and **10 isolated `companion_*` tables** that never reference work-domain tables. Companion wakes are deliberately conservative (user messages and explicit `@mentions` only; depth cap 3; default turn budget 6).
- **Project scopes**: support multi-folder and exact-file grants (`WorkspaceFileGrant`), `If-Match` + file-lease atomic edits, and per-scope `SearchPath` on PostgreSQL without relocating existing extension namespaces.
- **Terminal daemon scope**: `TinadecTerminal` runs against its own `~/.tinadec/terminal/core-data/` SQLite DB, completely isolated from `TinadecOffice`.

All three benchmark numbers below come directly from real local-project measurements recorded in `TinadecCore/AGENTS.md`:

| Area | Root Cause | Fix | Measured Impact |
| :--- | :--- | :--- | :--- |
| **Scope mount** (19 runs / 3,247 events) | Per-event `SELECT EXISTS` on JSONL replay + 698 `pragma_table_info` calls across 12 DbContexts | Preloaded global `event_id` `HashSet` + single `SqliteColumnCatalog` query | **`67.7s → 2.37s`** |
| **Session list** (`GET /api/v1/sessions`) | One `DbContext` per session querying the same `workspace_defaults` row (N+1) | `LoadSessionModeDefaultsAsync` batch dictionary load (`9 → 1` query) | **`p50 270ms → 54ms`** |
| **Storage statistics** | Full recursive walk of `~/.tinadec/cache` (27,221 files / 663 MiB) took 152s cold | `MeasureDirectory` stops at `400ms` per category (`truncated=true`); delete/export stay exhaustive | **`152s → ≤400ms/cat`** |

> Release cold-start baseline (8-core host): `.NET` hosting plus building the 12-module DI graph carries a **`6.8–7.3s`** floor (~`11.1s` including scope mount) — which is why both desktop and terminal run Core as a persistent background daemon with detachable frontends.

## 5. Open Protocol Extensions: `AcpServer` & `Peers`

Beyond embedding inside `TinadecOffice` and `TinadecTerminal`, Core ships two open protocol modules:

- **`AcpServer` (`TinadecCore.AcpServer`)**: exposes Agent Client Protocol over stdio (`initialize`, `session/new`, `session/prompt`, `session/cancel`, `session/update`), running either embedded in-process or forwarded through `RemoteHttpAcpCoreBackend`.
- **`Peers` (`TinadecCore.Peers`)**: implements node pairing (`PeerPairingService`), trust evaluation (`PeerTrustPolicyEvaluator`), remote capability delegation (`PeerDelegationService`), and P2P data-plane helpers (`PeerP2pDataPlaneHelper`).

## 6. Why MIT for the Foundation

Products built *on* Tinadec carry their own licenses, while **every one of the 27 modules in `TinadecCore` sets `PackageLicenseExpression=MIT`** centrally in `Directory.Build.props`. The bar for Core contributions stays straightforward: *would this change help another agent system that isn't `TinadecOffice`?* If yes, it belongs in Core; otherwise it stays in the product layer.

Explore the source or open a discussion:

- [Tinadec/TinadecCore on GitHub](https://github.com/Tinadec/TinadecCore)
- [Previous: Inside the Tinadec Architecture](/en/blog/tinadec-architecture/)
