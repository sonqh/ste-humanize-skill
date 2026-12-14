# Tasks

## 1. Skill text

- [x] 1.1 Apply 019/D1 to 019/D8 in `references/messages.md`. Add a test for SCN-SKILL-022-1, SCN-SKILL-022-2, and SCN-SKILL-022-3 in `tests/test_skill_contract.py`. [REQ-SKILL-022] Verify: `python3 -m unittest tests.test_skill_contract -v && python3 scripts/lint.py --baseline 4 references/messages.md`
- [x] 1.2 Apply 019/D11 to 019/D13 in `references/messages.md`. Add a test for SCN-SKILL-023-1 and SCN-SKILL-023-2. [REQ-SKILL-023] Verify: `python3 -m unittest tests.test_skill_contract -v && python3 scripts/lint.py --baseline 4 references/messages.md`

## 2. Fixture

- [x] 2.1 Apply 019/D10. Add the fixture `evals/fixtures/write-customer-reply-warm-en.json`. Add a test for SCN-SKILL-022-4. [REQ-SKILL-022] Verify: `python3 evals/eval.py list && python3 -m unittest tests.test_skill_contract -v`

## 3. Record

- [x] 3.1 Name the voice and the registers in `README.md`. Set the version to 0.12.0 in `SKILL.md` and `.claude-plugin/plugin.json`. Write `docs/verification/019.md` and `docs/releases/v0.12.0.md`. Full gate. [REQ-SKILL-022, REQ-SKILL-023] Verify: `bash scripts/ci-local.sh`

## Workflow follow-up

- The owner reviews the change before the archive.
- Archive with `bash scripts/openspec.sh archive 019-warm-formal-register -y`, then `specctx build`.
