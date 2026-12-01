# CLAUDE.md — {{APP_NAME}}

{{TAGLINE}}

## Overview
- **Repo:** `github.com/jamesalmeida/{{REPO_SLUG}}`
- **Production URL:** _TBD / https://…_
- **Hosting:** Vercel (company team) — _keep Vercel Auth on unless public launch was requested_
- **Data:** _Supabase / Convex / none_

## Stack
- {{STACK_BULLETS}}

## Local Development & Verification
```bash
# install
npm install

# dev server
npm run dev

# checks (run before opening/updating a PR)
npm run build
npm test
```

## Architecture Notes
- _Replace with 3–5 load-bearing invariants, key routes, or dependency version locks._
- Secrets live in `.env.local` (gitignored) and hosting env vars — never commit or print secrets.

## Workflow & Guardrails
- Shared web playbook: **`~/dev/coding-agent-playbook/web/PLAYBOOK.md`** (this file overrides on conflict).
- **Worktree + PR default:** Work in a git worktree on a short kebab-case branch (no tool prefixes like `claude/` or `cursor/`). Keep `~/dev/{{REPO_SLUG}}` clean on `main`.
- **Stage explicit paths only** (`git add path…`); never `git add -A`.
- **Clean authorship:** No `Co-Authored-By:` trailers or AI tool footers in commits/PRs.
- **Never spend money or deploy to production without explicit approval.** Setting up hosting is not shipping.
