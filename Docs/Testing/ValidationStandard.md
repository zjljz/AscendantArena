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
- 不依赖旧 Docs 作为事实来源。
- 新文档之间没有明显冲突。
- 文档声明 `UTF-8` 编码要求。

## C++ Build Validation

默认优先验证：

- Editor target 编译。
- Game target 编译。
- Server target 编译。

具体命令可以根据本机 UE 安装路径调整。报告时必须写明实际运行的命令或说明未运行原因。

## Editor Validation

涉及资产、Blueprint、UI、Map、DataAsset 时，建议验证：

- Editor 可打开项目。
- 相关 Blueprint 无编译错误。
- 相关 DataAsset 可加载。
- Test map 或目标 map 可打开。

如果无法打开 Editor，需要明确说明。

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
