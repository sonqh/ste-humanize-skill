# Tasks

## 1. Engine

- [ ] 1.1 Apply 020/D1. Set the pin to 0.7.3 in `scripts/specctx.sh`. Run `bash scripts/specctx.sh init --skills --force`. [REQ-SKILL-013] Verify: `python3 -m unittest tests.test_engine_pin -v && test "$(bash scripts/specctx.sh --version)" = 0.7.3 && diff -r .claude/skills/specctx-run .agents/skills/specctx-run`
- [ ] 1.2 Apply 020/D4 in `openspec/config.yaml`. [REQ-SKILL-013, REQ-SKILL-014] Verify: `bash scripts/openspec.sh validate --all --strict && grep -q "specctx next" openspec/config.yaml`

## 2. Record

- [ ] 2.1 Write `docs/verification/020.md`. Full gate. [REQ-SKILL-013] Verify: `bash scripts/ci-local.sh`

## Workflow follow-up

- The owner reviews the change before the archive.
- Archive with the command that `specctx next` prints, then `specctx build`.
