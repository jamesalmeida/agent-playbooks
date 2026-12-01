# GSV web coding-agent playbook

> Canonical copy: [`jamesalmeida/coding-agent-playbook`](https://github.com/jamesalmeida/coding-agent-playbook) → `web/PLAYBOOK.md`.

Shared ops, git, and hosting playbook for web apps, websites, and browser-based tools across **T3 Code**, **Claude Code**, **Codex**, **Grok Bot**, and **Cursor**.

---

## 1. Spend and ship

**Do not spend money or ship to production unless asked.**

Setting up hosting is not shipping. Keep preview/staging gated until James explicitly asks for a deploy or a public URL.

---

## 2. Git, worktrees, and PRs

**Default: work in a git worktree on a short kebab-case branch, and merge via PR.**

Multiple agents may work on the same repo at the same time. Keep `~/dev/<repo>` clean on `main` for pulling, merging, and local verification.

| Do | Don’t |
|----|--------|
| Work in a dedicated git worktree on a short kebab-case branch (e.g. `add-billing-page`) | Edit directly in `~/dev/<repo>` on `main` (unless James explicitly asks for a quick `main` edit) |
| Prefix-free branch names (`fix-auth-redirect`) | Prefix branches with tool names (`claude/`, `cursor/`, etc.) |
| Run the repo’s build/typecheck/tests before opening or updating a PR | Open unverified PRs or leave finished branches hanging |
| Stage **explicit paths** only (`git add path…`) | `git add -A` |
| Keep commits/PRs authored cleanly as the configured git user | Add `Co-Authored-By:` trailers or `"Generated with ..."` footers (unless a repo explicitly requires AI disclosure) |

---

## 3. Working across harnesses (T3 Code, Claude Code, Codex, Grok Bot, Cursor)

- **Local coding agents (T3 Code, Claude Code, Codex, Cursor):** Work directly in a git worktree on your branch, run local build/test commands, and verify UI changes in a browser when requested.
- **Chat orchestrators (e.g. Grok Bot or remote assistants without a local checkout):** Do **not** write or guess repo code by hand in a chat turn. Delegate repo code to a coding agent, and do not clone the repo onto an unrelated Linux or shared assistant machine.
- **Leave other agents’ sessions and worktrees alone.** Never kill another agent’s worker or overwrite another worktree.
- **Private GitHub repos:** use `gh` CLI (GitHub MCP connectors can 404 on private repos).

---

## 4. Starting a new web app

1. **Confirm the name first.** Do not invent the product, repo, or app name — wait for James to confirm it before creating a repo or scaffolding code.
2. **Create a private GitHub repo** under `jamesalmeida`. Public only if James explicitly says so.
3. **Clone at `~/dev/<repo>`.** If the project started in a scratch directory (e.g. T3 scratch), move it into `~/dev/<repo>` with its GitHub remote early.
4. **Add starter agent docs** (`CLAUDE.md` and `AGENTS.md` from [`web/`](README.md)) with stack, run/test commands, and production URLs/guardrails.

---

## 5. Stack and infra guardrails

**Defaults:** Cloudflare for domains · Vercel for hosting · Supabase or Convex for data.

1. **Do not add a third database product** without a clear reason. Pick Supabase or Convex to fit the app.
2. **Vercel projects live on the company Vercel team**, not a personal Hobby team, unless James says otherwise.
3. **Setting up infra is not shipping.** If hosting is configured before the app should deploy, setting Ignored Build Step to `exit 0` is fine until a deploy is asked for. Keep **Vercel Authentication** on unless a public link is explicitly requested.
4. **Never paste or request secrets in chat.** Do not put a Supabase service-role key in Vercel unless the app actually needs it and James asked for it. James sets secrets himself.
5. **Do not enable extra Cloudflare features or change DNS proxying** unless asked.

---

## 6. Out of scope

- **iOS apps:** see [`ios/PLAYBOOK.md`](../ios/PLAYBOOK.md).
- **Product-specific rules:** live in that repo’s own `CLAUDE.md` / `AGENTS.md`, which overrides this playbook on conflict.
