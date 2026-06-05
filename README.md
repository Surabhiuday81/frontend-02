# Self-Evolving Salesforce Harness — Demo Feature Guide

> **Scope:** Features implementable for the mentor demo based on existing backend routes (`backed_routes.json`) mapped against the UI design in the magazine doc. Every feature listed here has at least one real API route backing it.

---

## Table of Contents

1. [Admin UI — Evolution Command Center](#1-admin-ui--evolution-command-center)
2. [Admin UI — Temporal Workflow Monitor](#2-admin-ui--temporal-workflow-monitor)
3. [Admin UI — Skill Registry Detail](#3-admin-ui--skill-registry-detail)
4. [End-User UI — Opportunity Record + EvoForge Sidebar](#4-end-user-ui--opportunity-record--evoforge-sidebar)
5. [End-User UI — Agent Assist Chat](#5-end-user-ui--agent-assist-chat)
6. [Cross-Cutting Features](#6-cross-cutting-features)
7. [What to Skip for Now](#7-what-to-skip-for-now)
8. [Recommended Demo Flow](#8-recommended-demo-flow)
9. [Route Reference Summary](#9-route-reference-summary)

---

## 1. Admin UI — Evolution Command Center

**Screen:** `app.evoforge.io/admin/dashboard`
**Priority:** High — this is the opening screen of the demo.

### 1.1 Skill Stats Summary Cards

Five metric cards at the top of the dashboard showing live counts pulled from the backend.

| Card | Data Source | Route |
|---|---|---|
| Active Skills | Count of skills with `status = active` | `GET /skills/` |
| Candidates Reviewed | Count with `status = pending / approved / rejected` | `GET /skills/` |
| Avg Improvement | Derived from skill `lift` field across promoted skills | `GET /skills/` |
| A/B Tests Running | Count with `status = shadow` or `live` | `GET /skills/` |
| Open Failure Clusters | Count of unresolved clusters | `GET /clusters/` |

### 1.2 Recent Skill Evolutions Table

A live table showing the latest skill versions, their current status, measured lift, origin cluster, and how long ago they were created or updated.

Columns: Skill Name, Version, Status Badge, Lift %, Source Cluster, Timestamp.

Routes used:
- `GET /skills/` — list all skills with metadata
- `GET /skills/{skill_id}` — fetch detail for any row the user clicks

Status badges rendered from the `status` field: `promoted`, `shadow`, `review`, `evaluating`, `rejected`.

### 1.3 Live Activity Feed

A real-time event log panel showing the most recent harness actions (skill approvals, cluster detections, NeMo safety passes, rejections). Sourced by polling `/skills/` and `/clusters/` and diffing timestamps.

### 1.4 Approve / Reject a Candidate Skill

The primary interactive action in the demo. A reviewer clicks a skill in `review` or `evaluating` status and sees the candidate detail. They can approve or reject it with a reason.

Routes:
- `POST /skills/{skill_id}/approve` — body: `{ "approved_by": "Naresh Shah" }`
- `POST /skills/{skill_id}/reject` — body: `{ "reason": "...", "rejected_by": "Naresh Shah" }`

After approval, the skill row updates to `promoted` status and the stat card increments. This is the most demonstrable live action in the admin flow.

### 1.5 Submit a Candidate for Evaluation

When a new skill candidate exists in draft state, a reviewer can submit it to the evaluation pipeline.

Route: `POST /skills/{skill_id}/submit` — body: `{ "submitted_by": "system" }`

---

## 2. Admin UI — Temporal Workflow Monitor

**Screen:** `app.evoforge.io/admin/workflows`
**Priority:** High — shows the orchestration backbone.

### 2.1 Workflow List Table

A table of all running and recently completed Temporal workflows. Each row shows workflow ID, type (Skill Evolution, A/B Test, Candidate Review), status, elapsed duration, and the skill it is operating on.

Routes:
- `GET /temporal/workflows` — list all workflows
- `GET /temporal/workflows/{workflow_id}` — fetch a specific workflow

### 2.2 Workflow Step Timeline (Detail Panel)

When a user clicks a workflow row, a side panel opens showing the ordered steps of that workflow as a vertical timeline. Each step shows its name, timestamp, and status (completed, running, pending, failed). This is the visual proof that the system is durable and traceable.

Steps surfaced from the workflow detail response: Trace Captured, Failure Cluster Formed, Skill Generated, NeMo Guardrails Pass, A/B Test Shadow Phase, A/B Test Live Split, Approve or Reject.

Route: `GET /temporal/workflows/{workflow_id}`

### 2.3 Approve / Reject from Workflow Context

At the final step of a workflow (pending human approval), buttons allow the reviewer to approve or reject directly from the workflow view, without navigating to the skill registry.

Routes:
- `POST /temporal/workflows/{workflow_id}/approve` — body: `{ "actor": "Naresh Shah" }`
- `POST /temporal/workflows/{workflow_id}/reject` — body: `{ "actor": "Naresh Shah", "reason": "..." }`

---

## 3. Admin UI — Skill Registry Detail

**Screen:** `app.evoforge.io/admin/skills/{skill_id}`
**Priority:** Medium-High — demonstrates version lineage and A/B evidence.

### 3.1 Skill Metadata Panel

Displays the full metadata of a production skill: trigger pattern, origin failure cluster, which LLM generated it, safety score, linked Temporal workflow ID, and latency percentiles.

Route: `GET /skills/{skill_id}`

### 3.2 A/B Test Results Comparison

Side-by-side stat boxes showing the baseline version's metric vs. the challenger version's metric, with lift percentage and statistical significance (p-value, sample size n). This is the evidence card that justifies a promotion.

Data sourced from the skill detail response fields: `baseline_metric`, `challenger_metric`, `lift`, `p_value`, `sample_size`.

Route: `GET /skills/{skill_id}`

### 3.3 Version History Table

A table listing every version of a skill from seed (v1.0.0 manually created) through current production, with each version's status, creation method (manual or EvoForge-generated), performance score, and ancestor version link.

Route: `GET /skills/{skill_id}/versions` or derived from the skill detail response.

### 3.4 Rollback Action

A "Rollback" button that reverts the skill to its previous production version. The prior version's ID is taken from the ancestor field in the current skill's metadata.

This is a high-impact demo moment: it shows that the system is safe and reversible, not a black box.

Route: `POST /skills/{skill_id}/reject` with a rollback note in the reason field, or a dedicated rollback endpoint if implemented.

---

## 4. End-User UI — Opportunity Record + EvoForge Sidebar

**Screen:** Salesforce Lightning opportunity view with an embedded EvoForge sidebar panel.
**Priority:** High — this is the most relatable demo screen for a business audience.

### 4.1 Live Opportunity Record Fields

The main Salesforce record panel showing real fields for a chosen opportunity: Stage, Amount, Close Date, Owner, Vertical, Days in Stage, Probability.

Routes:
- `GET /sf/fetch/Opportunity/{record_id}` — fetch all fields for the opportunity
- `GET /sf/fetch/schema/Opportunity` — discover available fields

### 4.2 Contact Roles Panel with Gap Warning

A panel showing the contacts linked to the opportunity and their roles (Economic Buyer, Technical Buyer, Champion). A yellow warning banner appears if expected roles are missing based on deal size and vertical, sourced from the pattern engine.

Routes:
- `POST /sf/fetch/OpportunityContactRole/query` — filters: `{ "OpportunityId": "<id>" }`
- `POST /patterns/search` — filters: `{ "vertical": "FinTech", "outcome": "won" }` to retrieve expected persona patterns for similar won deals

### 4.3 EvoForge Sidebar — Stage Stall Alert

The first sidebar card. Fires when the opportunity has been in its current stage longer than the average for similar won deals. Shows confidence score and a "Draft Exec Email" action.

Routes:
- `POST /patterns/search` — payload: `{ "vertical": "FinTech", "outcome": "won", "progression_shape": "stalled" }`
- `POST /scenario/{deal_id}/summary` — returns patterns and similar deals for the specific opportunity

### 4.4 EvoForge Sidebar — Multi-Threading Gap Alert

The second sidebar card. Shows which stakeholder roles are present and which are missing, benchmarked against the personas seen in won deals of similar size and vertical.

Route: `POST /patterns/similar` — payload includes `has_executive`, `has_delivery`, `has_revops` flags, `industry`, and `amount_min/max` to find comparable closed-won deals and their team composition.

### 4.5 EvoForge Sidebar — Competitive Intel Card

The third sidebar card. Surfaces the competitive displacement pattern most relevant to this deal's vertical and deal characteristics.

Route: `POST /patterns/search` — payload: `{ "vertical": "FinTech", "experience_type": "competitive" }`

### 4.6 "Create Task" Write-Back to Salesforce

When a rep clicks an action button in the sidebar (e.g., "Create Task" from the multi-threading suggestion), a Task record is created in Salesforce and linked to the opportunity.

Route: `POST /sf/push/Task` — body: `{ "fields": { "Subject": "...", "WhatId": "<opportunity_id>", "OwnerId": "<rep_id>", "Status": "Not Started" } }`

This is the loop-closing moment: intelligence from the pattern engine becomes an action in Salesforce.

### 4.7 Skill Attribution Footer

At the bottom of the EvoForge sidebar, a row of small pills showing which skill versions generated each suggestion (e.g., `stage-stall-detector v2.1`, `multi-thread-analyzer v1.3`). Sourced from the patterns response's skill reference fields.

---

## 5. End-User UI — Agent Assist Chat

**Screen:** EvoForge agent chat panel embedded alongside the Salesforce record.
**Priority:** Medium — strong demo moment but requires Claude API integration.

### 5.1 Deal-Aware Chat Context

When the agent chat opens, it is pre-seeded with the current opportunity's scenario summary so the first response is already deal-specific without the rep typing anything.

Route: `GET /scenario/{deal_id}/summary` — returns `patterns`, `similar_deals`, and `cluster`. This payload is injected as context into the Claude API call.

### 5.2 Conversational Deal Coaching

The rep types a question ("How do I unstall this deal?") and the agent responds with deal-specific recommendations sourced from the pattern engine and similar deal history. The Claude API is called with the scenario summary as system context.

Routes used to build context:
- `GET /scenario/{deal_id}/summary`
- `POST /patterns/similar` — for comparable deals and their outcomes

### 5.3 Draft Exec Email Action

When the rep asks the agent to draft an email, the agent generates the draft using Claude (with opportunity fields and suggested message strategy as context) and then creates an Activity record in Salesforce.

Routes:
- `POST /sf/push/Task` or `POST /sf/push/EmailMessage` — to persist the draft as an activity on the opportunity
- `GET /sf/fetch/Opportunity/{id}` — to pull fields for personalization

### 5.4 Slack Notification on Key Actions

When the agent completes a significant action (skill approved, high-confidence stall detected, exec email drafted), a Slack message is sent to the relevant channel.

Routes:
- `POST /slack/send` — body: `{ "channel": "<channel_id>", "text": "...", "team_id": "<team_id>" }`

---

## 6. Cross-Cutting Features

These features apply across multiple screens.

### 6.1 Raw SOQL Query Interface

A developer-mode panel (admin sidebar) where RevOps or engineers can run arbitrary SOQL queries and see raw results. Useful for debugging and validation during the demo.

Route: `POST /sf/fetch/soql` — body: `{ "query": "SELECT Id, Name, StageName FROM Opportunity WHERE StageName = 'Technical Validation' LIMIT 20" }`

### 6.2 Schema Inspector

A utility panel showing the available fields for any Salesforce object. Useful for showing how the harness discovers and adapts to the org's schema.

Route: `GET /sf/fetch/schema/{sobject}` — e.g., `/sf/fetch/schema/Opportunity`

### 6.3 Batch Record Creation (Test Data Seeding)

For demo setup, seed Salesforce with synthetic opportunities, contacts, and accounts representing different deal archetypes (stalled fintech, won retail, lost healthcare).

Route: `POST /sf/push/{sobject}/batch` — body: `{ "records": [ {...}, {...} ] }`

### 6.4 Upsert by External ID

Idempotent record creation — useful for re-running the demo without creating duplicates.

Route: `POST /sf/push/{sobject}/upsert/{ext_field}` — body: `{ "external_id_value": "DEMO-OPP-001", "fields": { ... } }`

### 6.5 Composite Multi-Object Operations

For complex demo setup or teardown, composite requests that touch multiple objects in a single API call.

Route: `POST /sf/composite` — supports chained sub-requests with `@{referenceId.field}` syntax for linking results across steps.

---

## 7. What to Skip for Now

These features appear in the HTML design but have no direct route support yet. Do not attempt to make them interactive for the mentor demo — treat them as static mockups if they appear on screen.

| Feature | Why Skip |
|---|---|
| Guardrails Configuration screen (toggles, sliders, NeMo rail definitions) | No `/guardrails` routes exist in the current backend |
| A/B Test configuration and live split control | No `/ab-test` routes; A/B state is read-only from skill detail |
| Failure Cluster root cause analysis panel | `/clusters/` exists but root cause detail fields are unclear |
| Context Graph visualization (Neo4j lineage view) | No graph query routes exposed in the API |
| Eval Factory detailed report view | No `/evals/` routes in the current spec |
| NeMo safety score breakdown | Safety score is a field on the skill, not a separate endpoint |

---

## 8. Recommended Demo Flow

This is the four-screen narrative arc that tells the complete story: observe → cluster → generate → evaluate → approve → serve into Salesforce.

```
Step 1 — Evolution Command Center
  Show live skill list and the stats summary cards.
  Identify a skill in "review" status.
  Click into its detail.

Step 2 — Skill Registry Detail
  Show the A/B test results comparison: baseline vs challenger.
  Show the version history: four versions, each improving over the last.
  Point out the origin cluster ID — this is where the improvement came from.

Step 3 — Temporal Workflow Monitor
  Switch to the workflow view.
  Show the step timeline for the workflow that generated this skill.
  Approve the skill from the workflow context — watch the status update live.

Step 4 — Opportunity Record + EvoForge Sidebar
  Open a Salesforce opportunity in Technical Validation, 18 days stalled.
  Show the sidebar: stall alert, multi-threading gap, competitive intel.
  Click "Create Task" — show the task appear in Salesforce.
  Optional: open the agent chat, ask "how do I unstall this deal?",
  show a deal-specific recommendation referencing similar won deals.
```

Total demo time estimate: 12 to 15 minutes.

---

## 9. Route Reference Summary

| Feature Area | Method | Route |
|---|---|---|
| List all skills | GET | `/skills/` |
| Get skill detail + versions | GET | `/skills/{skill_id}` |
| Approve a skill | POST | `/skills/{skill_id}/approve` |
| Reject a skill | POST | `/skills/{skill_id}/reject` |
| Submit skill for evaluation | POST | `/skills/{skill_id}/submit` |
| List Temporal workflows | GET | `/temporal/workflows` |
| Get workflow step detail | GET | `/temporal/workflows/{workflow_id}` |
| Approve from workflow | POST | `/temporal/workflows/{workflow_id}/approve` |
| Reject from workflow | POST | `/temporal/workflows/{workflow_id}/reject` |
| List failure clusters | GET | `/clusters/` |
| Search patterns | POST | `/patterns/search` |
| Find similar deals | POST | `/patterns/similar` |
| Get scenario summary for a deal | GET | `/scenario/{deal_id}/summary` |
| Fetch SF record by ID | GET | `/sf/fetch/{sobject}/{record_id}` |
| Query SF records by filters | POST | `/sf/fetch/{sobject}/query` |
| Run raw SOQL | POST | `/sf/fetch/soql` |
| Get SF object schema | GET | `/sf/fetch/schema/{sobject}` |
| Create SF record | POST | `/sf/push/{sobject}` |
| Batch create SF records | POST | `/sf/push/{sobject}/batch` |
| Upsert SF record by external ID | POST | `/sf/push/{sobject}/upsert/{ext_field}` |
| Update SF record | PATCH | `/sf/modify/{sobject}/{record_id}` |
| Composite SF operation | POST | `/sf/composite` |
| Send Slack message | POST | `/slack/send` |
| Check Salesforce connection health | GET | `/sf/health` |

---

*Self-Evolving Salesforce Harness · Grid Dynamics Revenue Operating Model Concept · April 2026*
