# iOS app docs + release template

> Canonical git copy: [`jamesalmeida/agent-playbooks`](https://github.com/jamesalmeida/agent-playbooks) → `ios/`.

Reusable kit for new **James / GSV** iOS repos (pattern from Konteks → Memex → Sidney).

Copy into a new repo root, fill placeholders, and treat this as **day-one setup** — not optional polish.

**Shared agent ops:** [`PLAYBOOK.md`](PLAYBOOK.md) — main-first branches, cloud-agent launch on a **Cursor cloud VM** (Mini for checkout / TestFlight / Xcode UI only), when to ping Apple Developers / Macs. Git home: [agent-playbooks](https://github.com/jamesalmeida/agent-playbooks) (`ios/`). Mini working copy also at `/Users/james/dev/template-ios-docs`.

## Quick start

```bash
# from the new repo root
cp -R /path/to/sidney/docs-template/. .
mv README.app.md README.md   # if you don't already have a README
mkdir -p scripts
cp scripts/archive-testflight.sh.template scripts/archive-testflight.sh
chmod +x scripts/archive-testflight.sh
# fill placeholders (see below), then customize PROJECT/SCHEME/dirty paths in the script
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
| `{{AUTHOR}}` | Owner | James Almeida |
| `{{YEAR}}` | Copyright year | 2026 |
| `{{IOS_MIN}}` | Deployment target | 26.0 |
| `{{TEAM_ID}}` | Apple Team ID | `WZRRA4NFBY` |
| `{{APPLE_APP_ID}}` | ASC numeric app id (for TestFlight deep link; fill after ASC app exists) | `6791442948` |
| `{{STACK_BULLETS}}` | Short stack list | SwiftUI · SwiftData · Keychain |
| `{{PRIMARY_SURFACE}}` | What users open first | chat thread |
| `{{BACKEND}}` | `none` / `Convex` / etc. | none (local-first) |

### Bundle ID convention (required)

```
com.gsv.{{APP_NAME_LOWER}}
```

Examples: `com.gsv.sidney`, `com.gsv.konteks`, `com.gsv.memex`.

Do **not** use `com.{{name}}.app`, Xcode’s auto `XC …` ids for the ASC app record, or a random reverse-DNS. Register the explicit App ID in Developer → Identifiers **before** creating the App Store Connect app (ASC only lists already-registered ids).

### sed helper

```bash
APP=sidney
APP_TITLE=Sidney
APP_ENV=SIDNEY
find . -type f \( -name '*.md' -o -name '*.template' -o -name '.env.example' \) ! -path './.git/*' -print0 | xargs -0 sed -i '' \
  -e "s/{{APP_NAME}}/${APP_TITLE}/g" \
  -e "s/{{APP_NAME_LOWER}}/${APP}/g" \
  -e "s/{{APP_NAME_ENV}}/${APP_ENV}/g" \
  -e "s/{{BUNDLE_ID}}/com.gsv.${APP}/g" \
  -e "s/{{TAGLINE}}/Your tagline here./g" \
  -e "s/{{DOMAIN}}/TBD/g" \
  -e "s/{{AUTHOR}}/James Almeida/g" \
  -e "s/{{YEAR}}/2026/g" \
  -e "s/{{IOS_MIN}}/26.0/g" \
  -e "s/{{TEAM_ID}}/WZRRA4NFBY/g"
mv scripts/archive-testflight.sh.template scripts/archive-testflight.sh
chmod +x scripts/archive-testflight.sh
```

---

## New iOS repo checklist (day one)

Do these in order when spinning up an app:

1. **Scaffold** XcodeGen / Xcode project; sources under `{{APP_NAME}}/` (or `ios/…`).
2. **Bundle ID** = `com.gsv.{{APP_NAME_LOWER}}` in project settings.
3. **Team** = `{{TEAM_ID}}` (`DEVELOPMENT_TEAM`).
4. **Versioning:** marketing `1.0` (or `1.0.0`); build `YYYY.MM.DD.N` (e.g. `2026.07.15.1`). Bump `.N` on each shippable commit. After each TestFlight upload, the ship reply includes the build number **and** the TestFlight deep link (see Archives & TestFlight below).
5. **`gsv-ios-kit`:** SPM `https://github.com/jamesalmeida/gsv-ios-kit.git` (exactVersion tag), product `GSVAbout` (and `GSVChatUI` / re-exported kits as needed). Bundle `RELEASE-NOTES.md` in the app target. Drop `GSVBuildSection()` into Settings. Do **not** use a local `path:` dep (Xcode can’t open two apps that share a path package). Do **not** vendor upstream monorepo iOS ports into the app — re-export via gsv-ios-kit (`docs/GSV-IOS-KIT.md`). Agents should **suggest kit extractions** for reusable UI instead of rebuilding per app.
6. **App icon** 1024×1024 **opaque** (no alpha) in `AppIcon.appiconset`.
7. **Info.plist:** all four `UISupportedInterfaceOrientations` (and `~ipad`) — ASC rejects portrait-only for iPad multitasking. Set `ITSAppUsesNonExemptEncryption` appropriately.
8. **Capabilities:** only what you use (e.g. HealthKit). Skip iCloud/CloudKit until you actually sync.
9. **Register App ID** at developer.apple.com → Identifiers (explicit `com.gsv.…`, enable caps).
10. **Create ASC app** with that bundle ID; SKU e.g. `{{APP_NAME_LOWER}}-ios`; display name `{{APP_NAME}}`. Record the numeric **Apple ID** as `{{APPLE_APP_ID}}` in `docs/TESTFLIGHT-RELEASE.md` + the archive script’s success echo.
11. **Docs chain** from this template (`CLAUDE.md` + `docs/*`).
12. **TestFlight script** — copy `scripts/archive-testflight.sh.template` → `scripts/archive-testflight.sh`, fill `PROJECT` / `SCHEME` / dirty paths / `{{APPLE_APP_ID}}`.
13. **`.env.local`** with `{{APP_NAME_ENV}}_ASC_KEY_ID` + `_ASC_ISSUER_ID` (Admin Team Key; `.p8` in `~/.appstoreconnect/private_keys/`). May fall back to Konteks keys on this machine.
14. **First upload:** `bash scripts/archive-testflight.sh --confirm` (announce first; reply with deep link).

---

## Docs chain (what each file is for)

| File | Source of truth for |
|------|---------------------|
| `PLAYBOOK.md` | **Cross-app agent ops** (main-first, cloud VM for app code, ping Macs for TestFlight / Xcode) |
| `CLAUDE.md` | Agent entry: stack, main-first concurrency, **TestFlight script** |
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

**Scripted path is primary** — same as Konteks / Memex / Sidney. Do not leave “archive from Xcode Organizer” as the only documented path.

```bash
bash scripts/archive-testflight.sh --archive-only   # rehearsal
bash scripts/archive-testflight.sh --confirm        # archive → cloud sign → upload
```

### Invariants agents must follow

- **Announce + explicit approval before every `--confirm`** (burns build number at Apple).
- Refuse dirty trees that affect the binary; override only with `ALLOW_DIRTY_DEPLOY=1`.
- **Never let export “Manage Version and Build Number”** — keep committed `YYYY.MM.DD.N`.
- Team ID `{{TEAM_ID}}`; cloud signing via ASC **Admin** API key.
- Draft What’s New into `docs/RELEASE-NOTES.md`.
- **Ship reply includes the TestFlight deep link** next to the build number:
  `https://testflight.apple.com/v1/app/{{APPLE_APP_ID}}` (opens TestFlight → this app on James’s phone).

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
