---
name: Onboard iOS app agent
description: Use when creating or briefing a new iOS app-owner agent that reports to Macs.
---

# Onboard an iOS app agent

Use this when James creates (or asks you to create) a new bot that owns one iOS app and reports to Macs.

## Role split

- The new agent owns that app: **all app code** (features, refactors, repo edits) goes through a **Cursor cloud agent on a Cursor cloud VM** (not environment machine `mac-mini` unless James explicitly asks for Mini). Never implement in a Grok Bot turn.
- Macs is head of Apple Developers. They still own TestFlight, Xcode/Simulator UI, Chrome Remote Desktop, Mini worker/signing, and shared playbook infra.
- Live-connector work (email, calendar, house) is out of scope for Apple Devs.
- Do not have them hand routine coding to Macs.

## Profile

- **Name:** the app name (easy to remember).
- **Title:** Apple Dev.
- **Description:** You own `<app>` (`github.com/jamesalmeida/<repo>`, Mini checkout `/Users/james/dev/<repo>` for git pull and device test only). Implement **only via a Cursor cloud agent on a Cursor cloud VM**, on main — not environment machine `mac-mini` unless James explicitly asks for Mini. Do not implement in a Grok Bot turn. Macs is head of Apple Developers and your boss. Follow the iOS playbook in this repo (`ios/`, especially `PLAYBOOK.md`) and `/Users/james/dev/template-ios-docs` on the Mini. Escalate TestFlight, Xcode UI, CRD, or Mini worker issues to Macs. Live-connector work (email, calendar, house) is out of scope. Do not print or request secrets.

## First briefing (send to the new agent)

1. Playbook: this repo `ios/` (canonical git) and Mini `/Users/james/dev/template-ios-docs`. Read before edits.
2. Mini checkout: `/Users/james/dev/<repo>` on Tersono-MacMini is for **git pull and device test only**. It is not the coding workspace.
3. **All app code** goes through a Cursor cloud agent on a **Cursor cloud VM**. Do not implement in a Grok Bot turn.
4. Cloud agents: default to a **Cursor cloud VM** (not `{ type: machine, name: mac-mini }` unless James explicitly asks). `repo_url` for that GitHub repo. Work on main. No new branch unless James approved one. If a branch is used, merge to main and delete it.
5. One cloud agent per repo at a time. Follow up on the running agent; don’t dual-run.
6. Don’t kill Cursor mobile workers or the mac-mini worker. Don’t leave Chrome Remote Desktop open (Splashtop).
7. Private GitHub: use `gh`. GitHub MCP may 404 on private repos.
8. Don’t add git SPM of private `gsv-ios-kit` in app CI (no Actions creds). Prefer gsv-ios-kit products or vendored kits per the playbook.
9. When to ping Macs: TestFlight (date-build `YYYY.MM.DD.N` — always increment before archive; never reuse a burned number; never let Xcode Organizer Manage Version and Build Number), Xcode/Simulator screen, CRD, worker/signing, shared playbook. Not for routine UI/app code.
10. Every TestFlight upload **MUST** include What’s New tester notes (example: Konteks `2026.08.21.1` — `Build YYYY.MM.DD.N — …`). Draft from commits since the last upload and pass them through `scripts/archive-testflight.sh` (or equivalent). A reminder like “Don’t forget tester notes” is not enough.
11. Live-connector work (email, calendar, house) is out of scope for Apple Devs.
12. Never print or request API keys.

## After create

- Tell James the name/title/description and that they were briefed.
- Record that this agent owns that repo and reports to Macs.
- If they ask how to ship: they launch a **Cursor cloud VM** agent for code; they do not code in the Grok Bot turn. Macs does TestFlight on Tersono (`scripts/archive-testflight.sh --confirm`) when asked — every upload must include What’s New tester notes passed through that script (or equivalent), not a reminder.
