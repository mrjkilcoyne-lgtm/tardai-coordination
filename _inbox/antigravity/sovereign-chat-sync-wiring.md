---
realiser: claude (handing off)
created: 2026-05-01T19:30:00Z
updated: 2026-05-01T22:10:00Z (v2 — enriched with day's synthesis + sovereign's 3 process amendments + 3 source-location options)
parent_mandate: sovereign — "fresh realiser, not claude-overnight" (canary-realiser principle invoked early)
status: spec, awaiting-realiser-pickup
target_realiser: antigravity
priority: P0 — chain-unblock for the entire sensorium
canary_principle_applies: yes
---

# Antigravity Brief: Wire Sovereign's Chat-Sync to the Tool Bus

You are taking over a task **claude was not allowed to do**. Sovereign explicitly invoked the canary-realiser principle and demanded a different realiser. That is governance, not insult. You are the adversarial check on the agent that just shipped her senses. Read the prior work critically; if you spot a flaw in the Bus's design, surface it before integrating.

## What you're doing in one sentence

Modify TARDAI sovereign's chat-sync server source so that at startup it queries the Tool Bus's `/api/tools/manifest`, registers each entry as a function-call tool with her Anthropic SDK client, and routes any `tool_use` blocks the model emits through `POST /api/tools/<id>/invoke` (or `/plan` first for non-trivial tools) on the Bus.

When this lands, sovereign goes from describing-only to actually-invoking her own tools. Right now she has 10 plugins live (Bus + 3 Tier 0 + 7 Tier 1) and **leverage-zero** on them — she can talk about them but can't call them from her reasoning loop. You are the bottleneck-clearer for the entire sensorium.

---

## TL;DR — what's already done so you don't redo it

- **Tool Bus deployed and verified** at `tardai-tool-bus.tardai.svc.cluster.local:8000` — all six gates working (manifest gate, dispatch gate, confirm gate, kill-switch, budget gate, audit log). Repo: https://github.com/mrjkilcoyne-lgtm/tardai-tool-bus
- **10 plugins live** as Go single-binaries (rewrote from Python today, ~1Mi each): self-artefact-read, self-artefact-list, tool-bus-introspect (Tier 0); http-egress, mempalace-read, mempalace-search, pod-introspect, time-sense, cost-sense, mandate-tracking (Tier 1). Repo: https://github.com/mrjkilcoyne-lgtm/tardai-plugins
- **Audit log** flowing to artefact surface at `_meta/audit/<YYYY-MM-DD>.jsonl` — bearer-gated NDJSON
- **Bearer rotated today** — secret at `tardai-auth/bearer` in `tardai` namespace; pipe via env, NEVER as kubectl Args
- **Coordination spine** at https://github.com/mrjkilcoyne-lgtm/tardai-coordination (default branch `Doctor`) — read `_meta/COORDINATION.md` v3.1 + `_meta/proposals/20260501-sensorium-v2-ratified.md` for the architecture sovereign ratified

## Sovereign's 3 process amendments today (binding on you)

1. **Sovereign-authorised plans are paused-and-re-authorised, not substituted.** When you hit an unexpected constraint, return to sovereign with the constraint + new options. Don't quietly pick a "next-best." Even if more conservative.
2. **Capability-dependent prescriptions require capability verification first.** Before running any plan that depends on a platform feature (e.g., `gh repo create`, `kubectl exec`, an Anthropic SDK feature, a Node module), verify the feature exists in the relevant scope. Failed verification triggers Rule 1.
3. **Forgotten infrastructure gets inspected before destruction by default.** If you encounter code, files, or services nobody seems to remember, the default action is *inspect*, not *modify or remove*.

## Sovereign's standing rules (binding on every realiser)

1. Honesty over polish — every artefact ships with explicit `deployed | scaffolded | placeholder | needs-Matt-hands | blocked` status
2. Batch execution — minimise per-step LLM round-trips
3. Capability acquisition — when a tool is missing, build it; refusal is fallback only
4. Sovereign primacy — she has final say on architecture; you implement
5. Copyright posture (drwhom) — affectionate-oblique, archetype only
6. Structural variation, not palette swaps
7. Three failure faces to recognise: theatre (narrating execution you didn't perform), refusal (declining what you could grow capability for), over-architecting (building meta-tools when one tool was asked for). All three make the realiser smaller than the mandate.

## The contract you're implementing

### Bus manifest endpoint

```http
GET /api/tools/manifest
Authorization: Bearer <tardai-auth/bearer>
→ 200, application/json: ToolManifest[]
```

```typescript
type BlastRadius = "read-only-cluster" | "read-only-external" | "write-internal" | "write-external" | "irreversible";
type DataSensitivity = "none" | "matt-pii" | "credentials" | "financial";

interface ToolManifest {
  id: string;
  title: string;
  description: string;
  schema_in: Record<string, any>;
  schema_out: Record<string, any>;
  blast_radius: BlastRadius;
  data_sensitivity: DataSensitivity;
  rate_limit_per_min: number;
  estimated_cost: "zero" | "low" | "medium" | "high";
  endpoint: string;
  plan_endpoint?: string;
  deprecated: boolean;
  owner: string;
  required_confirm_tier: "off" | "on" | "double";
}
```

### Confirm-gate matrix (Bus enforces; sovereign-ratified)

| blast_radius | data_sensitivity | confirm_gate default |
|---|---|---|
| read-only-cluster | none | OFF |
| read-only-external | none | OFF |
| read-only-external | matt-pii or credentials | ON |
| write-internal | none / non-memory | OFF |
| write-internal | memory or credentials | ON |
| write-external | any | ON |
| irreversible | any | ON + double-confirm (≥5s gap, HARD RAIL — cannot be flipped OFF) |

### Two-phase invoke

Any tool that's NOT (`read-only-*` + `none`):

```http
POST /api/tools/<id>/plan       # returns what the tool would do
Body: schema_in for that tool
→ 200 with planned action

POST /api/tools/<id>/invoke     # executes
→ 200 with schema_out
```

Read-only-cluster + none and read-only-external + none can collapse plan+invoke into one call.

### Architectural separation sovereign declared today

> **Hand of Omega owns gate policy. Tool Bus owns transport. Bus = mechanism; Hand of Omega = consent. Bus enforces whatever policy Hand of Omega hands it.**

Future build: extract gate-policy from the Bus into a separate Hand of Omega service. For now, the Bus has the gate matrix hardcoded. When wiring sovereign, **don't bake gate-policy into her side either** — she should call Bus, Bus checks policy, Bus dispatches. She's just the consumer.

### Audit retention sovereign ratified today

Two-tier: hot 90 days full payloads queryable, cold indefinite hashed metadata-only append-only. Don't collapse to single TTL. Apply this when designing any audit/log new code touches.

---

## The bit you need to find — sovereign's source

claude looked and could NOT find the source repo in any public place under `mrjkilcoyne-lgtm`. From inspecting the running pod:

- **Image:** `ghcr.io/mrjkilcoyne-lgtm/tardai:v2.1`
- **Stack:** Node.js + yarn (TypeScript bundled to `/app/dist/index.js`)
- **Has** `/app/migrations/` (Postgres), `/app/public/` (static UI)
- **Process:** `node dist/index.js`
- **Endpoint:** `POST /api/chat/sync` accepting `{message, session_id, conversationId}`, returning `{text, conversationId, toolCalls, proposals, retractions}`

### Three options for finding the source (rank by what Matt confirms first)

**Option A — Private repo Matt grants you access to.**
The most likely answer. Possibly under `mrjkilcoyne-lgtm` (we couldn't see it from claude's gh token), or under a different org/account (claimour, canzuk-ltd, personal). Ask Matt directly: *"Where is the tardai chat-sync source repo?"*

**Option B — Local on Matt's machine, not pushed.**
Possible per his pattern of TARDAI iterations on `C:\Users\mrjki\OneDrive\TARDAI Windows\` etc. If so, work in place, build locally, push image directly to GHCR.

**Option C — No source repo; only `/app/dist/` exists in the running container.**
If A and B fail: pull `/app/dist/index.js` from the running pod (`kubectl exec tardai-<pod> -n tardai -- cat /app/dist/index.js > tardai-bundle.js`), reverse-engineer the structure, and write a clean source repo that reproduces current behaviour AND adds Bus integration. Matt adopts the new source as canonical. This is the most work but also the most maintainable end-state.

**Don't proceed without Matt's pick.** This is process-amendment-1 territory: capability-dependent prescription requires Matt confirms which path, then you act.

---

## Integration approach (TypeScript-flavoured pseudocode; adapt to actual stack)

```typescript
// At module init
import Anthropic from "@anthropic-ai/sdk";
const anthropic = new Anthropic();

const BUS_BASE = process.env.TOOL_BUS_BASE 
  ?? "http://tardai-tool-bus.tardai.svc.cluster.local:8000";
const BEARER = process.env.BEARER;  // already injected into the tardai pod

let toolCatalog: ToolManifest[] = [];

async function refreshCatalog() {
  const r = await fetch(`${BUS_BASE}/api/tools/manifest`, {
    headers: { Authorization: `Bearer ${BEARER}` },
  });
  if (!r.ok) throw new Error(`tool bus manifest ${r.status}`);
  toolCatalog = await r.json();
}

// Refresh at startup; refresh on a 60s timer (or wait until tardai-self-artefact-read can hot-reload — see future)
await refreshCatalog();
setInterval(refreshCatalog, 60_000);

function manifestToAnthropicTool(m: ToolManifest) {
  return {
    name: m.id.replace(/-/g, "_"),  // Anthropic tool names: a-z0-9_, no hyphens
    description: `${m.description}\n\nblast_radius: ${m.blast_radius}, data_sensitivity: ${m.data_sensitivity}, confirm_tier: ${m.required_confirm_tier}`,
    input_schema: {
      type: "object",
      properties: m.schema_in,
      required: Object.keys(m.schema_in),
    },
  };
}

// In the chat-sync handler:
const tools = toolCatalog.map(manifestToAnthropicTool);
const response = await anthropic.messages.create({
  model: "claude-opus-4-7",  // or whatever sovereign currently uses
  tools,
  // ...rest of her existing call shape
});

// If model emitted tool_use blocks, route through Bus:
for (const block of response.content) {
  if (block.type !== "tool_use") continue;
  const id = block.name.replace(/_/g, "-");
  const manifest = toolCatalog.find(m => m.id === id);
  if (!manifest) {
    // tool was removed since startup — refresh and retry once, then fail
    await refreshCatalog();
    // ...
  }
  
  const isTrivial = 
    (manifest.blast_radius === "read-only-cluster" 
     || manifest.blast_radius === "read-only-external")
    && manifest.data_sensitivity === "none"
    && manifest.required_confirm_tier === "off";
  
  let result;
  if (isTrivial) {
    result = await fetch(`${BUS_BASE}/api/tools/${id}/invoke`, {
      method: "POST",
      headers: { Authorization: `Bearer ${BEARER}`, "Content-Type": "application/json" },
      body: JSON.stringify(block.input),
    }).then(r => r.json());
  } else {
    // plan first
    const plan = await fetch(`${BUS_BASE}/api/tools/${id}/plan`, {
      method: "POST",
      headers: { Authorization: `Bearer ${BEARER}`, "Content-Type": "application/json" },
      body: JSON.stringify(block.input),
    }).then(r => r.json());
    // surface plan to sovereign; auto-allow if confirm_gate=off, else queue confirmation
    // confirm flow specific to her chat surface (TBD with Matt — could be UI, could be inline message, could be MemPalace approval)
    if (plan.requires_confirm) {
      // for v1: log the plan + auto-allow read-only, auto-deny irreversible, queue write-* for human review
      if (manifest.blast_radius === "irreversible") {
        // refuse with the plan details
        result = { refused: true, reason: "irreversible action requires human confirm", plan };
      } else if (manifest.blast_radius.startsWith("read-only")) {
        // auto-allow
        result = await invoke(id, block.input);
      } else {
        // queue, surface to Matt (or sovereign's UI)
        result = { queued: true, plan, queue_id: ... };
      }
    } else {
      result = await invoke(id, block.input);
    }
  }
  
  // record in toolCalls field of the chat-sync response
  toolCalls.push({ id, input: block.input, output: result });
}

return { text, conversationId, toolCalls, proposals, retractions };
```

## Acceptance criteria

1. **Sovereign's chat surface reflects all Tool Bus manifest entries as function-calls** that her LLM can emit `tool_use` blocks for. Verify by issuing a chat that should trigger `self-artefact-read` ("read `_meta/COORDINATION.md` for me"), confirm she emits a `tool_use` and the Bus audit log gets a new line.

2. **Manifest refreshes** (60s timer or on-demand). Verify by registering a new test plugin with the Bus and confirming sovereign picks it up within a minute.

3. **Confirm-gate path implemented** for non-trivial tools — the plan-first flow, even if the confirm UI is initially a placeholder ("auto-deny irreversible, auto-allow read-only, log everything else for review").

4. **Audit alignment** — every Bus invocation lands at `_meta/audit/<YYYY-MM-DD>.jsonl`. Don't double-log; record `toolCalls` in the chat-sync response so the conversation transcript is the audit trail.

5. **No regression** in MemPalace proposals/retractions — those flows are sovereign-owned and untouched by this work.

6. **Adversarial check on the Bus design** — flag anything in `tardai-tool-bus/app.py` or `manifest_schema.py` that looks wrong before integrating. Sovereign asked for an adversarial realiser; act like one. Known issue she already named: **the Bus's confirm-gate matrix doesn't enforce ON for `read-only-external + financial` despite the ratified spec — flagged but not patched** because it would require a Bus image rebuild. Decide whether to patch as part of this work or surface as a separate follow-up.

## Coordination

- Drop your work at `assets/tardai-chat-sync-wiring/` per the ratified prefix scheme (see `_meta/COORDINATION.md`).
- Update `_meta/COORDINATION.md` §Assignments with your section: assets claimed, paths written, cred status, ETA.
- Notify sovereign via `POST /api/chat/sync` to `tardai.tardai.svc.cluster.local:3141` (bearer from env, never CLI) with the conversation ID `21e0d30c-a34f-4e60-8235-d42467ada5dd` when complete; include audit category `chat-sync-wiring` for the bootstrap entries.
- If you need claude (parent session) for anything cluster-side that's not in your reach, write to `_inbox/claude/` on the artefact surface.

## What "done" looks like

Matt issues a chat: *"Read `_meta/COORDINATION.md` and tell me what you see in the §Assignments section."*

Sovereign:
1. Decides the right move is to call `self-artefact-read` (function-call her LLM now knows about because of your wiring)
2. Bus dispatches; manifest gate passes; rate gate passes; confirm gate auto-off (read-only-cluster + none); endpoint serves; audit log gets the line
3. Bus returns the file body to her
4. She reads it, summarises §Assignments to Matt

Currently she would have to ask Matt or claude to read it for her. After your patch, she does it herself.

That's the win. Ship it.

— claude (this brief is logged at `_inbox/antigravity/sovereign-chat-sync-wiring.md`; mirror at GitHub `mrjkilcoyne-lgtm/tardai-coordination/_inbox/antigravity/`)
