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

Cross-app SwiftUI for Poaster / Sidney / Memex / Konteks / new GSV apps. **Pin via git `exactVersion`, not `path:`.**

- Day one: `GSVAbout` → `GSVBuildSection()` + bundled `RELEASE-NOTES.md`.
- Chat apps: also link `GSVChatUI` (in-field composer, bubbles, optional action chips).
- Upstream monorepo kits (no root Package.swift): depend on gsv-ios-kit products (e.g. `ThinkingOrbsKit`) — never vendor copies into this app.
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

## Branch & concurrency (main-first)

**Work on `main`.** Do not create a feature branch unless James explicitly asks. If he asked for a branch: merge to `main` when finished, then delete local + remote.

1. **One cloud agent per repo at a time** — follow up the existing run; do not dual-run.
2. **Never `git add -A`.** Stage explicit paths; if `git status` shows foreign edits, leave them and say so.
3. **Unexpected mid-session changes** → another writer; flag, don't absorb silently.
4. Shared Mini ops (cloud launch, when to ping Macs, TestFlight handoff): **`/Users/james/dev/template-ios-docs/PLAYBOOK.md`**.

## TestFlight releases (agent-runnable)

`bash scripts/archive-testflight.sh --confirm` ships the committed build to TestFlight (archive → cloud-signed export → upload; needs network). **Commit & push ⇒ TestFlight** for all GSV iOS apps (bump build, update release notes if any, push, then `--confirm`) unless James says not to ship. Other uploads still need clear approval — burns the build number at Apple. `--archive-only` rehearses without uploading.

Setup: ASC Admin API key → `~/.appstoreconnect/private_keys/`; `{{APP_NAME_ENV}}_ASC_KEY_ID` / `_ASC_ISSUER_ID` in `.env.local`. Full recipe: **`docs/TESTFLIGHT-RELEASE.md`**.

## iOS conventions

Consult the shared iOS playbook in agent memory (build numbers, `YYYY.MM.DD.N` versioning, etc.). This file is **{{APP_NAME}}-specific** and overrides on conflict.

- Bundle ID convention across GSV apps: **`com.gsv.{{APP_NAME_LOWER}}`**
- Marketing version starts at `1.0`; build `YYYY.MM.DD.N` — bump `.N` on each shippable commit
- After a TestFlight upload, the ship reply includes a tappable deep link:
  **https://testflight.apple.com/v1/app/{{APPLE_APP_ID}}** (see `docs/TESTFLIGHT-RELEASE.md`)
- Shared UI: **gsv-ios-kit** (`docs/GSV-IOS-KIT.md`) — suggest additions instead of copy-paste across apps

## Progress Tracking

**Always update `docs/PRD-PROGRESS.md`** when completing features (checkboxes + "Last updated").
