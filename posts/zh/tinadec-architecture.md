---
title: Tinadec 架构解析：四层解耦、DmaEA 双层编排与节点总线
description: 深入拆解 Tinadec 工程软件家族的真实架构：如何用四层显式协议将界面、节点总线、MIT 运行时与跨端 UI 彻底解耦，让多智能体在可管、可停、可恢复的边界内协作。
pubDate: 2026-12-29
lang: zh-CN
category: engineering
author: Tinadec
tags: [Architecture, DmaEA, NodeBus, TinadecCore]
cover: /images/tinadec-architecture.jpg
featured: true
draft: false
---

绝大多数多智能体项目在早期都会把界面、对话状态、提示词、工具调用和权限校验揉在同一个进程里。演示阶段看起来顺滑，一旦进入真实工程场景——需要跨机器协同、重启恢复任务、审计每一次写文件与命令执行，或者同时接入多个外部编码 Agent——耦合就会迅速演变为失控。

Tinadec 从第一天起就做了一个更克制、也更工程化的决定：**前端不持有业务权威，后端不关心像素，协作平台不托管云端大模型，所有副作用必须穿过同一道受治理的闸门。**

本文将结合当前仓库里的真实实现，系统拆解 Tinadec 家族的四层解耦架构。

## 一、四层解耦架构全景

整个 Tinadec 产品族由 5 个核心仓库协同构成，自上而下分为四层，层与层之间只通过显式协议通信：

![Tinadec 四层解耦架构图](/images/arch-four-layers.jpg)

| 层级 | 核心组件 | 职责边界 | 关键协议 / 契约 |
| :--- | :--- | :--- | :--- |
| **L1 · 交互入口** | `TinadecOffice`、`TinadecDenv`、`TinadecTerminal (TUI)` | 只负责展示、交互与审批操作，不直接持有权限权威 | `/api/v1`、OpenAPI、SSE、WebSocket |
| **L2 · 节点总线与桥接** | `Hand` 守护进程、`Node Bus v1`、外部 CLI / ACP 适配器 | 跨设备连接工作站与构建机，发现并桥接本地编码 Agent | `Node Bus v1`、TLS、`tsnet`、CF Tunnel、ACP stdio |
| **L3 · 运行时与治理** | `TinadecCore`（MIT）、`DmaEA`、持久化引擎与审批门 | 唯一权威源：规划派发、权限数据、清单冻结、检查点恢复 | `Microsoft.Extensions.AI` 11、`TinadecTools`、MCP |
| **L4 · 基础设施与 UI** | `TinadecUI`、Logto OIDC / OAuth、双引擎存储 | 跨端设计令牌、身份认证与本地/云端对称存储 | `@tinadec/ui`、Go MyGo、EF Core LINQ |

几个值得单独点出的工程约定：

- **公共契约固定在 `/api/v1`**：`TinadecOffice` 的 HTTP / OpenAPI / SSE / WebSocket 接口明确固定在 `/api/v1`，不制造并行 `v2` 或隐式兼容别名，客户端、无状态网关（`Elysia + Bun`）与 `.NET 11` 运行时可以各自独立演进和替换。
- **可嵌入、非单体**：`TinadecCore` 以 MIT 协议开源，通过 `AddTinadecCoreHttp()` 与 `MapTinadecCore()` 即可挂载进自定义宿主，同时支持 `SQLite`（含 `sqlite-vec`）和 `PostgreSQL`（含 `pgvector`）。
- **终端与守护进程可分离**：`TinadecTerminal` 的 `Full` 档位采用独立的 `~/.tinadec/terminal/core-data/` SQLite 数据库（与 `TinadecOffice` 隔离），关闭 `Terminal.Gui v2` 界面不会中断后台任务与节点总线连接。

## 二、DmaEA 双层编排与审批门

只让一个 Agent 既规划任务又直接改代码、跑命令，很容易在长上下文里漂移或越权。`TinadecCore` 的核心机制是 **DmaEA 双层编排**：把 **治理层（Operation Layer）** 和 **执行层（Execution Layer）** 硬性拆开。

![DmaEA 双层编排与审批门流程图](/images/arch-dmaea-loop.jpg)

### 1. 治理层只声明，不执行副作用

任务通过幂等准入（idempotent admission）进入运行后，由 Planner / Supervisor 负责拆解任务图、控制子 Agent 派生预算（spawn budget），并在运行开始时**按哈希冻结工具清单与权限配置（Frozen Tool Manifest）**。治理层 Agent 可以声明需要哪些能力，但它本身永远不直接触碰文件系统或 Shell——所有派发都由 Core 统一掌控。

### 2. 执行层按最小权限运行，每次写入必过审批门

被派发出来的 Worker 运行在独立上下文与受限能力范围内。凡是涉及文件写入、命令执行或 Git 变更的调用，都必须经过逐调用审批门（Per-Call Gate Check），支持三种放行方式：

- **人工审批**：在 `TinadecOffice` 或 `TinadecDenv` 频道内查看 Diff / 命令后显式放行或拒绝；
- **委派审查闸门**：交由独立的审查策略或审查角色复核；
- **预授权租约（Pre-authorized Lease）**：在限定范围和有效期内自动通过，并全程写入审计记录。

同时，每次审批携带防 TOCTOU（检查时间与使用时间竞态）nonce 与幂等键，防止审批通过后目标被篡改或重复执行。

### 3. 持久化运行与检查点恢复

每次运行都基于带租约的检查点（leased checkpoints）持久化状态，天然支持暂停、恢复、取消和进程重启后的状态重建；模型与 Agent 配置在运行准入时即锁定版本（ETag / 不可变发布），避免长任务跑一半时配置漂移。

## 三、本地与云端对称：Denv 的「零云端 LLM」设计

很多团队在评估协作型 AI 平台时最担心两件事：聊天记录与代码要不要上传到第三方云端模型？已经买好的 Claude Code、Codex、OpenCode 订阅是不是要再付一遍 API 费用？

`TinadecDenv` 的设计直接回应了这两个问题：**Denv 自身不运行任何云端 LLM 服务，所有 AI 伙伴都直接运行在你自己配对的 `TinadecOffice` 或 `TinadecTerminal` 节点上。**

![Node Bus v1 与本地云端对称拓扑图](/images/arch-node-bus.jpg)

### 1. 分层节点：`Hand` 与 `Full`

`TinadecTerminal` 将原独立 CLI 能力整合进同一个 `.NET 11` 工程，提供两档按需安装形态：

- **Layer 0（`hand` 档位）**：零 Core、零 NuGet 依赖、支持 NativeAOT 的极简守护进程。它自动发现本机已登录的编码 Agent（**Antigravity `agy`、Claude Code、Codex、OpenCode、Gemini CLI、Cursor CLI、GitHub Copilot CLI** 以及双向 **ACP** Agent），直接复用本机已有登录态，**无需额外填写 LLM API Key**。
- **Layer 1（`full` 档位）**：在 `hand` 之上叠加嵌入式 `TinadecCore.Runtime`、`TinadecCore.AspNetCore`（内置 7 种 DmaEA 工程模式）与可分离的 `Terminal.Gui v2` 交互界面，并支持通过 `ProviderProxyClient` 借用主工作站的模型路由。

### 2. Node Bus v1：统一跨设备传输

为了让不同网络环境下的开发机、内网构建机和协作服务器都能稳定互通，`Node Bus v1` 抽象了多种传输通路与断线重连状态机：

- WebSocket 二进制快路径（实时消息流、工具轨迹、内联审批）
- 内置 Tailscale（`tsnet`）与 Cloudflare Tunnel 回退
- WebRTC / P2P 直连信令
- 仅限 Header 传递的 Bearer 鉴权（禁止 URL query token）

服务端 `denv-selfhost` 是单个 `Go 1.27+` 二进制，内嵌 Web PWA 与管理后台，开箱即用 SQLite，也可切换 PostgreSQL；既可以直接使用官方云 `denv.lincube.top`，也可以零席位限制私有化部署在自己的服务器上。

### 3. 不可绕过的安全边界

除了 `self-hand`、`personal-peer`、`team-shared` 三档默认预设（及可选 `--strict` 模式）外，节点宿主内置了不可被上层覆盖的硬性边界：

- 工作区边界校验、路径穿越与符号链接/联接点（symlink / junction）逃逸拦截；
- `.git` 元数据与 `.tinadec` 内部存储写保护，拒绝向磁盘根目录、`$HOME`、系统目录宽泛写入；
- 启动子 CLI 与原生 PTY 会话前强制剥离敏感凭证环境变量；
- 访客零可见性隔离（Guest zero-visibility）。

## 四、跨端一致：`TinadecUI` 与实时协作体验

为了避免 Web 端、桌面工作台与原生 Go 客户端各自长出一套毫无关联的视觉语言，`TinadecUI` 在同一仓库内维护两套纯黑白单色（Monochrome Zinc）实现：

- **`vue/`（`@tinadec/ui`）**：基于 `Vue 3.6`、`Tailwind CSS v4` 与 `reka-ui`，同时内置 `TinadecUIE` 布局与空间画布引擎；
- **`mygo/`（`github.com/Tinadec/TinadecUI/mygo`）**：纯 `Go 1.27` 原生组件实现，保持 `CGO_ENABLED=0` 零 C 依赖。

在交互表现上，TinadecOffice 通过 **OpenUI Lang** 让智能体在回复中流式渲染状态看板、对比矩阵、流程图与代码 Diff 审批控件；TinadecDenv 则在同一频道内打通折叠子线程、任务看板 / 表格 / 甘特图（对接 GitHub、CNB、Gitee、GitLab）以及基于 **CRDT** 的多人空间画布。

## 五、小结

回顾整套架构，Tinadec 没有追求把所有功能塞进一个巨型单体，而是守住了三条底线：

1. **协议先于实现**：`/api/v1`、`Node Bus v1`、OpenAPI、ACP 让各端可替换、可独立演进；
2. **治理先于自动化**：DmaEA 双层拆分、哈希冻结清单、审批门和检查点恢复，让长程任务可控可回退；
3. **本地与云端对称**：数据与算力掌握在用户自己的服务器和节点上，按需在官方云与单二进制自部署之间自由切换。

如果你想直接查阅源码或参与讨论，欢迎访问：

- [TinadecCore（MIT）](https://github.com/Tinadec/TinadecCore)
- [TinadecOffice](https://github.com/Tinadec/TinadecOffice)
- [TinadecDenv](https://github.com/Tinadec/TinadecDenv)
- [TinadecTerminal](https://github.com/Tinadec/TinadecTerminal)
- [TinadecUI](https://github.com/Tinadec/TinadecUI)
