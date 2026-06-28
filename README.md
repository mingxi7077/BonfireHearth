# BonfireHearth

[English](#english) | [简体中文](#简体中文)

BonfireHearth is a Bonfire-owned Purpur fork for heavy-plugin Minecraft production servers.

BonfireHearth 是 Bonfire 自有的 Purpur 分支核心，面向重插件 Minecraft 生产服务器。

---

## English

BonfireHearth is a compatibility-first Purpur fork for Bonfire-style production servers: high plugin density, dense model or MythicMobs scenes, startup pressure, scheduler pressure, and business-server worlds that do not rely on vanilla natural spawning.

### Current Branch Status

- Current source target: `Minecraft 1.21.11`
- API line: `1.21.11-R0.1-SNAPSHOT`
- Active Git branch: `codex/bonfirehearth-1.21.11-test`
- Runtime brand: `BonfireHearth Core`
- Source layout: `upstream/Purpur`
- Validation state: migration branch builds a runnable core and the local 8.0 runtime smoke reached server startup and clean shutdown.

This branch supersedes the older `1.21.8 RC1` source line for current development. The `1.21.8 RC1` notes remain in `docs/RELEASE-1.21.8-RC1.md` as historical release documentation.

### What Changed In The 1.21.11 Line

- Rebases the BonfireHearth fork onto the `1.21.11` Purpur/Paper shape.
- Repairs patch-chain drift caused by upstream package and class movement since `1.21.8`.
- Restores Bonfire-specific pressure controls and runtime branding on top of the new upstream line.
- Keeps the delivery model source-first and patch-backed so the fork can be rebuilt instead of being only a binary jar handoff.
- Preserves the compatibility-first goal: this is not a Folia-style thread-model rewrite.

See [docs/RELEASE-1.21.11-MIGRATION.md](docs/RELEASE-1.21.11-MIGRATION.md) for the migration notes and validation boundary.

### Project Position

- Codename: `炉心`
- Base upstream: `Purpur`
- Current target line: `1.21.11`
- Historical release line: `1.21.8 RC1`
- Primary goal: keep high Paper/Purpur API compatibility while improving real-world throughput for Bonfire-style heavy-plugin worlds.

### Optimization Scope

- Entity tracking and sync budgeting.
- Low-dynamic living-entity packet throttling.
- Mob AI budgeting for low-priority idle mobs.
- Sync scheduler budgeting and hotspot diagnostics.
- Chunk send budgeting.
- Chunk load and generation admission control.
- Network-pressure diagnostics.
- Startup guard and warmup smoothing.
- Low-memory observation hooks.
- Vanilla natural spawning shutdown for Bonfire business-mode servers.

### Validation Boundary

The currently uploaded 1.21.11 branch is a migrated and smoke-validated development line, not a final public release package. The previous `1.21.8 RC1` package remains the historical release candidate. Before calling 1.21.11 a formal release, the branch still needs a fresh release artifact name, release checksum, and longer real-server soak validation.

### Workspace Layout

- `docs/`: release notes, roadmap, and design notes.
- `upstream/Purpur/`: upstream Purpur source plus BonfireHearth patch/source changes.
- `LICENSE`: repository-level MIT license for BonfireHearth documentation and wrapper material. Upstream code keeps its original notices.

### License

BonfireHearth is released under the [MIT License](LICENSE) at the repository wrapper/documentation level.

Upstream code under `upstream/Purpur/` keeps its original license notices. Please keep existing upstream notices intact when redistributing or modifying the source tree.

---

## 简体中文

BonfireHearth 是 Bonfire 自有的 Purpur 分支核心，面向重插件 Minecraft 生产服务器。它的目标不是做低兼容实验核心，而是在尽量保留 Paper/Purpur 插件兼容面的前提下，为篝火业务服补上更针对性的运行时削峰和观测能力。

### 当前分支状态

- 当前源码目标：`Minecraft 1.21.11`
- API 版本线：`1.21.11-R0.1-SNAPSHOT`
- 当前 Git 分支：`codex/bonfirehearth-1.21.11-test`
- 运行时品牌：`BonfireHearth Core`
- 源码位置：`upstream/Purpur`
- 验证状态：迁移分支已经构建出可运行核心，本地 8.0 炉心运行目录完成过启动到 `Done` 和干净停服烟测。

这个分支是当前开发线，已经不应再把首页说明写成 `1.21.8 RC1`。`1.21.8 RC1` 仍然保留为历史发布候选说明，见 [docs/RELEASE-1.21.8-RC1.md](docs/RELEASE-1.21.8-RC1.md)。

### 1.21.11 线做了什么

- 将 BonfireHearth 炉心迁移到 `1.21.11` 的 Purpur/Paper 上游结构。
- 修复 `1.21.8` 到 `1.21.11` 之间因为包名、类名和 patch 位置变化造成的补丁链漂移。
- 在新上游线上恢复 Bonfire 专属的压力控制、运行时品牌和业务服优化路径。
- 保持源码和补丁可重建交付，而不是只交一个不可追溯的二进制 jar。
- 继续坚持兼容优先，不把当前线描述成 Folia 式深线程重写。

迁移说明与验收边界见 [docs/RELEASE-1.21.11-MIGRATION.md](docs/RELEASE-1.21.11-MIGRATION.md)。

### 项目定位

- 项目代号：`炉心`
- 上游基础：`Purpur`
- 当前目标版本线：`1.21.11`
- 历史发布候选线：`1.21.8 RC1`
- 核心目标：在保持高 Paper/Purpur API 兼容性的同时，提升篝火式重插件大世界的真实承载能力。

### 当前优化范围

- 实体追踪与同步预算。
- 低动态 LivingEntity 发包节流。
- 低优先级空闲 Mob AI 预算。
- 同步调度预算与热点插件诊断。
- 区块发送预算。
- 区块加载与生成准入控制。
- 网络压力诊断。
- 启动保护与暖机压平。
- 低内存观测钩子。
- 面向 Bonfire 业务服的原版自然刷怪链关闭。

### 验收边界

当前上传的 `1.21.11` 分支可以描述为“迁移完成并通过本地启动/停服烟测的开发线”，不要直接说成最终公开发布包。正式发布前仍需要新的发布包命名、校验值、Release 说明，以及更长时间的真实服挂载验证。

### 工作区结构

- `docs/`：发布说明、路线图和设计文档。
- `upstream/Purpur/`：Purpur 上游源码与 BonfireHearth 核心改动。
- `LICENSE`：仓库包装层与文档的 MIT License；上游代码继续保留原许可证和版权声明。

### 开源授权

BonfireHearth 仓库包装层与文档采用 [MIT License](LICENSE)。

`upstream/Purpur/` 中的上游代码继续保留其原始许可证与版权声明；分发或修改源码时，请保留这些既有声明。
