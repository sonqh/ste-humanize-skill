# Design

## Context

`scripts/specctx.sh` is the one place that names the version of spec-ctx (REQ-SKILL-013). `tests/test_engine_pin.py` checks the form of the pin, not its value. The CI job uses the action `sonqh/spec-ctx@v0` with `bash scripts/specctx.sh`, so it takes the same version. The session skills come from `specctx init --skills --force`.

## Decisions

- 020/D1 Pin 0.7.3, the latest version. A trial run on `main` gave no new finding. Refs: REQ-SKILL-013
- 020/D2 Keep `[loop] commit` at its default `"off"`. The owner commits and opens the pull request. Refs: REQ-SKILL-013
- 020/D3 Keep `[loop] archive` at its default `"ask"`. The owner approves each archive. Refs: REQ-SKILL-013
- 020/D4 The archive guidance in `openspec/config.yaml` names the command that `specctx next` prints, the native archive. Then `openspec validate --all --strict` runs as a second check. The alternative was to keep the OpenSpec archive. Two archive commands in two files can disagree. Refs: REQ-SKILL-013, REQ-SKILL-014
- 020/D5 The change adds no spec behavior. Its `.openspec.yaml` sets `skip_specs: true`. Refs: REQ-SKILL-013

## Risks / Trade-offs

- The release notes of 0.7 were not available in this session. The trial run and the diff of the skill text are the evidence. Mitigation: the full gate and the tests run in task 2.1.
