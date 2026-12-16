# Changelog

All notable changes to the Agentic Governance Framework are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning policy: see `GOVERNANCE.md`.

This changelog documents **canonical AGF framework evolution**. Site-level infrastructure changes (`agf-docs/`, build config) are excluded unless they affect published content.

---

## [Unreleased]

_(No unreleased changes yet.)_

---

## [0.4.0] — 2026-12-16

### Added

- **Graceful Relinquishment Policy (Decision #15)** — added `DECISIONS.md` #15 and `agf-docs/content/docs/transparency/decisions.mdx` formalizing AGF's discipline to explicitly cede and retire bespoke specifics as institutional standards mature, keeping AGF concentrated on its connective Practitioner's Map, Rings producer–verifier separation & learning isolation (`#1`–`#4`), Dual-Form gate contract & `GDR v1.1`, and task-scoped asymmetric Trust Ladders (`#11` runtime).
- **Relinquishment & Coverage Status Matrix** — added 3-state matrix (`Ceded to Institutional Standard`, `Watch / Ready to Cede`, `Active Gap-Fill Proposal`) covering all AGF constructs and all 19 primitives in `agf-docs/content/docs/reference/source-guide.mdx` and `docs/relationship-to-frameworks.md` (with summary in `agf-docs/content/docs/reference/relationship-to-frameworks.mdx`).
- **Worked Example #2: Enterprise Multi-Party Decision Gate** (`agf-docs/content/docs/overview/worked-example-enterprise-gate.mdx`) — tests AGF's Middleware/Interrupt Dual-Form contract and `docs/schemas/gdr.yaml` v1.1 across two contrasting `R3` irreversible scenarios: a mandatory human hold on a first-time new-destination supplier payment (`OUT-001` + 5-Line Human Challenge Card + `escalated_pending` → `resolved` successor GDR chain) and an urgent clinical pre-signed contingency override (`CLIN-CONT-09`), including three JSON Schema Draft 2020-12 validated GDR v1.1 receipts, explicit EU AI Act Art. 14/12, NIST AI RMF (`MANAGE 4.1`), and ISO/IEC 42001 (`A.6.2.6`, Clause `9.1`) mappings, honest limits, and four candid observations back to AGF.

### Changed

- **Source Guide & Landscape Map updates (2026-12-16)** — added **Secure Controls Framework (SCF)** (`AAT` domain, `AAT-44`/`AAT-45`, `SCF CORE` AI baselines, `STRM` crosswalks) to `source-guide.mdx`, `start-here.mdx`, and `relationship-to-frameworks`, and updated **MITRE ATLAS** (2026 `Agentic AI` platform tagging, `AML.T0116`–`AML.T0124`, `AML.M0037`/`AML.M0038`), **IETF SCITT (`RFC 9943`)**, and **OpenID SSF/CAEP 1.0** status checks.
- **Retired 19-primitive standalone schema aspiration (Decision #15)** — updated `docs/relationship-to-frameworks.md`, `agf-docs/content/docs/reference/relationship-to-frameworks.mdx`, `docs/shared-vocabulary.md`, `agf-docs/content/docs/resources/vocabulary.mdx`, and `BACKLOG.md` to reflect AGF's focused machine-schema boundary (`docs/schemas/gdr.yaml`).
- **Primer & state sync** — refreshed `docs/agf-primer.md`, `status.md`, `BACKLOG.md`, and site transparency pages (`decisions.mdx`, `roadmap.mdx`, `changelog.mdx`, `corrections.mdx`, `governance.mdx`).

### Fixed

- **Pre-D12 / v0.2.0 drift scrubbed in deep `docs/` & repo cleanup** — replaced stale v0.2.0 status note and lingering "Layer 0" / "prescriptive" wording in `docs/relationship-to-frameworks.md`, aligned `Four verbs` and `Governance landscape map` in `docs/shared-vocabulary.md`, refreshed `docs/publication-map.md` (retiring pre-site checklist & 5-phase path), added D12–D15 positioning banner to `docs/agf-reference-architecture.md`, updated `docs/release-playbook.md` and `docs/tooling-guide.md` to `v0.3.0+`, and removed four zero-reference superseded numbered PNGs from `diagrams/`.

---

## [0.3.0] — 2026-11-30

### Added

- **Worked Example #1, Runtime Control Crosswalk, & CISO Day-1 guides (2026-11-27, audited 2026-11-29)** — published `worked-example-smp.mdx` (Security Market Pulse patterns-only scorecard with honest limits, six surfaced gaps, and seven observations back to AGF), `runtime-crosswalk.mdx` (mapping AGF Gate Resolutions and GDRs onto OWASP ACS v0.1.0, CSA AARM v1.0, and coding-agent hooks with operational cracks and late-2026 vocabulary), `bought-vs-built-and-shadow-agents.mdx` (shadow discovery signals, Bought/Shadow/Built matrix, five vendor questions), RACI + US sector/SR 26-2 orientation in `first-30-days.mdx`, and `Incident Response and Kill Switches` on `profiles/security.mdx`.
- **Start Here page** (2026-11-10) at `agf-docs/content/docs/overview/start-here.mdx`: a map for the early-stage security or risk leader. It shows which source answers which of twelve questions, where the sources say little, and what to do first by stage. Each version, date and count on the page was checked against the linked source on 2026-11-10. It is now the first page in the Overview section, and the home page's main button and the docs index point to it.
- **First 30 Days workplan** — week-by-week starter at `agf-docs/content/docs/overview/first-30-days.mdx` for teams adopting the Minimum Viable Control composition pattern. Prerequisites + four week sections (Inventory & Scope → Identity & Attribution → Provenance & Observability → Scoped Environment) + exit criteria into Validation Pipeline and Governed Decision Flow. Closes G5-F12.
- **Reference Walkthrough** — single threaded customer-refund scenario at `agf-docs/content/docs/overview/reference-walkthrough.mdx` traced across Rings 0–3 with two complete GDR YAML examples and a primitive/artifact/event mapping table. Closes G5-F13.
- **Transparency section** — public surfaces at `agf-docs/content/docs/transparency/`: changelog, decisions, roadmap, contribute. Site grows 29 → 33 routes.
- **Confidence markers across flagship pages** — empirical claims now carry `<Confidence level="established|informed|open" />` proportional to the evidence base. Time-sensitive references (Agent 365, AICM v1.0.3, Trust Ladders citations) carry verification dates so readers can confirm currency. Closes G5-F03 + G5-F20. Path A (2026-04-25) extended this to four previously-unmarked flagship pages — closes G5-F32.
- **AI Engineering profile rewrite** — restructured around the four canonical Composition Patterns instead of the retired "Phase 1–5" sequence. Pairs with the new First 30 Days and Reference Walkthrough pages for an AI engineer's reading path.
- **GDR cross-doc integration** — `gate_triggered`/`gate_resolved`/`approval_*` events now carry `decision_id`; #11 promotion/demotion noted as Domain Outcomes emitting GDRs. Mirrored from canonical `docs/profiles/{grc,observability}-profile.md` to site MDX.
- **Per-signal dual-form table** — Composability Interface specification now includes a per-signal emission table (which Ring Control Signals emit observability events vs Governance Decision Records); Trust Ladder promotions/demotions have an explicit GDR emission spec. D17 follow-on closeout.
- **AGF Primer** — agent-context primer at `docs/agf-primer.md` (~1100 words, public, CC BY 4.0). Six pillars + core constructs + seven-layer stack + audience entry table + operational tail for agents.
- **Composition Patterns diagram regenerated** — `composition-patterns.png` now renders true four-pattern progression (MVC → Validation Pipeline → GDF → Full Governed) with hardening-posture modifier band overlapping Patterns 3–4. `implementation-phases-roadmap.png` retired as superseded.

### Changed

- **Split single-source-of-truth ownership (D13, 2026-11-27).** Living site pages and role profiles live canonically in `agf-docs/content/docs/**.mdx`; deep reference specs and `docs/schemas/gdr.yaml` stay canonical in `docs/`; `sync-content.sh` retired and earlier long-form drafts archived under `docs/archive/pre-split-canonical/`. Two-layer sidebar IA separates the Practitioner's Map ahead of optional Architecture Proposals.
- **May 2026 draft closeout & GDR schema v1.1 (D14, 2026-11-27 / refined 2026-11-29).** Expanded `docs/schemas/gdr.yaml` to v1.1 (structurally backward-compatible with v1.0 via version-dispatched validation: `"1.0"` retains historical 5-state lifecycle rules; `"1.1"` adds non-terminal `deferred_pending` and `escalated_pending` with bounded `due_at` successor-GDR fallbacks, `expired_reason`, pre-allocated `decision_id` guidance with store-level uniqueness, and fail-closed `HALT` defaults on GDR store outage). Folded four Worked Example #1 qualifications (`#1`, `#2`, `#11`, `#12`) into `docs/agentic-primitives.md` and `primitives.mdx`. Deferred six wire-level concurrency forks, closed seven-layer clarification as superseded by D12, and retired the 5-doc RFC-2119 rewrite. Refreshed `docs/agf-primer.md` and regenerated `four-verbs-invariants.png` and `reference-architecture-macro.png`.
- **Home page rebuilt (2026-11-10).** One sentence on what AGF is, two buttons (Start here, Browse the sources), three stage cards, the landscape image, and four proposal cards. About 260 words, down from about 510. Removed the is / is not lists, the standards strip, the Rings diagram, the role grid and the philosophy row. Roles remain as one line of links.
- **Front door cut down (2026-11-10).** Start Here is now one screen: pick a stage, get three actions, then a two-column table of question and source. The per-source detail moved to a new Source Guide page (`reference/source-guide.mdx`). Status and history notes moved off content pages to a new Changes and Corrections page (`transparency/corrections.mdx`). MITRE ATLAS counts now cite the ATLAS site.
- **Positioning (D12, 2026-11-10).** AGF is a practitioner's map across the agentic governance sources, with gap-fills. It is the guide across the layers and is not a layer. This supersedes the "Layer 0" wording of D4. `intent.md` now names the reader and four tests for judging AGF. Pages that still use Layer 0 wording are to be revised.
- **Composition Patterns canonicalized at four.** Rings Model "Phase 1–5" growth language retired in favor of the four pattern names; Ring activation reframed as a consequence of pattern selection. The #11/#15/#18 hardening stack (Trust Ladders, Adversarial Robustness, Evaluation & Assurance) is expressed as a **hardening posture** — a modifier applied within Governed Decision Flow, or as a precondition for entering Full Governed — not a fifth named pattern. Earlier drafts referring to "Secure Governed System" as a pattern are retired. Decision: D10 (a).
- **"Governance" qualifier conventions added** to `docs/shared-vocabulary.md` and the site vocabulary. Five-sense disambiguation table + required qualified forms — "AGF" for the framework, "Ring 2 / the Governance ring", "AGF program maturity" (replacing "program-level governance"), "Governance Gates" capitalized, "NIST CSF Govern" prefixed. Bare "governance" reserved for the framework sense or deliberate adjectival use. Decision: D10 (b).
- **Observability three-layer disambiguation added** to `docs/shared-vocabulary.md`, the site vocabulary, and `docs/agentic-observability.md` (both canonical and site) as a "Where This Fits in AGF" frame block. Primitive #10 (emits) → Agentic Observability concept (correlates) → Observability Profile (implements) hierarchy now stated explicitly. Decision: D10 (c).
- **Microsoft Agent 365** references updated from "GA target May 2026" to "GA May 1, 2026" with primary-source link, after Microsoft confirmed GA on the announced date.
- **License canonized** — D11 added retroactively to `DECISIONS.md`: CC BY 4.0 retained for docs (adoption-first); Apache-2.0/MIT for any reference implementations or tooling.

### Fixed

- **Start Here corrections after an independent check, 2026-11-10.** Removed the claim that ACS and AARM both decide one action at a time (AARM requires session context). Corrected the EU AI Act dates in force, the MAESTRO v2 status, the OWASP title and link, and the Microsoft AGT mapping statement (the README still lists it). Softened the CAISSI naming to Informed. AICM v1.1 release date corrected to 22 June 2026.
- **Layer 0 wording removed (D12)** from the site's Relationship to Frameworks page, home page, vocabulary, diagrams page and Core Concepts, and from `docs/relationship-to-frameworks.md` and `docs/agf-primer.md`. New diagram `governance-landscape-map.png` replaces the seven-layer image on the site. The old image stays in `diagrams/` as a record.
- **Fact corrections, 2026-11-10** in `docs/relationship-to-frameworks.md`, `docs/agentic-primitives.md`, `docs/profiles/security-profile.md`, `docs/agentic-governance-framework.md` and `docs/agf-primer.md`. Each was checked against its source on 2026-11-10. CSA ATF: version shown as v0.9.1 public review draft, single named author, Microsoft not a co-developer, and the toolkit's mapping described as self-assessed. EU AI Act: serious incident reporting cited as Article 73 (was 62); log retention stated as at least six months under Articles 19 and 26 (was "operational lifetime" under Article 12). AAIF: the five named companies are platinum members (was gold). NIST: the two comment periods are closed. Crosswalks: the doc now says which crosswalks exist (NIST 800-53, ISO 27001, EU AI Act) and which do not yet (CSA AICM, ISO/IEC 42001, CSA ATF). Dated notes added for MAESTRO v2.0 (peer review draft, ten layers) and for MCP 2026-07-28 removing protocol-level sessions. The primer now reports four open structural blockers, matching the 2026-10-28 baseline. The published site pages did not contain these statements and are unchanged. A second pass the same day updated: MITRE ATLAS counts to release v2026.09; the OpenTelemetry GenAI status (still Development, moved to its own repository in June 2026); the OWASP MCP Top 10 check date (still beta); NIST naming (CAISSI and COSIS noted beside CAISI); the description of what the GRC and platform profiles contain; and a note on the baseline that a related public tool, agent-harness, exists. The vendor "state of play" list in `docs/agentic-observability.md` is now labeled as last edited in May 2026. Dated correction notes were added to four October research files.
- **G5-M01 + G5-M02 → validated** via two-pass closeout convergence (Codex generic-reviewer + new-adopter persona) — Cluster D (Actionability) + Credibility Pass v0.3 + Cohesion Pass v0.3 produced the shifts that closed both metas.
- **Roadmap freshness** — "Now (in flight)" reframed around remaining work after Path A shipped; "Recently shipped" section captures public-readiness pass + AI Engineering alignment + Transparency surfaces + GDR.

Closes findings G5-F03, G5-F09, G5-F12, G5-F13, G5-F15, G5-F16, G5-F20, G5-F32. M03 staged at 7/10 floor pending F33 (first adopter case study) — structural, cannot be manufactured editorially.

---

## [0.2.0] — 2026-04-22

### Added

- **Governance Decision Record (GDR)** as canonical audit artifact — new Primitive #8 cross-reference, `docs/governance-decision-record.md` (~440 lines), `docs/schemas/gdr.yaml` (JSON Schema draft-2020-12). Five-state lifecycle (`pending / resolved / expired / superseded / aborted`), Lifecycle Invariants table, Default Action on Timeout table, Sensitive Content Handling subsection. Decisions: D16 + D17.
- **Relationship to Frameworks** — new canonical doc positioning AGF in the broader governance landscape. Seven-layer stack, role-based entry points, TOGAF/SABSA/COBIT context, Trust Ladders ↔ ATF relationship. `docs/relationship-to-frameworks.md`. Decision: D12 application.
- **Macro positioning diagrams** — three new high-altitude visuals:
  - `diagrams/seven-layer-landscape-stack.png` — AGF as architectural substrate (Layer 0) below L1 OWASP → L5 MS AGT. Supports D13.
  - `diagrams/four-verbs-invariants.png` — Four-verb causal flow (Synthesize → Unify → Prescribe → Operationalize) with OTAA/dual-form invariant bands. Supports D12 pillars.
  - `diagrams/reference-architecture-macro.png` — Four concentric rings, 19-primitive legend, NIST CSF Parallel callout. Supports D12 pillar #6.
- **Gate Vocabulary section** in `docs/shared-vocabulary.md` — disambiguates Gate Resolution (Pass/Revise/Reject/Halt/Delegate/Error), Ring Control Signals, and Gate Boundary outputs. Decision: D16.
- **Five new vocabulary sections** in `docs/shared-vocabulary.md` — positioning pillars, harness terminology, maturity model terms, identity & credentialing, governance program constructs.
- **DECISIONS.md entries D12–D17** — positioning pillars, seven-layer stack, gate-boundary dual-form principle, maturity model, harness definition, gate vocabulary disambiguation, GDR as canonical audit artifact.
- **16-diagram refresh** — all architecture diagrams regenerated with upgraded generation model (gpt-image-2, 2026-04-21). Canonical prompts preserved in `diagrams/DIAGRAM-SPECS.md`.
- **Agent harness architecture diagrams** — `agent-harness-components-v2.png`, `agent-harness-enforcement-v2.png`, `agent-harness-two-file-format.png` added to diagram set.

### Changed

- **L1 Maturity Level renamed** — "Awareness" → "Non-existent"; inventory content absorbed into L2 Foundation for cleaner maturity ladder. Decision: D14.
- **Primitive #8 (Governance Gates)** — GDR emission requirement added to gate resolution spec; Composability Interface cross-reference updated; gate vocabulary annotations aligned with D16.
- **`docs/agf-reference-architecture.md`** — cross-link added to new relationship-to-frameworks doc.
- **`docs/publication-map.md`** — Relationship to Frameworks and GDR registered.
- **Gate boundary language** in `docs/relationship-to-frameworks.md` aligned with D16/D17 disambiguation (D12.4a wording fix propagated).

### Fixed

- Gate boundary dual-form language inconsistency across `docs/relationship-to-frameworks.md` — conflation of Ring Control Signals with Gate Resolutions corrected per D16.

---

## [0.1.0] — 2026-03-19

Initial public release of the Agentic Governance Framework.

### Added

- **Rings Model** — four-ring governance architecture (Ring 0: Trusted Core → Ring 3: External Systems). Core framework construct. `docs/agentic-governance-framework.md`.
- **19 Primitives** — complete primitive set from P01 (Trust Establishment) through P19 (Agent Environment Governance). Each primitive: intent, rationale, inputs/outputs, machine-form stub. `docs/agentic-primitives.md`.
- **Shared Vocabulary** — canonical AGF terminology, acronym expansions, confidence-level labels. `docs/shared-vocabulary.md`.
- **Reference Architecture** — component inventory, deployment modes, composition patterns. `docs/agf-reference-architecture.md`.
- **Decision Intelligence concept doc** — RDG (Reasoning Decision Graph), Belief Layer, evidence weighting, pipeline integration. `docs/decision-intelligence.md`.
- **Agentic Observability concept doc** — observability event taxonomy, OTAA invariant definition, ring-level telemetry requirements. `docs/agentic-observability.md`.
- **Cross-Concept Relationship Model** — `docs/cross-concept-relationship.md`.
- **Five domain profiles** — Security (`docs/profiles/security-profile.md`), GRC (`docs/profiles/grc-profile.md`), Platform (`docs/profiles/platform-profile.md`), Compliance (`docs/profiles/compliance-profile.md`), AI Engineering (`docs/profiles/ai-engineering-profile.md`). Each profile: primitive applicability map, maturity baseline, decision tree.
- **White papers** — Rings Model and Trust Ladders white papers for external audiences.
- **Original diagram set** — 18 architecture diagrams covering rings model, deployment modes, composition patterns, multi-agent coordination, observability event flow, governance latency tradeoff, implementation roadmap. Generated via Diagram Forge.
- **Documentation site** — `agf.jessepike.dev` launched. Next.js + Fumadocs. 18 MDX content pages across four sections (Overview, Profiles, Reference, Resources). `/llms.txt` agent-accessible endpoint.
- **Community infrastructure** — `CONTRIBUTING.md`, `DECISIONS.md` (D01–D11 initial decision set), `README.md`, `LICENSE` (CC BY 4.0), `.github/` templates.
- **Publication map** — `docs/publication-map.md` tracking all canonical docs and site routes.

---

[Unreleased]: https://github.com/jessepike/agf/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/jessepike/agf/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/jessepike/agf/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/jessepike/agf/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/jessepike/agf/releases/tag/v0.1.0
