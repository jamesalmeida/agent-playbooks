# GSV web shared playbook

> Canonical git copy: [`jamesalmeida/agent-playbooks`](https://github.com/jamesalmeida/agent-playbooks) → `web/PLAYBOOK.md`.

Canonical ops playbook for web apps, websites, and browser-based tools.

Git home: [agent-playbooks](https://github.com/jamesalmeida/agent-playbooks) (`web/`).

---

## 1. Spend and ship

**Do not spend money or ship to production unless asked.**

Setting up hosting is not shipping.

---

## 2. New web app

### Hard rules

1. **Do not invent the product, repo, or app name.** Get the name confirmed before creating a repo or starting a coding agent.
2. **Private GitHub repo under `jamesalmeida`.** Public only if James says so.
3. **A coding agent writes the code.** Do not write or investigate repo code by hand in chat. Do not clone the repo onto Linux or a shared assistant machine.
4. **One coding agent per repo at a time.**

### Sequence

1. Get the name confirmed. Do not invent it. Wait for that before creating a repo or starting a coding agent.
2. Create a **private GitHub repo** under `jamesalmeida`. Public only if James says so.
3. A **coding agent** writes the code. Do not write or investigate repo code by hand in chat. Do not clone onto Linux or a shared assistant machine. One coding agent per repo at a time.
4. Clone to the desk machine at `~/dev/<repo>`.

---

## 3. Stack

### Hard rules

1. **Do not add a third database product** without a reason. Supabase or Convex; pick what fits.
2. **Vercel projects live on the company Vercel team**, not a personal Hobby team, unless James says otherwise.
3. **Setting up infra is not shipping.** If hosting is set up but the app should not deploy yet, Ignored Build Step `exit 0` is fine until a deploy is asked for. Keep Vercel Auth on unless a public link is asked for.
4. **Never paste secrets in chat.** Do not put a Supabase service-role key in Vercel unless the app needs it and that was asked. James sets secrets himself.
5. **Do not enable extra Cloudflare features or change DNS proxying** unless asked.

Cloudflare for domains. Vercel for hosting. Supabase or Convex for data.

---

## 4. Out of scope

iOS is a separate playbook: [`ios/PLAYBOOK.md`](../ios/PLAYBOOK.md).

Product-specific standing rules live with that product, not here.
