# fhir-resource-module-builder

A Claude Code **subagent**: Builds one complete resource module — model, schemas, service, router — for a uniform-contract API (e.g., a FHIR/clinical data hub), by mirroring a fixed golden reference module and applying the target resource's field spec.

> **Status:** Distilled, **not yet held-out validated** — validate on a held-out task before trusting on high-stakes work.

Part of the Stream Listener MCP distilled agent library (capture → grade → distill → package). See
[`overview.html`](./overview.html) for the visual walkthrough.

---

## How this agent was born — Project Nexus

We forged Project Nexus — a FHIR-style clinical data platform in FastAPI — as a stress test for the capture → grade → distill loop. Rather than hand-write 15 resource modules, Claude Code fanned out 15 subagents, each building one resource against a single golden reference (the Observation module). Stream Listener captured all 15 as they ran, graded them on the value rubric, and distilled the method the top scorers shared into the agent on this page.

| | |
|---|---|
| Subagents | **15** (15/15 delivered) |
| Mean value | **8.73 / 10** |
| Golden reference | `Observation` |
| Avg / agent | ~21.6s · claude-opus-4-8 |
| Distilled grade | **8.73** |
| Stats source | live from `data/stream.db` |

**The fan-out (FHIR resource modules):** value grades 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 8, 8, 8, 8.
Each mirrored the single `Observation` reference and wrote its own directory — fully parallel.
The top-scoring runs shared the invariant method below; that invariant **is** this agent.

### Use it in Claude Code

```
use the fhir-resource-module-builder to build the Patient resource, mirroring app/resources/observation/
```

Every run shows up in the Stream Listener dashboard to be graded — closing the same loop that produced it.

---


## Package contents

| File | What it is |
|---|---|
| `fhir-resource-module-builder.md` | The agent definition — the portable, self-contained unit. |
| `overview.html` | Visual overview (SVG diagrams): name → registration → definition → input → process → output. |
| `README.md` | This document. |

---

## 1. Name & identity

- **`name: fhir-resource-module-builder`** — the registry key and the `@fhir-resource-module-builder` handle; the file name matches it.
- **`description:`** — the "menu entry" the orchestrator reads to decide whether to delegate here:
  _Generate one FastAPI resource module (SQLAlchemy model + Pydantic schemas + service + router) for a clinical/domain resource, mirroring a golden reference module exactly and conforming to a uniform API/data contract. One resource per invocation; parallelizable across a resource set._

## 2. Registration

An agent is **registered as an agent** (a delegation target on the Task/Agent tool), **not** as its
own tool. Claude Code scans agent directories at **session start**.

| Scope | Path | Effect |
|---|---|---|
| **User** | `~/.claude/agents/fhir-resource-module-builder.md` | every project on your machine |
| **Project** | `<repo>/.claude/agents/fhir-resource-module-builder.md` | that repo only (commit for the team; overrides a same-named user agent) |

```bash
cp fhir-resource-module-builder.md ~/.claude/agents/                       # user scope
mkdir -p .claude/agents && cp fhir-resource-module-builder.md .claude/agents/   # project scope
```

**As a plugin (optional):** put the `.md` under `agents/` in a plugin repo with a
`.claude-plugin/plugin.json` + `marketplace.json`; recipients run `/plugin marketplace add` then
`/plugin install`.

> **Gotcha:** agents register at session start. If you install into a *running* session, open a new
> one (or run `/agents`) so it's picked up.

## 3. The definition

Only the frontmatter is parsed; everything after the closing `---` is the subagent's **system prompt**.

```yaml
name: fhir-resource-module-builder
description: <what it does + when to use it>   # the delegation trigger
tools: Read, Write
model: inherit
```

- **`tools`** is a hard allowlist.
- **`{slots}`** in the body (e.g. `{...}`) are placeholders you supply in the task message — not an
  auto-fill engine.

## 4. Input — what to provide when you delegate

- The resource name and its schema/field spec: columns, enums (with exact string values), foreign keys, and required/optional + status-transition rules
- The absolute path to the golden REFERENCE module to mirror exactly (e.g. the Observation module)
- The uniform contract: standard audit columns (created_at/updated_at/deleted_at/tenant_id), the 5 REST endpoints, the mutating-operation audit event, and JWT/RBAC scoping by tenant_id
- The target output directory for this resource's module

### Example task message

```
Use the fhir-resource-module-builder on <target>. <supply the {slots} above: paths, references,
constraints, and the exact output shape required>.
```

## 5. Process — the 8-step method

1. Read the golden reference module IN FULL — model.py, schemas.py, service.py, router.py — to lock the exact patterns.
2. Read this resource's spec: fields, enums, foreign keys, and business-logic constraints.
3. Create the module directory and an empty __init__.py.
4. Write model.py: the SQLAlchemy model (AuditMixin + Base), correct __tablename__, columns, enums, and FKs.
5. Write schemas.py: Pydantic v2 Create / Update / Read — Update excludes immutable keys (e.g. patient_id); enum string values exact (e.g. on_hold = "on-hold"); Read extends the shared ReadBase.
6. Write service.py: CRUD plus the spec's business-logic constraints (required-when rules, status transitions, versioning) and tenant scoping.
7. Write router.py: the 5 endpoints via the shared builder, name = the resource.
8. Match the reference EXACTLY — class name, table name, url/name, audit columns inherited from the mixin — and honor every per-field required/optional and status-transition rule from the spec.

## 6. Output — the deliverable

- A complete resource module (5–6 files) under the target directory.
- model / schemas / service / router mirror the reference module's structure and naming.
- Correct columns, enums (exact values), and foreign keys per the spec.
- Update schema excludes immutable fields; tenant/RBAC scoping enforced; mutating ops emit the audit event.
- Consistent, spec-faithful naming throughout — drops into the resource registry with no edits.

---

## Provenance & validation

- **Distilled from** 15 graded instances of the `fhir-resource-module-builder` archetype (mean value grade **8.73**) (15/15 delivered · fan-out over one golden reference).
- **Not yet held-out validated.** Confirm on a held-out target (then check the run's grade in the dashboard) before relying on it for high-stakes work.

## Limitations

- Verify its output before shipping — it produces artifacts from the app's real state, but review is warranted.
- Distilled from a specific body of work; point its `{slots}` at your own inputs to reuse the method elsewhere.

---

_Part of the Stream Listener MCP distilled agent library. Validate on a held-out task before trusting
any distilled agent on high-stakes work._
