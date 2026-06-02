# Technical Direction

## Engine And Platform

- Engine：Unreal Engine 5.8。
- Language：C++ 为核心，Blueprint 用于配置和表现。
- Initial platform：Windows PC。
- Project module：早期保持单 Runtime 模块 `AscendantArena`。
- Text encoding：所有文本文件统一使用 `UTF-8`。

## Architecture Principles

- Dedicated Server 权威是多人玩法判断标准。
- Gameplay 规则数据驱动，不写死模式规模或胜利条件。
- C++ 负责稳定系统边界，Blueprint 负责内容配置和展示。
- Online 平台能力必须通过内部 `OnlineFacade` 或等价边界访问。
- GAS 负责技能、属性、效果、冷却、消耗、Buff/Debuff、伤害和死亡相关规则。
- Common UI 负责主要 UI 结构和输入适配。
- GameFeature 在核心玩法稳定后再引入，用于英雄、模式包、地图规则包或可选装备包。

## Multiplayer Direction

服务端负责：

- 队伍分配。
- Match state。
- Bot 填充和 Bot 权威行为。
- 目标点、资源、建筑、核心等规则。
- 伤害、治疗、死亡、复活、胜负结算。

客户端负责：

- 输入采集。
- 本地 UI。
- Camera、音频、VFX、动画表现。
- 可预测但不权威的显示反馈。

Listen Server 可以用于本地调试和朋友联机，但不能作为多人正确性的唯一标准。

## Online Direction

Steam 早期目标：

- Steam Overlay。
- Lobby create/find。
- Friend invite。
- Lobby metadata：模式、地图、玩家数、连接类型、连接地址等。

保留直连 Dedicated Server 调试路径。Steam 接入不能让 Gameplay、Lobby UI 或 Match Flow 直接依赖 Steam API。

## Data-Driven Direction

默认通过 `GameModeDefinition` 或等价 DataAsset 表达模式规则。数据至少应能覆盖：

- Mode id。
- Map 或 Map rule。
- Team count。
- Players per team。
- Human player limits。
- Bot fill policy。
- Hero pool。
- Spawn rules。
- Objective rules。
- Victory rules。

代码可以提供验证、默认值和执行逻辑，但不能把 1v1、3v3、5v5 或具体胜利条件写死为唯一流程。

## Module Direction

早期保持单 Runtime 模块：

- 降低 Build.cs 和跨模块依赖复杂度。
- 通过 Source 目录分层表达系统边界。
- 当 GAS、Online、Mode、Hero loop 稳定后，再评估 GameFeature 或插件化。

任何模块拆分、插件化或 GameFeature 迁移都属于架构变更，执行前必须获得用户确认。
