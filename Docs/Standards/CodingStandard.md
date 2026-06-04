# Coding Standard

## General

代码风格以 Epic C++ Coding Standard 为基础，并加入本项目的多人、GAS、数据驱动和 AI 协作约束。

所有代码和配置文本文件必须使用 `UTF-8` 编码。不要因为格式化工具造成大范围无意义 diff。

## C++ Responsibilities

C++ 应负责：

- Dedicated Server 权威规则。
- Replication 和 RPC 边界。
- GAS 基础架构。
- Match Flow。
- OnlineFacade。
- Subsystem。
- 资产加载边界和运行时资产生命周期。
- 数据验证。
- 关键 Gameplay 状态机。

Blueprint 应负责：

- DataAsset 配置。
- UI 组装。
- VFX/SFX 和动画表现。
- 灰盒迭代。
- 设计调参。

不要在 Blueprint 中实现需要服务器权威判断的核心规则，除非 C++ 已提供清晰、安全的调用边界。

## Server Authority

多人玩法默认以 Dedicated Server 为权威。

服务端决定：

- Match start/end。
- Team assignment。
- Spawn/respawn。
- Damage/heal/death。
- Cooldown/cost 是否生效。
- Objective progress。
- Victory result。

客户端不得直接决定权威 Gameplay 结果。客户端可以请求行动，但结果必须由服务端确认。

## Replication And RPC

- Replicated state 必须有明确 owner 和生命周期。
- RPC 命名应表达方向和意图，例如 `ServerRequestCastAbility`、`ClientShowMatchResult`。
- Client-to-server RPC 必须验证输入是否合理。
- 不要复制纯表现数据；表现应由客户端根据权威状态触发。
- 不要为了修复 UI 显示问题而扩大权威状态复制范围。

## GAS

GAS 负责：

- Ability activation。
- Attribute。
- Gameplay Effect。
- Cooldown。
- Cost。
- Buff/Debuff。
- Damage。
- Death state。
- Ability interruption。

非 GAS 类可以请求激活能力或读取状态，但不能重复实现 GAS 已经负责的冷却、消耗、伤害和 Buff 逻辑。

## OnlineFacade

Gameplay、Lobby UI 和 Match Flow 不应直接调用 Steam API。平台相关逻辑必须收敛到 `OnlineFacade` 或等价内部边界。

OnlineFacade 需要隐藏：

- Steam Lobby。
- Friend invite。
- Connection metadata。
- Direct DS fallback。
- 未来 EOS 或其他平台替换。

## Subsystem Guidance

- `GameInstanceSubsystem`：账号、Online 生命周期、跨 World 流程、全局设置。
- `WorldSubsystem`：Match 内服务、Team、Bot、Objective、规则协调。
- `LocalPlayerSubsystem`：本地输入、UI 状态、用户偏好、本地表现。

Subsystem 不应变成万能全局变量。职责不清时，先补设计说明再实现。

## Error Handling And Logs

- 失败路径必须可诊断。
- 日志应包含系统名、关键 id、上下文。
- 不要吞掉 Online、GAS、Replication、Data validation 错误。
- 面向玩家的错误提示和面向开发者的日志应分开。

## Comments

注释用于解释意图、约束和非显然原因，不用于重复代码表面含义。

建议注释场景：

- 服务器权威边界。
- 数据驱动 fallback。
- GAS/Replication 生命周期。
- 临时方案及删除条件。

避免注释：

- 重复函数名。
- 解释显而易见的赋值。
- 用注释掩盖复杂度过高的代码。
