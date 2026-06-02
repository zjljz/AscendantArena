# AI Context

## Purpose

本文定义 Codex、ClaudeCode 和其他 AI 工具如何读取项目、修改文件、处理冲突和报告验证结果。

`AGENTS.md` 和 `CLAUDE.md` 是入口；本文件是 AI 协作规则的主要来源。

## Reading Order

AI 在执行非简单任务前必须读取：

1. `Docs/Project/ProjectOverview.md`
2. `Docs/Project/TechnicalDirection.md`
3. `Docs/Standards/CodingStandard.md`
4. `Docs/Standards/NamingAndDirectoryStandard.md`
5. `Docs/Standards/EncodingAndFileStandard.md`
6. `Docs/AI/AIContext.md`

按任务补充：

- 资产和数据：`Docs/Standards/AssetAndDataStandard.md`
- 验证：`Docs/Testing/ValidationStandard.md`

旧 Docs 内容不再作为事实来源。若旧文档仍存在，除非用户明确要求，否则不要引用它们作为规范依据。

## Modification Boundary

AI 默认只能修改用户授权范围内的文件。

需要用户确认的行为：

- 超出授权范围。
- 违反规范。
- 批量格式化。
- 大规模移动或重命名文件。
- 删除文件。
- 修改模块边界、插件结构、GameFeature 结构。
- 引入新第三方依赖。

## Conflict Policy

如果出现以下冲突，AI 必须停止相关修改：

- 用户要求与项目规范冲突。
- 代码现状与项目规范冲突。
- `AGENTS.md`、`CLAUDE.md` 与 Docs 冲突。
- 新旧 Docs 冲突。
- 实现需求与 Dedicated Server 权威或数据驱动原则冲突。

报告格式：

```text
发现冲突：
- 来源 A：
- 来源 B：
- 影响：
- 建议裁决点：
```

在用户裁决前，不要自行选择一个规则继续实现。

## Default Implementation Bias

AI 应默认选择：

- 数据驱动优先。
- Server authority 优先。
- 小范围修改优先。
- 清晰命名优先。
- 可编译优先。
- 文档与代码同步优先。

不要为了一次性完成更多功能而扩大修改范围。

## Output Expectations

完成任务时应说明：

- 修改了哪些文件。
- 实现了哪些行为。
- 运行了哪些验证。
- 哪些验证无法执行。
- 剩余风险或需要用户确认的事项。

不要声称未验证的功能已经工作。

## Tool-Specific Notes

Codex：

- 适合架构判断、代码实现、审查、验证和文档维护。
- 修改前应检查当前文件状态，避免覆盖用户改动。

ClaudeCode：

- 适合长上下文阅读、批量草稿、重复性实现和文档初稿。
- 大范围生成后需要 Codex 或人工复核，确认没有违反项目边界。
