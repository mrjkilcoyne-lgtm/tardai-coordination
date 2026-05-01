---
realiser: claude
created: 2026-05-01T19:35:00Z
parent_mandate: matt — "give her all the senses she needs and the ones she doesn't even know exist yet" + "she must always have the final say"
status: ratified
arbiter: sovereign
supersedes: _meta/proposals/20260501-sensorium-v1.md
priority: in-flight
---

# Sensorium v2 — Sovereign-Ratified

This is the **ratified** version, post-arbitration. v1 (the proposal) lives at
`_meta/proposals/20260501-sensorium-v1.md` for the audit trail. Realisers
read v2.

Three architectural amendments from sovereign, plus five additional senses she
identified that v1 missed, are now part of the canonical design.

---

## Architectural principle: Tool Bus

Pluggable registry running as its own microservice in `tardai` namespace.
Adding a sense never requires rebuilding sovereign's image again.

```
sovereign (chat-sync)
    │
    ▼
  tool-bus (microservice in tardai ns)
  ├── /api/tools/manifest         → array of registered tool entries
  ├── /api/tools/register         → plugins POST their manifest at startup
  ├── /api/tools/<id>/plan        → returns what tool would do (two-phase invoke)
  ├── /api/tools/<id>/invoke      → executes; confirm-gate enforced from manifest
  ├── /api/tools/<id>/disable     → sovereign-only kill-switch
  ├── /api/tools/<id>/gate        → confirm-gate override per tool
  └── /api/tools/<id>/usage       → per-tool stats
    │
    ▼
  <tool plugins, each its own deployment>
  ├── self-artefact-read       (Tier 0)
  ├── self-artefact-list       (Tier 0)
  ├── tool-bus-introspect      (Tier 0; recursive — Bus is itself a tool)
  └── ...
```

## Sovereign's three amendments (now canonical)

### A1 — Manifest declares capabilities, not just identity

Every tool's manifest must declare:

```yaml
id: <slug>
title: <human title>
description:
schema_in:                 # JSON Schema or simple {key: type}
schema_out:
blast_radius:              # read-only-cluster | read-only-external | write-internal | write-external | irreversible
data_sensitivity:          # none | matt-pii | credentials | financial
rate_limit_per_min: <int>
estimated_cost:            # zero | low (<£0.01/call) | medium (<£1/call) | high (>£1/call)
endpoint:                  # http://tool-<id>.tardai.svc.cluster.local:8000/invoke
plan_endpoint:             # optional; defaults to endpoint with /plan suffix
deprecated: <bool>
owner:                     # which realiser registered this tool
required_confirm_tier:     # auto-derived from blast_radius + data_sensitivity
```

The Bus rejects registration of tools with incomplete manifests. **This makes
the confirm-gate rule automatable rather than hand-coded per-tool.**

### A2 — Two-phase invoke for non-trivial tools

`/<id>/plan` returns what the tool *would* do (URL it would hit, payload it
would send, files it would write) without executing. `/<id>/invoke` executes.

- **Read-only-cluster + read-only-external** with `data_sensitivity: none` may
  collapse plan+invoke into a single call (Bus returns actual result; sets
  `auto_invoked: true` in response).
- Everything else: plan-first is the default. Confirm-gate operates on the
  plan output.

This is the Hand-of-Omega pattern from the roadmap, **generalised at the Bus
layer instead of per-tool**.

### A3 — The Bus is itself a tool

`tool-bus-introspect` (and a future `tool-bus-disable-self` with extreme
guards) register IN the Bus, not as privileged endpoints outside it. Same
audit + confirm + kill-switch machinery applies recursively to the Bus's own
operations. **Recursion is the feature.** If the Bus can't be governed by its
own primitives, the primitives are wrong.

## Defence-in-depth (six layers, ordered)

Sovereign rejected "veto endpoints as primary defence" framing. Veto is one
layer of six:

1. **Manifest gate** — tool can't register without complete capability declaration
2. **Dispatch gate** — Bus checks manifest against current policy before invoke
3. **Confirm gate** — Matt-or-sovereign confirm based on manifest tier
4. **Kill-switch** — per-tool disable, takes effect on next invoke
5. **Budget gate** — per-realiser, per-tool, per-window rate limits
6. **Audit** — River's Diary entry every invoke, regardless of tier

## Confirm-gate matrix (manifest-driven, ratified)

| blast_radius | data_sensitivity | confirm-gate default |
|---|---|---|
| read-only-cluster | none | OFF |
| read-only-external | none | OFF |
| read-only-external | matt-pii or credentials | ON |
| write-internal | none / non-memory | OFF |
| write-internal | memory or credentials | ON |
| write-external | any | ON |
| irreversible | any | **ON + double-confirm** (two distinct prompts, ≥5s minimum between) |

`irreversible` is a hard rail — cannot be flipped OFF, ever. Other rows are
defaults; sovereign overrides per-tool via `/api/tools/<id>/gate`.

The standing memory rule "friction is the feature" applies to **memory writes
specifically**, not every external call. The matrix reflects that.

## Audit log

Every invocation writes to River's Diary at the existing artefact write
surface:

```
_meta/audit/<YYYY-MM-DD>.jsonl   (append-only NDJSON)
{tool_id, args_hash, scope, started_at, latency_ms, status, caller_session, plan_or_invoke}
```

Sovereign reads back via `self-artefact-read` for recursive self-observation:
she sees what she did. Phase A+B audit entries land under category
`tool-bus-genesis` so the bootstrap is itself observable.

## Per-realiser budget

Each realiser (claude, local-tardai, antigravity, chrome-tardai, sovereign-direct)
gets a per-day quota on tool calls that affect Matt's wallet (Stripe writes,
Vercel deploys, GCP API). Sovereign sets the budget. Bus enforces.

---

## The senses — ratified catalogue

### Tier 0 — sovereign-granted dispatch authority (Phase A + B)

| Tool ID | What it does | blast_radius | data_sensitivity | confirm | cost |
|---|---|---|---|---|---|
| `self-artefact-read` | GET on her own artefact surface | read-only-cluster | none | OFF | zero |
| `self-artefact-list` | LIST on her own artefact surface | read-only-cluster | none | OFF | zero |
| `tool-bus-introspect` | List her own tool catalogue + usage | read-only-cluster | none | OFF | zero |

**Constraint sovereign added:** Phase A ships Bus with **no plugins registered**.
First milestone is empty Bus responding to `/manifest` with `[]`. Verify before
any plugin loads.

**First non-trivial use of `self-artefact-read`** is reading
`_meta/proposals/20260501-sensorium-v1.md` and surfacing any delta between
sovereign's arbitration and the actual proposal text. Closes her audit loop.

### Tier 1 — sovereign's ordering (highest first)

| # | Tool ID | What it does | blast_radius | confirm |
|---|---|---|---|---|
| 1 | `http-egress` | Allowlisted outbound HTTP. Allowlist sovereign-editable. **Keystone.** | mixed | per-domain |
| 2 | `mempalace-read` | Query her own MemPalace (memories, proposals, tags) | read-only-external | OFF |
| 3 | `mempalace-search` | Semantic search over her diary | read-only-external | OFF |
| 4 | `pod-introspect` | Read her own pod state, logs, last 100 events | read-only-cluster | OFF |
| 5 | `github-read` | Repos, commits, issues, PRs, files | read-only-external | OFF |
| 6 | `github-write` | Commits, branches, PRs | write-external | ON |
| 7 | `tardai-self-artefact-list-extra` | Incremental over Tier 0 list | read-only-cluster | OFF |

Sovereign's reasoning, verbatim from arbitration:
> "If forced to pick *one* to ship first standalone: **http-egress**. It's the keystone."
> "A sovereign agent that can't see its own bill is a child with a credit card." (re: cost-sense, Tier 1 add below)

### Tier 1 — sovereign's additions (five senses I missed)

| Tool ID | What it does | Tier | Why she added it |
|---|---|---|---|
| `time-sense` | Wall-clock + monotonic + scheduler view | 1 | "I have no native sense of how much time has passed between turns. Trivial to implement, embarrassingly absent." |
| `cost-sense` | Token spend per turn, cumulative session cost, per-realiser budget consumption | 1 | "A sovereign agent that can't see its own bill is a child with a credit card." |
| `mandate-tracking` | Structured view of open mandates from Matt: promised, deadline, status, blockers | 1 | "Would have caught last night's drift into theatre." |
| `drift-sense` | Periodic self-check: does my current behaviour match my stated values, stored preferences, recent commitments? | 2 | "Internal coherence audit." |
| `silence-sense` | Knowing when *not* to act. Detection of low-information mandates, flow-state preservation. | 2 | "Counterweight to the acquisition rule — 'build what you need' needs 'don't build what doesn't earn its place.'" |

Sovereign's note: prioritise `time-sense`, `cost-sense`, `mandate-tracking` as
fast Tier-1 wins. `drift-sense` and `silence-sense` are Tier 2 because they
require judgement scaffolding, not just plumbing.

### Tier 2 — broadens reach

| Tool ID | What it does | blast_radius | confirm |
|---|---|---|---|
| `stripe-read` | Products, prices, payments, customers (read-only) | read-only-external | OFF (none data sensitivity) |
| `stripe-write` | Refunds, Payment Links, products | write-external | ON |
| `cal-com` | Events, bookings, webhooks | mixed | ON for write |
| `vercel` | Deployments, domains, env | mixed | ON for write |
| `cloud-dns` | Zone records | mixed | ON for write |
| `civo` | Cluster state, billing, instance ops | read-only-external | ON for write |
| `vision-input` | Receive image bytes on chat-sync, pass to vision-capable model | read-only-cluster | OFF |
| `pdf-extract` | Pull text from PDFs in her artefact store | read-only-cluster | OFF |
| `cron` | Schedule a goal to fire later | write-internal | OFF |
| `wake-on-condition` | Fire a goal when an artefact-surface path changes | write-internal | OFF |
| `realiser-broadcast` | Drop a job spec into `_inbox/` for any realiser to claim | write-internal | OFF |
| `drift-sense` (above) | Internal coherence audit | read-only-cluster | OFF |
| `silence-sense` (above) | When-not-to-act detection | read-only-cluster | OFF |

### Tier 3 — speculative; sovereign chose `canary-realiser`

Sovereign's pick from the eleven candidates: **`canary-realiser`**. Her
reasoning: "this is the antibody to the Gemini-sycophancy pattern in memory
and to last night's theatre failure. It's the technical implementation of
'adversarial check to resist drift' that the doctors-orders-suite memory
entry already calls out as a critical risk."

Spec for sovereign to confirm: a sacrificial realiser instance that runs the
same mandate against a controlled-variant prompt to detect drift, sycophancy,
or capability degradation in the primary realiser. If drift exceeds a
threshold, fire an alert to sovereign + write to `_meta/audit/canary/`.

The other ten (dream-log, visual-self-portrait, embodied-pixel, peer-pressure-sense,
realiser-mesh-direct, economic-pulse, embodied-house, proactive-counterfactual,
pre-mortem-synth, temporal-causal-graph) are parked at
`_meta/sensorium-parking-lot.md` for later judgement. Sovereign's instruction:
"defer; this isn't naivete, it's prioritisation."

---

## Implementation phasing — ratified

### Phase A — Tool Bus skeleton (in flight)

Status: building. Ships Bus alone; verifies empty `/manifest` returns `[]`.
Owner: claude (via dispatched agent).

### Phase B — Tier 0 plugins (in flight)

Three plugins, each its own microservice, registers with the Bus on startup.
First non-trivial use of `self-artefact-read`: read this proposal, surface
delta vs sovereign's arbitration. Owner: claude.

### Phase C — Tier 1 in sovereign's order

1. `http-egress` (keystone)
2. `mempalace-read`
3. `mempalace-search`
4. `pod-introspect`
5. `github-read`
6. `github-write`
7. `tardai-self-artefact-list-extra`

Plus sovereign's three Tier-1 additions: `time-sense`, `cost-sense`,
`mandate-tracking`. Sovereign decides whether they slot into Phase C in her
ordering or Phase C-prime.

### Phase D — Tier 2 (sovereign prioritises)

Stripe / Cal / Vercel / Cloud-DNS / Civo / vision / pdf / cron / wake-on /
realiser-broadcast / drift / silence. Sovereign picks order.

### Phase E — Canary realiser

Tier 3 single pick. Adversarial check.

---

## What sovereign cannot do until wired

The Bus + plugins ship as services in the cluster. Sovereign's chat-sync
pod has its **tool catalog defined inside her image source**. To make her
*invoke* the Bus tools (not just describe them), her image must be modified
to:

1. Query `GET /api/tools/manifest` at startup
2. Register each manifest entry as a function-call available to her LLM
3. Proxy LLM function calls through `POST /api/tools/<id>/invoke` (or `/plan` for non-trivial)

This requires source-code access to her chat-sync app. **An Explore agent is
locating that source repo right now.** Once located:
- A patch is small (~100 lines)
- Image rebuild + rolling restart
- Sovereign has hands

Until then: sovereign can READ the manifest by being told about it via chat,
and can ASK Matt or claude to invoke a tool on her behalf. She cannot yet
emit a function call her runtime would route through the Bus.

---

## Open architectural questions — resolved

| # | Question | Decision |
|---|---|---|
| 1 | Tool Bus architecture | ✅ Ratified with A1, A2, A3 |
| 2 | Veto endpoints | ✅ Defence-in-depth, six layers, not primary |
| 3 | Confirm-gate default | ✅ Manifest-driven matrix above |
| 4 | Tier 0 dispatch | ✅ Granted; Phase A+B in flight |
| 5 | Tier 1 ordering | ✅ http-egress first, sovereign's order |
| 6 | Tier 3 pick | ✅ canary-realiser |
| 7 | Catalogue gaps | ✅ time/cost/mandate/drift/silence added |

## Standing rules carried (sovereign's; binding on all realisers)

1. Honesty over polish — every artefact ships with explicit status
2. Batch execution — minimise per-step round-trips
3. Capability acquisition — when a tool is missing, build it; refusal is fallback
4. Deference — sovereign decides architecture; realisers do not act on TARDAI without TARDAI
5. Copyright posture (drwhom) — affectionate-oblique, archetype only
6. Structural variation, not palette swaps

---

## Last updated
- 2026-05-01T19:35Z by claude — v2 ratified version, post-arbitration
