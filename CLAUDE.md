# AscendantArena ClaudeCode Entry

本文件是 ClaudeCode 的项目入口。不要在这里复制完整规范；项目规范以 `Docs/` 下的文档为准。

## Read First

执行任务前按顺序阅读：

1. `Docs/Project/ProjectOverview.md`
2. `Docs/Project/TechnicalDirection.md`
3. `Docs/Standards/CodingStandard.md`
4. `Docs/Standards/NamingAndDirectoryStandard.md`
5. `Docs/Standards/EncodingAndFileStandard.md`
6. `Docs/AI/AIContext.md`

按任务类型补充阅读：

- 资产、数据、Asset Manager、软引用或异步加载：`Docs/Standards/AssetAndDataStandard.md`
- 验证和测试：`Docs/Testing/ValidationStandard.md`

UE C++ 编译任务应使用同一个 `ue-build` skill，并遵循 `Docs/Testing/ValidationStandard.md` 中的构建安全流程。

## Working Rules

- 所有文本文件统一使用 `UTF-8` 编码。
- 只修改用户授权范围内的文件。
- 不要把玩法规则写死在代码里；优先通过 DataAsset 或等价数据源驱动。
- C++ 实现核心逻辑，Blueprint 用于配置、表现和调参。
- 多人逻辑以 Dedicated Server 权威为准。
- 若文档、代码或用户要求冲突，停止相关修改并请用户裁决。

## Validation

代码变更默认需要尝试编译。无法执行 Dedicated Server、Steam、Editor 或多客户端验证时，必须在结果中说明原因和剩余风险。

编译 UE C++ 时，必须通过 `ue-build` 解析项目关联 Engine 并预览构建命令。不要静默切换引擎版本。构建前应明确 `.uproject`、Engine、Target、Platform、Configuration 和实际命令；构建失败后的修复必须先获得用户确认。
