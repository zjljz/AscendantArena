# Project Overview

## Purpose

`AscendantArena` 是一个基于 Unreal Engine 5.8 的 C++ MOBA / Hero Arena 作品集项目。项目目标不是制作商业级完整美术内容，而是用可运行、可解释、可扩展的工程成果展示通用 UE 全栈能力。

重点展示方向：

- Gameplay loop：英雄、技能、目标点、胜负流程。
- Multiplayer engineering：Dedicated Server、Replication、多人状态同步。
- Systems design：GAS、OnlineFacade、Subsystem、数据驱动规则。
- Asset management：Asset Manager、软引用、异步加载、预加载和运行时资产生命周期。
- UI and presentation：Common UI、HUD、菜单、结果展示。
- Tooling and workflow：文档、验证流程、AI 协作、打包说明。

## Product Direction

项目类型是 MOBA / Hero Arena。默认展示目标可以接近 5v5，但实现不能写死 5v5。所有模式规模、队伍数量、英雄池、出生规则、目标规则和胜利条件都必须来自数据配置。

首要目标是建立一个可以被招聘方快速理解的工程项目：

- 能运行。
- 能说明架构选择。
- 能展示网络、GAS、UI、数据驱动和工具链能力。
- 能让第三方开发者或 AI 通过文档继续实现功能。

## Scope Priorities

优先级从高到低：

1. 稳定的多人核心流程。
2. 数据驱动的玩法规则。
3. 可展示的英雄技能和 UI。
4. 可维护的资产管理和加载流程。
5. 可复用的工程规范和验证流程。
6. 少量有代表性的视觉包装。

美术资产不是项目核心竞争点。图片类资产可以使用 AI 生成；模型、场景、动画优先使用 Epic 免费资产或保持灰盒。

## Non Goals

- 不追求商业 MOBA 的完整英雄数量、完整美术品质或大规模内容量。
- 不在早期实现完整匹配系统、账号系统、排行榜或商业化功能。
- 不为了快速演示而牺牲 Dedicated Server 权威、数据驱动和可维护性。

## Source Of Truth

项目规范以以下文件为主：

- `Docs/Project/ProjectOverview.md`
- `Docs/Project/TechnicalDirection.md`
- `Docs/Standards/*`
- `Docs/AI/AIContext.md`
- `Docs/Testing/ValidationStandard.md`

如果入口文件、代码现状、项目规范或用户要求互相冲突，AI 必须列出冲突并交由用户裁决。
