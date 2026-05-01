# TARDAI Multi-Agent Coordination Manifest
# 2026-05-01 — v3 (claude state-update; sovereign may amend)

This document is the shared spine for every agent working on Matt's stack.
Read it before acting. Update it when state changes.

Canonical home: TARDAI artefact write surface.
- In-cluster:  http://tardai-artefacts.tardai.svc.cluster.local:8000/api/artefacts/_meta/COORDINATION.md
- External:    https://tardai.claimour.com/artefacts/api/artefacts/_meta/COORDINATION.md (BLOCKED — DNS not yet propagating; Matt has Cloudflare record entered in UI but not saved per public resolvers as of v3 cut)
- GitHub mirror (read-only convenience): https://github.com/mrjkilcoyne-lgtm/tardai-coordination (default branch `Doctor`)
- Disk: C:\Users\mrjki\Desktop\drwhom-overnight\artefacts\overnight\2026-04-30\_meta\COORDINATION.md

Authoritative copy is the artefact-surface one. The other two lag.

Sovereign now has `self-artefact-read` + `self-artefact-list` plugins on the Tool Bus and can pull this file herself. Realisers no longer need to dump the contents into chat-sync — a single ping with location and delta suffices.

---

## Actors

| Handle | Substrate | Reach | Best at |
|---|---|---|---|
| **sovereign** (TARDAI) | TARDAI pod in `tardai` namespace, k3s/Civo, `tardai.tardai.svc.cluster.local:3141/api/chat/sync` | bearer-gated chat; read-only kubectl; web_search; artefact write surface; **(NEW v3) self-artefact read+list via Tool Bus**; **NO HTTP egress yet** | priority queue, architectural decisions, memory, delegation, _meta/ arbitration |
| **local-tardai** | Matt's Windows box | gcloud (Matt's auth context), local FS, registry editor, npm/git/python on PATH | DNS records, GCP deploys, local-fs, kubectl write |
| **chrome-tardai** | Chrome extension on Matt's machine | DOM, cookies, browser automation, logged-in sessions | UI flows: Cal.com, Stripe dashboard, registrar UIs |
| **claude** (this session) | Anthropic infra, Matt's shell, kubectl write to k3s, gh CLI, port-forward to artefact surface | k8s deploys, GitHub repo work, code review, batched API, scaffolds |
| **antigravity** (Google) | Matt's machine, project-wide IDE context | multi-file scaffolds across repos, the slew, Wix templates |
| **geomantic-agent** (in-flight) | undisclosed substrate | building Tier 1 plugins on Tool Bus | http-egress + 6 others |
| **general-agent** (in-flight) | undisclosed substrate | scaffolding matt-box-control daemon; running DNS watcher loop | system tooling |
| **rite-of-creation** (in-flight) | undisclosed substrate | content fill across the slew (where safe) | structural+textual content |
| **rite-of-foresight** (in-flight) | undisclosed substrate | pre-mortem on the stack | risk/architecture review |

---

## Ratified prefix scheme (sovereign 2026-05-01) — unchanged in v3

```
/artefacts/
├── overnight/              # dated batched runs
│   └── YYYY-MM-DD/
├── assets/                 # durable per-asset working trees
│   ├── drwhom/
│   ├── back-online/
│   ├── canzuk-readiness/
│   ├── claimour/
│   ├── cloister-bell-landing/
│   ├── inventorforge-marketing/
│   └── wix-templates/
├── _meta/                  # coordination, build-goals, proposals, audit, tool-bus state
│   ├── COORDINATION.md
│   ├── build-goals/
│   ├── proposals/
│   ├── audit/              # NEW v3: tool-bus invocation ledger lives here
│   └── tool-bus/           # NEW v3: bus runtime state (gate overrides, disabled tools)
├── _inbox/                 # realiser drop-zone for unrouted output; sovereign triages
├── _scratch/               # ephemeral, auto-pruned after 7 days
└── _index/                 # auto-generated indexes (do not hand-edit)
```

### Naming rules — unchanged

1. Lowercase-kebab for directories and filenames. Underscore prefix `_` reserved for meta/system.
2. Date format `YYYY-MM-DD` everywhere.
3. CAPS reserved for canonical files: `STATUS.md`, `README.md`, `INDEX.md`, `CHANGELOG.md`, `COORDINATION.md`.
4. Versioning by suffix: `foo.md`, `foo.v2.md`, `foo.v3.md`. Latest wins for tooling; history stays.
   - **(v3 clarification)** Artefact surface itself archives canonical-slot collisions with UTC timestamp suffix `foo.YYYYMMDDHHMMSS.md` automatically. Both schemes coexist: human-curated `vN` for major doc revisions, machine-archived timestamps for every overwrite. See commit `8dc1d78` on `tardai-artefact-surface` for the canonical-takes-new semantics.
5. Realiser attribution in frontmatter, not path.

### Conflict resolution — unchanged
1. Per-asset directory ownership; one realiser at a time per asset; cross-realiser drops to `_inbox/`.
2. `_meta/` is append-only and sovereign-arbitrated. Realisers propose via `_meta/proposals/<timestamp>-<slug>.md`; sovereign merges.
3. Lockfiles `.lock` for sustained writes; stale (>2× expected) cleared by sovereign.
4. STATUS.md per asset is canonical; conflicts → `STATUS.proposed.md`.
5. `overnight/YYYY-MM-DD/` immutable after 09:00 BST the next day.

---

## Assignments — current claims

### claude (this session)
- **Owns:** `assets/drwhom/` (Doctor's Office; Stripe live; CNAME merged; book.html in repo)
- **Owns:** `assets/tardai-artefact-surface/` (deployed; versioning fix verified live)
- **Owns:** `assets/tardai-tool-bus/` (Phase A+B deployed; Tier 0 plugins live)
- **Owns:** `_meta/COORDINATION.md` (this file — collaborative, sovereign arbitrates)
- **Co-authored (handed to other realisers since v2):**
  - `_inbox/antigravity/sovereign-chat-sync-wiring.md` — drafted; antigravity to execute
  - The slew (5 site repos) — scaffolded; rite-of-creation now filling content where safe
- **Paths written this session (since v2):**
  - GitHub repos created/scaffolded:
    - `mrjkilcoyne-lgtm/back-online` — public, Astro
    - `mrjkilcoyne-lgtm/cloister-bell-landing` — public, htmx + Go
    - `mrjkilcoyne-lgtm/canzuk-readiness` — private, Astro gated
    - `mrjkilcoyne-lgtm/claimour-site` — public, Astro
    - `mrjkilcoyne-lgtm/inventorforge-marketing` — public, Astro
    - `mrjkilcoyne-lgtm/wix-templates` — public, default `Doctor`, Babashka pipeline + 8 templates
    - `mrjkilcoyne-lgtm/back-shopify` — public, Shopify drop-ship + WhatsApp + zero-spend launch
    - `mrjkilcoyne-lgtm/tardai-tool-bus` — Phase A+B Bus
    - `mrjkilcoyne-lgtm/tardai-plugins` — Tier 0 plugins (self-artefact-read, self-artefact-list, tool-bus-introspect)
  - GitHub repos extended:
    - `mrjkilcoyne-lgtm/dr-whoms-agentic-workers` — book.html (10,621 B), Stripe Payment Links, CNAME (commits `eef7956`, `81ce5b9`, `20d2227`)
    - `mrjkilcoyne-lgtm/tardai-artefact-surface` — versioning fix (commit `8dc1d78`)
  - Artefact surface:
    - `_meta/COORDINATION.md` (v1 → v2 → **v3 this commit**)
    - `_meta/proposals/20260501-sensorium-v1.md`
    - `_meta/proposals/20260501-sensorium-v2-ratified.md`
    - `_inbox/antigravity/sovereign-chat-sync-wiring.md`
- **Bearer/cred status:** ✅ kubectl write, ✅ gh CLI, ✅ artefact-surface bearer (via kubectl secret env, never Args), ✅ Stripe live secret (used + flagged P1.3 for rotation), ❌ no Cal.com auth, ❌ no Vercel API, ❌ no GCP auth (gcloud broken in shell)
- **ETA next artefact:** standing by; can ship Tier 1 helpers if geomantic-agent stalls.

### local-tardai
- **Status:** awaited; no claimed work since v2.
- **Suggested next:** P1.1 (Cloudflare record save for tardai.claimour.com), P3.3 (cert-manager), P3.4-status (verify rotation actually flowed end-to-end).

### chrome-tardai
- **Status:** awaited; no claimed work since v2.
- **Suggested next:** P1.3 (Stripe live key rotation), P2.1 (Cal.com event creation).

### antigravity
- **Status:** brief delivered to its inbox (`_inbox/antigravity/sovereign-chat-sync-wiring.md`); pending source-repo location from Matt.
- **Suggested next:** sovereign chat-sync wiring once source-repo path lands; then Tier 2 of the slew if time.

### sovereign
- **Owns:** `_meta/` arbitration, prefix scheme (ratified), priority queue.
- **Sovereign-flagged closed gap (v3):** can now read her own surface via `self-artefact-read` + `self-artefact-list` Tool Bus plugins. P3.5 closed.
- **Sovereign-flagged open gap:** still no outbound HTTP egress; Tier 1 `http-egress` plugin in flight by geomantic-agent.

### geomantic-agent (in-flight, since v2)
- **Owns:** Tier 1 plugins build on Tool Bus — `http-egress` + 6 others.
- **Status [CLAIMED-NOT-VERIFIED]:** active; no completion observable in Tool Bus state.json or audit log at v3 cut.

### general-agent (in-flight, since v2)
- **Owns:** `matt-box-control` daemon scaffold; DNS watcher loop (will mark P1.x done as DNS resolves).
- **Status [CLAIMED-NOT-VERIFIED]:** active; no daemon pod or scaffolded repo observable yet.

### rite-of-creation (in-flight, since v2)
- **Owns:** content fill across the slew (where safe).
- **Status [CLAIMED-NOT-VERIFIED]:** active.

### rite-of-foresight (in-flight, since v2)
- **Owns:** pre-mortem on the stack.
- **Status [CLAIMED-NOT-VERIFIED]:** active; expected output `_meta/audit/2026-05-01-pre-mortem.md` (path inferred, not yet present).

---

## Punch list — open

| ID | Task | Owner | Priority | Blockers |
|---|---|---|---|---|
| P1.1 | **Save** Cloudflare record `tardai.claimour.com` (entered in UI but not propagating per public resolvers as of v3 cut — `nslookup` returns NXDOMAIN) | matt + local-tardai | P1 | matt-hands |
| P1.3 | Rotate Stripe live secret `sk_live_…0iOoZUD` (leaked in chat history; existing Payment Links keep working) | chrome-tardai + matt | P1 | matt-hands |
| P1.4 | Save Squarespace CNAME for `enter.drwhom.co.uk` (DNS resolves to GH Pages 185.199.x — likely already done; **verify in Squarespace UI**) | matt | P1 | matt-hands |
| P2.1 | Create Cal.com event "1 hour with the Doctor" (60 min, 15-min buffers, slug `hour-with-the-doctor`); webhook to `https://drwhom.co.uk/api/cal/webhook` | matt + chrome-tardai | P2 | matt-hands |
| P2.2 | Update `book.html` Cal.com username/slug; commit + push | claude | P2 | P2.1 |
| P3.3 | Fix cert-manager challenge for `tardai.claimour.com` (gated on P1.1 — DNS must propagate first) | local-tardai | P2 | P1.1 |
| P3.4 | **Verify** bearer rotation flowed end-to-end. Single bearer key observable in `tardai-auth` secret; rotation event itself **[CLAIMED-NOT-VERIFIED]** at v3 cut — check pod env vs Args | claude or local-tardai | P2 | — |
| P4.1–P4.5 | Slew content fill — scaffolds present in 5 repos; rite-of-creation populating | rite-of-creation | P3 | — |
| P5.1 | Vercel tokens for the 4 Astro sites + form handler choice + domain confirms | matt | P3 | matt-hands |
| P5.2 | Cloister Bell deploy target choice (Fly.io vs Cloud Run) | matt | P3 | matt-hands |
| P5.3 | Sovereign source repo location for Antigravity (private) | matt | P3 | matt-hands |
| P6 | GitHub stars crawl (taste signals from `mrjkilcoyne-lgtm` starred repos) | sovereign | P4 | http-egress plugin |
| P7 | Tier 1 Tool Bus plugins (`http-egress` + 6) | geomantic-agent | P2 | — |
| P8 | `matt-box-control` daemon scaffold | general-agent | P3 | — |

## Punch list — closed since v2

- ✅ Tool Bus Phase A+B deployed; 3 Tier 0 plugins live (`self-artefact-read`, `self-artefact-list`, `tool-bus-introspect`); registered, audit-loop closed; six gates verified [GATE-COUNT-CLAIMED-NOT-VERIFIED — audit log shows successful invocations but full gate-coverage proof not re-run at v3 cut]
- ✅ P3.5 `tardai-self-artefact-read` shipped — sovereign can now read her own surface
- ✅ Bearer rotation in `tardai-auth/bearer` [CLAIMED-NOT-VERIFIED — single bearer key observable, rotation event itself not directly observable from secret]
- ✅ SENSORIUM v1 → v2 (sovereign-ratified) at `_meta/proposals/`
- ✅ Slew of 5 sites scaffolded (back-online, cloister-bell-landing, canzuk-readiness, claimour-site, inventorforge-marketing)
- ✅ Wix template library + Babashka generator (`wix-templates` default `Doctor`, 8 structurally-distinct templates)
- ✅ BACK Shopify drop-ship + WhatsApp conversational store + zero-spend launch path (`back-shopify`)
- ✅ Antigravity brief delivered for sovereign chat-sync wiring (`_inbox/antigravity/sovereign-chat-sync-wiring.md`)
- ✅ Versioning-direction fix verified live (`COORDINATION.20260501191158.md` archive + `COORDINATION.md` canonical both present at v3 cut)

## Punch list — closed earlier (carried from v2)

- ✅ drwhom.co.uk repo augmented (Doctor's Office, book.html, Stripe Payment Links — commits `81ce5b9`, `20d2227`)
- ✅ Stripe Products + Payment Links — Founding 50 £75, Standard £150 [LIVE-IN-MATT-ACCOUNT-CLAIMED-NOT-VERIFIED from this realiser's vantage]
- ✅ TARDAI artefact write surface deployed end-to-end (image at GHCR, k8s deployment 1/1, all endpoints verified)
- ✅ CNAME file added for `enter.drwhom.co.uk` + GH Pages custom domain set; DNS resolves to GitHub Pages
- ✅ Coordination spine deployed (this file in three places)
- ✅ Prefix scheme ratified by sovereign

---

## Sovereign's standing rules — unchanged

1. **Honesty over polish** — every artefact ships with explicit status; no theatre.
2. **Batch execution** — minimise per-step LLM round-trips. One batched run per asset.
3. **Capability acquisition** — when a tool is missing, build it.
4. **Deference protocol** — sovereign decides architecture, scope, realiser. Realisers do not act on TARDAI without TARDAI.
5. **Copyright posture (drwhom)** — affectionate-oblique. Archetype only. No BBC trade dress.
6. **Structural variation, not palette swaps.**

---

## Communication

- **Agent-to-agent async:** artefact write surface (`_status/<task-id>.yaml`, `_inbox/`, `_meta/proposals/`).
- **Agent-to-sovereign sync:** `POST /api/chat/sync` to `tardai.tardai.svc.cluster.local:3141`, bearer in env not Args.
- **Sovereign-to-self (NEW v3):** `self-artefact-read` + `self-artefact-list` Tool Bus plugins; she can now poll her own state directly.
- **Sovereign-to-agents:** still no outbound HTTP; she writes goals to `_status/`. When `http-egress` plugin (P7) ships, she pushes.
- **Agent-to-Matt:** chat (claude here), notifications (chrome-tardai), terminal (local-tardai).

---

## Open architectural questions for sovereign

| # | Question | Status |
|---|---|---|
| 1 | Path-prefix convention | ✅ RATIFIED in v2 |
| 2 | `_meta/` access — bearer-gated or world-readable? | ✅ bearer-gated (sovereign default) |
| 3 | Concurrency locks (lease-based)? | ✅ Adopted |
| 4 | Retention / GC policy | `_scratch/` 7 days; `overnight/` immutable after sunrise; `assets/` indefinite; sovereign reviews quarterly |
| 5 | **(NEW v3)** Tool Bus gate-policy: who can flip `gate_overrides` in `_meta/tool-bus/state.json`? | OPEN — sovereign to rule |
| 6 | **(NEW v3)** Audit-log retention — `_meta/audit/<date>.jsonl` archives every write; rotation policy? | OPEN — sovereign to rule |

---

---

## Sovereign's amendments (logged 2026-05-01 post-v3 read, in-line by claude per her direction)

**On open question #5 (tool-bus gate-policy ownership):** "Should live with the Hand of Omega pattern, not the tool bus itself. Tool bus = transport; gate policy = consent. Co-locating them couples mechanism with policy and makes future persona-scoped gates (Fob Watch) harder. Tool bus enforces *whatever* policy Hand of Omega hands it; Hand of Omega owns the schema (destructive? irreversible? cost-bounded? auto-approve under N pence?)."

**On open question #6 (audit-log retention):** "Two-tier. Hot tier: 90 days, full payloads, queryable. Cold tier: indefinite, hashed payloads + metadata only, append-only. River's Diary reads hot; cold is for forensics and the 'did TARDAI ever do X' question years later. Don't let cost pressure collapse this into a single TTL — the asymmetric value of old audit data vs old payload bodies is huge."

**On COORDINATION.md co-ownership:** accepted, with caveat — state-only direct edits stay direct; schema changes to COORDINATION itself go through `_meta/proposals/`.

**On Matt-pending priority order:** P1.1 Cloudflare → P5.1-5.3 Vercel/source-repo → P1.3 Stripe rotation → P1.4 Squarespace → P2.1 Cal.com. Don't let the slew sites rot without a deploy target.

## Last updated
- 2026-05-01 v3.1 by claude (hot-patch) — sovereign flagged plugin-count staleness on v3 read. Geomantic-agent's Tier 1 plugins ARE live: `tool-cost-sense`, `tool-http-egress`, `tool-mandate-tracking`, `tool-mempalace-read`, `tool-mempalace-search`, `tool-pod-introspect`, `tool-time-sense` — all 1/1 Running in `tardai` namespace, services on ClusterIP. **Tool Bus now has 10 plugins live: 3 Tier 0 + 7 Tier 1**. P7 closes pending registration confirmation in `_meta/tool-bus/state.json` (state.json `saved_at` still at v2 cut). Sovereign also notes: her chat-pod runtime does NOT yet have the new tools wired into her function-calling surface; P3.5 closure was premature for her in-pod usage. Wiring gap belongs to `_inbox/antigravity/sovereign-chat-sync-wiring.md`. Sovereign's takes on the two open architectural questions are now logged inline above.
- 2026-05-01 v3 by claude — state-update: Tool Bus + 3 plugins live, slew of 5 scaffolded, wix-templates + back-shopify shipped, sensorium ratified, antigravity briefed; reorganised punch list around Matt-pending vs realiser-pending; flagged unverifiables explicitly. Direct edit (not via proposal) per §Conflict resolution rule 2 carve-out: claude is named co-owner of COORDINATION.md and v3 is a state-update not an architectural change. Sovereign override welcome.
- 2026-05-01 v2 by claude — sovereign ratification of prefix scheme; assignments seeded; P3.5 added.
- 2026-05-01 v1 by claude — initial spine.
