# AGF Primer

A one-pass orientation to the Agentic Governance Framework for first-time readers and for agents loading project context. Canonical sources are named throughout (`code spans` for paths) — read those when depth is needed.

**Last updated:** 2026-12-16 (v0.4.0 release: Decision #15 Graceful Relinquishment, Relinquishment Matrix, Worked Example #2, SCF & MITRE ATLAS 2026 updates) · **Live site:** https://agf.jessepike.dev

---

## In one sentence

AGF is a vendor- and consortium-neutral **practitioner's map across agentic governance sources, with narrow architectural proposals where institutional standards still leave seams — and an explicit policy to cede ground as those bodies mature** — written for security and risk leaders who are early in building an agent governance program.

## What AGF is (Two-Layer Structure)

1. **Layer 1 — Practitioner's Map (start here; canonical in `agf-docs/content/docs/**.mdx`):**
   - **[Start Here](../agf-docs/content/docs/overview/start-here.mdx)** — pick your stage and get three concrete actions, plus the 12-question source index.
   - **[Source Guide](../agf-docs/content/docs/reference/source-guide.mdx)** — the single dated table of major external sources (NIST, OWASP, MITRE ATLAS 2026 agentic releases, CSA AICM/MAESTRO/ATF/AARM, Secure Controls Framework `SCF` `AAT` domain & `STRM`, ISO/IEC 42001, EU AI Act, Five Eyes, Singapore IMDA, OTel GenAI, IETF AIMS & SCITT `RFC 9943`, OpenID SSF/CAEP 1.0, MCP) plus the **Decision #15 Relinquishment and Coverage Status Matrix**.
   - **[Runtime Control Crosswalk](../agf-docs/content/docs/reference/runtime-crosswalk.mdx)** — translation across AGF Gate Resolutions, OWASP ACS v0.1.0, CSA AARM v1.0, and coding-agent hooks, highlighting real operational cracks (fail-open vs. fail-closed, action receipts vs. GDRs, host-dependent hook limits).
   - **Day-1 Playbooks:** [First 30 Days](../agf-docs/content/docs/overview/first-30-days.mdx) (Minimum Viable Control, 1-page RACI, US sector / SR 26-2 orientation), [Bought Agents & Shadow Discovery](../agf-docs/content/docs/overview/bought-vs-built-and-shadow-agents.mdx), and [Incident Response & Kill Switches](../agf-docs/content/docs/profiles/security.mdx#incident-response-and-kill-switches).
   - **[Worked Example #1: Security Market Pulse](../agf-docs/content/docs/overview/worked-example-smp.mdx)** — one running public-data batch pipeline (Wrapper mode) scored candidly against all 19 primitives, including six gaps surfaced and seven observations back to AGF.
   - **[Worked Example #2: Enterprise Multi-Party Decision Gate](../agf-docs/content/docs/overview/worked-example-enterprise-gate.mdx)** — an enterprise Middleware/Interrupt runtime gate contrasting a mandatory `R3` first-time new-destination payment hold (`OUT-001` + 5-Line Human Challenge Card) with an urgent clinical pre-signed contingency override, paired with schema-validated **`GDR v1.1`** receipts (`docs/schemas/gdr.yaml`) and EU AI Act Art. 14/12, NIST AI RMF (`MANAGE 4.1`), and ISO/IEC 42001 (`A.6.2.6`, Clause `9.1`) mappings.

2. **Layer 2 — Architecture Proposals (optional depth where institutional sources leave seams):**
   - **Graceful Relinquishment (Decision #15):** AGF classifies all constructs and 19 primitives into three states (`agf-docs/content/docs/reference/source-guide.mdx`, `docs/relationship-to-frameworks.md`):
     - **Ceded to Institutional Standard:** threats (`#15` → OWASP ASI / MITRE ATLAS / MS Failure Modes), control catalogs & data governance (`#9` catalog rules, `#17` → CSA AICM / SCF / ISO 42001 / NIST 800-53), organizational autonomy tiers (`#11` org-tier → CSA ATF / AWS Scoping / SCF `AAT-44`/`AAT-45`), telemetry & wire schemas (`#5`, `#10` → OTel GenAI SemConv), runtime enforcement / sandboxing / recovery / assurance (`#7`, `#13`, `#16`, `#18`, `#19` → Microsoft AGT / AWS AgentCore / MCP / NIST 800-61r3 / STAR for AI / AIUC-1). Retires the earlier v0.2 aspiration of maintaining standalone machine schemas for all 19 primitives.
     - **Watch / Ready to Cede:** agent identity (`#14` → NIST NCCoE/CAISI + IETF AIMS), multi-agent threat modeling (CSA MAESTRO v2 draft), cryptographic provenance & invalidation (`#6`, `#12` → IETF SCITT `RFC 9943`/SCRAPI + OpenID SSF/CAEP 1.0 + W3C PROV-DM), single-action wire gates (`#8` per-action → OWASP ACS + CSA AARM).
     - **Active Gap-Fill Proposal (AGF's durable center of gravity):** Connective Practitioner's Map & Crosswalks; Rings producer–verifier separation & Ring 3 learning isolation (`#1`–`#4`); Dual-Form gate contract & cross-session/multi-party **`GDR v1.1`** (`#8` cross-session + `docs/schemas/gdr.yaml`); task-scoped asymmetric Trust Ladders & non-relaxable mandatory-gate invariant (`#11` runtime).
   - **Four verbs (D3 revised by D12):** Synthesizes, Organizes, Recommends, Operationalizes. AGF recommends and proposes; it prescribes nothing a reader must conform to.
   - **19 primitives** (`docs/agentic-primitives.md`) — 17 runtime patterns, 1 lifecycle primitive (#18 Evaluation & Assurance), 1 substrate primitive (#19 Agent Environment Governance).
   - **Rings Model** — Ring 0 Execution → Ring 1 Independent Verification → Ring 2 Governance → Ring 3 Learning (proposes improvements; cannot self-enact). Cross-cutting Fabric and Three-Level Security Model (#15).
   - **Three deployment modes** — Wrapper, Middleware/Interrupt (hooks & gateways), Graph-Embedded.
   - **Four-part gate vocabulary (D8):** Ring Control Signals (`PASS / REVISE / HALT / GATE / DELEGATE / ERROR`), Gate Resolutions (`APPROVE / REJECT / MODIFY / DEFER / ESCALATE`), Domain Outcomes, and Audit Artifact (**Governance Decision Record**).
   - **Governance Decision Record (GDR, D9 & D14)** — machine-readable YAML/JSON schema (`docs/schemas/gdr.yaml` v1.1, structurally backward-compatible with v1.0) emitted at every fired AGF gate boundary and cross-session governance decision, with seven lifecycle states (including non-terminal `deferred_pending` and `escalated_pending` with bounded `due_at` fallbacks), `expired_reason`, pre-allocated `decision_id` guidance, and fail-closed defaults on GDR store outage (with life-safety pre-authorized contingency documented as a bounded domain exception in Worked Example #2).
   - **Composition Patterns (D10)** — Minimum Viable Control → Validation Pipeline → Governed Decision Flow → Full Governed Agentic System (`Hardened` is a posture modifier, not a fifth pattern).
   - **Program Maturity Model (D6)** — L1 Non-existent → L2 Foundation → L3 Governed → L4 Adaptive → L5 Optimized (complementary to CSA ATF's per-deployment autonomy scale).
   - **Confidence gradient** — `Established` (corroborated primary sources) / `Informed` (AGF synthesis or single source) / `Open` (speculative / unresolved).
   - **Harness (D7)** — `Agent = Model + Harness` (declarative source artifacts + runtime enforcement adapters, inseparable).

**Landscape framing (D12 & D15):** AGF is a **guide across** five layers of external sources (threat baseline → threat modeling → control catalogs → operating models → runtime references, with risk quantification alongside) and is **not** a layer itself. Earlier `"Layer 0 architectural substrate"` wording from D4 is retired.

## What AGF is NOT

- **Not a runtime, tool, or SaaS product.** Documentation + architecture proposals under CC BY 4.0 (Apache-2.0/MIT for any reference tooling in adjacent repos).
- **Not a replacement** for NIST, OWASP, CSA, ISO, MITRE, SCF, EU AI Act, or cloud control planes — it maps them, cedes covered ground as they mature, and proposes answers only where seams remain.
- **Not a control catalog or certification.** Use CSA AICM v1.1, SCF, NIST SP 800-53, ISO/IEC 42001, CSA STAR for AI, and AIUC-1 for catalogs and third-party assurance.
- **Not vendor-aligned.** Cloud and open-source stacks (AWS AgentCore Policy, Microsoft AGT / Agent 365, Google Model Armor, OWASP ACS, CSA AARM) are mapped neutrally.

## Single-Source-of-Truth Ownership (Decision #13)

- **`agf-docs/content/docs/**.mdx`** is canonical for all living site content (Start Here, Source Guide, Runtime Control Crosswalk, First 30 Days, Bought/Shadow Agents, Worked Examples #1 & #2, overview proposals, role profiles, and transparency pages). Edit directly there; do not maintain `.md` twins in `docs/`.
- **`docs/`** is canonical for deep reference specifications (`agentic-primitives.md`, `governance-decision-record.md`, `agentic-governance-framework.md`, `decision-intelligence.md`, `agentic-observability.md`, `shared-vocabulary.md`, `relationship-to-frameworks.md`, `agf-reference-architecture.md`, `agf-primer.md`), machine schemas (`docs/schemas/gdr.yaml`), and governance/ops artifacts (`baseline/`, `operations/`, `reviews/`, `findings-ledger.md`).
- Earlier longer markdown profile/white-paper drafts live archived under `docs/archive/pre-split-canonical/`.

## Current State & Open Priorities (December 2026)

- **Shipped (`v0.4.0`, 2026-12-16):** Decision #15 (Graceful Relinquishment & 3-state Relinquishment Matrix covering all constructs and 19 primitives), SCF & MITRE ATLAS 2026 updates in Source Guide and Relationship to Frameworks, Worked Example #2 (`worked-example-enterprise-gate.mdx` with 3 schema-validated `GDR v1.1` receipts), deep-doc pre-D12/v0.2 drift scrub, and orphan diagram cleanup.
- **Shipped (`v0.3.0`, 2026-11-30):** Full 3-family baseline audit across live site, two-layer sidebar IA, Worked Example #1 (`worked-example-smp.mdx`), Runtime Control Crosswalk (`runtime-crosswalk.mdx`), Bought Agents & Shadow Discovery (`bought-vs-built-and-shadow-agents.mdx`), de-jargoned First 30 Days (RACI + US sector/SR 26-2 rules), Incident Response & Kill Switches on `security.mdx`, and Decision #14 (GDR v1.1 + May draft closeout).
- **Next:** Cold practitioner field trial with 3–5 working security/risk leaders against the four tests in `intent.md` (external adoption proof, F33).

## Sacred & Key Files

- `intent.md` — sacred north star (never auto-edit; surface proposed changes for Jesse).
- `DECISIONS.md` — append-only decision log (`#1`–`#15`).
- `CHANGELOG.md` — release history.
- `status.md` — current operational state (keep under ~80 lines).
- `BACKLOG.md` — prioritized work queue.
- `lessons.md` — recent lessons learned.

## For Agents Working in This Repo

1. On session start, read `status.md`, newest `docs/baseline/`, `BACKLOG.md`, and `lessons.md` (and this primer when needing full context).
2. Respect the public/private boundary: this repo is public; commercial, employer, client, and strategy material belongs in `.private/` only.
3. Follow D13 ownership: edit living site pages directly in `agf-docs/content/docs/**.mdx`; edit deep specs and schemas in `docs/`.
4. Read `docs/agentic-primitives.md` (~200 KB) by section, never whole.
5. Every factual external claim needs a dated source or confidence label (`established` / `informed` / `open`).
6. Commit identity rule (see `CLAUDE.md` / `AGENTS.md`): agents never commit under Jesse's name or email.
