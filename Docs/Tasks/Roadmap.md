# AscendantArena Roadmap

## Goal

Track the implementation path for a UE5.8 C++ multiplayer Hero Arena portfolio project, focused on Dedicated Server, Steam friend play, GAS, data-driven NvN rules, GameFeatures, and documented AI collaboration.

## Scope

This roadmap is phase-level. Each major system should receive a small design note before implementation.

## Phase 0: Documentation And Engineering Baseline

- Create `Docs/` architecture, task, AI workflow, and testing documents.
- Initialize Git and Git LFS with Unreal-safe ignore rules.
- Add Dedicated Server target.
- Record required plugin and module direction.
- Do not implement gameplay code in this phase.

Acceptance:

- Docs exist and link to next tasks.
- Git status works.
- Unreal generated directories are ignored.
- LFS tracks Unreal binary assets.
- Game, Editor, and Server targets are discoverable.

## Phase 1: Dedicated Server And Early Steam Skeleton

- Launch Dedicated Server and connect local clients by direct address.
- Add early `OnlineFacade` interface and Steam implementation boundary.
- Verify Steam Overlay, Lobby create/find, friend invite, and lobby metadata.
- Keep direct connection available as the debugging fallback.

Acceptance:

- 1 DS + 2 clients can join a test map.
- Steam Lobby can carry mode/map/player count/connection metadata.
- Gameplay code does not call Steam APIs directly.

## Phase 2: GAS Single Hero Loop

- Add GAS dependencies and base hero ability architecture.
- Implement attributes, ability sets, input tags, cooldowns, costs, damage, death, and respawn.
- Build one complete hero loop under server authority.

Acceptance:

- Server decides damage, death, respawn, cooldowns, and costs.
- Two connected clients see replicated combat state correctly.
- Ability grant comes from data, not hard-coded pawn setup.

## Phase 3: NvN Data-Driven Mode

- Implement `GameModeDefinition` and related validation.
- Support 1v1, 3v3, and 5v5 presets.
- Add team assignment, bot fill, spawn selection, hero pool, and victory rule data.

Acceptance:

- Changing team size or bot policy does not require C++ edits.
- Underfilled 5v5 tests can be completed with bots.
- Invalid mode data produces clear warnings or validation failures.

## Phase 4: GameFeature Modularization

- Move heroes, mode packs, map rule packs, and optional equipment packs into GameFeature-owned content.
- Make feature activation affect discoverable content.
- Keep core runtime stable when a feature is disabled.

Acceptance:

- Enabling/disabling a hero feature changes hero availability.
- Ability grants and assets resolve only when the feature is active.
- Missing feature content fails gracefully during development.

## Phase 5: 5v5 Graybox Playable Loop

- Complete three heroes, bots, resource points, defensive cores, HUD, scoreboard, and match results.
- Make 5v5 the default showcase preset while keeping NvN support.

Acceptance:

- A full match can start, progress, end, and show results.
- Player shortage can be covered by bot fill.
- DS remains authoritative for objectives and combat.

## Phase 6: Portfolio Hardening

- Add automation tests, latency tests, replay/logging/debug panels, profiling notes, and packaging docs.
- Build Development Client, Development Server, and Shipping Client.
- Write postmortems for major networking, GAS, Online, and AI-assisted development issues.

Acceptance:

- A recruiter or reviewer can build, run, and understand the project from repo docs.
- Known limitations and future work are explicit.

## Phase 7: Optional Extensions

- EOS implementation behind OnlineFacade.
- Cloud Dedicated Server and containerization.
- More heroes and editor tooling.
- UE AI/MCP-driven data and asset validation tools.

## Next Tasks

- Complete Phase 0 baseline.
- Draft Phase 1 OnlineFacade design before writing Steam code.
- Draft Phase 2 GAS hero design before adding gameplay classes.
