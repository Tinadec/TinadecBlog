---
title: TinadecCore 深度解析：MIT 开源 .NET 11 智能体运行时内部设计
description: 深入源码拆解 TinadecCore 的 27 模块边界、无反射显式注册机制、ToolDispatcher 先播报后鉴权管线、存储作用域隔离以及真实性能优化数据。
pubDate: 2026-12-29
lang: zh-CN
category: engineering
author: Tinadec
tags: [TinadecCore, Runtime, DotNet11, Governance]
cover: /images/tinadec-core-deep-dive.jpg
featured: true
draft: false
---

在上一篇《[Tinadec 架构解析](/blog/tinadec-architecture/)》里，我们从全局视角梳理了四层解耦设计。这一篇把镜头推到最核心的一层——**TinadecCore**：一个完全自研、基于 `.NET 11` 与 `Microsoft.Extensions.AI 11`、以 **MIT 协议** 开源的智能体运行时（Tinadec Harness）。

它不依赖任何第三方 Agent 框架分支，所有权限、审批、检查点与工具副作用权威都收敛在这里；上层的 `TinadecOffice`、`TinadecTerminal`（`Full` 档位）和独立容器宿主 `Api` 都只是它的消费者。

## 一、27 个可打包模块与无反射显式注册

很多运行时框架一旦做大，就会滑向“靠扫描程序集动态发现插件”的黑盒模式，导致依赖关系难以追踪、启动顺序不可预测，也不利于 AOT 和精简裁剪。`TinadecCore` 反其道而行之：**全部模块显式注册，零反射扫描。**

![TinadecCore 27 模块拓扑与 NuGet 边界](/images/core-module-map.jpg)

整个仓库由 **27 个 MIT 可打包模块** 组成，对外严格收敛成两个层次：

- **4 个公开可检索的 NuGet 包（`0.1.0-preview.1`）**：
  - `TinadecCore.Contracts`：HTTP DTO、事件信封与厂商无关的契约类型；
  - `TinadecCore.Abstractions`：核心端口（Ports）、`IModuleRegistrar` 与 `ITinadecCoreBuilder`；
  - `TinadecCore.Runtime`：完整组合根（Composition Root）；
  - `TinadecCore.AspNetCore`：可挂载到任意宿主的 HTTP 层（`AddTinadecCoreHttp()` / `MapTinadecCore()`）。
- **23 个内部实现包**：涵盖 `DmaEA`、`Governance`、`LoopGuard`、`AgentConfiguration`、`AgentGraph`、`Lifecycle`、`Tools`、`Context`、`Skills`、`Models`、`Persistence`、`Memory`、`VectorStore`、`Tenancy`、`Companion`、`Exploration`、`TinaChat`、`Peers`、`AcpServer` 以及 SQLite / PostgreSQL 双份迁移包等，同源发布但不列为公共稳定 API。

每个业务模块只需实现 `Abstractions/IModuleRegistrar.cs` 中极简的接口：

```csharp
public interface IModuleRegistrar
{
    string ModuleId { get; }
    void Register(ITinadecCoreBuilder builder);
}
```

模块注册时通过 `builder.RegisterModule(new ModuleDescriptor { ... })` 声明自己的 `ModuleId`、`Dependencies`、`Capabilities` 和 `HarnessPrimitives`。这些描述符直接汇聚到 Harness 清单里，搭配 `TinadecCore.Architecture.Tests` 等 5 套测试工程守住模块边界。

## 二、`DmaEA` 运行引擎与单源图编辑

`TinadecCore/DmaEA/` 是运行时的调度心脏，主引擎 `FullDuplexRunEngine` 按职责拆分为一组 `partial` 文件：`Planning`、`ToolExecution`、`ReviewAndCloseout`、`Space`、`Teammates`、`Worktrees` 与 `BoardAndOrg`。

这套设计里有三条非常克制的原则：

- **运行准入即冻结**：`RunFreezeGate` 与 `FrozenRunConfiguration` 在任务开始时锁死模型路由、工具清单哈希、Agent / Mode / Prompt 版本（ETag）与 `SpaceRunOptions`。长任务跑一半时用户改了设置，不会污染正在执行的运行。
- **拓扑编辑只有一个写路径**：无论是 HTTP 端点还是模型侧调用的 `tinadec_*` 配置工具，全部收敛到 `AgentConfiguration/AgentTopologyService.cs` 的 `IAgentTopologyService`。草稿编辑、边校验（`GraphValidation`）与发布翻牌走同一套实现，不留“两套快照各写各的”的隐患。
- **不拿累计 Token 当正常收敛条件**：`ContextPolicy.DefaultTokenBudget` 负责上下文打包窗口与压缩阈值；累计支出预算默认可设为 `0`（关闭），真正拦截失控循环的是重复工具调用、连续错误、连续空回合与 `max_tool_calls`（`LoopGuard`）。

## 三、先播报、后鉴权：`ToolDispatcher` 审计管线

如果一个工具调用在被审批闸门拦截或拒绝前什么事件都没发，前端时间线和审计记录里就会丢掉“模型到底试图做什么”。因此 `Tools/ToolDispatcher.cs` 采用了 **先落盘播报、后执行鉴权** 的两阶段链路：

![ToolDispatcher 先播报后鉴权与脱敏预览管线](/images/core-tool-pipeline.jpg)

1. **先落盘再播报**：只要执行记录持久化完成，立即在 `AuthorizeAsync` 之前发出 `tool.execution.requested`，附带经 `ApprovalEvidenceProjector` 脱敏后的摘要（绝不把原始参数直接塞进事件流）。
2. **外部世界写面强制人工门**：类似 `browser_navigate`、`browser_click`、`browser_type`、`browser_batch` 等 10 个操作类工具与文件/Shell 写入一样，被强制放入 `DefaultHumanOnlyTools` 与 `DefaultDelegationBlockedTools`；只读四件工具（`snapshot` / `tabs_list` / `wait` / `screenshot`）才允许自动放行。
3. **非幂等操作绝不盲目重试**：`ToolDispatcher` 的 `retryable` 判定同时要求 `RetrySafety == "safe"`，防止超时后的浏览器点击或外部写动作被意外重放。
4. **预览投影器统一脱敏**：`ToolResultPreviewProjector` 对 `GET /api/v1/tool-executions/{id}/preview` 强制执行 **1–64 KiB（默认 16 KiB）UTF-8 响应总预算**（不切碎代理对），递归丢弃任意 JSON 深度的敏感键名，并将 `.env*`、`*.pem`、`id_rsa*`、`.npmrc`、`credentials*` 等凭证形态路径在预览、搜索结果与 Diff 中一律扣留。

同样值得一提的还有 **Core 虚拟工具**（`CoreVirtualToolPolicy`）：内置技能加载（`load_skill`）、配置检查与变更（`tinadec_*`）、纠偏追踪（`update_correction_trace`）、空间画布和任务账本工具都统一走同一个冻结 manifest 与 `ToolDispatcher`，其中 `tinadec_inspect` 属于低风险只读，5 个 `tinadec_*` 写工具全部 `RequiresApproval=true`。

## 四、存储作用域隔离与真实性能工程

`TinadecCore` 支持本地多文件夹工作区与服务端多租户，存储抽象通过 EF Core LINQ 同时覆盖 **SQLite（含 `sqlite-vec`）** 与 **PostgreSQL（含 `pgvector`）**。

![存储作用域隔离与实测性能优化数据](/images/core-storage-isolation.jpg)

三个明确的作用域边界互不串扰：

- **用户作用域（User Scope）**：存放 `models.toml`、用户级密钥引用（Windows DPAPI / POSIX AES-GCM）以及 **10 张独立的 `companion_*` 表**。伙伴域刻意不引用工作域表，唤醒策略严格保守（仅用户消息与显式 `@名称` 触发，深度上限 3，每轮默认预算 6）。
- **项目作用域（Project Scope）**：支持多目录与精确文件授权（`WorkspaceFileGrant`），配置文件变更走 `If-Match` + 文件租约 + 原子替换；PostgreSQL 下每个作用域绑定独立 `SearchPath`，绝不擅自搬迁已有扩展的命名空间。
- **终端守护进程作用域**：`TinadecTerminal` 独立占用 `~/.tinadec/terminal/core-data/`，与 `TinadecOffice` 完全隔离。

下面三组数字直接来自 `TinadecCore/AGENTS.md` 中的真实本地项目基准记录：

| 优化点 | 问题根因 | 改法 | 实测结果 |
| :--- | :--- | :--- | :--- |
| **作用域挂载**（19 run / 3,247 事件） | 重扫 JSONL 逐条发 `SELECT EXISTS`，12 个 DbContext 逐表查 `pragma_table_info`（698 次） | 预加载全局 `event_id` `HashSet` + `SqliteColumnCatalog` 单次联查并缓存 | **`67.7s → 2.37s`** |
| **会话列表**（`GET /api/v1/sessions`） | 每个会话新建一次 `DbContext` 查同一行 `workspace_defaults`（N+1） | `LoadSessionModeDefaultsAsync` 批量读一次建字典（查询 `9 → 1`） | **`p50 270ms → 54ms`** |
| **存储用量统计** | 对 `~/.tinadec/cache`（27,221 个文件 / 663 MiB）全量递归遍历耗时 152s | `MeasureDirectory` 每类别设 `400ms` 预算，超时返回 `truncated=true`（清理/导出仍全量枚举） | **`152s → ≤400ms/类`** |

> 顺带记下冷启动实测基线（Release，8 核）：仅 `.NET` 宿主与 12 模块 DI 图构建就有约 **`6.8–7.3s`** 地板，叠加作用域挂载后总计约 `11.1s`——这也是为什么终端与桌面端都采用“常驻守护进程 + 可分离前端”的原因。

## 五、协议扩展：AcpServer 与跨设备 Peers

除了内嵌在 `TinadecOffice` 和 `TinadecTerminal` 中，`TinadecCore` 还原生提供了两条开放协议通道：

- **`AcpServer`（`TinadecCore.AcpServer`）**：通过 stdio 暴露标准 Agent Client Protocol（`initialize`、`session/new`、`session/prompt`、`session/cancel`、`session/update`），既可以嵌在本地 Core 进程内运行，也能通过 `RemoteHttpAcpCoreBackend` 转发到远端 HTTP Core。
- **`Peers`（`TinadecCore.Peers`）**：提供节点配对（`PeerPairingService`）、信任评估（`PeerTrustPolicyEvaluator`）、跨设备能力委托（`PeerDelegationService`）与 P2P 数据面辅助（`PeerP2pDataPlaneHelper`），支撑多机联邦执行。

## 六、为什么坚持 MIT 协议

在 Tinadec 家族里，应用层产品各有各的许可边界，但 **`TinadecCore` 全部 27 个模块都通过 `Directory.Build.props` 统一标注 `PackageLicenseExpression=MIT`**。原因很简单：

1. 你可以把它直接嵌进商业产品、内部研发平台或开源项目，无需担心传染性协议；
2. 评判一个 PR 是否该进 `TinadecCore` 的标准也很清晰——*“它能否帮到 `TinadecOffice` 之外的另一个 Agent 系统？”* 如果能，就放在 Core；如果只是某个产品的专属逻辑，就留在上层应用仓库。

欢迎直接浏览源码或参与讨论：

- [Tinadec/TinadecCore（GitHub）](https://github.com/Tinadec/TinadecCore)
- [上一篇：Tinadec 架构解析](/blog/tinadec-architecture/)
