# TestFlight releases — {{APP_NAME}}

> **Last updated:** YYYY-MM-DD — Scripted path is **primary**.

`scripts/archive-testflight.sh` takes a committed `main` build to TestFlight: **archive (Release, generic iOS device) → cloud-signed export → upload**.

## One-time setup

1. **ASC Team Key** with **ADMIN** role (App Manager keys fail cloud signing).
2. `.p8` → `~/.appstoreconnect/private_keys/AuthKey_<KEYID>.p8`
3. **`.env.local`** (gitignored):

```bash
{{APP_NAME_ENV}}_ASC_KEY_ID=<key id>
{{APP_NAME_ENV}}_ASC_ISSUER_ID=<issuer uuid>
```

See `.env.example`.

4. **Bundle ID** registered + ASC app created: **`{{BUNDLE_ID}}`** (convention `com.gsv.{{APP_NAME_LOWER}}`).
5. **Team** `{{TEAM_ID}}` in project / script.
6. App icon 1024 opaque; all four interface orientations (ASC 90474 otherwise).

## Shipping a build

```bash
bash scripts/archive-testflight.sh --archive-only   # safe local rehearsal
bash scripts/archive-testflight.sh --confirm        # archive → upload (explicit approval required)
```

### Rules (agents)

- **Explicit approval before every `--confirm`** — never auto-upload on commit & push; batch meaningful commits (Apple enforces daily upload limits).
- **Archive from clean `main`** — merge the `YYYY.MM.DD.N` build bump and What’s New notes to `main` first, then pull clean `origin/main` before running `--confirm`.
- Refuse dirty binary-affecting paths (`ALLOW_DIRTY_DEPLOY=1` to override).
- **Never bumps automatically** — committed `YYYY.MM.DD.N` wins (`manageAppVersionAndBuildNumber=false`); never reuse a burned number.
- Archives in `build/testflight/` (gitignored).
- **Ship reply always includes the build number + TestFlight deep link** so James can open the app’s beta page on his phone in one tap.

## Deep link (open TestFlight → {{APP_NAME}})

After an upload, include this in the ship reply:

**https://testflight.apple.com/v1/app/{{APPLE_APP_ID}}**

(`{{APPLE_APP_ID}}` is this app’s App Store Connect numeric id — fill it
after the ASC app is created. Lookup: ASC API
`GET /v1/apps?filter[bundleId]={{BUNDLE_ID}}`.) Opens TestFlight to
{{APP_NAME}}’s beta page (Install / Update once Apple finishes processing).
Per-build deep links aren’t reliably public; app-level is the practical one.

## Compliance notes

- Set `ITSAppUsesNonExemptEncryption` appropriately
- Document Health / AI / third-party data in review notes if applicable

## What's New

Draft tester notes into `docs/RELEASE-NOTES.md` (and `docs/TESTFLIGHT-WHATS-NEW.txt` if used) from commits since the last upload.
