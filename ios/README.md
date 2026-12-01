# iOS app docs + release template

> Canonical copy: [`jamesalmeida/coding-agent-playbook`](https://github.com/jamesalmeida/coding-agent-playbook) → `ios/`.

Reusable day-one kit for new **GSV** iOS repos (pattern from Konteks → Memex → Sidney → Mote).

Copy into a new repo root, fill placeholders, and treat this as **day-one setup** — not optional polish.

**Shared agent ops:** [`PLAYBOOK.md`](PLAYBOOK.md) — worktree + PR workflow, cross-harness rules (T3 Code, Claude Code, Codex, Grok Bot, Cursor), `com.gsv.*` defaults, and TestFlight guardrails.

## Quick start

```bash
# from the new repo root (assuming coding-agent-playbook is cloned at ~/dev/coding-agent-playbook)
cp -R ~/dev/coding-agent-playbook/ios/. .
rm -f PLAYBOOK.md README.md .DS_Store
mv README.app.md README.md
mkdir -p scripts
mv scripts/archive-testflight.sh.template scripts/archive-testflight.sh
chmod +x scripts/archive-testflight.sh
# fill placeholders (see below), then customize PROJECT/SCHEME/dirty paths in scripts/archive-testflight.sh
```

## Placeholder legend

| Token | Meaning | Example |
|-------|---------|---------|
| `{{APP_NAME}}` | Product name (display) | Sidney |
| `{{APP_NAME_LOWER}}` | Repo / slug / script prefix | sidney |
| `{{APP_NAME_ENV}}` | Uppercase env prefix | SIDNEY |
| `{{TAGLINE}}` | One-line pitch | Chat about your health data — with the model you choose. |
| `{{BUNDLE_ID}}` | **Must be** `com.gsv.{{APP_NAME_LOWER}}` | `com.gsv.sidney` |
| `{{DOMAIN}}` | Marketing domain or `TBD` | sidney.app |
| `{{AUTHOR}}` | Owner | `YOUR_NAME` |
| `{{YEAR}}` | Copyright year | 2026 |
| `{{IOS_MIN}}` | Deployment target | 26.0 |
| `{{TEAM_ID}}` | Apple Team ID | `YOUR_TEAM_ID` |
| `{{APPLE_APP_ID}}` | ASC numeric app id (for TestFlight deep link; fill after ASC app exists) | `YOUR_APPLE_APP_ID` |
| `{{STACK_BULLETS}}` | Short stack list | SwiftUI · SwiftData · Keychain |
| `{{PRIMARY_SURFACE}}` | What users open first | chat thread |
| `{{BACKEND}}` | `none` / `Convex` / etc. | none (local-first) |

### Bundle ID convention (required)

```
com.gsv.{{APP_NAME_LOWER}}
```

Examples: `com.gsv.sidney`, `com.gsv.konteks`, `com.gsv.memex`, `com.gsv.mote`.

Do **not** use `com.{{name}}.app`, `com.jamesalmeida.*`, Xcode’s auto `XC …` ids for the ASC app record, or a random reverse-DNS. Register the explicit App ID in Developer → Identifiers **before** creating the App Store Connect app (ASC only lists already-registered ids).

### sed helper

```bash
APP=sidney
APP_TITLE=Sidney
APP_ENV=SIDNEY
find . -type f \( -name '*.md' -o -name '*.sh' -o -name '.env.example' \) ! -path './.git/*' -print0 | xargs -0 sed -i '' \
  -e "s/{{APP_NAME}}/${APP_TITLE}/g" \
  -e "s/{{APP_NAME_LOWER}}/${APP}/g" \
  -e "s/{{APP_NAME_ENV}}/${APP_ENV}/g" \
  -e "s/{{BUNDLE_ID}}/com.gsv.${APP}/g" \
  -e "s/{{TAGLINE}}/Your tagline here./g" \
  -e "s/{{DOMAIN}}/TBD/g" \
  -e "s/{{AUTHOR}}/YOUR_NAME/g" \
  -e "s/{{YEAR}}/2026/g" \
  -e "s/{{IOS_MIN}}/26.0/g" \
  -e "s/{{TEAM_ID}}/YOUR_TEAM_ID/g"
```

---

## New iOS repo checklist (day one)

Do these in order when spinning up an app:

1. **Confirm name & create private repo** under `jamesalmeida` (public only if asked), cloned at `~/dev/{{APP_NAME_LOWER}}`.
2. **Scaffold** XcodeGen (`project.yml`) / Xcode project; sources under `{{APP_NAME}}/` (or `ios/…`).
3. **Bundle ID** = `com.gsv.{{APP_NAME_LOWER}}` in project settings (or explicit casing if specified).
4. **Team** = `{{TEAM_ID}}` (`DEVELOPMENT_TEAM`).
5. **Versioning:** marketing `1.0` (or `1.0.0`); build `YYYY.MM.DD.N` (e.g. `2026.12.01.1`). Bump `.N` when cutting a TestFlight build. After each approved TestFlight upload, the ship reply includes the build number **and** the TestFlight deep link.
6. **`gsv-ios-kit`:** SPM `https://github.com/jamesalmeida/gsv-ios-kit.git` (`exactVersion` tag), product `GSVAbout` (and `GSVChatUI` / re-exported kits as needed). Bundle `RELEASE-NOTES.md` in the app target. Drop `GSVBuildSection()` into Settings. Do **not** use a local `path:` dep (Xcode can’t open two apps that share a path package). Do **not** vendor upstream monorepo iOS ports into the app — re-export via `gsv-ios-kit` (`docs/GSV-IOS-KIT.md`). Suggest kit extractions for reusable UI instead of rebuilding per app.
7. **App icon:** 1024×1024 **opaque** (no alpha) in `AppIcon.appiconset`.
8. **Info.plist:** all four `UISupportedInterfaceOrientations` (and `~ipad`) — ASC rejects portrait-only for iPad multitasking. Set `ITSAppUsesNonExemptEncryption` appropriately.
9. **Capabilities:** only what you use (e.g. HealthKit). Skip iCloud/CloudKit until you actually sync.
10. **Register App ID** at developer.apple.com → Identifiers (explicit `com.gsv.…`, enable caps).
11. **Create ASC app** (manual step for James) with that bundle ID; SKU e.g. `{{APP_NAME_LOWER}}-ios`; display name `{{APP_NAME}}`. Record the numeric **Apple ID** as `{{APPLE_APP_ID}}` in `docs/TESTFLIGHT-RELEASE.md` + the archive script’s success echo.
12. **Docs chain** from this template (`CLAUDE.md`, `AGENTS.md`, `docs/*`).
13. **TestFlight script:** customize `PROJECT` / `SCHEME` / `DIRTY_PATHS` / `{{APPLE_APP_ID}}` in `scripts/archive-testflight.sh`.
14. **`.env.local`:** set `{{APP_NAME_ENV}}_ASC_KEY_ID` + `_ASC_ISSUER_ID` (Admin Team Key; `.p8` in `~/.appstoreconnect/private_keys/`).
15. **First upload:** rehearse with `--archive-only`, then ask before running `bash scripts/archive-testflight.sh --confirm` (reply with build number + deep link).

---

## Docs chain (what each file is for)

| File | Source of truth for |
|------|---------------------|
| `PLAYBOOK.md` | **Cross-app agent ops** (stays in `coding-agent-playbook/ios/`, not copied into apps) |
| `CLAUDE.md` | Agent entry: stack, worktree/PR rules, **TestFlight script** |
| `AGENTS.md` | Thin pointer → `CLAUDE.md` |
| `README.md` | Humans: clone, run, structure |
| `docs/DESIGN.md` | *What* we're building |
| `docs/DESIGN_LANGUAGE.md` | *How it looks* |
| `docs/PRD.md` | *Why* / *for whom* |
| `docs/ROADMAP.md` | *When* |
| `docs/STRATEGY.md` | *How to start* (milestones) |
| `docs/PRD-PROGRESS.md` | Running checklist — **update every ship** |
| `docs/CONTEXT.md` | User context → prompts / AI |
| `docs/CODEBASE-TOUR.md` | Engineering map + traps |
| `docs/SCALABILITY.md` | Debt ledger |
| `docs/TESTFLIGHT-RELEASE.md` | **How we archive + upload** |
| `docs/RELEASE-NOTES.md` | Tester "What's New" (docs mirror; app bundles its own copy) |
| `docs/GSV-IOS-KIT.md` | Shared SPM library — products, git pin, **when to extract** |
| `docs/archive/` | Superseded docs |

**Rule:** When UI disagrees with `DESIGN_LANGUAGE.md`, the doc wins. When the doc disagrees with reality, update the doc.

---

## Archives & TestFlight (standard)

**Scripted path is primary.** Do not leave “archive from Xcode Organizer” as the only documented path.

```bash
bash scripts/archive-testflight.sh --archive-only   # safe local rehearsal
bash scripts/archive-testflight.sh --confirm        # archive → cloud sign → upload (explicit approval required)
```

### Invariants agents must follow

- **Explicit approval before every `--confirm`** (burns a build number and counts against Apple’s daily upload limit; batch meaningful commits first).
- Archive from a clean, up-to-date `main` checkout after merging the build bump + release notes.
- Refuse dirty trees that affect the binary; override only with `ALLOW_DIRTY_DEPLOY=1`.
- **Never let export “Manage Version and Build Number”** — keep committed `YYYY.MM.DD.N`.
- Team ID `{{TEAM_ID}}`; cloud signing via ASC **Admin** API key.
- Draft What’s New into `docs/RELEASE-NOTES.md` (and `docs/TESTFLIGHT-WHATS-NEW.txt` if used).
- **Ship reply includes the TestFlight deep link** next to the build number:
  `https://testflight.apple.com/v1/app/{{APPLE_APP_ID}}` (opens TestFlight → this app).

Hard-won gotchas (document in each app’s `TESTFLIGHT-RELEASE.md` as they hit):

- ASC Bundle ID dropdown only shows **registered** Identifiers — register `com.gsv.…` first.
- Portrait-only orientations → upload error 90474 (iPad multitasking) — declare all four.
- App Manager API keys fail cloud signing — need **Admin**.
- Organizer “Manage Version and Build Number” can replace date builds with a rogue integer.

Details live in `docs/TESTFLIGHT-RELEASE.md` (filled per app).

---

## What this template intentionally omits

Per-app provider setup (Convex, Google OAuth, APNs, payments). Add `docs/*-SETUP.md` when needed — don’t bloat the starter.

## Suggested first agent session on a new app

1. Fill placeholders; set `{{BUNDLE_ID}}` = `com.gsv.{{APP_NAME_LOWER}}`.
2. Write honest Stage 0 / M0 in `STRATEGY.md` / `ROADMAP.md`.
3. Land `archive-testflight.sh` + `.env.example` **before** first ASC upload.
4. Keep `PRD-PROGRESS.md` as the living checklist from day one.
