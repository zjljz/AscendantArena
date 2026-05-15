# AI Collaboration Workflow

## Goal

Define how AI tools may contribute to AscendantArena without losing reviewability, build stability, or architectural intent.

## Scope

This applies to GPT/Codex, GLM, ClaudeCode, and any other assistant used to inspect, generate, refactor, or review project work.

## Responsibilities

- GPT/Codex: architecture decisions, critical C++ design, GAS/Online/Dedicated Server review, bug triage, final acceptance criteria.
- GLM/ClaudeCode: long-context scanning, bulk implementation, documentation drafts, repetitive refactors, data asset/table generation.
- Human owner: final product direction, asset choices, scope tradeoffs, commits, and external account credentials.

## Required Task Packet

Every AI execution task must include:

- Goal.
- Current context.
- Allowed files or directories.
- Explicit out-of-scope areas.
- Expected changes.
- Validation commands.
- Rollback instructions.
- Documentation updates required.

## Modification Rules

- Do not let an AI edit unrelated files.
- Do not mix architecture changes, gameplay changes, and formatting sweeps in the same task.
- Large GLM/ClaudeCode changes require GPT/Codex review before being treated as accepted.
- AI-generated gameplay code must compile and must be tested in the expected DS/client scenario before it is considered complete.
- AI-generated docs must match current code and must not invent implemented features.

## Review Checklist

- Does the change preserve server authority?
- Does gameplay code avoid direct Steam dependencies?
- Does GAS own ability, cooldown, cost, buff, damage, and death behavior where applicable?
- Is team size or mode behavior data-driven instead of hard-coded?
- Are generated assets and binary files tracked through LFS?
- Are test commands and limitations documented?

## Standard Prompt Template

```text
Goal:
Context:
Allowed modification scope:
Out of scope:
Implementation requirements:
Validation commands:
Expected output:
Rollback plan:
Documentation updates:
```

## Acceptance Criteria

- Every non-trivial AI task can be reviewed from its task packet.
- Every code task has validation commands.
- Every architectural or behavioral change updates relevant docs.

## Next Tasks

- Create per-phase task cards under `Docs/Tasks/` as implementation begins.
- Add postmortems under `Docs/Postmortems/` for major failures or reversions.
