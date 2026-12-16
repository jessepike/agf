# AGF's Relationship to Existing Frameworks

**Last updated:** 2026-12-16 (Decision #15 Graceful Relinquishment matrix; SCF & MITRE ATLAS 2026 updates; pre-D12/v0.2 drift scrubbed)
**Status:** Active
**Related decisions:** DECISIONS.md #3 (Positioning Pillars), #4 (Landscape Stack — Layer 0 superseded by #12), #5 (Gate-Boundary Dual-Form), #6 (Maturity Model), #7 (Harness Definition), #12 (Practitioner's Map), #13 (Split Ownership), #14 (GDR v1.1 & Draft Closeout), #15 (Graceful Relinquishment)

**Positioning note (updated 2026-12-16).** Decision #12 established AGF as a practitioner's map across external governance sources, with narrow proposals where seams remain — not a layer or substrate that other frameworks sit on. Decision #15 (Graceful Relinquishment) formalizes AGF's commitment to cede and retire bespoke specifics as institutional bodies mature, keeping AGF concentrated on its connective map and active gap-fill proposals.

---

## Status Note — What Ships Today vs. What AGF Intentionally Cedes

AGF ships its Practitioner's Map (`agf-docs/content/docs/`), deep reference specs (`docs/`), and one normative machine-readable schema: the **Governance Decision Record (`docs/schemas/gdr.yaml` v1.1, structurally backward-compatible with v1.0)** shipped in v0.3.0 (Decision #14). Under **Decision #15 (Graceful Relinquishment)**, AGF has retired the earlier v0.2 aspiration of publishing standalone machine schemas for all 19 primitives — institutional standards (OWASP ACS, CSA AARM, OpenTelemetry GenAI SemConv, CSA AICM v1.1, SCF, NIST OSCAL, IETF SCITT RFC 9943) increasingly own those wire and catalog surfaces. AGF focuses its normative machine contract on gate-boundary decision records (`gdr.yaml`) and points practitioners to authoritative bodies everywhere else.

---

## Why This Doc Exists

Any organization deploying agentic systems in 2026 is looking at a crowded field:

- **Threat catalogs** from OWASP, MITRE ATLAS, and dozens of vendor advisories
- **Threat-modeling frameworks** from CSA (MAESTRO) and Microsoft (Failure Mode Taxonomy)
- **Control catalogs** from CSA (AICM), Secure Controls Framework (SCF), ISO (42001, 27001), NIST (800-53, AI 600-1), BSI (AIC4), the EU AI Act, and more
- **Operating models** from CSA (Agentic Trust Framework), NIST CSF, ISO 27001 Annex A
- **Runtime implementations** from Microsoft (Agent Governance Toolkit), AWS (Agentic AI Security Scoping Matrix), Google, and emerging open-source projects
- **Risk quantification methodologies** from FAIR, FAIR-CAM, ISO 31000

Each one is authoritative within its scope. None is sufficient alone. Together, they overlap, conflict, and leave gaps — particularly where agentic behavior diverges from the assumptions the frameworks were built under.

AGF's job is not to replace any of them. AGF's job is to show how they fit together, where they reinforce each other, and where they fail to cover agent-specific concerns. This document is the map.

---

## The Core Question

> "We already have NIST. We're evaluating AICM. Our CSO wants ISO 42001. Our security team is reading about MAESTRO. Microsoft is shipping the Agent Governance Toolkit. Do we need another framework?"

No. You need the architecture that makes the frameworks you already use work together for agentic systems. That is AGF.

AGF is **derived from the composition of existing frameworks, guidance, and standards.** AGF does not invent a new control catalog or threat taxonomy. It synthesizes existing work, organizes it with one shared model, recommends pathways for implementation, and is designed to operationalize at machine speed. Where AGF introduces novel architectural framing (Rings Model, OTAA invariant, Producer-Verifier Separation), it marks those as such with explicit confidence levels — see `DECISIONS.md` #3 (AGF Positioning Pillars).

---

## The Governance Landscape Map (Five Layers + Risk Quantification Lens)

The landscape can be read as a five-layer map of what an organization needs to know and do, paired with an orthogonal sixth lens for risk quantification and prioritization economics. (Earlier April 2026 versions counted AGF itself as a seventh layer, "Layer 0", and called the diagram a "seven-layer stack." Decision #12 retired that framing: AGF is the guide across the layers, not a layer beneath them.)

```text
┌────────────────────────────────────────────────────────────────────┐
│ 6. Risk quantification lens     FAIR, FAIR-CAM, ISO 31000,         │
│    (orthogonal, cross-cutting)  NIST AI RMF "Measure"              │
├────────────────────────────────────────────────────────────────────┤
│ 5. Runtime reference            OWASP ACS, CSA AARM, Microsoft     │
│                                 AGT / CAF / Agent 365, AWS         │
│                                 AgentCore / Scoping Matrix         │
├────────────────────────────────────────────────────────────────────┤
│ 4. Operating model              CSA ATF (5 Qs, 4-tier maturity,    │
│                                 25 conformance requirements)       │
├────────────────────────────────────────────────────────────────────┤
│ 3. Control catalog              CSA AICM v1.1 (18 domains, 247     │
│                                 controls); SCF (AAT domain + STRM);│
│                                 ISO 42001/27001; NIST 800-53;      │
│                                 EU AI Act; BSI AIC4                │
├────────────────────────────────────────────────────────────────────┤
│ 2. Threat modeling              CSA MAESTRO (v1 7-layer / v2 draft)│
│                                 + Microsoft Failure Mode Taxonomy  │
│                                 (2×2, 28 named modes)              │
├────────────────────────────────────────────────────────────────────┤
│ 1. Threat baseline              OWASP Agentic Top 10 (ASI01–ASI10) │
│                                 + MITRE ATLAS (2026 Agentic AI)    │
├────────────────────────────────────────────────────────────────────┤
│ Guide across                    AGF — Practitioner's Map + active  │
│ (not a layer)                   gap-fill proposals (Rings, Dual-   │
│                                 Form GDR v1.1, Trust Ladders)      │
└────────────────────────────────────────────────────────────────────┘
```

The layers are ordered from most concrete and specific (top) to most abstract and foundational (bottom). Risk quantification sits outside the stack because it is methodology, not content.

Each layer answers a distinct question. Organizations typically engage with several of them simultaneously, which is how gaps and duplicate work emerge. AGF is a guide across the layers. It offers a shared vocabulary and model for reading them together.

---

## What Each Layer Is For

### AGF — the guide across the layers

**Answers:** *"How do the pieces fit together, architecturally, for an agentic system — and where do institutional sources still leave seams?"*

AGF provides:

- **Rings Model** — four governance control loops (Execution, Verification, Governance, Learning) that frame where each concern lives in a running agent system
- **19 Primitives** — named, reusable architectural components (identity, memory, planning, tools, observability, etc.) that every agentic system contains in some form
- **Three deployment modes** — wrapper, middleware/interrupt, graph-embedded — describing where in the runtime governance controls are enforced
- **Three-level security model** — Fabric, Governance, Intelligence, with a Security Response Bus across them
- **Seven named tensions** — points where primitives conflict (autonomy vs. oversight, latency vs. verification, self-improvement vs. reproducibility), with architectural invariants for resolving each
- **OTAA invariant** — every primitive MUST be Observable, Traceable, Auditable, and Agent-operable
- **Dual-form principle** — every primitive exists in both human-readable and machine-readable form

AGF does not replicate content from the other layers. It provides the structural map onto which the other layers project.

**What AGF is not:** a control catalog, a certification regime, a product, a threat list, or a runtime. It is a guide across those layers, with proposals where they leave gaps.

### Layer 1 — Threat Baseline (OWASP Agentic Top 10 + MITRE ATLAS)

**Answers:** *"What are the most important things that can go wrong, and what techniques do adversaries use?"*

- **OWASP Top 10 for Agentic Applications for 2026** (`ASI01` through `ASI10`, published 9 December 2025) is AGF's primary prioritized threat baseline — a community-vetted, freely available list of the ten most significant risk categories for agentic systems.
- **MITRE ATLAS** (`https://atlas.mitre.org/`, `mitre-atlas/atlas-data`) complements OWASP with a granular adversary technique and mitigation knowledge base. In 2026 (`YYYY.MM.N` content releases alongside Format v6.x, verified 2026-12-16), MITRE ATLAS added explicit `Agentic AI` platform tagging, autonomous agent techniques (`AML.T0116`–`AML.T0124`), and structural runtime mitigations (`AML.M0037` AI Agent Authority Expansion Controls and `AML.M0038` AI Agent Scope Drift Detection).

AGF cedes threat-catalog maintenance entirely to OWASP and MITRE ATLAS (Decision #15). Every AGF security discussion should be readable by someone whose only prior exposure is the OWASP Agentic Top 10.

### Layer 2 — Threat Modeling (MAESTRO + Microsoft Failure Mode Taxonomy)

**Answers:** *"What specifically can go wrong, by what mechanism, at what point in the system?"*

Where Layer 1 enumerates risk categories, Layer 2 provides structured frameworks for mapping threats to the components and flows of a specific agentic system.

- **CSA MAESTRO** (Multi-Agent Environments, Security, Threat, Risk, and Outcome) provides a seven-layer reference architecture for threat-analyzing agentic systems. Layers include Foundation Models, Data Operations, Agent Frameworks, Deployment and Infrastructure, Observability and Monitoring, Security and Compliance, and Agent Ecosystem. Note (2026-11-10): CSA has published a MAESTRO v2.0 draft for peer review with ten layers in three domains. AGF's mappings use the seven-layer v1 model until v2 is final.
- **Microsoft Failure Mode Taxonomy** (Ram Shankar Siva Kumar et al., Apr 2025) organizes 28 named failure modes into a 2×2 grid: Safety vs Security × Novel vs Existing. Ten modes are classified as "novel" to agentic systems.

These two frameworks are complementary, not competitive. MAESTRO is architectural. The Microsoft taxonomy is mode-by-mode. AGF cites both. Specific per-failure-mode-to-primitive mappings live in `agf-docs/content/docs/profiles/security.mdx`.

### Layer 3 — Control Catalog (AICM, SCF, ISO 42001, NIST, EU AI Act, BSI AIC4)

**Answers:** *"What specific controls must we implement to satisfy regulators, auditors, and customers?"*

Control catalogs are enumerative. They tell you what to do, not why or how it fits together.

- **CSA AI Controls Matrix (AICM) v1.1** (22 June 2026) — 18 domains, 247 controls. Maps to ISO 42001, ISO 27001, NIST AI 600-1, BSI AIC4, EU AI Act. Five controls were explicitly agent-native as of v1.0.3, and v1.1 added no new agent-specific controls: AIS-11 (Agents Security Boundaries), AIS-13 (AI Sandboxing), AIS-15 (Prompt Differentiation), IAM-19 (Agent Access Restriction), TVM-11 (Guardrails). The rest are AI-general or cloud-inherited. Control IDs above are from v1.0.3 and should be rechecked against v1.1. Expected to grow in future revisions.
- **Secure Controls Framework (SCF)** (`https://securecontrolsframework.com/`, verified 2026-12-16) — a free, community-maintained control metaframework published quarterly in Excel and NIST OSCAL JSON formats. Its expanded **Artificial Intelligence & Autonomous Technologies (`AAT`)** domain adds explicit 2026 autonomy controls (including `AAT-44` Autonomy Levels and `AAT-45` Autonomy Human Oversight Level), paired with tailored **SCF CORE** baselines (`AI Model Deployment`, `AI-Enabled Operations`) and **Set Theory Relationship Mapping (`STRM`)** crosswalking to the EU AI Act, NIST AI RMF, NIST AI 600-1, ISO/IEC 42001, ISO/IEC 27001, and SOC 2.
- **ISO/IEC 42001:2023** — the AI Management System standard. Organizations seeking certification against 42001 need the AICM or SCF mapping (AICM maps to all 10 ISO 42001 domains, 39 controls).
- **ISO/IEC 27001:2022** — information security foundation; still relevant but doesn't cover AI-specific concerns.
- **NIST 800-53 + NIST AI RMF + NIST AI 600-1 (Generative AI Profile)** — the U.S. federal control and risk-management stack.
- **EU AI Act** — high-risk system requirements (Articles 9, 10, 12, 15, 16, 20, 26, 73 are the most commonly relevant).
- **BSI AIC4** — Germany's AI cloud service compliance criteria catalogue.

AGF primitives crosswalk to some of these catalogs today. `agf-docs/content/docs/profiles/grc.mdx` holds a crosswalk to NIST 800-53, ISO 27001 and the EU AI Act, and alignment sections for NIST AI RMF and CSA MAESTRO. Crosswalks to CSA AICM and ISO/IEC 42001 are not yet written. AGF does not replicate the catalogs; AGF provides the architectural map of how controls cluster.

**An important honest observation:** AICM's explicit agentic coverage is thin — about 5 of 247 controls (the five listed above) are agent-native as of v1.1. This reflects the youth of the agentic field, not a flaw in AICM. AGF's gap analysis ("Agentic Compliance Blind Spots," forthcoming) surfaces the agent-specific failure modes that current control catalogs do not yet cover.

### Layer 4 — Operating Model (CSA Agentic Trust Framework)

**Answers:** *"How do we organize our team, policies, and decisions to actually run governed agents over time?"*

Where Layer 3 enumerates controls, Layer 4 provides the operating model — roles, decision cadence, maturity progression, conformance evidence.

**CSA Agentic Trust Framework (ATF)** — the leading public operating-model artifact as of April 2026. Its public repository showed v0.9.1, a public review draft, when checked on 2026-11-10. Built around:

- **Five governance questions:** Who are you? What are you doing? What are you eating/serving? Where can you go? What if you go rogue?
- **Four-tier maturity model:** Intern → Junior → Senior → Principal, mapped 1:1 to AWS Agentic AI Security Scoping Matrix Scopes 1–4
- **Five promotion gates:** Performance, Security Validation, Business Value, Incident Record, Governance Sign-off
- **Twenty-five conformance requirements** with MUST/SHOULD/MAY precision per maturity level
- **Two-tier conformance program:** ATF-Compatible (self-attestation) and ATF-Certified (third-party audit)

ATF's specification is open (CC BY 4.0). Its repository names one author, Josh Woodruff of MassiveScale.AI, and says it was published through the Cloud Security Alliance. The repository lists Microsoft's Agent Governance Toolkit as "independent convergence" and does not name Microsoft as a co-developer (checked 2026-11-10). The README of Microsoft's Agent Governance Toolkit (Layer 5) lists a self-assessed mapping to all five ATF elements (checked 2026-11-10). That is not a formal conformance claim.

A crosswalk from AGF primitives to ATF's five elements and 25 requirements is not yet written.

**Relationship to AGF Primitive #11 (Trust Ladders).**
AGF's Trust Ladders primitive and ATF's four-tier maturity model are parallel expressions of the earned-autonomy pattern, operating at different scopes and cadences. AGF Primitive #11 governs per-agent, per-task runtime trust adjustment — promotion and demotion signals, asymmetric degradation, the mandatory-vs-adaptive control distinction. ATF's tiers specify organizational deployment-maturity stages with explicit promotion gates (Performance, Security Validation, Business Value, Incident Record, Governance Sign-off). Both draw on the same principle that autonomy should be earned, not assumed. Organizations adopting AGF typically implement both — the primitive at runtime, the tiers at program governance. See `agf-docs/content/docs/overview/trust-ladders.mdx` for the primitive specification.

**Relationship to AGF's maturity model (DECISIONS.md #6).**
AGF maintains its own five-level maturity model (L1 Non-existent → L2 Foundation → L3 Governed → L4 Adaptive → L5 Optimized) in `docs/agentic-governance-framework.md`. The AGF levels describe organizational progression across the full framework (Rings, primitives, observability, decision intelligence). ATF's four tiers describe per-deployment autonomy posture. These are complementary — AGF's L1–L5 is a program scale; ATF's Intern→Principal is a per-agent-cohort scale. A crosswalk will live in `agf-docs/content/docs/profiles/grc.mdx`.

### Layer 5 — Runtime Reference (Microsoft AGT + CAF + Agent 365)

**Answers:** *"What does a production implementation of this look like in code and infrastructure?"*

Runtime references are working implementations. Today's most mature public reference is Microsoft's:

- **Agent Governance Toolkit (AGT)** — MIT-licensed open-source runtime reference implementing primitive-level control across identity, policy, isolation, observability, supply chain, and evaluation. Includes a policy kernel (Agent OS), identity platform (AgentMesh — DIDs, Ed25519, post-quantum crypto), privilege-ring execution runtime, compliance CI integration, and framework adapters for 20+ agent frameworks. The AGT README lists a self-assessed mapping to all five ATF elements (see Layer 4; checked 2026-11-10). That is not a formal conformance claim. For benchmarks, package architecture and the adapter list, see the toolkit's own repository. AGF's profiles do not document them.
- **Azure Cloud Adoption Framework (CAF) for AI Agents** — a four-layer reference architecture (Data governance & compliance, Agent security, Agent observability, Agent development) with prescriptive controls per layer.
- **Microsoft Agent 365** — the enterprise control-plane SKU. Generally available since May 1, 2026 ([Microsoft, April 21, 2026](https://blogs.microsoft.com/blog/2026/04/21/accelerating-frontier-transformation-with-microsoft-partners/)). Organizes governance around five capabilities: Registry, Access Control, Visualization, Interoperability, Security.

AGF cites Microsoft AGT as the current leading open-source runtime reference for primitive-level control. Other runtimes (AWS, Google, Salesforce and open-source stacks) are treated neutrally and are not endorsed; `docs/agf-primer.md` lists the current examples. AGF is deliberately neutral about which runtime to use, and profile docs will expand coverage over time.

**A note on "Rings" terminology.** AGT uses "Ring 0–3" to describe CPU-style privilege tiers (Root/Trusted/Standard/Sandbox) that enforce execution isolation. AGF uses "R0–R3" to describe governance control loops (Execution/Verification/Governance/Learning). Same numbering, orthogonal concepts. AGT's privilege rings live inside AGF's R0 Execution ring.

### Layer 6 — Risk Quantification (FAIR, FAIR-CAM, ISO 31000, NIST AI RMF Measure)

**Answers:** *"Given our threats, controls, and posture, what's the quantified risk, and how should we prioritize investment?"*

This layer is orthogonal to the others. It does not tell you what to do; it tells you which things are worth doing, and how much to spend on them.

- **FAIR** (Factor Analysis of Information Risk, Jack Jones 2005) — calibrated probabilistic risk model: Loss Event Frequency × Loss Magnitude = Annualized Loss Expectancy, in dollar-denominated terms.
- **FAIR-CAM** (FAIR Controls Analytics Model, 2022) — extends FAIR to quantify control effectiveness, i.e., the rate at which a specific control reduces LEF or LM.
- **ISO 31000:2018** — generic enterprise risk management process.
- **NIST AI RMF's "Measure" function** — AI-specific risk measurement guidance, including evaluation methodology for model and system behavior.

FAIR is methodology, not primitive. AGF does not absorb FAIR into its architecture. Instead, AGF's **Decision Intelligence** capability layer (see `docs/decision-intelligence.md`) is the natural home for FAIR-style quantified reasoning — belief updating, probabilistic evidence integration, and explicit uncertainty modeling.

FAIR-CAM is particularly valuable to AGF because it measures whether specific controls actually reduce risk, not just whether they exist. AGF's recommended implementation pathways need empirical validation that the recommended controls work; FAIR-CAM supplies the methodology.

Organizations should not choose between AGF and FAIR. They are complementary tools answering different questions.

---

## Graceful Relinquishment & Coverage Status Matrix (Decision #15)

AGF was never meant to replace institutional standards — it exists to stitch them together into a clear practitioner's map and propose answers only where real seams remain. Under **Decision #15 (Graceful Relinquishment)**, whenever institutional bodies mature to cover a slice where AGF previously supplied bespoke specificity, AGF explicitly cedes and retires that specificity rather than defending vocabulary sprawl.

The matrix below classifies every AGF construct and all 19 primitives into three operational states (the living site summary sits in `agf-docs/content/docs/reference/source-guide.mdx`):

- **Ceded to Institutional Standard** — 2–4 authoritative bodies cover this slice; AGF stops expanding bespoke spec surface here and points practitioners directly to those bodies.
- **Watch / Ready to Cede** — institutional workstreams are actively converging; AGF tracks explicit ceding triggers.
- **Active Gap-Fill Proposal** — AGF's narrow, durable center of gravity (`Informed` or `Open` proposals kept open to future ceding).

*Published 2026 specification statuses below are `Established` (verified 2026-11-10 and 2026-12-16); coverage-depth judgments and watch triggers are `Informed`.*

| Status | Governance Slice / AGF Construct | Primitives | Authoritative Bodies / Workstreams | AGF's Remaining Role & Ceding Trigger |
|---|---|---|---|---|
| **Ceded to Institutional Standard** | Threat taxonomy & adversarial failure modes | `#15` | OWASP Agentic Top 10 (`ASI01`–`ASI10`), MITRE ATLAS (2026 `Agentic AI` + `AML.M0037`/`AML.M0038`), Microsoft Failure Mode Taxonomy | Map threats onto Rings; no competing threat catalog. |
| **Ceded to Institutional Standard** | Control catalogs, compliance & data governance | `#9` (catalog rules), `#17` | CSA AICM v1.1, Secure Controls Framework (`SCF` `AAT` & `STRM`), ISO/IEC 42001/27001, NIST SP 800-53 | Crosswalk evidence needs; retain only GDR sensitive-content minimization rule. |
| **Ceded to Institutional Standard** | Organizational autonomy tiers & operating model | `#11` (org-tier scale) | CSA ATF, AWS Agentic AI Security Scoping Matrix, SCF `AAT-44`/`AAT-45`, NIST AI RMF | Point to ATF/AWS/SCF for deployment tiers; keep AGF L1–L5 strictly as lightweight program orientation. |
| **Ceded to Institutional Standard** | Telemetry spans, event naming & wire schemas | `#5`, `#10` | OpenTelemetry GenAI Semantic Conventions, JSON Schema Draft 2020-12 | Recommend `decision_id` correlation on gate events until OTel defines native governance fields. |
| **Ceded to Institutional Standard** | Runtime enforcement, sandboxing, fault recovery & pre-release assurance | `#7`, `#13`, `#16`, `#18`, `#19` | Microsoft AGT / Agent 365, AWS AgentCore / Scoping Matrix, MCP 2026-07-28, NIST SP 800-61 Rev. 3, CSA STAR for AI / AIUC-1 | Retain `Agent = Model + Harness` mental model and Ring placement only. |
| **Watch / Ready to Cede** | Agent identity, delegation & attribution | `#14` | NIST NCCoE Agent Identity Project, NIST CAISI/CAISSI, IETF AIMS (`draft-ietf-wimse-aims`), SPIFFE/SPIRE | *Trigger:* Finalized NIST NCCoE guidance or IETF AIMS RFC covering delegated agent principals. |
| **Watch / Ready to Cede** | Multi-agent threat modeling | *(cross-cutting)* | CSA MAESTRO v2.0 (peer-review draft), MITRE ATLAS agentic attack flows | *Trigger:* Final publication of CSA MAESTRO v2.0. |
| **Watch / Ready to Cede** | Cryptographic provenance, state lineage & revocation/invalidation | `#6`, `#12` | IETF SCITT (`RFC 9943`, June 2026; SCRAPI in RFC Editor Queue), OpenID SSF & CAEP 1.0 (Final Aug 2025), W3C PROV-DM | *Trigger:* Agentic receipt/revocation profiles on SCITT/SSF; keep stateless runtime posture note under `#12`. |
| **Watch / Ready to Cede** | Single-action runtime policy gate vocabularies | `#8` (per-action wire gate) | OWASP Agent Control Standard (`ACS` v0.1.0), CSA `AARM` v1.0, coding-agent hook interfaces | *Trigger:* Converged multi-vendor action-gate spec across ACS/AARM; maintain `runtime-crosswalk.mdx` in the meantime. |
| **Active Gap-Fill Proposal** | Connective Practitioner's Map & Crosswalks | *(all)* | Spans all bodies above without duplicating them | AGF's primary durable artifact (`Start Here`, `Source Guide`, crosswalks, worked examples). |
| **Active Gap-Fill Proposal** | Rings producer–verifier separation & Ring 3 learning isolation | `#1`, `#2`, `#3`, `#4` | Complements NIST AI RMF, CSA MAESTRO, runtime gateways | Deterministic verification first (`#1`), gate-and-hold batch option (`#2`), dedicated challenger (`#4`), non-self-enacting learning (`#3`). |
| **Active Gap-Fill Proposal** | Dual-Form gate contract & cross-session / multi-party `GDR v1.1` | `#8` (cross-session / audit), `gdr.yaml` | Complements OWASP ACS, CSA AARM, EU AI Act Art. 14/12, NIST `MANAGE 4.1`, ISO/IEC 42001 | Maintain `docs/schemas/gdr.yaml` v1.1 (non-terminal `deferred_pending` / `escalated_pending`, bounded fallbacks, human-legible + machine-verifiable receipts). |
| **Active Gap-Fill Proposal** | Task-scoped asymmetric Trust Ladders & mandatory-gate invariant | `#11` (runtime) | Complements CSA ATF deployment tiers | Retain runtime task-scoped demotion and non-relaxable mandatory-gate rule (`#11` ↔ `#8`) until an institutional standard covers them. |

---

## How AGF Plays Across the Layers

The four verbs from AGF's positioning pillars (DECISIONS.md #3, revised by DECISIONS.md #12) describe how AGF operates across this landscape:

**Synthesize.** AGF pulls from every layer. It does not invent primitives; it composes them from patterns named across NIST, OWASP, CSA, ISO, Microsoft, EU AI Act, OpenTelemetry, and academic research. Every primitive carries attribution.

**Organize.** AGF sorts the synthesized material with one shared model — the Rings Model, the 19 primitives, the three-level security model, the seven tensions — so readers can see dozens of framework artifacts as one coherent map rather than an unconnected pile of specifications.

**Recommend.** AGF proposes actionable implementation pathways where external sources leave gaps — how to assess current state, define target state, and track progression — without claiming normative authority or prescribing conformance.

**Operationalize.** AGF translates patterns into runnable controls across wire-speed, near-realtime, and human-speed tempos (DECISIONS.md #3 pillar 5). Dual-form has teeth at every gate boundary: every Gate Resolution (`APPROVE/REJECT/MODIFY/DEFER/ESCALATE`) and every Domain Outcome emits both a human-readable rationale and a machine-readable Governance Decision Record (GDR) simultaneously — see `DECISIONS.md` #5, #8, #9, and #14. Normative `MUST`/`SHOULD` language is scoped strictly to the GDR schema (`docs/schemas/gdr.yaml`) and its lifecycle contract; AGF does not prescribe a blanket RFC-2119 conformance spec across all 19 primitives (DECISIONS.md #14).

---

## How to Use This Document

Different roles approach this stack from different entry points. AGF's job is to make sure everyone ends up talking about the same system.

**If you are a security lead** starting from OWASP Agentic Top 10 or MAESTRO:

- You are at Layers 1–2.
- AGF's `agf-docs/content/docs/profiles/security.mdx` maps each threat to AGF primitives, then down to specific controls and runtime implementations.
- Your primary AGF docs: security-profile, agentic-primitives, three-level security model.

**If you are a GRC or compliance lead** starting from AICM, ISO 42001, or EU AI Act:

- You are at Layer 3.
- AGF's `agf-docs/content/docs/profiles/grc.mdx` maps AGF primitives to control-catalog entries and identifies gaps where the catalogs do not yet cover agentic concerns.
- Your primary AGF docs: grc-profile, agentic-governance-framework, shared-vocabulary.

**If you are an executive or board-level sponsor** starting from ATF, CxOtrust, or similar:

- You are at Layer 4.
- AGF provides the architectural model underneath the operating model. The CSF parallel (Rings → Primitives → Sub-capabilities → Control Mappings) is the fastest way in.
- Your primary AGF doc: this one.

**If you are a platform engineer or AI engineering lead** starting from Microsoft AGT, AWS Bedrock, or an open-source agent framework:

- You are at Layer 5.
- AGF's `agf-docs/content/docs/profiles/platform.mdx` and `agf-docs/content/docs/profiles/ai-engineering.mdx` show how runtime components implement AGF primitives.
- Your primary AGF docs: platform-profile, ai-engineering-profile, agentic-primitives, deployment modes.

**If you are a risk officer, CFO, or portfolio lead** starting from FAIR, ISO 31000, or internal risk programs:

- You are at Layer 6.
- AGF's Decision Intelligence capability layer is where quantified risk integrates.
- Your primary AGF docs: decision-intelligence, and FAIR-CAM-compatible loss-scenario templates (forthcoming).

---

## What AGF Commits To

AGF's relationship to every framework in this stack is governed by three commitments:

1. **Vendor neutrality.** AGF does not privilege one vendor's runtime, one consortium's operating model, or one regulator's control catalog. AGF's synthesis draws from all; implementations are illustrated via all; no single external artifact is positioned as required.

2. **Honest attribution.** Every primitive carries attribution to the prior work it synthesizes. Where a pattern originates with a specific author, consortium, or vendor (e.g., CSA ATF's five questions, Microsoft's Failure Mode Taxonomy, FAIR's Loss Event Frequency), AGF names the source. Where AGF introduces a novel framing (e.g., Producer-Verifier Separation, the Rings Model's four-loop structure, OTAA invariant), AGF marks it as such with explicit confidence level (see `docs/shared-vocabulary.md` on confidence levels).

3. **Gap disclosure.** Where existing frameworks leave agentic-specific failure modes uncovered, AGF surfaces the gap rather than papering over it. The "Agentic Compliance Blind Spots" analysis (forthcoming) enumerates the specific Microsoft-named agentic failure modes that current AICM controls do not cleanly address.

---

## What Sits Above This Stack

AGF's governance landscape map describes the content frameworks (threat baseline, threat modeling, control catalog, operating model, runtime reference) and the risk-quantification lens relevant to an agentic system. It does not include the **enterprise architecture methods** that organizations use to develop, maintain, and integrate architecture artifacts into their broader business context.

These methods operate at a different abstraction and are deliberately out of scope for this document. They are noted here for future reference:

- **TOGAF** (The Open Group Architecture Framework) — enterprise architecture method with the Architecture Development Method (ADM) phases, Architecture Repository, and views/viewpoints. Organizations using TOGAF can adopt AGF as an architecture artifact within their Architecture Repository. AGF neither replaces nor competes with TOGAF.
- **SABSA** (Sherwood Applied Business Security Architecture) — security architecture method driven from business attributes through six layers (Contextual → Conceptual → Logical → Physical → Component → Operational). AGF's three-level security model (Fabric / Governance / Intelligence) can be expressed as inputs to SABSA's Logical and Component layers.
- **COBIT** — IT governance and management framework. AGF's operating-model primitives integrate with COBIT's governance and management objectives where agentic systems are part of the IT estate.

AGF-to-TOGAF, AGF-to-SABSA, and AGF-to-COBIT crosswalks are not currently prioritized. If organizational demand emerges, these will be addressed in future profile documents.

---

## What AGF Does Not Claim

To be honest about the limits of AGF's position in this stack:

- **AGF is not a runtime.** Do not install AGF. Install Microsoft AGT, or AWS-native agent governance, or whatever runtime your organization converges on. AGF maps how these runtimes fit alongside threat, control, and governance frameworks.
- **AGF is not a certification.** CSA STAR for AI and ISO 42001 certification are the relevant assurance programs. AGF is the architecture assurance auditors can use to explain why specific controls meet specific primitive requirements.
- **AGF is not a control catalog.** AICM, NIST 800-53, and ISO 42001 are the catalogs. AGF maps to them.
- **AGF is not a threat list.** OWASP Agentic Top 10 is the canonical list. AGF uses it as a baseline.
- **AGF is not consensus.** AGF is synthesized by a single author, in public, with explicit confidence levels and acknowledged open questions. CSA, ISO, NIST, and OWASP produce consensus artifacts; AGF produces a coherent synthesis that consensus bodies can use as an architectural reference without having to reach consensus on it themselves.

---

## Maintenance and Updates

This document evolves when:

- A new major framework, standard, or runtime enters the landscape at any layer
- An existing framework ships a substantial update (e.g., AICM v1.1 with expanded agentic coverage)
- AGF's own positioning pillars evolve (tracked in `DECISIONS.md`)
- The landscape map or Relinquishment Matrix needs revision based on institutional releases or evidence from production AGF implementations

This document is the deep reference for AGF's relationship to external frameworks. Role profiles live canonically in `agf-docs/content/docs/profiles/` (Decision #13). Positioning decisions — including the landscape map, the four verbs, OTAA, dual-form, tempo taxonomy, the maturity model, and harness terminology — live in `DECISIONS.md`.

---

## Related Documents

- **`agf-reference-architecture.md`** — the core AGF architecture (Rings, Primitives, deployment modes, security model, tensions)
- **`agentic-governance-framework.md`** — the top-level operating model
- **`agentic-primitives.md`** — the 19 primitives in depth
- **`decision-intelligence.md`** — the belief/decision capability layer where FAIR integrates
- **`agentic-observability.md`** — the observability capability layer
- **`shared-vocabulary.md`** — definitions, including OTAA, dual-form, tempo taxonomy, wire-speed
- **`agf-docs/content/docs/profiles/security.mdx`** — threat-to-primitive-to-control mappings, OWASP Agentic Top 10, CSA ATF alignment
- **`agf-docs/content/docs/profiles/grc.mdx`** — NIST 800-53, ISO 27001 and EU AI Act crosswalk; NIST AI RMF and CSA MAESTRO alignment
- **`agf-docs/content/docs/profiles/platform.mdx`** — deployment modes, MCP integration and cost of governance
- **`agf-docs/content/docs/profiles/ai-engineering.mdx`** — agent framework integration guidance
- **`agf-docs/content/docs/profiles/observability.mdx`** — OpenTelemetry and telemetry schemas
- **`DECISIONS.md`** — positioning and structural decisions, including #3–#15

---

*AGF is a guide across the frameworks you already use. When the next one ships, AGF helps show where it fits and what it leaves out.*
