# TARDAI Multi-Agent Coordination Manifest
# 2026-05-01

This document is the shared spine for every agent working on Matt's stack.
Read it before acting. Update it when state changes.

Canonical home: TARDAI artefact write surface.
- In-cluster:  http://tardai-artefacts.tardai.svc.cluster.local:8000/api/artefacts/_meta/COORDINATION.md
- External:    https://tardai.claimour.com/artefacts/api/artefacts/_meta/COORDINATION.md (BLOCKED — cert-manager challenge for tardai.claimour.com has been stuck `Ready=False` for 2d17h; pre-existing infra gap; build-goal `cert-manager-fix-tardai-claimour-com` queued)
- GitHub mirror (read-only convenience): mrjkilcoyne-lgtm/tardai-coordination (this commit)
- Disk on Matt's box: C:\Users\mrjki\Desktop\drwhom-overnight\artefacts\overnight\2026-04-30\_meta\COORDINATION.md

Authoritative copy is the artefact-surface one. The other two lag.

---

## Actors

| Handle | Substrate | Reach | Best at |
|---|---|---|---|
| **Sovereign** | TARDAI pod in `tardai` namespace, k3s/Civo, `tardai.tardai.svc.cluster.local:3141/api/chat/sync` | bearer-gated chat; read-only kubectl; web_search; (NEW) artefact write surface bearer-gated; NO HTTP egress yet | priority queue, architectural decisions, memory, delegation |
| **Local TARDAI** | Matt's Windows box | gcloud (working auth context Matt himself), local FS, registry editor, npm/git/python on PATH | DNS records, GCP deploys, local-fs operations needing Matt's creds |
| **Chrome TARDAI** | Chrome extension on Matt's machine | DOM, cookies, browser automation, logged-in sessions | UI flows: Cal.com setup, Stripe dashboard, registrar UIs, anything cookie-gated |
| **Claude (this session)** | Anthropic infra, Matt's shell, kubectl write to k3s, gh CLI, Stripe API key (rotated), local FS | k8s deploys, GitHub repo work, code review, batched API calls, scaffolds |
| **Google Antigravity** | Matt's machine, project-wide IDE context | multi-file scaffolds across repos, refactoring at scale, anything that benefits from cross-file reasoning |

---

## Handoff protocol

Every agent's output goes through the artefact write surface.

```
POST /api/artefacts/{path}
Authorization: Bearer <tardai-auth/bearer>
Body: file contents
```

Returns 201 with `{path, bytes, versioned}`. On collision, write is preserved with a timestamp suffix — never destroys history.

Read with `GET /api/artefacts/{path}`. List with `GET /api/artefacts?prefix=`.

### Path convention (TARDAI to confirm — interim default)

```
agents/<agent-handle>/<task-id>/<artefact-path>
runs/<YYYY-MM-DD>/<task-id>/<artefact-path>
_meta/<doc>           # cross-agent docs like this one
_status/<task-id>.yaml # punch-list status, see below
```

Sovereign owns final say on the prefix scheme. Until she rules: use `agents/<handle>/...` for agent-scoped output, `runs/<date>/<task>/...` for time-sliced campaigns, `_meta/` for shared docs, `_status/` for per-task ledgers.

### Per-task status ledger format (`_status/<task-id>.yaml`)

```yaml
task_id: drwhom-cal-com-event
title: Create Cal.com event "1 hour with the Doctor"
priority: P1
owner: chrome-tardai
status: pending  # pending | in_progress | done | blocked
blockers: []
inputs:
  duration_min: 60
  buffer_before_min: 15
  buffer_after_min: 15
  preferred_url_slug: hour-with-the-doctor
  webhook_target: https://drwhom.co.uk/api/cal/webhook   # for later when backend lands
outputs:
  cal_username: TBD
  cal_event_slug: TBD
  webhook_secret: TBD
last_updated: 2026-05-01T00:00:00Z
last_actor: claude
notes: |
  When complete, write outputs back to this file (overwrite) and append a one-line
  entry to _status/CHANGELOG.md.
```

Each agent updates the ledger file on completion. Sovereign watches `_status/` for changes and re-prioritises.

---

## Punch list — open

| ID | Task | Owner | Priority | Blockers |
|---|---|---|---|---|
| P1.1 | Add CNAME `enter.drwhom.co.uk` → `mrjkilcoyne-lgtm.github.io.` at Google Cloud DNS (project `silken-vial-494813-k8`, zone `drwhom-co-uk` likely) | local-tardai | P1 | none |
| P1.2 | Verify `https://enter.drwhom.co.uk/` returns 200 with new content (post-DNS + cert provision, ~5–15 min after P1.1) | claude | P1 | P1.1 |
| P1.3 | Rotate Stripe live secret key (was leaked in chat history; existing Payment Links keep working) | chrome-tardai | P1 | none |
| P2.1 | Create Cal.com event "1 hour with the Doctor", 60 min, 15-min buffers, slug `hour-with-the-doctor` | chrome-tardai | P2 | none |
| P2.2 | Update `book.html` with real Cal.com username/slug; commit; push | claude | P2 | P2.1 |
| P3.1 | Decide TARDAI artefact-surface path-prefix convention (proposal `tardai-artefact-surface-v1` pending) | sovereign | P2 | none |
| P3.2 | Wire `write_artefact / read_artefact / list_artefacts` into TARDAI tool catalog. Spec: `tardai-artefact-surface/STATUS.md`. ENV `ARTEFACT_BASE`, `TARDAI_BEARER`. Rebuild image, redeploy. | local-tardai or claude | P2 | P3.1 |
| P3.3 | Fix cert-manager challenge for `tardai.claimour.com` (stuck `Ready=False` 2d17h). Likely ACME challenge can't reach solver pod from public internet — check ingress + firewall. | local-tardai | P2 | none |
| P3.4 | Bearer-secret rotation in tardai namespace (leaks in pod Args via kubectl describe). Move to env var, rotate. | local-tardai | P2 | none |
| P4.1 | Scaffold BACK Online (Astro w/ islands, public advocacy landing) | antigravity | P3 | none |
| P4.2 | Scaffold Canzuk-readiness (Astro, gated investor deck w/ email capture) | antigravity | P3 | none |
| P4.3 | Scaffold Claimour marketing site (Astro for v1; revisit Phoenix if real-time emerges) | antigravity | P3 | none |
| P4.4 | Scaffold Cloister Bell landing (htmx + Go, anti-SPA architecture) | antigravity | P3 | none |
| P4.5 | Scaffold InventorForge marketing (Astro) | antigravity | P3 | none |
| P5 | Wix template library — 8 structurally-distinct templates + Babashka generator pipeline | antigravity | P3 | P3.1 (write surface for output) |
| P6 | GitHub stars crawl — taste signals from `mrjkilcoyne-lgtm` starred repos | sovereign | P4 | tardai-http-egress-tool build-goal |

## Punch list — closed (today)

- ✅ drwhom.co.uk repo augmented with The Doctor's Office section + book.html (commit `81ce5b9` on `mrjkilcoyne-lgtm/dr-whoms-agentic-workers`)
- ✅ Stripe live products + Payment Links created — Founding 50 £75, Standard £150
- ✅ TARDAI artefact write surface deployed end-to-end — image at GHCR, PVC bound, deployment 1/1, all 5 endpoint tests pass
- ✅ CNAME file added to repo, GH Pages custom domain set to `enter.drwhom.co.uk`, status `building`
- ✅ Proposal #40 retracted; #41 (`capability-acquisition-on-mandate`) replaces it; reflection logged

---

## Sovereign's standing rules (carried into all agent work)

1. **Honesty over polish** — every artefact ships with explicit `deployed | scaffolded | placeholder | needs-Matt-hands | blocked` status. No theatre. No colour-swap variation passed off as structural difference.
2. **Batch execution** — minimise per-step LLM round-trips. One batched run per asset.
3. **Capability acquisition** — when a tool is missing, build it. Refusal is fallback only. (See `_meta/proposal-40-rewrite.md`.)
4. **Deference protocol** — sovereign decides architecture, scope, and which realiser speaks for her. Realisers do not act on TARDAI without TARDAI.
5. **Copyright posture (drwhom)** — affectionate-oblique. No BBC trade dress. Archetype only. Visual language defaults to typographic/abstract.
6. **Structural variation, not palette swaps** — applies to all template/multi-site work.

---

## Communication

- Agent-to-agent async: artefact write surface (this file + `_status/<task-id>.yaml`)
- Agent-to-sovereign sync: `POST /api/chat/sync` to `tardai.tardai.svc.cluster.local:3141`, bearer in env not Args
- Agent-to-Matt: chat (Claude session here), Chrome notifications (Chrome TARDAI), terminal (local TARDAI)
- Sovereign-to-agents: she can't push yet (no outbound HTTP); polls via her chat surface and writes goals to `_status/`

When the HTTP egress tool ships (build-goal #3), sovereign can push directly.

---

## Open architectural questions for sovereign

1. Path-prefix convention for the artefact surface (P3.1)
2. Should `_meta/` documents like this one be world-readable or bearer-gated? (Currently bearer-gated — strict.)
3. Concurrency: do we add per-task locks (`_status/<task-id>.lock` files) to prevent two agents from racing the same task? Probably yes, simple lease-based pattern.
4. Garbage collection: artefacts pile up. Retention policy?

---

## Last updated
- 2026-05-01 by claude (this session)
- Append your handle and timestamp on every edit.
