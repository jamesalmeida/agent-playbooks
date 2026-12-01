# agent-playbooks

Shared playbook home for agents.

Agents should access this with `gh`:

```bash
gh repo clone jamesalmeida/agent-playbooks
# or
gh repo view jamesalmeida/agent-playbooks
```

## Layout

| Path | What |
|------|------|
| [`ios/`](ios/) | iOS app docs + agent ops playbook |
| [`web/`](web/) | Web app playbook ([`web/PLAYBOOK.md`](web/PLAYBOOK.md)) |
| [`skills/`](skills/) | Shared skills / templates agents can reuse |

## iOS today

Canonical git copy of the iOS playbook lives in **`ios/`**.

A working copy may also sit at `~/dev/template-ios-docs` until we symlink. Keep both in sync for now; prefer this repo when sharing or cloning elsewhere.

Start with:

- [`ios/PLAYBOOK.md`](ios/PLAYBOOK.md) — main-first, when to hand off TestFlight, cloud-agent SOP
- [`ios/README.md`](ios/README.md) — day-one docs + TestFlight scaffold for new iOS apps
- [`skills/onboard-ios-app-agent/SKILL.md`](skills/onboard-ios-app-agent/SKILL.md) — briefing a new iOS app-owner agent
