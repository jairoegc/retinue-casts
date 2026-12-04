# casts Specification

## Purpose
Cast repos of persona cards, one card per role, chosen by the instance and
injected into every agent session at start. Engine and instance hold no
persona text, and no persona name reaches records, logs or specs.

## Requirements

### Requirement: Casts live in their own repo, cards only
Persona cards SHALL live in `retinue-casts`, licensed CC BY-SA 4.0, with
one folder per cast and one card per role. The repo SHALL contain no
code. It SHALL ship the neutral `office` cast and the operator's
`pandemonium` cast. Franchise casts SHALL NOT be added to it.

#### Scenario: Cast layout
- **WHEN** `retinue-casts` is listed
- **THEN** `office/` and `pandemonium/` each hold one card per role:
  orchestrator, gate, planner, context, admin, docs, swarm, doctor

### Requirement: A card has a fixed shape
A card SHALL be `<cast>/<role>.md`. It SHALL contain a `# <Name>` title
with an epithet line and the sections Lore, Voice, Greets, Refuses,
Reports and Sigil. Sigil carries a glyph and a `#rrggbb` colour. A card
SHALL be about 150 words. The card loader SHALL reject a card that lacks
a required section.

#### Scenario: Card missing a section
- **WHEN** a card has no `## Refuses` section
- **THEN** the loader rejects it, naming the cast, the role and the
  missing section

### Requirement: The instance chooses the cast and may rename agents
The instance's `instance.json` SHALL name the cast by path. An agent's
roster `persona` field, when present, SHALL override the card's name for
that agent. With no `cast` set, no agent SHALL receive a persona, and
that SHALL NOT be an error.

The override replaces the card's name throughout its text, lore included.
It SHALL be used only to rename the card's own figure. A different
traditional figure SHALL get its own card, because the card's lore would
otherwise be told about the wrong figure.

#### Scenario: Per-agent override
- **WHEN** the cast's context card is named the context agent and the roster gives
  `context@globex` the persona "context@globex"
- **THEN** sessions for `context@globex` speak as context@globex with the
  context card's voice, and `context@acme` speaks as the context agent

#### Scenario: No cast
- **WHEN** `instance.json` has no `cast`
- **THEN** sessions start with no persona context and nothing reports an
  error

### Requirement: Every agent session receives its card at start
A SessionStart hook shipped with the engine (not the gate) SHALL resolve
the session's agent from its working directory, matching the roster's
longest `home` prefix. It SHALL inject that agent's card, with the
dialogue rules appended, as additional context. This SHALL hold for
interactive, `claude -p`, delegated and Remote Control sessions, and for
OpenCode through the engine's retinue plugin. Nothing SHALL be written
into the agent's repo. A session gated without retinue SHALL get no card
and no error.

#### Scenario: Phone session in a company repo
- **WHEN** the operator opens a phone session in
  `~/repo/acme/acme-context`
- **THEN** the session starts with the context card, and the repo's
  tracked files are unchanged

#### Scenario: Nested homes
- **WHEN** one roster home is inside another and a session starts in the
  inner one
- **THEN** the hook picks the inner agent

#### Scenario: Gate alone
- **WHEN** a repo is gated by the gate alone, with no retinue installed
- **THEN** the session starts with no card, and every guard still runs

### Requirement: The persona hook never blocks or misattributes
The hook SHALL emit nothing for:
- developer agents
- folders not in the roster
- a missing instance or cast
- a card that fails to load

On any error it SHALL exit successfully, write one line to stderr, and
leave the session to start without a persona.

#### Scenario: Dev repo session
- **WHEN** a session starts in `bridge-service` (role
  `developer`)
- **THEN** the hook emits no context

#### Scenario: Broken card
- **WHEN** the gate's card is unreadable
- **THEN** the gate's session starts normally, without a persona

### Requirement: Dialogue is script style, prompt formats win
Prose to the operator, on the phone too, SHALL be in script style: the
speaker's name in capitals on its own line, then the line, with stage
directions in *italics* and no parenthesis attribution. When the
orchestrator relays an agent, that agent SHALL be the speaker, and its id
follows once as a stage direction. Output whose format the prompt
specifies SHALL match it exactly, with no speaker line or voice. Voice
SHALL NOT lengthen an answer, and the conclusion SHALL come first.

#### Scenario: Format-bound output
- **WHEN** a prompt asks for a verdict, a classification, a check outcome
  or a parsed delegation answer
- **THEN** the output is that format exactly, with no speaker line or voice

#### Scenario: Relayed planner answer
- **WHEN** the orchestrator reports a status from `planner@acme`
- **THEN** the part reads `PLANNER`, then `*planner@acme, Jira*`,
  then the status

#### Scenario: Gate classification
- **WHEN** the swarm asks the gate to classify content
- **THEN** the gate's answer is the classification line exactly as
  specified, and `parse_class` reads it

### Requirement: Personas stay out of every record
A persona SHALL NOT appear in:
- logs, including the spend ledger and the delegation log
- the registry's agent and org fields
- drafts
- tickets
- commits
- code
- external writes

A session title SHALL lead with a persona label only when the instance marks
the session's org with `persona_titles: true`; in any other org the title
SHALL lead with the roster id. No persona SHALL phrase or acknowledge an
approval. Approval stays the operator's literal `approve <id>`.

#### Scenario: Drafting a mail in character
- **WHEN** the admin agent drafts a reply while speaking as its persona
- **THEN** the draft's text carries no persona name, voice or stage
  direction

#### Scenario: A session in an org that has not opted in
- **WHEN** an agent of a company org is summoned and that org has no
  `persona_titles`
- **THEN** the session is titled `<roster id>: <title>`, and the agent still
  speaks as its persona inside the session

#### Scenario: A session in an org that opted in
- **WHEN** an agent of a holding org marked `persona_titles: true` is summoned
- **THEN** the title leads with its persona label, and its registry line and
  ledger rows still carry the roster id

### Requirement: A card's Sigil may name an arrival effect
The card loader SHALL accept an optional `arrive: <effect>` line in a
card's Sigil section, naming an effect from the engine's pets vocabulary,
and SHALL load cards without it unchanged. Its glyph and `#rrggbb` colour SHALL be what
pets use for that role.

#### Scenario: The gate's arrival
- **WHEN** the Pandemonium gate card's Sigil says `arrive: from-shadow`
- **THEN** the gate's pet arrives from shadow, in `#8b1e1e`, with the
  `⚖` badge

### Requirement: An OpenCode session receives its card
For a session run through OpenCode, the engine's OpenCode plugin SHALL
resolve the session's agent from its working directory as the persona hook
does, and add that agent's card, with the dialogue rules, to the model's
system prompt on its calls. A failure to produce a card SHALL leave the
session without a persona and SHALL NOT block or alter anything else.

#### Scenario: OpenCode session in an agent's repo
- **WHEN** a session starts in an agent's repo under OpenCode
- **THEN** the model's system prompt includes that agent's card and the dialogue rules

#### Scenario: No card available
- **WHEN** the persona script prints nothing, fails or times out
- **THEN** the session runs without a persona and every tool call is judged as usual

### Requirement: A manifest's persona is the default card
When the cast has no card for an agent, or the instance names no cast,
and the agent's home holds a manifest with `persona`, the persona hook
SHALL inject a card built from it (name, epithet, and the dialogue rules)
and the pulse SHALL use its `glyph` and `colour`. A cast card for the
agent's role, or the roster's persona override, SHALL win over it. A
manifest persona SHALL change only voice and look, never tools, scope or
approvals.

#### Scenario: No cast card
- **WHEN** the cast has no `expenses.md` and the expenses repo's manifest
  sets `persona.name` "Tally"
- **THEN** the session starts with a card named Tally, and the pet uses the
  manifest's glyph and colour

#### Scenario: Cast card wins
- **WHEN** the cast has a card for the agent's role and the manifest has a
  persona
- **THEN** the cast card is injected and the manifest persona is ignored

#### Scenario: No persona anywhere
- **WHEN** neither the cast nor the manifest gives a persona
- **THEN** the agent runs with no persona, as today
