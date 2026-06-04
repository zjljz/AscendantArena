# Validation Standard

## Purpose

本文定义 AscendantArena 的默认验证标准。项目是 UE5.8 多人作品集项目，验证必须覆盖编译、Editor、Dedicated Server、Steam 和多人场景的不同风险层级。

## Default Requirement

代码变更默认至少尝试编译。

无法执行某类验证时，必须说明：

- 未执行的验证。
- 原因。
- 可能风险。
- 建议后续验证方式。

## Documentation-Only Changes

文档变更至少检查：

- 文件路径正确。
- Markdown 可读。
- 不依赖规范文件清单之外的文档作为事实来源。
- 规范文档之间没有明显冲突。
- 文档声明 `UTF-8` 编码要求。

## C++ Build Validation

默认优先验证：

- Editor target 编译。
- Game target 编译。
- Server target 编译。

具体命令可以根据本机 UE 安装路径调整。报告时必须写明实际运行的命令或说明未运行原因。

## UE Build Skill

Codex 或 ClaudeCode 进行 UE C++ 编译时，优先使用同一个 skill `ue-build`。

`ue-build` 的默认范围：

- 只执行 C++ 编译。
- 通过项目关联的 Unreal Engine 调用 `Engine/Build/BatchFiles/Build.bat`。
- 不默认 cook、package、BuildCookRun 或编译完整引擎。

构建前必须预览：

- `.uproject`。
- 项目运行时目录：`AI/ue-build-skill/`。
- 状态文件：`AI/ue-build-skill/state.json`。
- 项目 KB：`AI/ue-build-skill/references/build-error-kb.md`。
- Engine 路径和置信度。
- Target name。
- Target type。
- Platform。
- Configuration。
- 完整 `Build.bat` 命令。

默认构建选择：

- 用户指定优先。
- 否则读取有效的 `AI/ue-build-skill/state.json`。
- 否则默认 `Development Editor` / `Win64`。

禁止行为：

- 静默切换到非项目关联 Engine。
- 在 Engine 解析不明确时继续构建。
- 未经用户确认修复代码、`.Build.cs`、`.Target.cs`、`.uproject`、`.uplugin`、SDK、环境变量、项目设置或引擎文件。

构建失败时，报告至少包含：

- 实际命令。
- `.uproject`。
- Engine 路径。
- Target / Configuration / Platform。
- Exit code。
- 第一个有意义的 compiler 或 UBT error。
- 相关文件和行号。

修复流程：

1. 查询项目 KB：`AI/ue-build-skill/references/build-error-kb.md`。
2. 如果项目 KB 不存在，只将 skill 安装目录的 starter KB 作为只读参考。
3. 提出批量修复计划，列出可能触碰的文件或环境区域。
4. 等待用户批准。
5. 获批后再修改和重建。

当失败被修复且后续构建成功时，AI 应判断是否值得把问题写入项目 KB。只有错误签名稳定、根因清晰、修复模式可复用且不是一次性项目私有问题时，才建议新增 KB 条目；写入 KB 前必须获得用户确认。

## Editor Validation

涉及资产、Blueprint、UI、Map、DataAsset 时，建议验证：

- Editor 可打开项目。
- 相关 Blueprint 无编译错误。
- 相关 DataAsset 可加载。
- 关键软引用和 Primary Asset id 可解析。
- 异步加载路径有失败日志或 fallback。
- Test map 或目标 map 可打开。

如果无法打开 Editor，需要明确说明。

## Asset Loading Validation

涉及 Asset Manager、软引用、Primary Asset、预加载或异步加载时，建议验证：

- 目标资产能通过配置的加载路径解析。
- 异步加载完成前不会访问未加载对象。
- 加载失败时有可诊断日志和安全 fallback。
- Dedicated Server 不加载纯客户端表现资产。
- 关键流程没有新增明显同步加载卡顿点。

## Dedicated Server Validation

涉及多人规则时，建议验证：

- Dedicated Server 可启动。
- 至少一个 Client 可连接。
- 涉及的 Replication 状态在 Client 可见。
- 服务端日志无关键错误。

涉及 Match Flow、Team、Bot、Objective、Victory 的变更，应优先考虑 Dedicated Server 验证。

## Steam Validation

涉及 Steam 或 OnlineFacade 时，建议验证：

- Steam Overlay 可用。
- Lobby 可创建。
- Lobby 可搜索或加入。
- Friend invite 可触发。
- Lobby metadata 正确写入和读取。
- Steam 不可用时直连 DS fallback 仍可用于调试。

无法验证 Steam 时，不能声称 Steam 功能完成。

## GAS Validation

涉及 GAS 时，建议验证：

- Ability 可授权和激活。
- Cooldown 生效。
- Cost 生效。
- Attribute 正确变化。
- Gameplay Effect 正确应用和移除。
- Damage/death/respawn 由服务端决定。
- Client 无法本地绕过权威规则。

## Report Format

建议结果报告：

```text
Validation:
- Ran:
  - <command or scenario>
- Passed:
  - <observed result>
- Not run:
  - <validation>: <reason>
- Risk:
  - <remaining risk>
```

验证报告应真实、具体，不要用“应该可以”代替实际结果。
