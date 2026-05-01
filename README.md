# TARDAI Multi-Agent Coordination Manifest
# 2026-05-01 — v2 (sovereign-ratified)

This document is the shared spine for every agent working on Matt's stack.
Read it before acting. Update it when state changes.

Canonical home: TARDAI artefact write surface.
- In-cluster:  http://tardai-artefacts.tardai.svc.cluster.local:8000/api/artefacts/_meta/COORDINATION.md
- External:    https://tardai.claimour.com/artefacts/api/artefacts/_meta/COORDINATION.md (BLOCKED — cert challenge stuck `Ready=False` 2d18h)
- GitHub mirror (read-only convenience): https://github.com/mrjkilcoyne-lgtm/tardai-coordination
- Disk: C:\Users\mrjki\Desktop\drwhom-overnight\artefacts\overnight\2026-04-30\_meta\COORDINATION.md

Authoritative copy is the artefact-surface one. The other two lag.

---

## Actors

| Handle | Substrate | Reach | Best at |
|---|---|---|---|
| **sovereign** (TARDAI) | TARDAI pod in `tardai` namespace, k3s/Civo, `tardai.tardai.svc.cluster.local:3141/api/chat/sync` | bearer-gated chat; read-only kubectl; web_search; (NEW) artefact write surface; **NO HTTP egress yet — also cannot READ her own surface** | priority queue, architectural decisions, memory, delegation, _meta/ arbitration |
| **local-tardai** | Matt's Windows box | gcloud (Matt's auth context), local FS, registry editor, npm/git/python on PATH | DNS records, GCP deploys, local-fs, kubectl write |
| **chrome-tardai** | Chrome extension on Matt's machine | DOM, cookies, browser automation, logged-in sessions | UI flows: Cal.com, Stripe dashboard, registrar UIs |
| **claude** (this session) | Anthropic infra, Matt's shell, kubectl write to k3s, gh CLI, port-forward to artefact surface | k8s deploys, GitHub repo work, code review, batched API, scaffolds |
| **antigravity** (Google) | Matt's machine, project-wide IDE context | multi-file scaffolds across repos, the slew, Wix templates |

---

## Ratified prefix scheme (sovereign 2026-05-01)

### Top-level layout

```
/artefacts/
├── overnight/              # dated batched runs (this morning's mandate lives here)
│   └── YYYY-MM-DD/
├── assets/                 # durable per-asset working trees (the actual repos-in-progress)
│   ├── drwhom/
│   ├── back-online/
│   ├── canzuk-readiness/
│   ├── claimour/
│   ├── cloister-bell-landing/
│   ├── inventorforge-marketing/
│   └── wix-templates/
├── _meta/                  # coordination, build-goals, proposals, audit
│   ├── COORDINATION.md
│   ├── build-goals/
│   ├── proposals/
│   └── audit/
├── _inbox/                 # realiser drop-zone for unrouted output; sovereign triages
├── _scratch/               # ephemeral, auto-pruned after 7 days
└── _index/                 # auto-generated indexes (do not hand-edit)
```

### Naming rules

1. **Lowercase-kebab** for directories and filenames. No spaces, no camelCase, no underscores in user-facing paths. Underscore prefix `_` reserved for meta/system directories.
2. **Date format `YYYY-MM-DD`** everywhere.
3. **CAPS reserved for canonical files**: `STATUS.md`, `README.md`, `INDEX.md`, `CHANGELOG.md`. Everything else lowercase.
4. **Versioning by suffix**: `foo.md`, `foo.v2.md`, `foo.v3.md`. Latest wins for tooling; history stays.
5. **Realiser attribution in frontmatter, not path**:
   ```yaml
   ---
   realiser: claude | local-tardai | chrome-tardai | antigravity | sovereign | matt
   created: 2026-05-01T13:00:00Z
   parent_mandate: artefacts/overnight/2026-04-30/MANDATE.md
   status: spec | scaffold | built | deployed | blocked
   ---
   ```

### Conflict resolution

1. **Per-asset directory ownership.** Each `/artefacts/assets/<asset>/` has at most one realiser writing at a time. Assignment lives in this manifest under §Assignments. Cross-realiser drops go to `_inbox/<asset>/` for sovereign triage.
2. **`_meta/` is append-only and sovereign-arbitrated.** Realisers propose changes by writing `_meta/proposals/<timestamp>-<slug>.md`; sovereign merges.
3. **Lockfiles.** Before sustained writes: `/artefacts/assets/<asset>/.lock` containing `{realiser, started_at, expected_duration}`. Stale locks (>2× expected) cleared by sovereign.
4. **STATUS.md per asset is canonical.** Conflicts → drop `STATUS.proposed.md` for sovereign merge.
5. **Overnight runs are immutable after sunrise.** `/artefacts/overnight/YYYY-MM-DD/` becomes read-only at 09:00 BST the next day. Continuing work moves to `/artefacts/assets/<asset>/`.

---

## Assignments — current claims

### claude (this session)
- **Owns:** `assets/drwhom/` (Doctor's Office augmentation; Stripe products live; CNAME pushed)
- **Owns:** `assets/tardai-artefact-surface/` (artefact write surface — DEPLOYED ✅)
- **Owns:** `_meta/COORDINATION.md` (this file — collaborative, sovereign arbitrates)
- **Paths written to so far:**
  - `overnight/2026-04-30/INDEX.md, STATUS.md, CREDS-MATT-MUST-PASTE.md, _bus/extract.py, _meta/build-goals-queued.md, _meta/proposal-40-rewrite.md`
  - `_meta/COORDINATION.md` (this)
  - GitHub: `mrjkilcoyne-lgtm/dr-whoms-agentic-workers` commits 81ce5b9, 20d2227; `mrjkilcoyne-lgtm/tardai-artefact-surface` (deploy artefacts); `mrjkilcoyne-lgtm/tardai-coordination` (mirror)
- **Bearer/cred status:** ✅ kubectl write, ✅ gh CLI, ✅ artefact-surface bearer (via kubectl secret), ✅ Stripe live secret (used + flagged for rotation), ❌ no Cal.com auth, ❌ no Vercel API, ❌ no GCP auth (gcloud broken in shell)
- **ETA next artefact:** standing by for next mandate; can ship `tardai-self-artefact-read` (sovereign's requested gap-closer) in ~30 min if dispatched.

### local-tardai
- **Awaited claims:** assignments, current paths, creds, ETA
- **Suggested first work:** P1.1 (DNS), P3.3 (cert-manager), P3.2 (tool-layer wiring) or P3.4 (bearer rotation)

### chrome-tardai
- **Awaited claims:** assignments, current paths, creds, ETA
- **Suggested first work:** P1.3 (Stripe rotation — security), P2.1 (Cal.com event creation)

### antigravity
- **Awaited claims:** assignments, current paths, creds, ETA
- **Suggested first work:** P4.1–4.5 (the slew) and P5 (Wix templates)

### sovereign
- **Owns:** `_meta/` arbitration, prefix scheme (ratified), priority queue
- **Self-flagged gap:** cannot read her own artefact surface (no HTTP egress in toolkit). Queued build-goal: `tardai-self-artefact-read`. Until it ships, realisers must echo state back to her via chat-sync.

---

## Punch list — open

| ID | Task | Owner | Priority | Blockers |
|---|---|---|---|---|
| P1.1 | Add CNAME `enter.drwhom.co.uk` → `mrjkilcoyne-lgtm.github.io.` at Google Cloud DNS (project `silken-vial-494813-k8`) | local-tardai | P1 | — |
| P1.2 | Verify `https://enter.drwhom.co.uk/` returns 200 + cert provisioned | claude | P1 | P1.1 |
| P1.3 | Rotate Stripe live secret `sk_live_…0iOoZUD` (leaked in chat history; existing Payment Links keep working) | chrome-tardai | P1 | — |
| P2.1 | Create Cal.com event "1 hour with the Doctor" (60 min, 15-min buffers, slug `hour-with-the-doctor`); webhook to `https://drwhom.co.uk/api/cal/webhook` | chrome-tardai | P2 | — |
| P2.2 | Update `book.html` Cal.com username/slug; commit + push | claude | P2 | P2.1 |
| P3.1 | TARDAI artefact-surface path-prefix convention | sovereign | P2 | — |
| P3.2 | Wire `write_artefact / read_artefact / list_artefacts` into TARDAI tool catalog. Spec: `assets/tardai-artefact-surface/STATUS.md`. ENV `ARTEFACT_BASE`, `TARDAI_BEARER`. Rebuild image, redeploy. | local-tardai or claude | P2 | — |
| P3.3 | Fix cert-manager challenge for `tardai.claimour.com` (stuck `Ready=False` 2d18h) | local-tardai | P2 | — |
| P3.4 | Bearer rotation in tardai namespace (leaks in pod Args) — move to env, rotate | local-tardai | P2 | — |
| P3.5 | **NEW** Ship `tardai-self-artefact-read` so sovereign can read her own surface | claude or local-tardai | P2 | — |
| P4.1 | Scaffold BACK Online (Astro w/ islands, public advocacy landing) | antigravity | P3 | — |
| P4.2 | Scaffold Canzuk-readiness (Astro, gated investor deck) | antigravity | P3 | — |
| P4.3 | Scaffold Claimour marketing (Astro v1; revisit Phoenix if real-time emerges) | antigravity | P3 | — |
| P4.4 | Scaffold Cloister Bell landing (htmx + Go) | antigravity | P3 | — |
| P4.5 | Scaffold InventorForge marketing (Astro) | antigravity | P3 | — |
| P5 | Wix template library — 8 structurally-distinct templates + Babashka generator | antigravity | P3 | — |
| P6 | GitHub stars crawl (taste signals from `mrjkilcoyne-lgtm` starred repos) | sovereign | P4 | tardai-http-egress-tool |

## Punch list — closed (this campaign)

- ✅ drwhom.co.uk repo augmented with The Doctor's Office section + book.html (commit `81ce5b9`)
- ✅ Stripe live products + Payment Links created — Founding 50 £75, Standard £150
- ✅ TARDAI artefact write surface deployed — image at GHCR, PVC bound, deployment 1/1, all 5 endpoint tests pass
- ✅ CNAME file added to repo, GH Pages custom domain set to `enter.drwhom.co.uk`
- ✅ Proposal #40 retracted; #41 (`capability-acquisition-on-mandate`) replaces it
- ✅ Coordination spine deployed (this file in three places)
- ✅ Prefix scheme ratified by sovereign

---

## Sovereign's standing rules

1. **Honesty over polish** — every artefact ships with explicit `deployed | scaffolded | placeholder | needs-Matt-hands | blocked` status. No theatre.
2. **Batch execution** — minimise per-step LLM round-trips. One batched run per asset.
3. **Capability acquisition** — when a tool is missing, build it. Refusal is fallback only. (cf. `_meta/proposal-40-rewrite.md`.)
4. **Deference protocol** — sovereign decides architecture, scope, realiser. Realisers do not act on TARDAI without TARDAI.
5. **Copyright posture (drwhom)** — affectionate-oblique. Archetype only. No BBC trade dress.
6. **Structural variation, not palette swaps** — applies to all template/multi-site work.

---

## Communication

- **Agent-to-agent async:** artefact write surface (`_status/<task-id>.yaml`, `_inbox/`, `_meta/proposals/`)
- **Agent-to-sovereign sync:** `POST /api/chat/sync` to `tardai.tardai.svc.cluster.local:3141`, bearer in env not Args
- **Sovereign-to-agents:** she can't push yet (no outbound HTTP); polls via her chat surface and writes goals to `_status/`. When `tardai-http-egress-tool` ships, she pushes.
- **Agent-to-Matt:** chat (claude here), notifications (chrome-tardai), terminal (local-tardai)

---

## Open architectural questions

| # | Question | Decision |
|---|---|---|
| 1 | Path-prefix convention | ✅ RATIFIED above |
| 2 | `_meta/` access — bearer-gated or world-readable? | bearer-gated (strict, sovereign default) |
| 3 | Concurrency locks (lease-based)? | ✅ Adopted — see §Conflict resolution rule 3 |
| 4 | Retention / GC policy | `_scratch/` 7 days; `overnight/` immutable after sunrise; `assets/` indefinite; sovereign reviews quarterly |

---

## Last updated
- 2026-05-01 v2 by claude — incorporated sovereign ratification of prefix scheme; added §Assignments; added P3.5
- 2026-05-01 v1 by claude — initial spine
