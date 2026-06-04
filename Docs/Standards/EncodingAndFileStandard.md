# Encoding And File Standard

## Encoding

所有文本文件统一使用 `UTF-8` 编码。

适用范围包括但不限于：

- `.h`
- `.cpp`
- `.cs`
- `.ini`
- `.json`
- `.md`
- `.uproject`
- `.uplugin`
- `.bat`
- `.ps1`
- `.py`

不得提交使用 ANSI、GBK、UTF-16 或其他编码的项目文本文件。

## Line Endings

建议使用 LF。若 Unreal Editor、Visual Studio、Rider 或 Windows 工具生成 CRLF，允许保留，但不要在无业务修改时批量转换换行。

禁止为了格式洁癖进行大范围换行 churn。

## File Format

- Markdown 文档使用 `.md`。
- JSON 文件必须保持有效 JSON。
- Unreal `.ini` 配置应避免无关重排。
- C++ 文件应遵循 Unreal Header Tool 要求。

## Generated And Local Files

不要提交以下目录或文件：

- `Binaries/`
- `Intermediate/`
- `Saved/`
- `DerivedDataCache/`
- `Build/`
- `.vs/`
- `.idea/`
- `.codex/`
- `.claude/`
- `.mcp.json`
- 本地日志、崩溃转储、个人 IDE 状态。

根目录的 `AGENTS.md` 和 `CLAUDE.md` 是项目文档入口，应提交；`.codex/` 和 `.claude/` 目录仍然视为本地工具状态。

## AI Runtime Data

允许存在项目级 AI 运行时目录：

```text
AI/ue-build-skill/
  state.json
  references/build-error-kb.md
```

该目录用于 `ue-build` skill 记录项目构建选择和可复用构建错误知识。`state.json` 可以由 `ue-build` 在构建选择确认后更新；`build-error-kb.md` 只有在用户批准后才能新增或修改。

不要把本机 skill 安装目录中的脚本或参考资料复制进项目，除非用户明确要求。Skill 安装目录是只读工具来源，项目运行时数据才放在 `AI/ue-build-skill/`。

## Formatting

不要在同一次变更中混合：

- 业务逻辑修改。
- 大规模格式化。
- 文件移动。
- 命名重构。

如果必须批量格式化或批量重命名，需要先说明范围、原因和风险，并获得用户确认。

## Deletion

删除以下内容前必须获得用户确认：

- Source 文件。
- Config 文件。
- Content 资产。
- Docs 文档。
- Plugin。
- Build 或工具脚本。

删除任何项目文档前都必须先获得用户确认。
