# agent-playbooks

Shared **private** playbook home for GSV AI agents.

Agents should access this with `gh` (private repo):

```bash
gh repo clone jamesalmeida/agent-playbooks
# or
gh repo view jamesalmeida/agent-playbooks
```

## Layout

| Path | What |
|------|------|
| [`ios/`](ios/) | iOS app docs + agent ops playbook (from Mini `template-ios-docs`) |
| [`web/`](web/) | Web app agent playbook (stub — fill when we start web apps) |
| [`skills/`](skills/) | Shared private skills / templates agents can reuse |

## iOS today

Canonical git copy of the iOS playbook lives in **`ios/`**.

On Tersono-MacMini, a working copy also remains at `/Users/james/dev/template-ios-docs` until we decide to symlink. Keep both in sync for now; prefer this repo when sharing or cloning elsewhere.

Start with:

- [`ios/PLAYBOOK.md`](ios/PLAYBOOK.md) — main-first, when to ping Macs, cloud-agent SOP
- [`ios/README.md`](ios/README.md) — day-one docs + TestFlight scaffold for new GSV iOS apps
- [`skills/onboard-ios-app-agent/SKILL.md`](skills/onboard-ios-app-agent/SKILL.md) — briefing a new iOS app-owner agent that reports to Macs
