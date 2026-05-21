---
name: personal-obsidian-kb
description: Use when the user asks about Obsidian, a personal knowledge base, vault seeding, durable project memory, open loops, current project dashboards, or preserving reusable context across Codex sessions.
---

# Personal Obsidian KB

Use the user's Obsidian vault as a proactive, human-readable knowledge base for Codex work.

## Setup Assumptions

- Vault: ask once for the active Obsidian vault path if it is not already known.
- Optional Git repo: use the vault's Git remote if present; do not invent one.
- Start here when present: `AGENTS.md`, `wiki/index.md`, `agent/operating-rules.md`, `agent/open-loops.md`, `current.md`, `lessons.md`.

## Core Pattern

1. Read `AGENTS.md` first when it exists, then `wiki/index.md` when it exists.
2. For active project work, prefer the project-local `current.md` in the relevant repo or project folder when one exists. Use root `current.md` as a cross-project dashboard.
3. Read the smallest relevant project, entity, decision, workflow, or analysis notes before acting.
4. Add durable knowledge back to the vault when work produces reusable context.
5. Keep updates concise, dated, and linked to evidence.
6. Commit and push intentional KB updates when practical and when the user wants the vault synced through Git.

## What To Capture

- Project status, blockers, next actions, and decisions.
- Repeatable workflows, commands, local paths, and setup notes.
- User preferences, corrections, operating rules, and recurring constraints.
- Important repos, automations, account surfaces, browser/app surfaces, and verification results.
- Useful research synthesis or answers that should survive chat.
- Regression or fix notes with symptom, cause, fix, verification proof, and failed approaches when useful.

## Suggested Vault Structure

- `raw/`: immutable source material or lightly cleaned imports.
- `wiki/`: synthesized, interlinked knowledge written for future use.
- `wiki/index.md`: navigation front door.
- `wiki/log.md`: chronology of ingests, decisions, and important maintenance.
- `wiki/analyses/`: reusable answers or analysis that do not fit a project note.
- `projects/`: project pages and project-local context.
- `agent/open-loops.md`: unresolved tasks and follow-ups.
- `agent/goal-queue.md`: optional queue for tasks agents may resume later.
- `current.md`: active-project dashboard.
- `lessons.md`: cross-project lessons and reusable patterns.

## Safety Rules

- Do not dump whole chat logs into the vault.
- Do not store secrets, access tokens, passwords, API keys, private keys, or recovery codes.
- Do not overwrite Obsidian app changes or user edits.
- Before committing, check `git status` and stage only intentional files.
- External-world actions remain approval-gated: messages, purchases, deletions, live account changes, and production publishes.

## Seeding Strategy

Seed selectively. Prefer active projects, durable preferences, workflows, decisions, people/entities, and open loops first. Seed enough for a future agent to continue without rediscovery; let ongoing work refine the KB.
