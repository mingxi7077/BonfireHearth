# BonfireHearth 1.21.11 Migration Line

本文记录 `codex/bonfirehearth-1.21.11-test` 分支的当前说明口径。它用于替代根 README 中过时的 `1.21.8 RC1` 当前版本说法，但不删除 `1.21.8 RC1` 的历史发布记录。

## 当前结论

- 当前源码目标：Minecraft `1.21.11`
- API 版本线：`1.21.11-R0.1-SNAPSHOT`
- 分支：`codex/bonfirehearth-1.21.11-test`
- 运行时品牌：`BonfireHearth Core`
- 本地运行目录：`8.0正式服核心-炉心`
- 验证状态：已构建可运行核心，已完成本地启动到 `Done` 与干净 `stop` 烟测

## 本轮迁移做了什么

- 拉起 `1.21.11` 上游 Purpur/Paper 结构。
- 修复 `1.21.8` 旧补丁在 `1.21.11` 上的路径、类名和 patch 上下文漂移。
- 恢复 BonfireHearth 的运行时品牌、网络压力诊断、实体/区块/调度预算和业务服优化方向。
- 保留 patch-backed 源码交付方式，确保后续可以继续重建和追踪，而不是只维护运行目录 jar。

## 不能夸大的地方

- 这不是新的正式 Release 包，还缺少公开发布名、SHA256 和 Release 页面。
- 这不是 Folia 式深线程改造，当前路线仍是 Purpur/Paper 兼容优先的运行时削峰。
- 当前 smoke 证明“能启动、能停服、核心 jar 可运行”，不等于已经完成长时间正式服压测。

## 后续发布前建议

1. 重新生成正式发布包名，例如 `BonfireHearth-Core-1.21.11-migration.1-mojmap.jar`。
2. 记录 SHA256、构建命令、Git 提交和运行目录。
3. 做至少一轮真实插件栈长时间挂载验证。
4. 把验证日志、回滚方案和已知风险补进 Release 文档。
