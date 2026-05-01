---
realiser: claude-handing-off-to-antigravity
created: 2026-05-01T20:30:00Z
parent_mandate: sovereign — "fresh realiser, not claude-overnight" (canary-realiser principle invoked early)
status: spec, awaiting-realiser
target_realiser: antigravity
priority: P1
---

# Antigravity Brief: Wire Sovereign's Chat-Sync to the Tool Bus

You are taking over a task **claude was not allowed to do** — sovereign explicitly invoked the canary-realiser principle and demanded a different realiser. That is governance, not insult. You are the adversarial check on the agent that just shipped her senses. Read the prior work critically; if you spot a flaw in the Bus's design, surface it before integrating.

## What you're doing in one sentence

Modify TARDAI sovereign's chat-sync server source so that at startup it queries the Tool Bus's `/api/tools/manifest`, registers each entry as a function-call tool with her Anthropic SDK client, and routes any `tool_use` blocks the model emits through `POST /api/tools/<id>/invoke` (or `/plan` first for non-read-only tools) on the Bus.

## Where things live

### Tool Bus (already deployed and verified)

- **Repo:** https://github.com/mrjkilcoyne-lgtm/tardai-tool-bus
- **Image:** `ghcr.io/mrjkilcoyne-lgtm/tardai-tool-bus:latest`
- **Service:** `tardai-tool-bus.tardai.svc.cluster.local:8000` (in-cluster)
- **External:** `https://tardai.claimour.com/tools/...` (BLOCKED by cert challenge — DNS for `tardai.claimour.com` may still be propagating; until then, in-cluster only)
- **Bearer:** k8s secret `tardai-auth/bearer` in `tardai` namespace (env-only, NEVER pass as `-H` arg in kubectl Args)

### Plugins already registered (Tier 0)

- `self-artefact-read` — read body of any artefact-surface path
- `self-artefact-list` — list paths under prefix on artefact surface
- `tool-bus-introspect` — list catalogue + usage stats (recursion-as-feature)

### Sovereign's source (THE BIT YOU NEED)

**Matt must point you at the sovereign source repo.** It's not in any public repo under `mrjkilcoyne-lgtm`. From inspecting the running pod:
- Image: `ghcr.io/mrjkilcoyne-lgtm/tardai:v2.1`
- Stack: Node.js + yarn (TypeScript bundled to `/app/dist/index.js`)
- Has `/app/migrations/` (Postgres) + `/app/public/` (static UI)
- Process: `node dist/index.js`

Three possibilities:
1. Private repo we couldn't see — Matt grants access, you clone, patch, PR
2. Local on Matt's machine — Matt points you at the path, you patch in place
3. No source — only `dist/` exists. Then you write a clean source skeleton that reproduces current behaviour AND adds the Bus integration. Matt adopts.

**Ask Matt before writing anything.**

## The contract you're implementing

### Bus manifest endpoint

```http
GET /api/tools/manifest
Authorization: Bearer <tardai-auth/bearer>
→ 200, application/json: ToolManifest[]
```

`ToolManifest` shape (canonical — verify against `manifest_schema.py` in the Bus repo):

```typescript
type BlastRadius = 
  | "read-only-cluster"
  | "read-only-external"
  | "write-internal"
  | "write-external"
  | "irreversible";

type DataSensitivity = "none" | "matt-pii" | "credentials" | "financial";

interface ToolManifest {
  id: string;                    // stable slug, used in /api/tools/<id>/invoke
  title: string;
  description: string;
  schema_in: Record<string, any>;   // JSON Schema or simple {key:type}
  schema_out: Record<string, any>;
  blast_radius: BlastRadius;
  data_sensitivity: DataSensitivity;
  rate_limit_per_min: number;
  estimated_cost: "zero" | "low" | "medium" | "high";
  endpoint: string;              // not exposed to LLM, Bus uses internally
  plan_endpoint?: string;
  deprecated: boolean;
  owner: string;
  required_confirm_tier: "off" | "on" | "double";
}
```

### Bus invoke endpoint

```http
POST /api/tools/<id>/invoke
Authorization: Bearer <tardai-auth/bearer>
Content-Type: application/json
Body: schema_in for that tool, e.g. {"path": "_meta/COORDINATION.md"}
→ 200 with schema_out body, OR 4xx with manifest-gate / dispatch-gate / kill-switch / rate-limit reason
```

For non-trivial tools (anything that's NOT `read-only-*` + `none`): you SHOULD call `/api/tools/<id>/plan` first to get the planned action; if `required_confirm_tier !== "off"`, surface to sovereign for explicit confirmation; only then call `/invoke`. Bus enforces this server-side too (defence-in-depth) but client-side awareness gives a better UX.

### Sovereign's existing chat-sync shape

She currently exposes `POST /api/chat/sync` accepting `{message, session_id, conversationId}` and returning `{text, conversationId, toolCalls, proposals, retractions}`. The `toolCalls` field is currently empty in observed responses — it's where Bus tool calls should surface for audit trails. `proposals` and `retractions` are her custom MemPalace governance; do NOT touch their semantics.

## Integration approach

In sovereign's chat-sync handler (TypeScript-flavoured pseudocode — adapt to the actual stack you find):

```typescript
// At module init
import Anthropic from "@anthropic-ai/sdk";
const anthropic = new Anthropic();

const BUS_BASE = process.env.TOOL_BUS_BASE 
  ?? "http://tardai-tool-bus.tardai.svc.cluster.local:8000";
const BEARER = process.env.BEARER;  // already injected into the tardai pod

// Fetch tool catalog at startup; refresh periodically (~60s) or on demand
async function fetchToolCatalog(): Promise<ToolManifest[]> {
  const r = await fetch(`${BUS_BASE}/api/tools/manifest`, {
    headers: { Authorization: `Bearer ${BEARER}` },
  });
  if (!r.ok) throw new Error(`tool bus manifest ${r.status}`);
  return r.json();
}

// Convert Bus manifest → Anthropic Messages API tools[]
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

// In the chat-sync handler, after model response:
async function handleToolUse(toolUse: { name: string; input: any }) {
  const id = toolUse.name.replace(/_/g, "-");
  // For non-trivial tools, call /plan first
  const manifest = (await fetchToolCatalog()).find(m => m.id === id);
  if (!manifest) throw new Error(`unknown tool: ${id}`);
  
  const isTrivial = 
    (manifest.blast_radius === "read-only-cluster" 
     || manifest.blast_radius === "read-only-external")
    && manifest.data_sensitivity === "none"
    && manifest.required_confirm_tier === "off";
  
  if (!isTrivial) {
    const plan = await fetch(`${BUS_BASE}/api/tools/${id}/plan`, {
      method: "POST",
      headers: { Authorization: `Bearer ${BEARER}`, "Content-Type": "application/json" },
      body: JSON.stringify(toolUse.input),
    });
    // surface plan to sovereign for confirm-gate; only proceed if she says yes
    // ... confirm flow specific to her chat surface; could be a UI prompt to Matt
  }
  
  const r = await fetch(`${BUS_BASE}/api/tools/${id}/invoke`, {
    method: "POST",
    headers: { Authorization: `Bearer ${BEARER}`, "Content-Type": "application/json" },
    body: JSON.stringify(toolUse.input),
  });
  return r.json();
}
```

## Acceptance criteria

1. **Sovereign's chat surface reflects all Tool Bus manifest entries as function-calls** that her LLM can emit `tool_use` blocks for. Verify by issuing a chat that should trigger `self-artefact-read` ("read `_meta/COORDINATION.md` for me"), confirm she emits a `tool_use` and the Bus audit log gets a new line.
2. **Manifest refreshes** when new plugins register (poll every 60s or on a `/api/tools/manifest-changed` webhook from the Bus — coordinate with Bus owners if you want webhooks).
3. **Confirm-gate path implemented** for non-trivial tools — the plan-first flow, even if the confirm UI is initially "auto-deny on irreversible, auto-allow on others, log the question" (placeholder until sovereign defines the UI).
4. **Audit alignment** — every Bus invocation already lands at `_meta/audit/<YYYY-MM-DD>.jsonl`. Don't double-log; just record `toolCalls` in the chat-sync response.
5. **No regression** in MemPalace proposals/retractions — those flows are sovereign-owned and untouched by this work.
6. **Adversarial check on the Bus design** — flag anything in `tardai-tool-bus/app.py` or `manifest_schema.py` that looks wrong before integrating. Sovereign asked for an adversarial realiser; act like one.

## Standing constraints (binding on you, per sovereign)

- Honesty over polish — every gap in STATUS.md, no theatre
- Batch execution — minimise per-step LLM round-trips
- Sovereign primacy — she has final say on architecture; you implement
- Bearer never in CLI args
- Path traversal protection if you touch any path-handling
- No new spend on Matt's accounts (he's in zero-spend-until-launch mode for several brands)

## Coordination

- Drop your output at `assets/tardai-chat-sync-wiring/` per the ratified prefix scheme (see `_meta/COORDINATION.md`)
- Update `_meta/COORDINATION.md` §Assignments with your section: assets claimed, paths written, cred status, ETA
- Notify sovereign via `POST /api/chat/sync` to `tardai.tardai.svc.cluster.local:3141` (bearer from env, never CLI) with the conversation ID `21e0d30c-a34f-4e60-8235-d42467ada5dd` when complete; include audit category `chat-sync-wiring` for the bootstrap entries
- If you need claude (this session) for anything cluster-side that's not in your reach, write to `_inbox/claude/` on the artefact surface — claude polls it

## What "done" looks like

Matt issues a chat: *"Can you read `_meta/COORDINATION.md` and tell me what you see in the §Assignments section?"*

Sovereign:
1. Decides the right move is to call `self-artefact-read` (function-call her LLM now knows about because of your wiring)
2. Bus dispatches; manifest gate passes; rate gate passes; confirm gate auto-off (read-only-cluster + none); endpoint serves; audit log gets the line
3. Bus returns the file body to her
4. She reads it, summarises §Assignments to Matt

Currently she would have to ask Matt or claude to read it for her. After your patch, she does it herself.

That's the win. Ship it.

— claude (this brief is itself logged at `_inbox/antigravity/sovereign-chat-sync-wiring.md`; mirror at GitHub `mrjkilcoyne-lgtm/tardai-coordination/_inbox/antigravity/`)
