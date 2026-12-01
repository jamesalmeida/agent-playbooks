# GSV iOS shared playbook

> Canonical git copy: [`jamesalmeida/agent-playbooks`](https://github.com/jamesalmeida/agent-playbooks) → `ios/PLAYBOOK.md`.

Canonical ops playbook for **app-owner agents** (Konteks, Memex, Poaster, Sidney, Ooko, Relay, future Apple Dev agents) and the **Apple Developers** head.

Git home: [agent-playbooks](https://github.com/jamesalmeida/agent-playbooks) (`ios/`). A working copy may also sit at `~/dev/template-ios-docs/` until we symlink. Copy or link from app `CLAUDE.md` / agent briefings; keep this file as the source of truth for cross-app agent ops.

---

## 1. Main-first branch policy (only rule)

**Work on `main`.** Commit and push to `main` in the app repo you own.

| Do | Don’t |
|----|--------|
| Edit, commit, and push on `main` | Create a feature / `cursor/*` branch unless James **explicitly** asks |
| If James asked for a branch: finish → **merge to `main`** → **delete local + remote** branch | Leave finished branches hanging |
| TestFlight date-build bumps: land on `main` (merge first if a cloud VM used a PR) | Leave a `CURRENT_PROJECT_VERSION` bump on `cursor/*`, or archive from a pre-merge SHA |
| One agent per repo at a time (follow up the existing run) | Dual-run two cloud agents on the same repo |
| Stage **explicit paths** only (`git add path…`) | `git add -A` |

**TestFlight bumps are not an exception.** App-owners bump `CURRENT_PROJECT_VERSION` (`YYYY.MM.DD.N`, never reuse a burned number) themselves and **merge that bump to `main`** (and write What’s New in `docs/TESTFLIGHT-WHATS-NEW.txt`) **before** anyone pulls the desk checkout to archive. A cloud VM may use a PR only if it is merged to `main` first. Then send the SHA on `main` to the Apple Developers head. Archiving from a `cursor/*` branch or a pre-merge SHA is a bug. See §3.

James’s latest instruction wins over older “stay off main / always PR” notes. There is **no** standing stay-off-main rule.

If you find leftover “always branch / never push main” text in a copied app template, treat **this playbook** as authoritative and fix the copy when you touch that app’s docs.

---

## 2. Cloud-agent launch SOP

**All iOS app code** (features, refactors, repo edits) launches on a **Cursor cloud VM**. Do **not** implement in a chat turn.

App-owner and Apple Dev agents launch that agent on a **Cursor cloud VM** — **not** the desk machine — unless James **explicitly** asks for the desk machine.

This wins over any older “coding SOP = desk machine” note.

Desk checkout `~/dev/<repo>` is for **`git pull` and device test only**. It is not the default coding workspace.

### Launch settings (app code)

| Field | Value |
|-------|--------|
| **Environment** | Cursor **cloud VM** (default). Use the desk machine **only** if James explicitly asks. |
| **`repo_url`** | That **app’s** GitHub URL (e.g. `https://github.com/jamesalmeida/memex`) — never a unrelated repo |
| **Desk checkout** | `~/dev/<repo>` — **git pull + device test only**, not where coding agents land work |
| **Branch** | `main` (see §1) |
| **Host for TestFlight / archive / Xcode UI** | Desk machine (Apple Developers head) |

### Hard rules

1. **App code → cloud VM.** Do not default to the desk machine for features or refactors. Desk machine only when James explicitly asks.
2. **Desk checkout is pull + device test.** `~/dev/<repo>` is not the coding workspace.
3. **Xcode / signing / TestFlight stay on the desk machine.** Do not archive, sign, or upload from a Linux cloud VM. The Apple Developers head runs those on the desk machine (see §3).
4. **Do not kill** other agents’ workers. Leave other agents’ sessions alone.
5. **One cloud agent per repo at a time.** If a run for that app is already active, **follow up** that run — do not start a second parallel agent on the same repo.
6. **Remote desktop:** prefer **Splashtop**. Do **not** leave Chrome Remote Desktop open (it fights Splashtop / the desk session). Close it when done; don’t leave it parked.

### Desk machine — checkout, TestFlight, Xcode UI

Keep the desk machine in the loop for:

- **Checkout:** `~/dev/<repo>` — `git pull` after the cloud agent pushes to `main`; device test on a plugged-in iPhone
- **TestFlight / archive:** the Apple Developers head runs `scripts/archive-testflight.sh --confirm` on the desk machine, with What’s New tester notes (see §3)
- **Xcode / Simulator UI** that needs the live Mac display

### Docs-only / playbook edits on the desk machine

When updating this playbook or `~/dev/AGENTS.md` from a desk-machine agent: edit in place on `main` (that folder is **not** its own git repo). Do not invent a GitHub remote for `template-ios-docs` unless James asks.

---

## 3. When to ping the Apple Developers head

App-owners **launch a Cursor cloud agent on a Cursor cloud VM** for product work (SwiftUI, Convex, docs in their app). Do not write that code in a chat turn.

**The Apple Developers head still owns** TestFlight, Xcode/Simulator UI, Chrome Remote Desktop, desk-machine worker/signing, and shared playbook infra. Ping them only for that:

| Ping the Apple Developers head for | App-owners launch a cloud agent for |
|------------------------------------|-------------------------------------|
| **TestFlight** archive/upload (`scripts/archive-testflight.sh --confirm`) with What’s New tester notes — send the **SHA on `main`** after the bump is merged | Feature code, UI, backend, PRD-PROGRESS |
| Archive from the desk checkout of `origin/main` after that merge — never from `cursor/*` or a pre-merge SHA | **Date-build bump** `YYYY.MM.DD.N` — **app-owners increment themselves** (never reuse a burned number), merge to `main`, write What’s New; Design/docs product decisions inside the app |
| Xcode / Simulator UI that needs the live Mac display | App source edits on a **Cursor cloud VM** (not the desk machine unless James asked) |
| **Remote desktop** session issues | Following up their own cloud agent run |
| Worker down, signing failures, ASC / API key / provisioning | Convex `dev` pushes for their own project (when already set up) |
| Playbook / infra shared by other apps (`template-ios-docs`, kit release process, desk-machine worker) | App-local README / CLAUDE tweaks |

**Out of scope for Apple Devs:** live-connector work (email, calendar, house). Leave that to the connector owners.

### TestFlight (hard rules)

#### Cut sequence (bump → merge to main → archive)

When a cut is ready for TestFlight:

1. **App-owner bumps** `CURRENT_PROJECT_VERSION` (`YYYY.MM.DD.N`, never reuse a burned number).
2. **Merge that bump to `main`** and write What’s New in `docs/TESTFLIGHT-WHATS-NEW.txt`.
3. **Then send the Apple Developers head** the SHA on `main`. They archive (`scripts/archive-testflight.sh --confirm` on the desk machine).

Hard:

- Do **not** leave the bump on a `cursor/` branch.
- Cloud VM may use a PR only if it is merged to `main` **before** anyone pulls the desk checkout to archive.
- The desk pull for archive must be `origin/main` after the merge. Archiving from a `cursor/*` branch or a pre-merge SHA is a bug.
- App-owners stay off `archive-testflight.sh`.

#### Date-build numbers

Format: `YYYY.MM.DD.N` (zero-padded month/day; `N` = nth build that calendar day).

1. **Always increment** `CURRENT_PROJECT_VERSION` **before** archive / TestFlight. App-owners do this bump and merge it to `main`; the Apple Developers head does not bump.
2. Same day → increment `N` only. New day → `YYYY.MM.DD.1`.
3. **Never reuse a burned number.** Once Apple has seen a build number, it is gone — even if the upload failed after that.
4. **Never** let Xcode Organizer “Manage Version and Build Number.” That produced marketing version `2027` and requires a new marketing-version train.
5. Ship reply includes build number + TestFlight deep link (`docs/TESTFLIGHT-RELEASE.md` / user rule `ios-commit-push-testflight`).

#### What’s New tester notes (required — not a reminder)

Every TestFlight upload **MUST** include What’s New tester notes. A leftover reminder such as “Don’t forget tester notes” is **not** a completed step.

1. Draft notes from commits since the last upload.
2. Shape (example): Konteks `2026.08.21.1` — `Build YYYY.MM.DD.N — …` (app name + date-build + short change summary).
3. Pass the drafted notes through `scripts/archive-testflight.sh` (or equivalent). Do not upload without them.

---

## Related paths

| Path | Role |
|------|------|
| `~/dev/AGENTS.md` | Dev-folder map; **main-first** (must match this playbook) |
| `~/dev/template-ios-docs/CLAUDE.md` | Per-app agent template (concurrency = main-first) |
| `~/dev/template-ios-docs/docs/TESTFLIGHT-RELEASE.md` | Per-app TestFlight recipe template |
| `~/dev/gsv-ios-kit` | Shared SPM (git tag + `exactVersion`) |
