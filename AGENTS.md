# AscendantArena Agent Entry

本文件是 Codex 和通用 AI Agent 的项目入口。它只提供读取顺序和工作边界；完整规范以 `Docs/` 下的规范文档为准。

## Required Reading

在执行任何非简单任务前，先阅读：

1. `Docs/Project/ProjectOverview.md`
2. `Docs/Project/TechnicalDirection.md`
3. `Docs/Standards/CodingStandard.md`
4. `Docs/Standards/NamingAndDirectoryStandard.md`
5. `Docs/Standards/EncodingAndFileStandard.md`
6. `Docs/AI/AIContext.md`

按任务类型补充阅读：

- 资产、DataAsset、Content 目录、Asset Manager、软引用或异步加载变更：`Docs/Standards/AssetAndDataStandard.md`
- 编译、运行、多人或 Steam 验证：`Docs/Testing/ValidationStandard.md`

UE C++ 编译任务应使用本机 Codex skill `ue-build`。该 skill 负责解析 `.uproject` 的 `EngineAssociation`、预览 `Build.bat` 命令、执行 UBT 编译，并在失败后按证据和 KB 流程处理。

## Project Rules

- 项目使用 Unreal Engine 5.8，主模块为 `AscendantArena`。
- 文档、代码、配置等文本文件统一使用 `UTF-8` 编码。
- C++ 负责核心逻辑，Blueprint 负责配置、表现和迭代调参。
- 多人玩法必须以 Dedicated Server 权威为默认判断标准。
- 玩法规则必须数据驱动，不允许把队伍大小、英雄池、出生点、胜利条件、Bot 填充策略写死在代码路径中。
- AI 默认只修改任务授权范围内的文件。

## Conflict Handling

如果用户要求、代码事实、`AGENTS.md`、`CLAUDE.md` 或 `Docs/` 规范互相冲突：

1. 停止相关修改。
2. 明确列出冲突来源。
3. 说明可能影响。
4. 等待用户裁决。

不要自行选择其中一个规则继续实现。

## Change Safety

执行以下操作前必须先获得用户确认：

- 超出任务授权范围的修改。
- 违反既定规范的实现。
- 批量格式化。
- 大规模重命名或移动文件。
- 修改 C++ 模块边界、Build.cs 依赖、插件结构或 GameFeature 结构。
- 删除文档、资产、Source、Config 或 Content 文件。

## Validation

代码任务默认至少尝试编译并报告结果。无法验证 Dedicated Server、Steam、多客户端或 Editor 场景时，必须明确说明限制。

涉及 UE C++ 编译时，优先使用 `ue-build` skill。不要静默切换 Engine，不要在未经用户确认时修复 `.Build.cs`、`.Target.cs`、`.uproject`、插件、SDK、环境变量或引擎文件。
