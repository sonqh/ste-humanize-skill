# Proposal

## Why

A user of the skill sent feedback on 2026-12-14. The skill wrote correct replies to a B2B customer, but the user asked twice for a softer tone. Then the user gave a sample that they approved. The sample is in a formal register that `references/messages.md` does not allow:

- It uses no contractions. The file asks for "we're" and "it's".
- It opens with a thank-you that names a real action of the customer. The order of a reply in the file starts with the answer.
- It uses "Please feel free to continue configuring and testing". The file bans "feel free to contact us". A model reads that as a ban of "feel free" in any form.
- It closes with an offer of more help and a call.
- The user set the order of the points. The file has no rule for an order that the user gives.

Two points of the feedback are not correct:

- The file does not ban "kindly". The feedback reads it as a form of "please note".
- The sample has one closing sentence. The rule "One closing sentence, or none" allows it.

The linter already passes the sample. `support-cliche` matches only "feel free to contact" and "feel free to reach", and no rule matches "kindly". The linter needs no change.

On 2026-12-14 the owner also asked for the voice of a support person. That voice is how an agent sounds in a reply to a customer or to a reader who is not technical. `messages.md` says what to leave out and in which order to write. It does not say how a good support person sounds.

## What Changes

- `references/messages.md` gets a section `## Register` with two registers: plain, the rules of today, and warm formal, for a reply to a B2B customer or a partner.
- The register comes from the request or from a sample of the user. Without either, it is plain.
- Warm formal allows a thank-you that names an action of the reader, and a closing offer of help. It allows "Please feel free to" with an action that is not "contact us". It writes full forms, not contractions.
- The empty phrases stay banned in both registers.
- An order of the points that the user gives wins over "answer first".
- `references/messages.md` gets a section `## Voice`. It holds the voice of a support person who owns the case, in both registers, with one example before and after.
- A new fixture checks a warm formal reply. The version rises to 0.12.0.

## Capabilities

### Modified Capabilities
- `skill-contract`: the voice and the register of a message.

## Impact

- `references/messages.md`, `evals/fixtures/`, `tests/test_skill_contract.py`, `README.md`, `SKILL.md`, `.claude-plugin/plugin.json`, `docs/`.
- No change in `scripts/`.

## Layer and benefit

The layer is the skill text. The benefit: a reply to a customer sounds like a support person who read the case. The user does not ask again for a softer tone. The fixture measures the register. The voice rules need a person to judge them.

## Out of scope

- No change in the linters.
- No new phrase list in Vietnamese.
- No templates with blanks.
