# skill-contract (delta)

## ADDED Requirements

### Requirement: REQ-SKILL-022 Register of a message
`references/messages.md` SHALL have a section `## Register` with two registers, plain and warm formal. The request or a sample of the user SHALL set the register. Plain SHALL be the default. Warm formal SHALL allow a thank-you that names an action of the reader and a closing offer of help. It SHALL use full forms. An order of the points that the user gives SHALL win over "answer first".
Refs: REQ-SKILL-021

#### Scenario: SCN-SKILL-022-1 Two registers
- **WHEN** the test reads `## Register` in `references/messages.md`
- **THEN** it contains `plain`, `warm formal`, `sample`, and `order`

#### Scenario: SCN-SKILL-022-2 Allowed and banned phrases
- **WHEN** the test reads `## Register` in `references/messages.md`
- **THEN** it contains `Thank you for`, `Please feel free to`, `We will be happy to`, `feel free to contact us`, and `rest assured`

#### Scenario: SCN-SKILL-022-3 Contractions by register
- **WHEN** the test reads `## English` in `references/messages.md`
- **THEN** it contains `warm formal` and `we are`

#### Scenario: SCN-SKILL-022-4 Fixture for warm formal
- **WHEN** the test scores two outputs against the fixture `write-customer-reply-warm-en`
- **THEN** a warm formal reply passes, and a reply with "we're" and a generic thank-you fails

### Requirement: REQ-SKILL-023 Voice of a support reply
`references/messages.md` SHALL have a section `## Voice` with the voice of a support person who owns the case. The voice SHALL be the same in both registers. The section SHALL hold rules for ownership, a detail of the reader, the impact on the reader, the options, and the next step. It SHALL hold one example before and after.
Refs: REQ-SKILL-021, REQ-SKILL-022

#### Scenario: SCN-SKILL-023-1 Voice rules
- **WHEN** the test reads `## Voice` in `references/messages.md`
- **THEN** it contains `Own the action`, `impact`, `I understand your frustration`, `options`, and `Close the loop`

#### Scenario: SCN-SKILL-023-2 Example
- **WHEN** the test reads `## Voice` in `references/messages.md`
- **THEN** it contains one `Before:` and one `After:`, and `Voice` comes before `Register`
