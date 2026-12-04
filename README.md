# retinue casts

Personas for [retinue](https://github.com/jairoegc/retinue) agents. A
cast gives each role a name, a voice and a look; it changes how an agent
speaks, never what it may do. The roster, the gate's hooks and the operator
decide that.

| Cast | Feel |
|---|---|
| `office` | A plain workplace: a chief, a warden at the door, a librarian. |
| `pandemonium` | The court of Hell, from the old demonologies. |

## Contents

- [Quick start](#quick-start)
- [A card](#a-card)
- [Repo layout](#repo-layout)
- [Development](#development)
- [Related repos](#related-repos)
- [License](#license)

## Quick start

Requirements: a retinue engine checkout and an instance to point at a cast.
There is nothing to build or install here.

```bash
git clone <this repo> retinue-casts    # next to the engine
```

Then set the cast in the instance's configuration to one of the folders:

```json
"cast": "~/agents/retinue-casts/office"
```

With no `cast`, agents run with no persona. A cast is text only: it holds
no code, no secrets and no permissions.

## A card

One Markdown file per role (`orchestrator.md`, `gate.md`, `planner.md`,
...). The first heading is the persona's name and the line under it its
epithet. Then:

| Section | What it holds |
|---|---|
| `Lore` | who the persona is, and the limits of the role in its words |
| `Voice` | how it speaks |
| `Greets`, `Refuses` | one line each |
| `Reports` | how it shapes an answer |
| `Sigil` | `glyph:` and `colour:` (hex), used by the pets overlay |

A role with no card in the cast speaks with no persona. To make a cast,
copy one of these folders and rewrite the cards.

## Repo layout

```
office/        one card per role (admin, context, docs, doctor, finance,
               gate, orchestrator, planner, swarm)
pandemonium/   the same roles, in the other voice
openspec/      specs and changes for this repo
LICENSE
```

## Development

Work lands on `dev`. There is no build or test suite: a change is an edit
to a card. Keep the section names above, since the engine and the pets
overlay read `Sigil` (`glyph:`, `colour:`, and optionally `arrive:`). Keep
cards free of real names, organizations and paths. Changes to the repo's
rules go through `openspec/`.

## Related repos

- `retinue`: the engine that loads a cast.
- `retinue-pets`: the desktop overlay that draws each card's Sigil.
- `retinue-gate`: the standalone gate.

## License

[CC BY-SA 4.0](LICENSE).
