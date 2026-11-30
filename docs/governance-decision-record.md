# Governance Decision Record (GDR)

**Status:** Active proposal (schema v1.1, structurally backward-compatible with v1.0)
**Related decisions:** DECISIONS.md #5 (Dual-Form at Gate Boundaries), #8 (Gate Vocabulary Disambiguation), #9 (GDR as Canonical Audit Artifact), #14 (May 2026 Draft Closeout — Non-Terminal DEFER/ESCALATE & Fail-Closed Defaults)

The Governance Decision Record (GDR) is AGF's proposed audit artifact at gate boundaries. It is a single record format with polymorphic content that serializes any governed runtime decision — across primitives, across domain applications, across automation modes — into a reusable, auditable form. GDR fulfills the decision-record artifacts referenced in `agf-docs/content/docs/profiles/grc.mdx` (*Governance Evidence: What Each Primitive Produces*) for Primitive #8 (Governance Gates) and Primitive #11 (Trust Ladders).

## What a GDR is

A GDR captures *what was decided, by whom or what, on what evidence, under what conditions, with what consequences*. It is the machine-readable companion to the human-readable rationale that every gate resolution emits — together fulfilling the dual-form principle (DECISIONS.md #5).

GDRs are emitted at two boundary classes (see DECISIONS.md #8):

- **Gate Resolution** — when a Governance Gate (Primitive #8) fires and an authorizer returns one of `APPROVE / REJECT / MODIFY / DEFER / ESCALATE`
- **Domain Outcome** — when a domain application of a gate produces a domain-specific outcome (e.g., Tool Gate emits `Authorized / Conditionally Authorized / Denied`); a Domain Outcome maps onto a Gate Resolution

Ring Control Signals (`PASS / REVISE / HALT / GATE / DELEGATE / ERROR`) crossing ring boundaries continue to emit observability events per Primitive #10 (`policy_evaluated`, `gate_triggered`, `gate_resolved`, etc., as catalogued in `agf-docs/content/docs/profiles/observability.mdx`). Observability events are the **log** that something happened; GDRs are the **record** of the decision and its reasoning. Both are emitted at gate resolution; they are not redundant.

## What a GDR is not

- **Not an ADR.** Architectural Decision Records capture engineering design choices made by humans during system design. GDRs capture runtime governance decisions made during system operation.
- **Not an evidence record.** Evidence records (e.g., AICM control evidence) describe a system's posture against a control catalog; GDRs describe individual runtime decisions. Evidence may *cite* GDRs as supporting artifacts.
- **Not an observability event.** Events log that something happened; GDRs record the decision with its full reasoning, inputs, and conditions. The two are paired at gate resolution.
- **Not the Risk Decision Graph (RDG).** The RDG (see `docs/decision-intelligence.md`) is AGF's rich internal reasoning substrate — claims, beliefs, evidence relationships, scenarios, decision options. GDRs are the externally shareable serialization of the RDG's `Final Decision` and `Approval` nodes plus their supporting context. The RDG holds the full graph; GDR is the export format for governance handoffs.

## Schema

A GDR has eight required sections.

1. **`metadata`** — `decision_id` (implementations SHOULD pre-allocate deterministically before `gate_triggered` and enforce store-level uniqueness), `timestamp` (decision creation), `gdr_schema_version` (`"1.0"` or `"1.1"`), `status` (v1.1: `pending | deferred_pending | escalated_pending | resolved | expired | superseded | aborted`; historical v1.0: five statuses omitting `deferred_pending` and `escalated_pending`), `expired_reason` (v1.1: `ttl_elapsed | context_changed` when `expired`), `supersedes` (optional GDR id reference if this record supersedes a prior one).
2. **`decision`** — `gate_resolution` (one of `APPROVE / REJECT / MODIFY / DEFER / ESCALATE`, or `null` when `status` is `pending` or `aborted`), optional `domain_outcome` (domain-specific enum value), `label` (free-text human-readable summary).
3. **`subject`** — what the decision is about. `type` (e.g., `tool_authorization`, `trust_promotion`, `policy_override`); typed sub-fields for the specific subject (tool reference, agent reference, action reference).
4. **`inputs`** — what evidence informed the decision. References to scanner findings, organizational policy, workflow context, prior GDRs cited, observability signals. **Inputs MUST use classifications, hashes, and access-controlled URIs for sensitive content; raw payloads MUST NOT be embedded.**
5. **`rationale`** — why the decision came out this way. `composite_risk_score` (where applicable), `triggering_policies` (with version pins), `evaluator` (`type: human | automated | hybrid` with sub-fields for each).
6. **`conditions`** — constraints attached to the decision. Time bounds, scope restrictions, monitoring requirements, reassessment triggers. Free-text or structured.
7. **`authorization`** — who authorized and the validity/timeout envelope. `granted_by`, `valid_from`, `valid_until`, `reassessment_required`, `reassessment_date`, `timeout_at`, `default_action` (on `pending`), plus v1.1 non-terminal tracking fields: `owner` (accountable principal on `deferred_pending`), `routing_target` (accountable principal or role on `escalated_pending`), `due_at`, `fallback_default_action`, and `successor_required`.
8. **`audit`** — provenance metadata. Policy version, context version, hashes of source artifacts (scan results, policy file, context file), authorization signatures, `resolved_at` (timestamp of status transition to `resolved` or `aborted`; forbidden on `pending`, `deferred_pending`, and `escalated_pending`).

A canonical YAML schema lives at `docs/schemas/gdr.yaml`. The schema enforces structural validation and version-dispatched status enums (`"1.0"` vs. `"1.1"`). Lifecycle invariants — which fields are required for which `status` values, valid timeout/fallback transitions, and version-scoped rules — are specified normatively below. Implementations MUST emit valid YAML or JSON conforming to both the schema and the lifecycle invariants for the declared `gdr_schema_version`.

### Sensitive Content Handling

Consistent with Primitive #17 (Data Governance & Confidentiality), governance records MUST minimize sensitive content:

- **Inputs containing PII/PHI/financial/regulated data**: store data classifications and content hashes in the GDR; store the raw evidence in a separate access-controlled location with an opaque URI reference in the GDR.
- **Scanner findings with embedded payloads** (e.g., a finding that includes the leaked credential value): store the finding code, severity, and a hash of the payload; do NOT embed the raw payload.
- **Workflow context**: data classification labels (`pii`, `phi`, etc.) and compliance regime labels (`hipaa`, `co-sb21-169`, etc.) are NOT sensitive and SHOULD be embedded directly — they are the metadata that makes the decision evaluable.
- **Authorization audit trail** (signatures, signer identity, timestamp) is durable in the GDR.

This separation enables GDRs to serve as durable audit records while keeping regulated content under access controls aligned with the host organization's data minimization policy.

### Versioning and Compatibility

`docs/schemas/gdr.yaml` is **structurally backward-compatible** with historical `"1.0"` records, while dispatching lifecycle semantics by `metadata.gdr_schema_version`:

- **`"1.0"` (historical):** Five statuses (`pending`, `resolved`, `expired`, `superseded`, `aborted`). `DEFER` and `ESCALATE` were permitted on `resolved`, and `expired_reason` was optional. `"1.0"` records MUST NOT use `deferred_pending` or `escalated_pending`.
- **`"1.1"` (current, DECISIONS.md #14):** Seven statuses (`pending`, `deferred_pending`, `escalated_pending`, `resolved`, `expired`, `superseded`, `aborted`). `resolved` is restricted to operationally final outcomes (`APPROVE`, `REJECT`, `MODIFY`), and `expired` requires `metadata.expired_reason`. New implementations SHOULD emit `"1.1"`.

### Lifecycle (Schema v1.1)

Under v1.1, GDR `status` evolves through seven states so `resolved` means operationally closed:

- **`pending`** — created when an authorizer is required but has not yet responded. `timeout_at` and `default_action` MUST be set; `decision.gate_resolution` MUST be `null`. When `default_action: ESCALATE`, the escalation target fields (`routing_target`, `due_at`, `fallback_default_action`, `successor_required: true`) MUST be pre-populated on `pending` so timeout routing produces a valid `escalated_pending` record without human input.
- **`deferred_pending`** — non-terminal state entered when the authorizer returns `DEFER`. `decision.gate_resolution: DEFER`, `authorization.owner` (the accountable principal), `authorization.due_at`, `authorization.fallback_default_action`, and `authorization.successor_required: true` MUST be set. A successor GDR (with `metadata.supersedes` referencing this id) closes the chain once an operationally final outcome is reached.
- **`escalated_pending`** — non-terminal state entered when a gate is routed to another reviewer (via `ESCALATE` Gate Resolution or `default_action: ESCALATE` on timeout). `decision.gate_resolution: ESCALATE`, `authorization.routing_target` (the accountable escalation principal or role), `authorization.due_at`, `authorization.fallback_default_action` (`REJECT` or `HALT` — `ESCALATE` MUST NOT be used to prevent infinite loops), and `authorization.successor_required: true` MUST be set.
- **`resolved`** — an authorizer (or policy engine on timeout/fallback `REJECT`) has made an operationally final decision (`APPROVE`, `REJECT`, or `MODIFY`). `audit.resolved_at` and `decision.gate_resolution` MUST be set.
- **`expired`** — a previously `resolved` decision is no longer operative because either its `valid_until` window elapsed (`metadata.expired_reason: ttl_elapsed`) or underlying workflow context changed materially — via explicit `REVISE(context)` or Security Intelligence material-change detection (`metadata.expired_reason: context_changed`). Reassessment (a new GDR) is required to resume.
- **`superseded`** — a newer GDR (`metadata.supersedes` referencing this id) has replaced this decision. The original GDR is preserved intact for audit.
- **`aborted`** — a gate terminated via `HALT` without an operationally final Gate Resolution — either a `pending` GDR whose `default_action: HALT` fired at `timeout_at`, or a successor GDR emitted when a `deferred_pending` / `escalated_pending` GDR's `fallback_default_action: HALT` fired at `due_at`. `decision.gate_resolution` MUST be `null`, `audit.resolved_at` is set to the abort instant, and a ring-layer `HALT` observability event references this GDR's `decision_id`.

### Lifecycle Invariants (Schema v1.1)

Normative constraints for `gdr_schema_version: "1.1"` (enforced by implementations alongside the JSON Schema):

| `status` | Required fields | Forbidden fields |
|---|---|---|
| `pending` | `metadata`, `decision.gate_resolution: null`, `subject`, `inputs`, `rationale.evaluator`, `authorization.timeout_at`, `authorization.default_action` (plus `routing_target`, `due_at`, `fallback_default_action`, `successor_required: true` whenever `default_action: ESCALATE`) | `audit.resolved_at` |
| `deferred_pending` | `metadata`, `decision.gate_resolution: DEFER`, `authorization.owner`, `authorization.due_at`, `authorization.fallback_default_action`, `authorization.successor_required: true` | `audit.resolved_at` |
| `escalated_pending` | `metadata`, `decision.gate_resolution: ESCALATE`, `authorization.routing_target`, `authorization.due_at`, `authorization.fallback_default_action` (`REJECT \| HALT`), `authorization.successor_required: true` | `audit.resolved_at` |
| `resolved` | `metadata`, `decision.gate_resolution` (`APPROVE \| REJECT \| MODIFY`), `subject`, `inputs`, `rationale`, `authorization.granted_by` (`"system:policy-engine"` for timeout/fallback `REJECT`), `audit.resolved_at` | — |
| `expired` | `metadata`, `metadata.expired_reason` (`ttl_elapsed \| context_changed`), `decision.gate_resolution` (preserved from prior `resolved` state), `authorization.valid_until` (when `ttl_elapsed`) | — |
| `superseded` | `metadata.supersedes` (on the SUCCESSOR GDR; this GDR's `metadata.status` becomes `superseded`), `audit.resolved_at` (preserved when previously resolved) | — |
| `aborted` | `metadata.status: aborted`, `decision.gate_resolution: null`, `audit.resolved_at` (set to timeout/deadline instant), plus either `authorization.default_action: HALT` & `timeout_at` (direct from `pending`) or `metadata.supersedes` (fallback from `deferred_pending` / `escalated_pending`) | — |

### Default Action on Timeout (`pending` at `timeout_at`)

When a `pending` GDR's `timeout_at` elapses without an authorizer response, the GDR transitions per `authorization.default_action`:

| `default_action` | Transition | `decision.gate_resolution` | Side effect |
|---|---|---|---|
| `ESCALATE` | `pending` → `escalated_pending` | Set to `ESCALATE` | Escalation routing per Primitive #8 using pre-populated `routing_target`, `due_at`, `fallback_default_action`, and `successor_required: true`; `audit.resolved_at` remains omitted until a successor GDR closes the chain |
| `REJECT` | `pending` → `resolved` | Set to `REJECT` | Standard fail-closed path; sets `authorization.granted_by: "system:policy-engine"` and `audit.resolved_at` to timeout instant; requested action does not proceed |
| `HALT` | `pending` → `aborted` | Stays `null` | Sets `audit.resolved_at` to timeout instant and emits ring-layer `HALT` observability event referencing this GDR's `decision_id`; requested action does not proceed |

### Fallback Action on `due_at` Expiry (`deferred_pending` / `escalated_pending`)

When a `deferred_pending` or `escalated_pending` GDR's `due_at` elapses without human resolution, the runtime MUST preserve the predecessor's original history by transitioning the predecessor to `status: superseded` and emitting a **new successor GDR** with `metadata.supersedes` pointing to the predecessor's `decision_id`:

| Source status | `fallback_default_action` | Successor GDR status & fields | Side effect |
|---|---|---|---|
| `deferred_pending` or `escalated_pending` | `REJECT` | `status: resolved`, `gate_resolution: REJECT`, `authorization.granted_by: "system:policy-engine"`, `audit.resolved_at` set to `due_at` instant | Fail-closed closure; requested action does not proceed |
| `deferred_pending` or `escalated_pending` | `HALT` | `status: aborted`, `gate_resolution: null`, `audit.resolved_at` set to `due_at` instant | Emits ring-layer `HALT` observability event referencing the successor's `decision_id`; requested action does not proceed |
| `deferred_pending` only *(disallowed on `escalated_pending`)* | `ESCALATE` | `status: escalated_pending`, `gate_resolution: ESCALATE`, populated `routing_target`, new `due_at`, `fallback_default_action` (`REJECT \| HALT`), `successor_required: true`, `audit.resolved_at` omitted | Routes deferred item to higher authority with a bounded terminal fallback |

### Runtime Atomicity & Fail-Closed Posture (DECISIONS.md #14)

- **Pre-allocated `decision_id`:** Implementations SHOULD deterministically derive `decision_id` before `gate_triggered` fires (conforming to `GDR-YYYY-MMDD-NNN+`, e.g., UTC date plus deterministic sequence or numeric hash of `(case_id, gate_definition_id, attempt_number)`) and enforce store-level uniqueness to reject conflicting writes under concurrency. Derivation provides correlation; store-level uniqueness prevents divergent records.
- **Fail-closed on GDR store unavailability:** When the GDR store cannot durably persist a decision for a gate marked high-risk or irreversible, the runtime MUST fail closed (`HALT`). Lower-risk gates MAY buffer per explicit policy.

### Examples

**Example 1: Tool Gate authorization (Domain Outcome → Gate Resolution APPROVE with conditions)**

```yaml
metadata:
  decision_id: "GDR-2026-0402-001"
  timestamp: "2026-04-02T14:30:00Z"
  gdr_schema_version: "1.1"
  status: resolved

decision:
  gate_resolution: APPROVE
  domain_outcome: conditional_authorization
  label: "Conditionally authorize document-parser-mcp for insurance-claims-processing"

subject:
  type: tool_authorization
  tool:
    name: document-parser-mcp
    server_type: stdio
    source: third-party
    vendor: acme-corp

inputs:
  scanner_findings:
    scanner: snyk-agent-scan
    scan_version: "0.4.13"
    scan_hash: "sha256:abc123..."
    finding_summary:
      - code: W007
        severity: warning
        payload_hash: "sha256:def456..."
        description: "Credential handling — long-lived API key in config"
  workflow_context:
    name: insurance-claims-processing
    environment: production
    data_classifications: [pii, phi, financial]
    compliance_regimes: [co-sb21-169, hipaa]
    context_uri: "secure-store://ctx/claims-workflow-v3.1"
  policy_references:
    - "flag-credential-weakness-regulated@v1.2"

rationale:
  composite_risk_score: high
  triggering_policies:
    - name: flag-credential-weakness-regulated
      matched: true
      reason: "W007 in HIPAA/CO SB21-169 regulated workflow"
  evaluator:
    type: hybrid
    automated_recommendation: conditional_authorization
    human_authorizer:
      identity: security-review-team
      review_id: SR-2026-0402-018

conditions:
  - "Rotate API key to short-lived OAuth token within 30 days"
  - "Enable enhanced monitoring on all tool invocations"
  - "Restrict tool to read-only operations — no data write-back"

authorization:
  granted_by: security-review-team
  valid_from: "2026-04-02"
  valid_until: "2026-05-02"
  reassessment_required: true
  reassessment_date: "2026-05-02"

audit:
  policy_version: agf-policy-default-enterprise-v1.2
  context_version: claims-workflow-v3.1
  resolved_at: "2026-04-02T14:30:00Z"
  signatures:
    - signer: security-review-team
      sig_hash: "sha256:789abc..."
```

**Example 2: Trust Ladder promotion (Domain Outcome → Gate Resolution APPROVE; organization-specific automated tier relaxation)**

*(Note: This example illustrates an organization-defined trust-band adjustment where automated relaxation of adaptive gates is permitted by policy. Promotions between CSA ATF deployment tiers require human sign-off and multi-stakeholder governance gates.)*

```yaml
metadata:
  decision_id: "GDR-2026-0415-014"
  timestamp: "2026-04-15T09:12:00Z"
  gdr_schema_version: "1.1"
  status: resolved

decision:
  gate_resolution: APPROVE
  domain_outcome: trust_promotion
  label: "Relax adaptive gate band for claims-triage-bot from org-tier-2-supervised to org-tier-3-relaxed-adaptive"

subject:
  type: trust_promotion
  agent:
    name: claims-triage-bot
    current_tier: org-tier-2-supervised
    target_tier: org-tier-3-relaxed-adaptive

inputs:
  observability_signals:
    window: last-90-days
    signal_uri: "secure-store://obs/claims-triage-bot/2026-Q1"
    summary:
      deployments: 14237
      gate_overrides: 0
      revision_rate: 0.012
  policy_references:
    - "org-tier-2-to-3-adaptive-relaxation@v2.0"

rationale:
  triggering_policies:
    - name: org-tier-2-to-3-adaptive-relaxation
      matched: true
      reason: "90-day clean record, override rate 0%, revision rate <2% (mandatory gates remain active)"
  evaluator:
    type: automated
    rule_engine_version: trust-ladders-v1.4

conditions:
  - "Re-evaluate at 180 days"
  - "Demote on any P0 incident in next 30 days"

authorization:
  granted_by: trust-ladders-rule-engine
  valid_from: "2026-04-15"
  valid_until: "2026-10-15"
  reassessment_required: true
  reassessment_date: "2026-10-15"

audit:
  policy_version: trust-ladders-policy-v1.4
  resolved_at: "2026-04-15T09:12:00Z"
  rule_engine_signature: "sha256:111aaa..."
```

**Example 3: Pending gate awaiting human authorizer (status: pending, schema v1.1)**

```yaml
metadata:
  decision_id: "GDR-2026-0420-007"
  timestamp: "2026-04-20T11:00:00Z"
  gdr_schema_version: "1.1"
  status: pending

decision:
  gate_resolution: null   # MUST be null while pending
  domain_outcome: null
  label: "Awaiting CISO approval for emergency policy override request"

subject:
  type: policy_override
  policy_reference: "block-cross-border-data-transfer@v3.1"
  override_request:
    requestor: incident-response-team
    justification_uri: "secure-store://incidents/IR-2026-0420-003"

inputs:
  context_uri: "secure-store://incidents/IR-2026-0420-003/context"

rationale:
  evaluator:
    type: human
    pending_authorizer: ciso

conditions: []

authorization:
  granted_by: null
  valid_from: null
  valid_until: null
  timeout_at: "2026-04-20T15:00:00Z"
  default_action: ESCALATE
  routing_target: "role:deputy-ciso"
  due_at: "2026-04-20T19:00:00Z"
  fallback_default_action: HALT
  successor_required: true

audit:
  policy_version: agf-policy-default-enterprise-v1.2
  # resolved_at MUST be omitted while status is pending (see Lifecycle Invariants above)
```

## Relationship to existing AGF artifacts

GDR formalizes the format for evidence artifacts AGF has already referenced in other docs. It does NOT introduce competing artifact types.

| Existing artifact / promise | Source | GDR's relationship |
|---|---|---|
| Gate resolution records, evidence packages, human decision records, override logs (Primitive #8) | `agf-docs/content/docs/profiles/grc.mdx` *Governance Evidence* table | GDR IS the format for the resolution / human-decision / override records. **Gate trigger records** (the event that a gate was fired) are observability events per Primitive #10 (`gate_triggered`), NOT GDRs. The `gate_triggered` event creates the corresponding `pending` GDR; on resolution, the `gate_resolved` event references the GDR by `decision_id`. |
| Trust level history, promotion/demotion records, calibration justifications (Primitive #11) | `agf-docs/content/docs/profiles/grc.mdx` *Governance Evidence* table | GDR IS the format for promotion/demotion records. |
| `gate_triggered`, `gate_resolved` observability events (Primitive #10) | `agf-docs/content/docs/profiles/observability.mdx` Governance events | Observability events log THAT a decision occurred (and its enum value). GDRs RECORD the decision with full reasoning. Both emitted at gate resolution; not redundant. The event references the GDR by `decision_id`. |
| `Final Decision` and `Approval` nodes in the Risk Decision Graph (RDG) | `docs/decision-intelligence.md` Risk Decision Graph | The RDG is AGF's rich internal reasoning substrate (claims, beliefs, evidence relationships, scenarios). The GDR is the externally shareable serialization of the Final Decision + Approval nodes plus their supporting context. RDG holds the full graph; GDR is the export format for governance handoffs. |
| Verification decision records (pass/revise/fail per output) for Primitive #1 | `agf-docs/content/docs/profiles/grc.mdx` *Governance Evidence* table | NOT a GDR. Verification records are produced inside Ring 1 by the Verifier as part of normal output verification — they are observability event records, not gate-boundary decisions. Distinct artifact class. |

GDR integration into the GRC Profile evidence table and Observability Profile event payloads is live. The RDG-to-GDR export format specification remains a backlog item.

## Standards alignment

GDRs provide evidence in support of regulatory record-keeping and decision-documentation requirements. They do not by themselves satisfy these requirements; the host organization's overall governance program does. Specific regulatory mappings (informed synthesis; verify against official texts before contractual use):

- **EU AI Act Art. 14 (Human Oversight)** — GDRs capture the authorizer identity, evidence presented, and decision rationale for gates that satisfy Art. 14 oversight requirements. This is GDR's primary EU AI Act mapping.
- **EU AI Act Art. 12 (Record-keeping)** — Art. 12 mandates **automatic event recording throughout the high-risk system's lifecycle** (continuous telemetry, not governance decision records). The primary AGF mapping for Art. 12 is therefore **Agentic Observability** events (Primitive #10), not GDRs. GDRs *complement* the Art. 12 event log by serializing the governance-decision context at gate boundaries. See `agf-docs/content/docs/profiles/observability.mdx`.
- **NIST AI RMF MANAGE 4.1** — GDRs document override decisions, appeal outcomes, incident-response gates, and change-management approvals that fall under MANAGE 4.1's scope.
- **ISO/IEC 42001** — GDRs support the **documented information** requirements (Clause 7.5) and the **operational planning and control** requirements (Clause 8.1) where governance decisions are operational outputs that need to be evidenced. GDRs do **not** map to Clause 9.3 (Management Review). Clause references are based on Annex SL; the underlying ISO/IEC 42001 text (including Annex A controls) is paywalled and should be verified directly before contractual use.
- **CSA AICM** — where AICM controls require documented governance decisions, GDRs provide a consistent record format. A control-level AICM crosswalk is not yet written; see `agf-docs/content/docs/reference/source-guide.mdx` for current AICM v1.1 coverage notes.

The GDR schema does not encode any single regulatory framework's vocabulary; it carries the decision content, and crosswalks between GDR fields and regulatory fields are produced per regime.

## Tooling

The shipped artifact is the GDR YAML schema (`docs/schemas/gdr.yaml`) plus the contract specifications above (lifecycle, timeout/fallback transitions, sensitive-content handling). Schema validators, emission helpers, and worked example libraries are tracked on the Roadmap (`agf-docs/content/docs/transparency/roadmap.mdx`).
