## Project: {{APP_NAME}}

{{TAGLINE}}

## Key Documents
- `docs/CODEBASE-TOUR.md` — **Read early in any engineering session**: mental model, data flow, invariants, traps.
- `docs/DESIGN.md` — Architecture + product vision (*what*)
- `docs/DESIGN_LANGUAGE.md` — Visual + interaction contract (*building a screen*)
- `docs/PRD.md` — Product strategy (*why* / *for whom*)
- `docs/ROADMAP.md` — Sequenced stages (*when*)
- `docs/STRATEGY.md` — Numbered milestones (*how to start*)
- `docs/SCALABILITY.md` — Scale / sync debt tracker
- `docs/CONTEXT.md` — User-context map (storage → prompts / AI)
- `docs/PRD-PROGRESS.md` — Implementation checklist
- `docs/TESTFLIGHT-RELEASE.md` — **Scripted archive → TestFlight** (required reading before first upload)
- `docs/GSV-IOS-KIT.md` — **Shared UI library** across GSV apps; when to extract vs keep in-app
- `docs/archive/` — Superseded docs

When a screen disagrees with `DESIGN_LANGUAGE.md`, the doc wins. When the doc disagrees with reality, update the doc.

## Tech Stack
- {{STACK_BULLETS}}
- **Shared UI:** git SPM [gsv-ios-kit](https://github.com/jamesalmeida/gsv-ios-kit) → at least `GSVAbout` (see `docs/GSV-IOS-KIT.md`)
- **Backend:** {{BACKEND}}
- **Min iOS:** {{IOS_MIN}}
- **Bundle ID:** `{{BUNDLE_ID}}` (convention: `com.gsv.{{APP_NAME_LOWER}}`)
- **Team:** `{{TEAM_ID}}`

## Shared library (gsv-ios-kit)

Cross-app SwiftUI for GSV iOS apps. **Pin via git `exactVersion`, not `path:`.**

- Day one: `GSVAbout` → `GSVBuildSection()` + bundled `RELEASE-NOTES.md`.
- Chat apps: also link `GSVChatUI` (in-field composer, bubbles, optional action chips).
- Upstream monorepo kits (no root `Package.swift`): depend on `gsv-ios-kit` products (e.g. `ThinkingOrbsKit`) — never vendor copies into this app.
- **Suggest kit extraction** when building UI other GSV apps need — don’t rebuild the same shell N times. Keep product backends in this app.
- Details: **`docs/GSV-IOS-KIT.md`**.

## Architecture Notes
- _Replace with 3–5 load-bearing invariants for this product._
- Primary surface: **{{PRIMARY_SURFACE}}**.
- Secrets: never commit; prefer Keychain / server env — document which.

## Project Structure
```
{{APP_NAME_LOWER}}/
├── {{APP_NAME}}/           # app sources (adjust if ios/ layout)
├── scripts/                # archive-testflight.sh (required for iOS)
├── docs/
├── CLAUDE.md
└── README.md
```

## Getting Started
1. Read `docs/DESIGN.md`
2. _Add clone / open / run steps_
3. Bundle ID must be `{{BUNDLE_ID}}`

## Branch & concurrency (worktree + PR default)

Work in a **git worktree on a short kebab-case branch** (no tool prefixes like `claude/` or `cursor/`), and merge via PR. Keep `~/dev/{{APP_NAME_LOWER}}` clean on `main` for pulling, merging, device testing, and TestFlight archives. Only edit directly on `main` if explicitly asked.

1. **Multiple agents may work on this repo at once** — use your own worktree/branch and don’t touch other agents’ sessions.
2. **Never `git add -A`.** Stage explicit paths; if `git status` shows foreign edits, leave them and say so.
3. **Clean authorship** — no `Co-Authored-By:` trailers or AI tool footers in commits/PRs.
4. Shared cross-app iOS rules: **`~/dev/coding-agent-playbook/ios/PLAYBOOK.md`**.

## TestFlight releases (approval required)

`bash scripts/archive-testflight.sh --confirm` archives, cloud-signs, and uploads the committed `main` build to TestFlight.

- **Never upload without explicit approval for that build.** Commit and push freely, batch meaningful commits (daily upload limits), and ask before running `--confirm`.
- `--archive-only` is safe anytime to rehearse a Release archive without uploading.
- Always increment `CURRENT_PROJECT_VERSION` (`YYYY.MM.DD.N`, never reuse a burned number), update `docs/RELEASE-NOTES.md`, and merge to `main` before archiving from clean `main`.

Setup: ASC Admin API key → `~/.appstoreconnect/private_keys/`; `{{APP_NAME_ENV}}_ASC_KEY_ID` / `_ASC_ISSUER_ID` in `.env.local`. Full recipe: **`docs/TESTFLIGHT-RELEASE.md`**.

## iOS conventions

Shared iOS ops live in `~/dev/coding-agent-playbook/ios/PLAYBOOK.md`. This file is **{{APP_NAME}}-specific** and overrides on conflict.

- Bundle ID convention across GSV apps: **`com.gsv.{{APP_NAME_LOWER}}`**
- Marketing version starts at `1.0`; build `YYYY.MM.DD.N` — increment before each TestFlight cut
- After a TestFlight upload, the ship reply includes the build number and tappable deep link:
  **https://testflight.apple.com/v1/app/{{APPLE_APP_ID}}** (see `docs/TESTFLIGHT-RELEASE.md`)
- Shared UI: **gsv-ios-kit** (`docs/GSV-IOS-KIT.md`) — suggest additions instead of copy-paste across apps

## Progress Tracking

**Always update `docs/PRD-PROGRESS.md`** when completing features (checkboxes + "Last updated").
