# Asset And Data Standard

## Asset Strategy

项目美术资产服务于展示，不追求大规模内容量。

默认策略：

- 图片类资产可以使用 AI 生成。
- 模型、场景、动画优先使用 Epic 免费资产。
- 暂无合适资产时使用灰盒。
- 关键展示路径可使用少量高质量资产包装。

任何外部资产都必须记录来源、许可和用途。

## Asset Manager And Loading

项目应把资产管理作为工程展示能力之一，而不是只把资产放入 `Content` 目录。实现涉及运行时资产访问时，应优先考虑 UE Asset Manager、Primary Asset、软引用、异步加载和资产生命周期。

推荐原则：

- 使用 `AssetManager` 或等价资产服务统一发现和加载可配置内容，例如英雄、模式、地图规则、Ability set、UI display data 和 Bot 配置。
- 使用 `TSoftObjectPtr`、`TSoftClassPtr` 或 `FSoftObjectPath` 表达可延迟加载的资产依赖。
- 避免让核心 Gameplay 类、GameMode、PlayerState、Ability 或 Subsystem 直接硬引用大量表现资产。
- 区分服务端需要的数据资产与客户端表现资产。Dedicated Server 默认不应加载纯表现用的 Mesh、Texture、Material、VFX、SFX 或 Widget。
- 对首屏、Lobby、Hero select、Match start、Pawn spawn、Ability activation、HUD 打开等路径，明确哪些资产需要预加载，哪些可以异步加载。
- 异步加载必须有失败处理、日志和合理 fallback，不要假设资产一定存在或一定按时加载完成。
- 资产加载策略应避免把卡顿转移到玩家输入、战斗触发或多人加入的关键时刻。

如果临时实现必须使用同步加载或硬引用，应在代码或文档中说明适用范围、原因和后续替换条件。

## Data-Driven Rule

玩法规则必须由数据驱动。C++ 可以实现执行器、验证器和默认 fallback，但不能把设计内容写死为唯一流程。

应数据化的内容：

- Game mode。
- Team count。
- Players per team。
- Bot fill policy。
- Hero pool。
- Spawn rules。
- Objective rules。
- Victory rules。
- Ability set。
- Attribute defaults。
- UI display data。

## GameModeDefinition

默认使用 `GameModeDefinition` 或等价 DataAsset 表达模式规则。

数据应至少描述：

- Mode id。
- Display name。
- Map 或 Map rule。
- Team count。
- Players per team。
- Minimum human players。
- Maximum human players。
- Bot fill policy。
- Allowed hero pool。
- Spawn rules。
- Objective rules。
- Victory rules。

无论实现名称如何，必须保持“模式规则来自数据”的原则。

## Validation

数据资产应有明确验证路径。至少应能发现：

- Team count 小于 2。
- Players per team 小于 1。
- Hero pool 为空。
- Spawn rules 没覆盖所有 Team。
- Bot fill policy 需要 BotProfile 但缺少配置。
- Victory rules 缺失。
- Lobby metadata 无法表达该模式。
- 关键软引用为空或指向不存在的资产。
- Primary Asset id、Asset bundle 或等价加载规则无法覆盖目标英雄、模式、地图或 UI 数据。

验证可以先从 Editor 手动检查和日志警告开始，后续再自动化。

## LFS And Binary Assets

Unreal 二进制资产和常见媒体文件必须走 Git LFS，例如：

- `.uasset`
- `.umap`
- `.fbx`
- `.png`
- `.jpg`
- `.wav`
- `.mp4`

不要把大型二进制资产直接作为普通 Git blob 提交。

## Temporary Assets

临时资产必须能被识别：

- 放在 `Developer` 或明确的 `_Temp` 目录。
- 命名中包含用途或替换条件。
- 不作为长期正式内容依赖。

当临时资产进入正式 Gameplay 路径前，必须确认命名、目录、来源和许可。
