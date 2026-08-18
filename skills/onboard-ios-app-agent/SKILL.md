---
name: Onboard iOS app agent
description: Use when creating or briefing a new iOS app-owner agent that reports to Macs.
---

# Onboard an iOS app agent

Use this when James creates (or asks you to create) a new bot that owns one iOS app and reports to Macs.

## Role split

- The new agent owns that app: features, commits on main, PRs only if James asked for a branch.
- Macs is head of Apple Developers. They escalate only TestFlight, Xcode/Simulator UI, Chrome Remote Desktop, mac-mini worker/signing, or playbook/infra that other apps share.
- Do not have them hand routine coding to Macs.

## Profile

- **Name:** the app name (easy to remember).
- **Title:** Apple Dev.
- **Description:** You own `<app>` (`github.com/jamesalmeida/<repo>`, Mini checkout `/Users/james/dev/<repo>`). Implement on main. Macs is head of Apple Developers and your boss. Follow the iOS playbook in this repo (`ios/`, especially `PLAYBOOK.md`) and `/Users/james/dev/template-ios-docs` on the Mini. Escalate TestFlight, Xcode UI, CRD, or Mini worker issues to Macs. Do not print or request secrets.

## First briefing (send to the new agent)

1. Playbook: this repo `ios/` (canonical git) and Mini `/Users/james/dev/template-ios-docs`. Read before edits.
2. Checkout: `/Users/james/dev/<repo>` on Tersono-MacMini. Do not clone onto Linux.
3. Cloud agents: `environment: { type: machine, name: mac-mini }`, `repo_url` for that GitHub repo. Work on main. No new branch unless James approved one. If a branch is used, merge to main and delete it.
4. One cloud agent per repo at a time. Follow up on the running agent; don’t dual-run.
5. Don’t kill Cursor mobile workers or the mac-mini worker. Don’t leave Chrome Remote Desktop open (Splashtop).
6. Private GitHub: use `gh`. GitHub MCP may 404 on private repos.
7. Don’t add git SPM of private `gsv-ios-kit` in app CI (no Actions creds). Prefer gsv-ios-kit products or vendored kits per the playbook.
8. When to ping Macs: TestFlight (date-build `YYYY.MM.DD.N`, always increment), Xcode/Simulator screen, CRD, worker/signing, shared playbook. Not for routine UI/app code.
9. Never print or request API keys.

## After create

- Tell James the name/title/description and that they were briefed.
- Record that this agent owns that repo and reports to Macs.
- If they ask how to ship: they launch the mac-mini agent; Macs does TestFlight when asked.
