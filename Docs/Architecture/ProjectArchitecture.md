# AscendantArena Project Architecture

## Goal

Define the project-level architecture for a UE5.8 C++ multiplayer Hero Arena that prioritizes Dedicated Server correctness, early Steam connectivity, GAS combat, data-driven configuration, and AI-assisted development.

## Scope

This document covers architectural boundaries and implementation order. It does not define individual hero abilities, map layout, art direction, or final production deployment.

## Current Baseline

- UE version: 5.8 Launcher association.
- Project type: C++ Runtime module named `AscendantArena`.
- Current gameplay code: module bootstrap only.
- Initial target platform: Windows PC.
- Default showcase mode: 5v5, implemented as configurable NvN rules rather than hard-coded team size.

## Server Authority

- Dedicated Server is the primary runtime for combat, team assignment, bot control, match state, damage, death, respawn, score, and victory resolution.
- Listen Server is supported as a supplemental local testing and friend-play path, not the authority model used to judge correctness.
- Clients own input collection, local prediction-friendly presentation, UI, camera, audio, and cosmetic feedback.
- Gameplay code must assume the server is authoritative even when running in Listen Server.

## Online Boundary

- Gameplay, lobby UI, and match flow code must call an internal `OnlineFacade` boundary rather than Steam APIs directly.
- Phase 1 uses Steam early for Overlay, Lobby, friend invite, and connection metadata.
- Direct IP or Null-style connection remains available for Dedicated Server debugging when Steam introduces unrelated platform failures.
- EOS is a later implementation behind the same facade and must not reshape gameplay code.

## GAS Boundary

- Gameplay Ability System owns hero abilities, basic attacks, attributes, cooldowns, costs, buffs, debuffs, damage, death state, and ability interruption rules.
- Heroes receive abilities and effects through data-defined ability sets.
- Raw gameplay classes may request ability activation or read replicated state, but they should not duplicate GAS-owned cooldown, damage, or buff logic.

## GameFeature Boundary

- GameFeature modules are introduced after the first GAS hero lifecycle is stable.
- Heroes, game modes, map rule packs, and optional equipment packs can become feature-owned content.
- Feature activation must update discoverable hero/mode data without hard-coded gameplay lists.

## Subsystems

- `GameInstanceSubsystem`: account/session facade, Online lifecycle, persistent settings, and cross-world flow.
- `WorldSubsystem`: match rules, team assignment, bot fill, resource-point orchestration, and in-match services.
- `LocalPlayerSubsystem`: input mapping, UI state, local preferences, and client-only presentation services.

## Data-Driven Rules

- Hero definitions, ability sets, mode rules, team sizes, bot profiles, equipment, spawn waves, resource points, and victory rules are configured through assets/tables/tags rather than hard-coded constants.
- `GameModeDefinition` is the source of truth for NvN configuration.
- Gameplay Tags should be named consistently before wide content creation begins.

## Required Plugin And Module Direction

- Phase 0 records the plugin list and keeps gameplay code minimal.
- Phase 1 prepares networking and Online modules.
- Phase 2 introduces GAS dependencies and the first hero loop.
- Phase 3+ introduces GameFeatures and modular gameplay content.

Expected plugin/module families:

- Enhanced Input
- Gameplay Ability System
- Gameplay Tags
- Gameplay Tasks
- Common UI
- Online Subsystem
- Online Subsystem Steam
- Game Features
- Modular Gameplay

## Acceptance Criteria

- The architecture explains server/client responsibility, OnlineFacade boundaries, GAS ownership, GameFeature timing, subsystem roles, and data-driven rules.
- Steam can be planned early without forcing business logic to depend directly on Steam APIs.
- NvN team sizing is treated as mode data, with 5v5 only as the default showcase configuration.

## Next Tasks

- Create the initial `GameModeDefinition` design.
- Add the Dedicated Server target.
- Define Phase 1 OnlineFacade interfaces before implementing Steam lobby behavior.
