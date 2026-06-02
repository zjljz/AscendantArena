# Naming And Directory Standard

## General Naming

命名应优先可读、可搜索、可被 AI 理解。使用英文命名代码、资产、目录和 Gameplay Tags。文档正文可以中文为主。

不要使用模糊缩写。允许常见 UE 缩写，例如 `ASC`、`GAS`、`HUD`、`UI`、`DS`。

## C++ Naming

遵循 Unreal C++ 类型前缀：

- `A`：Actor。
- `U`：UObject。
- `F`：Struct。
- `E`：Enum。
- `I`：Interface。
- `S`：Slate widget。

项目类名应表达领域和职责，例如：

- `AArenaGameMode`
- `AArenaPlayerState`
- `UHeroAbilitySet`
- `UGameModeDefinition`
- `UOnlineFacadeSubsystem`

布尔变量使用清晰语义，例如 `bIsDead`、`bCanRespawn`、`bUseBotFill`。

## Asset Prefixes

使用常见 UE 资产前缀：

- `BP_`：Blueprint Actor 或通用 Blueprint。
- `WBP_`：Widget Blueprint。
- `DA_`：DataAsset。
- `DT_`：DataTable。
- `GA_`：Gameplay Ability。
- `GE_`：Gameplay Effect。
- `GC_`：Gameplay Cue。
- `IA_`：Input Action。
- `IMC_`：Input Mapping Context。
- `M_`：Material。
- `MI_`：Material Instance。
- `T_`：Texture。
- `SK_`：Skeletal Mesh。
- `SM_`：Static Mesh。
- `ABP_`：Animation Blueprint。
- `NS_`：Niagara System。
- `SFX_`：Sound Effect。
- `BGM_`：Background Music。

示例：

- `DA_Mode_Arena_5v5`
- `GA_HeroKnight_PrimarySlash`
- `GE_Buff_Haste`
- `WBP_HUD_Match`

## Content Layout

`Content` 采用功能包组织，便于未来迁移到 GameFeature。

建议结构：

```text
Content/
  Core/
  Heroes/
  Modes/
  Maps/
  UI/
  Audio/
  Art/
  Developer/
```

规则：

- `Core` 放稳定共享资产和基础配置。
- `Heroes/<HeroId>` 放该英雄相关能力、表现、配置和临时展示资产。
- `Modes/<ModeId>` 放模式规则和模式专属 UI/配置。
- `Maps/<MapId>` 放地图和地图规则。
- `Developer` 只放个人实验内容，不作为正式内容依赖。

不要按纯资产类型堆放所有内容，例如把所有 Blueprint 都放进一个全局 `Blueprints` 目录。

## Source Layout

早期保持单 Runtime 模块 `AscendantArena`，在模块内按领域分目录：

```text
Source/AscendantArena/
  Core/
  Online/
  Gameplay/
  GAS/
  Modes/
  Heroes/
  UI/
  AI/
  Data/
```

目录表达职责边界，不代表必须立即创建所有目录。新增目录前应有实际代码需要。

## Gameplay Tags

Gameplay Tags 使用英文层级，先定义核心顶层：

- `Ability`
- `Input`
- `State`
- `Team`
- `Mode`
- `Objective`
- `UI`
- `Damage`
- `GameplayCue`

示例：

- `Ability.Hero.Knight.Primary`
- `Input.Ability.Primary`
- `State.Dead`
- `Team.Red`
- `Mode.Arena`
- `Objective.Core`
- `Damage.Physical`
- `GameplayCue.Hit.Melee`

不要在不同系统中为同一概念创建多个近义标签。新增顶层标签前必须确认没有现有分类可用。

## Maps And Modes

Map id、Mode id、DataAsset 名称应保持一致，便于 Lobby metadata、日志和配置引用。

示例：

- Map id：`Arena_Test`
- Map asset：`L_Arena_Test`
- Mode id：`Arena_5v5`
- Mode data：`DA_Mode_Arena_5v5`

即使默认展示目标是 5v5，也不得让代码只支持 5v5。
