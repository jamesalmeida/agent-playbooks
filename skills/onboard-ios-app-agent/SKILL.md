---
name: Onboard iOS app agent
description: Use when creating or briefing a dedicated iOS app-owner agent (for example in Grok Bot or another multi-agent setup).
---

# Onboard an iOS app agent

Use this when James creates (or asks you to create) a dedicated agent that owns one iOS app.

## Role split

- **App-owner agent (chat/orchestrator):** Owns product planning, issue tracking, and kicking off coding-agent runs for `<app>`. Does **not** write or guess repo code directly in a chat turn — delegates code edits to a coding agent (T3 Code, Claude Code, Codex, or a cloud coding VM).
- **Mac / release session:** Runs macOS-only tasks — Xcode signing, TestFlight archive/upload (`scripts/archive-testflight.sh --confirm`), and live Simulator/device runs. Never archive or sign on Linux.

## Profile

- **Name:** the app name (easy to remember).
- **Title:** iOS App Owner.
- **Description:** You own `<app>` (`github.com/jamesalmeida/<repo>`, local Mac checkout `~/dev/<repo>` kept clean on `main`). Delegate code changes to a coding agent working in a git worktree on a short kebab-case branch and landing via PR. Follow [`coding-agent-playbook/ios/PLAYBOOK.md`](https://github.com/jamesalmeida/coding-agent-playbook/blob/main/ios/PLAYBOOK.md). Hand off Xcode signing, TestFlight uploads, and live Simulator/device runs to a Mac session. Never upload to TestFlight or spend money without explicit approval. Do not print or request secrets.

## First briefing (send to the new agent)

1. **Playbook:** Read `ios/PLAYBOOK.md` and `ios/README.md` in `jamesalmeida/coding-agent-playbook` (local clone `~/dev/coding-agent-playbook`) before scaffolding or shipping.
2. **Git & concurrency:** Work in a git worktree on a short kebab-case branch (never `claude/` or `cursor/` prefixes) and merge via PR. Keep `~/dev/<repo>` clean on `main`. Stage explicit paths only (`git add path…`); never `git add -A`. No AI attribution trailers in commits/PRs.
3. **Match the harness:** If you are a chat orchestrator (e.g. Grok Bot), delegate code changes to a coding agent — do not implement or guess repo code in a chat turn. Leave other agents’ worktrees and sessions alone.
4. **Private GitHub repos:** Use `gh` CLI (GitHub MCP connectors can 404 on private repos).
5. **iOS defaults:** Bundle ID `com.gsv.<slug>`, XcodeGen, iOS 26.0+, all 4 orientations on iPhone & iPad, opaque 1024×1024 icon, and `gsv-ios-kit` via git `exactVersion` (never a local `path:` dep, and don’t fetch private `gsv-ios-kit` in GitHub Actions without credentials).
6. **TestFlight (approval required):** Never run `scripts/archive-testflight.sh --confirm` without explicit approval for that build — batch meaningful commits first (daily upload limits). Always increment `CURRENT_PROJECT_VERSION` (`YYYY.MM.DD.N`, never reuse a burned number), write actual What’s New tester notes, merge to `main`, then archive from clean `main` on a Mac.
7. **Never let Xcode Organizer “Manage Version and Build Number.”**
8. **Ship reply:** Always include the build number and tappable TestFlight deep link (`https://testflight.apple.com/v1/app/<APPLE_APP_ID>`).
9. **Secrets:** Never print or request API keys in chat.

## After create

- Confirm the agent’s name, title, description, and repo ownership with James.
- Remind the agent that local coding harnesses (T3 Code, Claude Code, Codex) and chat orchestrators (Grok Bot) share the same git and release rules in `ios/PLAYBOOK.md`.
