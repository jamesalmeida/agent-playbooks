# {{APP_NAME}}

> **{{TAGLINE}}**

_One paragraph: what it is and who it's for._

> **Status:** _Active development / MVP / …_ — see [`docs/DESIGN.md`](docs/DESIGN.md).

**Bundle ID:** `{{BUNDLE_ID}}` (`com.gsv.{{APP_NAME_LOWER}}`)

## What it is

- Bullet the 3–5 product pillars.

## Tech stack

{{STACK_BULLETS}}

## Getting started

### Prerequisites

- Xcode (version for {{IOS_MIN}}+)
- Apple Team `{{TEAM_ID}}`
- _Other tools_

### Quick start

```bash
git clone <repo>
cd {{APP_NAME_LOWER}}
# open Xcode project / xcodegen generate / run
```

## Releasing to TestFlight

```bash
bash scripts/archive-testflight.sh --archive-only
bash scripts/archive-testflight.sh --confirm
```

See [`docs/TESTFLIGHT-RELEASE.md`](docs/TESTFLIGHT-RELEASE.md).

## Working with AI agents

- **[`CLAUDE.md`](CLAUDE.md)** is the agent entry point.
- Docs chain: `DESIGN` → `DESIGN_LANGUAGE` → `PRD` → `ROADMAP` → `STRATEGY` → `PRD-PROGRESS`.
- Update `docs/PRD-PROGRESS.md` when shipping.

## Project structure

```
{{APP_NAME_LOWER}}/
├── scripts/archive-testflight.sh
├── docs/
├── CLAUDE.md
└── README.md
```

## License

Copyright © {{YEAR}} {{AUTHOR}}. All rights reserved.
