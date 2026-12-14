# Proposal

## Why

The repo pins spec-ctx 0.6.0. The latest version on npm is 0.7.3, from 2026-12-11. A trial run of 0.7.3 on `main` passed `check --strict` and `gate --strict` with no new finding. `next` gave the same action as 0.6.0.

Version 0.7 adds these parts:

- A native `specctx new change` and `specctx archive`.
- `specctx commit plan`, `commit task`, and `commit archive`, with the key `[loop] commit`. The default is `"off"`, so no command commits.
- A run journal in `.ctx/local/`, with its own `.gitignore`.
- A new text of the `specctx-run` skill, with a section for the planning artifacts.

## What Changes

- `scripts/specctx.sh` pins 0.7.3.
- `specctx init --skills --force` writes the new skill text to `.claude/skills/` and `.agents/skills/`.
- The archive guidance in `openspec/config.yaml` names the command that `specctx next` prints. OpenSpec still validates after the archive.

## Layer and benefit

The layer is the tooling of the repo. The benefit: the skill text and the engine match again, and a session gets the native archive and the planning guide of 0.7.

## Out of scope

- No `[loop] commit = "task"`. The owner commits.
- No change in the specs, `SKILL.md`, or `scripts/` other than the pin.
- No change of the OpenSpec pin.
