# Game Mode Data Model

## Goal

Define the minimum data model for configurable NvN Hero Arena modes, with 5v5 as the default showcase configuration and 1v1/3v3 supported for testing and iteration.

## Scope

This document defines mode-level data and validation expectations. It does not define final C++ structs, asset paths, UI layout, or hero-specific balance.

## Core Concept

`GameModeDefinition` is the authoritative configuration asset for a match rule set. Gameplay code should read mode data instead of hard-coding 3v3, 5v5, spawn counts, victory conditions, or bot fill policy.

## Required Fields

- Mode id and display name.
- Map or map rule reference.
- Team count.
- Players per team.
- Minimum human players to start.
- Maximum human players.
- Bot fill policy.
- Allowed hero pool.
- Spawn rules.
- Resource point rules.
- Defensive core rules.
- Match time and overtime policy.
- Victory condition rules.

## Team Rules

- Default showcase configuration is 2 teams with 5 players per team.
- Smaller development presets should include 1v1 and 3v3.
- Team assignment must support humans first, then bots if enabled.
- Spawn selection must be derived from team id and mode/map rules, not from fixed player indices.

## Bot Fill Rules

Bot fill should be mode data so tests can run without requiring ten local clients.

Policies:

- Disabled: only human players are used.
- FillToEvenTeams: add bots until active teams have equal size.
- FillToConfiguredTeamSize: add bots until each team reaches `PlayersPerTeam`.

Bot behavior should reference `BotProfile` data for difficulty, targeting preference, ability use, and lane/objective priority.

## Hero Pool

- Mode data defines which heroes are legal.
- GameFeature-provided heroes become available only when their feature is active.
- Hero selection must reject unavailable or duplicate-locked heroes according to mode rules.

## Victory Rules

The first playable loop uses defensive core destruction as the primary victory condition.

Optional later rules:

- Score limit.
- Timed match with score tiebreaker.
- Resource objective dominance.
- Surrender or early termination.

## Validation

Mode data should be rejected or warned on when:

- Team count is less than 2.
- Players per team is less than 1.
- Maximum players does not equal or exceed minimum players.
- Bot fill requires profiles that are missing.
- Hero pool is empty.
- Spawn rules do not cover every team.
- Victory rules are missing.

## Acceptance Criteria

- 1v1, 3v3, and 5v5 can be represented without changing gameplay code.
- Bot fill can be enabled or disabled per mode.
- Steam lobby metadata can expose the mode id, map id, team size, player counts, and DS/LS connection type.

## Next Tasks

- Convert this model into C++/DataAsset definitions during the NvN data phase.
- Define Gameplay Tag naming for mode, team, hero, ability, and objective categories.
- Add automated data validation once the first assets exist.
