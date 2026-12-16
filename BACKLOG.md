# Backlog — AGF

Prioritized work queue. P0 = blocking. P1 = high value. Active = in progress. Backlogged = tracked but not scheduled.

---

## Restart queue (added 2026-10-28, updated 2026-12-16)

1. ~~**October 2026 landscape research**~~: landed on `main` 2026-11-10 in `research/2026-10/`.
2. ~~**Future-state conversation**~~: held 2026-11-10 (Decision #12: Practitioner's Map) and sharpened 2026-12-16 (Decision #15: Graceful Relinquishment).
3. ~~**Runtime integration contract forks**~~: resolved 2026-11-27 via Decision #14 (4 GDR v1.1 lifecycle/atomicity rules adopted; 6 wire-level concurrency forks deferred).
4. **Agent hooks reference implementation** — bring in the agent hooks article (deterministic lifecycle hooks: PreToolUse maps to #7/#8, PostToolUse to #6/#10, SessionStart to #14) and scope a hooks-based MVC reference implementation in middleware mode (see also `runtime-crosswalk.mdx`).
5. ~~**Refresh `docs/agf-primer.md` and the external context bundle**~~: refreshed for v0.3.0 (2026-11-27) and v0.4.0 (2026-12-16).
6. ~~**Disk cleanup**~~: done 2026-11-10. The two untrimmed MCP Dev Summit originals (about 12.5 GB) were deleted from `.private/research/AAIF/`.
7. ~~**Graceful Relinquishment policy + Worked Example #2 (`v0.4.0`)**~~: shipped 2026-12-16 (Decision #15 + Relinquishment Matrix + `worked-example-enterprise-gate.mdx` with 3 schema-validated `GDR v1.1` receipts + deep-doc drift scrub + orphan diagram cleanup).
8. **Cold practitioner field trial (F33)** — test https://agf.jessepike.dev against the four `intent.md` tests with 3–5 external security or risk leaders.
9. **GDR v1.2 candidate (from Worked Example #2)** — evaluate permitting `date-time` timestamps alongside `date` on `authorization.valid_from`/`valid_until` for sub-day runtime release and reconciliation windows, and document pre-authorized life-safety contingency guidance in `docs/governance-decision-record.md`.
10. **AGF Gap & First-30-Days Diagnostic workflow** — package a lightweight, repeatable diagnostic using the Source Guide, Decision #15 Relinquishment Matrix, and 3–5 real agent workflows so teams can turn named gaps into a concrete 30-day action plan (doubles as the structured field-trial instrument for F33).
11. **Visible release-evolution cadence** — accompany every minor AGF release with a concise public evolution note on `jessepike.dev` (started with `v0.4.0` on 2026-12-16) explaining what changed, what AGF ceded to institutional standards, and what remains open.

---

## P0 — Blocking

_(none — all P0 items resolved)_

### ~~LICENSE decision (BLOCKER before external contributors)~~ — RESOLVED 2026-04-23
- Resolution: **CC BY 4.0 retained** for docs; Apache-2.0/MIT for any reference implementations / tooling. Recorded as DECISIONS.md #11 (entry added 2026-04-24 retroactively after operational confirmation 2026-04-23).
- `LICENSE` file is correct as-is. `LICENSE-TODO.md` was deleted on 2026-10-28; it remains in git history.

## P1 — High Priority

### ~~Cluster D — Actionability (G5-F12 + F13)~~ — SHIPPED 2026-04-24

Resolved via two new MDX pages in `agf-docs/content/docs/overview/`:

- **`first-30-days.mdx`** — week-by-week MVC starter workplan, prerequisites + four week sections + exit criteria. Closes G5-F12.
- **`reference-walkthrough.mdx`** — single threaded refund scenario across Rings 0–3 with two GDR YAML examples and a primitive/artifact/event mapping table. Closes G5-F13.
- Both registered in `overview/meta.json` (positions 6–7), cross-linked from `core-concepts.mdx` and `composition-patterns.mdx`. Site builds clean; lint + link-check + cspell pass.
- **Scorecard projection:** Actionability 4 → 7+ pending re-rating (the only remaining stuck dimension; unblocks Differentiation + Public Readiness ceilings).

### ~~Credibility Pass v0.3~~ — SHIPPED 2026-04-24 (G5-F03 + G5-F20 resolved)

Closed via flagship-page audit + Confidence-marker application. G5-F14 batch-apply remains gated on primitive-stability content decision (separate item below).

- **G5-F03 — empirical claim citations:** `composition-patterns` empirical block now wrapped in `<Confidence level="established">` with source attribution + verification date; `relationship-to-frameworks` AICM 5/243 claim now `<Confidence level="established" />` + dated; `trust-ladders` Empirical Evidence section now carries section-level `<Confidence level="established" />` with all four citations carrying publication-date qualifications; `governance-framework` overhead multipliers labeled as design-target estimates with reference points cited; "most organizations" and "typically" claims across rings/composition/relationship now carry proportional `<Confidence level="informed">` or `<Confidence level="open">` markers.
- **G5-F20 — time-sensitive claims:** Agent 365 reference annotated "announced; GA target May 2026 per Microsoft Ignite 2025; verify current status on Microsoft Learn"; AICM v1.0.3 reference annotated with verification date; Trust Ladders empirical citations rewritten to "published Month YYYY" with verification guidance.
- **G5-M01 + G5-M02 → `validated` 2026-04-24** via two-pass convergence (Codex generic-reviewer first pass → `pattern-persists` with concrete child fix; Codex new-adopter persona second pass post-fixes → `pattern-closed`). Multi-reviewer scaling rule satisfied. Children spawned + resolved during the closeout passes: G5-F21 (bare empirical claims on rings-model + what-is-agf — fixed with `<Confidence level="informed" />` markers), G5-F22 (Seven-Layer Stack Layer 0 cell construct pile-up — replaced with substrate-function description + link to construct catalog).

### ~~Content Cohesion Pass v0.3~~ — SHIPPED 2026-04-24 (partial — G5-F18 remains)

Shipped via DECISIONS.md #10 across commits `eaef524`, `23588d9`, `b1366cd`. See `status.md` 2026-04-24 evening handoff for full detail.

- ~~**G5-F09 — Growth model drift**~~ **RESOLVED** — 4 composition patterns canonicalized (MVC / Validation Pipeline / GDF / Full Governed). "Secure Governed System" demoted to hardening-posture modifier. "Phase 1–5" language retired. (`eaef524`)
- ~~**G5-F15 — "Governance" overloaded**~~ **RESOLVED (canon + composition-patterns page)** — Five-sense disambiguation table in `shared-vocabulary.md`; qualifier conventions adopted; composition-patterns page audited for Ring 2 senses. Full audit across remaining 13+ public MDX pages queued into Tier 2 editorial. (`eaef524` + `23588d9`)
- ~~**G5-F16 — Observability taxonomy**~~ **RESOLVED** — Three-layer disambiguation (Primitive #10 emits / Agentic Observability correlates / Profile implements); "Where This Fits" frame block at top of both canonical and site concept docs. (`eaef524`)
- **G5-F18 — Slogan density** — STILL OPEN. Tier 2 editorial pass, pair with MI-F07 residual. See `status.md` Tier 2.
- **MI-F07** — PARTIAL. MD032 bulk auto-fix across 21 canonical docs + 10 flagship MD040 tags shipped (`b1366cd`). Deeper MD040 + MD022/031/024 residual non-blocking.
- **G5-M02 closeout** — gated on F18 completion per Meta-Finding Closeout Protocol.

### ~~Tier 2 Transparency section~~ — SHIPPED 2026-04-25 (commit `aca778c`)

Four new MDX routes under `/docs/transparency/`: changelog, decisions, roadmap, contribute. Site grows 29 → 33 routes. Closes the deferred "Site pages — /changelog + /decisions" item below and extends with /roadmap + /contribute beyond.

### ~~AI Engineering profile rewrite — Phase 1–5 retired~~ — SHIPPED 2026-04-25 (commit `1166b3e`)

Both canonical and site MDX restructured to four canonical Composition Patterns + hardening posture per D10(a). "Secure Governed System" demoted to posture modifier. Application Examples and Implementation Checklists rebuilt around pattern names. Pairs with Cluster D Actionability content shipped 2026-04-24. Diagram regen still queued.

### Site update execution (NEW 2026-04-22)
- Execute changelist at `.private/drafts/site-update-changelist.md` covering v1.0 positioning batch + GDR primitive + macro diagrams + 3 broken-link fixes + homepage card
- Coordinate with Jesse's parallel diagram work before deploy

### ~~Cross-doc integration passes for GDR~~ — SHIPPED 2026-04-25 (commit `a095608` site MDX sync; canonical `157b466`)

`grc.mdx` Evidence table references GDR for #8 / #10 / #11 rows; `observability.mdx` event taxonomy now has `gate_triggered`/`gate_resolved`/`approval_*` carrying `decision_id`. Mirrors canonical `docs/profiles/{grc,observability}-profile.md` integration done in earlier commit. Closes "competing artifact" coherence risk surfaced in external review.

### ~~Composability Interface + Primitive #11 dual-form audit~~ — SHIPPED 2026-04-25 (commit `7245094`)

D17 follow-on closeout. Per-signal dual-form table added to canonical `docs/agentic-primitives.md` Composability Interface section — specifies observability-event vs GDR emission profile for PASS / REVISE-quality / REVISE-context / HALT / GATE / DELEGATE / ERROR / Domain Outcome. Primitive #11 trust transitions now have explicit GDR field requirements (decision/subject/inputs/rationale/authorization/audit) with cross-reference to `trust_level_changed` event carrying `decision_id`. Implementation/clarification commit; refines but does not change D5/D16/D17.

### ~~Path A — Roadmap public-readiness pass~~ — SHIPPED 2026-04-25 (commits `cdea367` + `91b7183`)

Three coordinated changes that dissolved the F32 catch-22 and demonstrated AGF's confidence-gradient discipline against its own claim:

- **Confidence-marker audit** across 4 previously-unmarked flagship pages (`agentic-observability.mdx`, `governance-decision-record.mdx` Standards Alignment, `trust-ladders.mdx`, `decision-intelligence.mdx`). Homepage claim "load-bearing empirical and novel claims carry one of three confidence levels" is now defensible across the orientation path.
- **Transition-state cleanup** removed catch-22 caveats from `what-is-agf.mdx` + `ai-engineering.mdx` once underlying audit shipped.
- **Diagram regen** — `composition-patterns.png` regenerated as true 4-pattern progression (MVC → Validation Pipeline → GDF → Full Governed) with hardening-posture modifier band overlapping Patterns 3–4. Retired `implementation-phases-roadmap.png` superseded.
- **Codex pass 5 verification** returned 7/10 / `pattern-persists` — score floor unchanged, but Codex confirmed editorial path closed; remaining ceiling is structural (adoption proof).
- Closes G5-F32. M03 still bounded by F33 only.

### NEW 2026-05-01 — Structural Blockers from 3-model multi-lens pressure-test

The 5-pass Codex chain treated F33 (adopter case study) as the sole remaining structural blocker. The 2026-05-01 multi-lens review (Gemini 3.1 Pro + GPT-5 Codex + Opus 4.7) **contests that diagnosis**. Three new structural blocker classes emerged:

#### Tier A — Runtime Integration Contract (X-M04 cross-model meta) — **DRAFTED 2026-05-02, awaiting Jesse decisions**

**Status:** Full proposal drafted at `.private/drafts/runtime-integration-contract-2026-05-02.md` covering all 5 contract sections + sacred-file impact + 12-step adoption sequencing. **10 architectural forks need Jesse decisions before downstream work proceeds.** Once forks resolve: DECISIONS.md entry → `docs/runtime-integration-contract.md` canonical doc → primitives + GDR doc edits → schema update → vocabulary additions → observability profile → CHANGELOG → site MDX sync → agf-architect Mode B review.

**Convergent finding** — GPT-5.5 G55-F01/F02/F03/F04 + Opus O47-F02/F03 all surface distributed-systems failure semantics gaps. AGF specifies architectural objects well; specifies their runtime integration weakly.

Required new canonical doc covering:
- **GDR/event atomicity contract** (G55-F01) — `decision_id` creation timing; transactional outbox or equivalent durability; idempotent GDR upsert; orphan-event/orphan-GDR reconciliation; append-only mutation history; fail-closed behavior on storage unavailability for high-stakes gates.
- **Signal arbitration table** for graph-embedded mode (G55-F03) — HALT dominates; ERROR(halt) → HALT; GATE blocks release unless superseded; REVISE invalidates prior PASS; PASS only final after bounded quiet period or quorum; causal metadata required on concurrent signals.
- **DELEGATE handshake** (G55-F04 + O47-F03) — `DELEGATE_REQUEST` / `DELEGATE_ACCEPTED` / `DELEGATE_REJECTED` / `DELEGATE_EXPIRED`; cross-agent GDR required above configured risk tier or trust-domain boundary; policy-translation failure as first-class `ERROR` or `REJECT` path; issuer-side `delegation_attempted` event with `gdr_required: true|false|conditional`.
- **ESCALATE/DEFER lifecycle revision** (G55-F02) — non-terminal statuses `deferred_pending` and `escalated_pending`; required `owner` / `routing_target` / `due_at` / `fallback_default_action` / `successor_required` fields; reserve `resolved` for terminal authorizer outcomes only.
- **REVISE(context) lifecycle resolution** (O47-F02) — pick architectural option among (a) widen `expired` semantics; (b) require successor GDR with `superseded`; (c) add new `invalidated` state. CPO/Jesse decision required.

Co-equal structural blocker with F33 per GPT-5.5 verbatim: *"A case study would prove someone tried AGF; it would not prove the architecture is safe under partial failure, concurrency, escalation outage, or burst load."*

#### Tier B — Standards-Fidelity Audit (X-M05 cross-model meta)

**Gemini Critical + Informed findings** revealed that crosswalks to ISO 42001 / EU AI Act are LLM-fuzzy synthesis ("keyword matching on logs/records") rather than verified semantic alignment. Two findings already resolved this session via factual fixes (GEM-F01 EU AI Act Art. 12 → primary path is observability; GEM-F02 ISO 42001 Clause 9.3 → removed). Residual scope:

- **ISO 42001 Annex A controls** — independent verification against the published ISO 42001 text (paywalled). Annex A controls are AI-specific and NOT in Annex SL; AGF's GDR doc already carries `<Confidence level="informed">` flagging this gap. Verification is a paid-text-access task or community-source-fetch.
- **EU AI Act Articles 9, 10, 15, 16, 20, 26, 62 deep audit** — these are cited in `relationship-to-frameworks.md` and primitive-level docs but not deeply audited for semantic fidelity. Each Article needs a primary-source read + AGF-mapping verification.
- **AICM v1.0.3 control crosswalk** — AGF asserts 5/243 controls are agent-native; AGF's broader implicit mapping to AICM domains needs explicit per-control verification.
- **Independent semantic audit** of `relationship-to-frameworks.md` and all `docs/profiles/*.md` crosswalks to eliminate false equivalencies between AGF's software artifacts and systemic regulatory mandates.

Recommend: external GRC consultant or standards-body partner conducts the audit. Internal effort estimate: 20–30 hours focused work without external eyes.

#### Tier C — Multi-Axis Conformance Matrix (O47-F04, identified by Opus as highest-leverage editorial fix)

AGF's primer claims orthogonality across Patterns × Maturity × Modes × Risk-Tier × Security-Levels but supplies no cross-axis intersection table. An assessor cannot conformance-check without inventing the matrix.

Required new normative section in `docs/agentic-governance-framework.md` (Framework Maturity Model area): Pattern × Maturity × Risk-Tier matrix. Even a 5×4×4 table with cells marked "not required" or "out of scope" closes this. If the answer is "left to the organization," that is itself an architectural commitment requiring `<Confidence level="open">` markup.

Per Opus: *"F04 would unlock Actionability and Coherence simultaneously. Of the two, F04 is internally addressable; F33 is not."* Highest-leverage single editorial move.

Effort: 6–10 hours focused work. CPO + Jesse architectural input required for several cells.

#### Tier D — Confidence Gradient on Structural Claims (X-M06 cross-model meta)

**Convergent finding** — Opus O47-F06 + GPT-5.5 G55-F05: AGF dogfoods the confidence gradient on content claims about external evidence but leaves its own structural architectural decisions unmarked (presented as flat declaratives). Architecture appears more settled than the framework itself believes.

Required confidence-marker pass on:
- `shared-vocabulary.md` — entire doc is currently unmarked; structural definitions are load-bearing.
- `agentic-primitives.md` — Composability Interface signal restrictions; Governance Collapse Rule (`max 3 levels`); trust-ladder asymmetry (`trust degrades faster than it builds`); per-signal emission rules; Default Action on Timeout choices.
- `confidence-levels.mdx` — broaden coverage scope to "load-bearing empirical, comparative, novel, AND structural claims."

Pair with G5-F18 editorial pass + G55-F05 confidence-page-overclaim fix. Single coherent editorial pass closes both atomic findings + the meta.

#### Tier E — Replacement-Cost Matrix (G55-F06)

GPT-5.5 finding: positioning page does not name what would be lost without AGF. The "deletion test" (delete AGF tomorrow; what breaks?) is the strongest adoption objection AGF faces, and the current relationship-to-frameworks.md answer is mostly verbs (synthesize, unify, prescribe, operationalize).

Required new "What you lose without AGF" matrix on `relationship-to-frameworks.md`. For each AGF original synthesis (GDR at gate boundaries, Composability Interface, ring deployment modes, signal vocabulary, trust-ladder/gate interaction, Belief Layer, Environment Governance), state whether source frameworks provide it directly / partially / not at all.

CMO/CPO scope. Effort: 3–4 hours.

#### Sequencing recommendation

1. **Tier A (Runtime Integration Contract)** — load-bearing structural blocker; co-equal with F33; would unlock regulated-adoption scoring meaningfully.
2. **Tier C (Multi-Axis Matrix)** — Opus's highest-leverage single editorial fix; force-multiplies several other findings.
3. **Tier D (Confidence on Structural Claims)** — editorial; closes 2 atomic findings + 1 meta in one pass.
4. **Tier B (Standards-Fidelity Audit)** — partially shipped; remainder needs external partner or focused multi-day work.
5. **Tier E (Replacement-Cost Matrix)** — content; sharpens positioning.

### G5-F33 — first adopter case study (one structural blocker among multiple — NOT sole)

Per GPT-5.5 G55-F07 (2026-05-01): F33 reframed from "sole remaining structural blocker" to "external adoption proof — one of multiple structural blockers." See Tier A above for the runtime-contract co-equal blocker; Tier B for standards-fidelity blocker. Cannot be manufactured editorially. Coordination item — surface from any pilot/POC AGF implementation as a written walkthrough (artifacts, caveats, outcomes). Even a partial single-organization walkthrough closes this gap. Tracked in `/docs/transparency/roadmap` "Now (in flight)."

### G5-M03 strategic-meta closeout (4 passes, 11 children, accepted as continuous quality dimension) — 2026-04-25

Four Codex closeout passes with diversified personas (security/GRC, standards-body, practicing-engineer, technical-lead). All 4 returned 7/10 / `pattern-persists`. 11 children spawned across passes 1–4; 9 resolved same-session (F23–F31), 2 deferred to Roadmap as structural items (F32 transition-state catch-22, F33 adoption-proof gap). Codex itself acknowledged M03 is a continuous quality dimension that no single session can close. M03 will close when Roadmap "public-readiness pass" ships AND first adopter case study lands. See `docs/findings-ledger.md` for full pass-by-pass detail blocks.

### Primitive #8 timeout-behavior prose cleanup (NEW 2026-04-22)
- Canonical `docs/agentic-primitives.md` Primitive #8 prose says "default action — which may be HALT or ESCALATE" — conflates Ring Control Signal (HALT) with Gate Resolution (ESCALATE)
- Surfaced by Codex round 2 review while drafting GDR primitive
- Fix: revise to describe the three valid default actions (ESCALATE, REJECT, HALT) per the Default Action on Timeout table now in `docs/governance-decision-record.md`
- Pairs naturally with GDR promotion but kept separate to keep that commit atomic

### Gate-boundary dual-form audit — remaining work (PARTIAL — superseded by D17)
- ~~Audit Primitive #8 (Governance Gates) for gate-boundary dual-form emission~~ **Done in commit `288ddee` — Primitive #8 now requires GDR emission at every gate resolution**
- ~~Specify JSON/YAML schema for gate decision artifact~~ **Done in commit `288ddee` — `docs/schemas/gdr.yaml`**
- ~~Audit Composability Interface (PASS/REVISE/HALT/GATE/DELEGATE/ERROR signals) for dual-form emission per signal type~~ — **DONE 2026-04-25 commit `7245094`** — per-signal table added with observability-event vs GDR emission profile.
- ~~Audit Primitive #11 (Trust Ladders) — trust promotions/demotions are Domain Outcomes that emit GDRs (per D17)~~ — **DONE 2026-04-25 commit `7245094`** — explicit Dual-form emission at trust transitions subsection added.
- MDX summary already covers principle and links to canonical for per-signal detail; no MDX sync needed.

## Active

_(nothing actively in flight — session paused at checkpoint 2026-04-17)_

### Primer verification (NEW 2026-05-01)

`docs/agf-primer.md` (public) and `.private/agf-strategic-intent.md` (private) shipped 2026-05-01 as the agent-context payload replacement for canonical doc spelunking. Three verification items before treating either as authoritative:

- **Maturity L3/L4/L5 names** in `docs/agf-primer.md`. Primer asserts "L3 Defined / L4 Managed / L5 Optimizing" without reading `docs/agentic-governance-framework.md`. Confirm against canonical or correct.
- **Strategic-intent extrapolations** in `.private/agf-strategic-intent.md` — success thresholds, R5 (Big 4 / vendor co-option), R6 (timeline-compression invalidation), Year-2 STAR-for-AI mention. All extrapolated from session memory; user review needed.
- **AGF Lite worksheet status** — primer + strategic-intent treat as committed mitigation; agent state has it as Tier 1.5 candidate. Reconcile language.

**Maintenance discipline:** primer updates with major releases (v0.2 → v0.3 → ...). Strategic-intent updates quarterly or on major repositioning. Both files explicitly carry `Last updated:` markers.

**Optional follow-up (Forge-scope):** Add primer + strategic-intent to `.claude/CLAUDE.md` Context Map so they auto-load on AGF session start. That edit lives in dev-system ownership; route to Forge if approved.

## Backlogged

### Profile-page phases → patterns alignment (NEW 2026-04-24)

DECISIONS.md #10 (a) retired the "Phase 1–5" vocabulary in favor of 4 composition patterns + hardening posture. Propagated to `overview/composition-patterns.mdx` + `overview/rings-model.mdx` in commit `eaef524`. Still outstanding: `profiles/ai-engineering.mdx` "Implementation Priority" section uses "Phase 1–5" H3 headings + `implementation-phases-roadmap.png` (superseded per DIAGRAM-SPECS entry 2). Do a single rewrite pass when the AI Engineering profile gets its next edit — pair with Cluster D Actionability content work. Regeneration of the diagram (4-pattern progression) is a candidate for the next diagram batch.

### Site pages — deferred from release-infrastructure session (2026-04-23)

- **`/changelog` page on site** — expose `CHANGELOG.md` as an MDX route under `/docs/changelog` or `/changelog`. Route + MDX needed; content is the canonical `CHANGELOG.md`.
- **`/decisions` page on site** — promote `DECISIONS.md` to MDX route. Enables linking to individual decision entries from doc pages.
- **`/roadmap` page on site** — lightweight roadmap page. Content can be extracted from backlog + next-steps in `status.md`.
- **`/contribute` page on site** — contributor guide surface. Expose `CONTRIBUTING.md` as a docs route with onboarding guidance.

### Crosswalk files (`docs/crosswalks/`) — P1 when prioritized

Starter structure deferred from release-infrastructure session. Recommended P1 set:
- `docs/crosswalks/nist-ai-rmf.md` — NIST AI RMF ↔ AGF primitives mapping
- `docs/crosswalks/owasp-agentic.md` — OWASP Agentic Security ↔ AGF controls mapping
- `docs/crosswalks/aicm.md` — AICM 18 domains ↔ AGF primitives
- `docs/crosswalks/eu-ai-act.md` — EU AI Act obligations ↔ AGF primitives (Art. 12, Art. 14 already cited in GDR doc — good starting point)

Each crosswalk: table of standard controls/requirements → AGF primitive → confidence level → implementation guidance stub.

### ~~Rings-model canonical diagram selection~~ — RESOLVED 2026-04-24
- v6 selected as canonical, superseding v1. v2–v5 removed. v6 renamed to `rings-model-governed-agentic-systems.png` and synced to `agf-docs/public/diagrams/`. Generation prompt archived in `diagrams/DIAGRAM-SPECS.md` under "Rings Model — Canonical (2026-04-22)".

### Primitive upgrades (driven by 2026-04-17 extractions — re-scoped by Decision #15)
- Under Decision #15 (Graceful Relinquishment, 2026-12-16), standalone machine-form schemas across all 19 primitives are **retired**; AGF retains `docs/schemas/gdr.yaml` as its focused machine schema and cedes wire/catalog schemas to institutional standards.
- Primitive #14 Identity & Attribution — `Watch / Ready to Cede` (tracking NIST NCCoE / CAISI & IETF AIMS before expanding local spec).
- Primitive #15 Resilience — `Ceded to Institutional Standard` (OWASP ASI / MITRE ATLAS / Microsoft Failure Modes / SRE).
- OTAA invariant rollout — enforced at gate boundaries via `GDR v1.1`; no blanket RFC-2119 rewrite across all 19 primitives (D14/D15).

### Profile doc upgrades
- `docs/profiles/security-profile.md` — add Microsoft Failure Mode Taxonomy section (28 modes, 2×2, per-mode primitive mapping)
- `docs/profiles/security-profile.md` — add AICM control crosswalk table (18 domains × AGF primitive × security level)
- `docs/profiles/grc-profile.md` — AICM/ISO 42001/NIST AI RMF crosswalks
- New: `docs/profiles/assurance-profile.md` — stub for STAR for AI pathway, ISO 42001 alignment (currently AGF has no assurance posture)

### Publishable content (Campaign 03 candidates)
- **Agentic Compliance Blind Spots** — 10-gap analysis (MS failure modes with no clean AICM control match). Unique publishable assertion. Source: `.private/research/extractions-2026-04-17/aicm-and-ms-failure-modes.md` §14
- AGT × AGF crosswalk appendix (Strategic Rec #3 from 2026-04-15 diff doc)
- ATF × AGF crosswalk appendix (Strategic Rec #4 from 2026-04-15 diff doc)
- ~~Four-layer stack diagram~~ — superseded by seven-layer stack; shipped 2026-04-21 as `diagrams/seven-layer-landscape-stack.png`

### Intent.md review (deferred)
- Review `intent.md` against D12 pillars once positioning is high-confidence
- Expected updates: category stake sentence, OTAA invariant added to design principles, dual-form principle added
- **Sacred file — never auto-edit; surface proposed language and reasoning for Jesse decision**

### Existing backlog items (pre-2026-04-17)
- Review and update component inventory table in brief.md (Work Management status may have changed)
- Consider v0.2 revision based on community/reader feedback from Campaign 03 posts
- Glasswing / agentic-zero-day addendum (per 2026-04-15 diff doc Strategic Rec #5 — needs scoping)

### Future work (noted 2026-04-21, not urgent)
- AGF-to-TOGAF / SABSA / COBIT crosswalks in profile docs — only if organizational demand emerges. "What Sits Above This Stack" section in relationship-to-frameworks.md notes these as future-reference only.
- "Architectural Patterns that Span Layers" subsection in `docs/relationship-to-frameworks.md` to describe harness as a spanning architectural pattern — defer to v0.2 follow-up pass
- AGF-to-ATF maturity crosswalk in `docs/profiles/grc-profile.md` — after D14 maturity rewrite ships

### Community + credibility + adoption (NEW 2026-04-23)

Driven by the governance/lifecycle conversation on 2026-04-23. Added as considerations, not scheduled. Pick up when release infrastructure is proven and external awareness-building begins.

- **CMO-led public peer review program** — CMO identifies and invites 2–3 recognized names from the NIST AI RMF / OWASP Agentic / CSA ATF / AICM communities to conduct attributed reviews of AGF v0.x. Named reviewers + their findings surface on the site. Highest-leverage credibility move.
- **Primitive stability markers** — label each of the 19 primitives as Stable / Experimental / Proposed. Signals to implementers where to lean vs where to expect change. Candidate location: `docs/agentic-primitives.md` and primitive summary tables.
- **Deprecation policy** — document how primitive semantics or vocabulary can change without breaking users. Versioned per primitive, with migration notes. Pairs with SemVer-ish framework versioning in GOVERNANCE.md.
- **Citation format standard** — canonical citation format ("AGF v0.X.X, Primitive #N (Name)"). Add to README + site header + site footer. Makes AGF discoverable and standardizes how external docs reference it.
- **Reference implementations** — working code demonstrating primitives. Tool Gate MVP (for Primitive #8) is the natural starter — partially scoped already. Separate repo or subdir; Apache-2.0 or MIT license (not CC, which is docs-only). Shifts AGF from doc-only to doc+code, much harder to dismiss.
- **Challenge ledger** — public list of open challenges, counter-arguments, unresolved debates (`docs/challenges.md` or similar). Signals intellectual honesty — deliberately visible "we don't have all the answers."

### Tooling refinement — release infrastructure (NEW 2026-04-23, from findings ledger)

Residual tooling items. MI-F03/F04/F05 shipped in commit `3afefb4` (pre-push hook activation surfaced them as release-blockers); validated 2026-04-24. F06 and F07 remain.

- **MI-F06: `preflight.sh` blocks on untracked files** — treats `git status` output uniformly, failing on intentional in-flight workspace files. Fix: distinguish modified-tracked (block) from untracked (warn + continue). Align with conventional pre-commit behavior.
- **MI-F07: markdownlint content hygiene pass** — 108 residual errors after MI-F02 config fix. Breakdown: MD032 blanks-around-lists (45), MD013 long prose (42), MD040 missing code-fence languages (11), MD022/031/024 minor. Editorial pass at next content sweep; pair with G5-F18 (slogan density).

### Queue dependencies (from `.private/change-queue.md`)
- ~~Q1: Governance Decision Record (GDR)~~ **PROMOTED 2026-04-22** as DECISIONS.md #8 + #9 + `docs/governance-decision-record.md` + `docs/schemas/gdr.yaml`. Update `.private/change-queue.md` to reflect.
- Q2: Agent Harness Concept — Needs scoping (older)
- Q3: AGF Tool Governance — domain application (older, reviewed) — **Now unblocked by Q1 promotion.** Tool Gate is the first reference application for the GDR primitive. Ready for promotion when prioritized.
- Q4: Taxonomy Updates — Ready for review (older)
- ~~Q5: Relationship to Frameworks~~ **PROMOTED 2026-04-21** as `docs/relationship-to-frameworks.md` (commit `0e04172`).

### ~~Diagram orphan triage~~ — RESOLVED 2026-12-16 (partial)

Four superseded numbered originals (`diagrams/1_rings_model.png`, `2_deployment_modes.png`, `4_composition_patterns.png`, `5_multi_agent_coordination.png`) deleted from `diagrams/` in v0.4.0 (preserved in git history). `diagrams/multi-agent-coordination.png` kept intact as it remains mirrored under `agf-docs/public/diagrams/`.

### Future / low priority (NEW 2026-04-22)
- ISO 42001 clause verification — confirm Clauses 7.5 + 9.3 against official ISO text (paywalled). High-confidence based on Annex SL but not independently verified during GDR doc Standards section drafting. Soften citations if numbers are wrong.
- RDG → GDR export format specification in `docs/decision-intelligence.md` (P2) — document how the RDG's Final Decision + Approval nodes serialize to a GDR
- GDR retention and integrity policy template (P3) — operationalization helper aligned with EU AI Act Art. 12 retention requirements
- Second Codex review pattern documented — use review-loop pattern (round 1 → revise → round 2 → revise → commit) for high-stakes framework promotions; round 2 caught real defects round 1 missed
