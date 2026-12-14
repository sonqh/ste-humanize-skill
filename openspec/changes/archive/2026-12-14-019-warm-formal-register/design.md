# Design

## Context

`references/messages.md` came with change 017. It has one register. It asks for positive contractions, a reply that opens with the answer, and no stock phrases of support text. `references/human.md` says that a sample of the user sets the word choice and the openings. It does not say what wins when a sample breaks a rule of `messages.md`. `scripts/tells-lint.py` has the advisory rule `support-cliche`. The user sample of the feedback gives no finding.

## Goals / Non-Goals

**Goals:**
- A reply to a customer or a reader who is not technical sounds like a support person who read the case and owns it.
- A reply to a B2B customer can be warm and formal and still have no empty phrase.
- A sample or a request of the user sets the register.
- An order of the points that the user gives is kept.

**Non-Goals:**
- No change in the linters. A linter cannot know the register of a text.
- No third mode and no third task.
- No new phrase lists in Vietnamese. The rule for the pair of pronouns already covers the register.

## Decisions

- 019/D1 `references/messages.md` gets `## Register`, after `## Before you write`. It names two registers: plain and warm formal. Plain is the rules of today and the default. Warm formal is for a reply to a B2B customer or a partner. Refs: REQ-SKILL-022
- 019/D2 The register comes from the request ("formal", "softer", "warmer") or from a sample of the user. A sample wins over the request. The rule of `references/human.md` for a sample stays. Refs: REQ-SKILL-022
- 019/D3 In warm formal, the reply can open with one sentence of thanks. It names a real action of the reader, such as "Thank you for sending the logs on 9 December". The answer comes in the next sentence. A thank-you that names no action stays banned in both registers. Examples are "Thank you for contacting us" and "Thank you for your patience". Refs: REQ-SKILL-022
- 019/D4 Warm formal allows "Please feel free to" with an action of the reader that is not to contact you. "feel free to contact us" stays banned. Warm formal allows a closing offer, such as "We will be happy to investigate further". The offer gives no date and no promise that the material does not give. Refs: REQ-SKILL-022
- 019/D5 Warm formal uses "please" for a request. It allows "kindly" only when the sample of the user uses it. In US and UK English it can sound stiff. Refs: REQ-SKILL-022
- 019/D6 Warm formal writes full forms: "we are", "it is", "you will". The ban of negative contractions holds in both registers. Refs: REQ-SKILL-022
- 019/D7 These phrases stay banned in both registers: "unfortunately", "please note", "rest assured", and "we apologize for any inconvenience". So do "we value your feedback", "hope this helps", and "don't hesitate". Refs: REQ-SKILL-022
- 019/D8 When the user gives the order of the points, follow it, even when the answer comes later. The user knows the reader. The skill adds no trailer for it, because the user gave the order. Refs: REQ-SKILL-022
- 019/D9 No change in `scripts/`. The linter passes the user sample. A register switch in the linter needs a flag that the user must set. That cost is not worth it for two phrases. Refs: REQ-SKILL-022
- 019/D10 A new fixture `write-customer-reply-warm-en` asks for a warm formal reply to a B2B customer. A test scores two outputs against it. A warm formal reply passes. A reply with contractions and a generic thank-you fails. No agent runs in this change. The owner can run the fixture later. Refs: REQ-SKILL-022
- 019/D11 `references/messages.md` gets `## Voice`, before `## Register`. The voice is the same in both registers. The register changes the words and the forms, not the voice. Sources: the practice of support leads, the guides for replies of Zendesk and Help Scout, and Mailchimp, voice and tone. Refs: REQ-SKILL-023
- 019/D12 The voice has these rules. Refs: REQ-SKILL-023
  - Own the action. Use "I" or "we" and an active verb: "I checked your account".
  - Show that you read the case. Name a detail of the reader: the order, the file, the date, the error they saw.
  - Name the impact, not the feeling. Do it only when the message of the reader or the material gives the impact. "I understand your frustration" names no impact.
  - Be sure of the facts. Keep one hedge for what you do not know.
  - Match the formality and the length of the reader. Use the name of the reader once, in the greeting.
  - When there is more than one way forward, give the options and what each one costs the reader.
  - Do the work for the reader. Give the exact button name, the link, or the value. Do not ask for data you can find.
  - Close the loop. Say who acts next and when. When no date exists, say when you will write again.
  - In a no, stay on the side of the reader. Do not defend the product or the team.
- 019/D13 `## Voice` holds one example of a reply to a reader who is not technical, as `Before:` and `After:`. An example shows the tone better than a list of rules. Refs: REQ-SKILL-023

## Risks / Trade-offs

- `references/messages.md` grows by about 40 percent. A model reads it only for a message, and `SKILL.md` does not change.
- A linter cannot check the voice rules. The fixture checks only phrases and forms. Mitigation: the owner runs the fixture with an agent after the merge.
