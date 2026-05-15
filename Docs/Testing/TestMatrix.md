# Test Matrix

## Goal

Track the minimum tests needed to keep AscendantArena reviewable as a Dedicated Server, Steam, GAS, and NvN multiplayer project.

## Scope

This matrix starts as a manual checklist. Automated tests and scripts should be added as systems become stable.

## Phase 0: Baseline

- `git status` works from the project root.
- `.gitignore` excludes Unreal generated output and local IDE state.
- Git LFS tracks `.uasset`, `.umap`, and common binary asset formats.
- Unreal Build Tool can discover Game, Editor, and Server targets.
- `Docs/` contains architecture, roadmap, AI workflow, and testing documents.

## Dedicated Server

- Start one Dedicated Server on the test map.
- Connect two local clients by direct address.
- Verify players join, receive PlayerState/GameState replication, and can transition through the intended placeholder flow.
- Later: run 1 DS + 10 client/bot slots for the default 5v5 showcase.

## Steam Online

- Verify Steam Overlay is available in a development client.
- Create and find a Steam Lobby.
- Invite a Steam friend and join from the invite.
- Store and read lobby metadata for mode id, map id, player count, team size, DS/LS connection type, and connection address.
- Confirm direct DS connection still works when Steam is unavailable.

## GAS

- Verify cooldown, cost, damage, buff/debuff, death, respawn, and ability interruption under server authority.
- Verify clients cannot apply damage or bypass cooldowns locally.
- Verify ability grants come from data-defined ability sets.

## NvN Mode Rules

- Run 1v1, 3v3, and 5v5 presets without C++ changes.
- Verify team assignment, spawn selection, hero pool filtering, and bot fill.
- Verify invalid mode data produces warnings or validation failures.

## GameFeature

- Enable and disable a hero feature.
- Verify hero list changes based on feature state.
- Verify ability assets are loaded and granted only when their feature is active.

## Packaging

- Build Development Client.
- Build Development Server.
- Build Shipping Client.
- Record exact commands and output locations.

## Acceptance Criteria

- Each implemented phase has at least one repeatable verification path.
- Manual gaps are marked clearly until they become automated.
- Test results are documented when a phase is accepted.

## Next Tasks

- Add exact UBT command lines after engine path and target discovery are confirmed.
- Add scripts for DS/client local launch once Phase 1 begins.
