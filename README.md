# AGF: Agentic Governance Framework

**A Practitioner's Map for Governing AI Agents — with Architectural Proposals for the Gaps**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Version: v0.4.0](https://img.shields.io/badge/Version-v0.4.0-teal.svg)](CHANGELOG.md)

AGF is a vendor- and consortium-neutral map across the leading agentic governance sources — NIST, OWASP, MITRE ATLAS, CSA, Secure Controls Framework (SCF), ISO, EU AI Act, Singapore IMDA, OpenTelemetry, IETF, OpenID, and MCP — written for security and risk leaders who are early in building an agent governance program. Where existing sources leave gaps, AGF offers clearly labeled architectural proposals — and under [Decision #15 (Graceful Relinquishment)](DECISIONS.md), explicitly cedes and retires bespoke specifics as institutional standards mature.

We do not replace these standards or compete with the bodies that publish them. We sort the pieces, show how they connect, and propose bridges where nothing exists yet.

**Live site (best reading experience):** [agf.jessepike.dev](https://agf.jessepike.dev)

---

## Quick Start

| If you are... | Start with... |
|--------------|---------------|
| New to governing AI agents | **[Start Here](agf-docs/content/docs/overview/start-here.mdx)** ([live](https://agf.jessepike.dev/docs/overview/start-here)) — pick your stage and get three actions |
| Looking up which source covers what | **[Source Guide](agf-docs/content/docs/reference/source-guide.mdx)** ([live](https://agf.jessepike.dev/docs/reference/source-guide)) — versions, dates, coverage, gaps, and the Decision #15 Relinquishment Matrix |
| Putting a floor in place | **[First 30 Days](agf-docs/content/docs/overview/first-30-days.mdx)** ([live](https://agf.jessepike.dev/docs/overview/first-30-days)) — four-week Minimum Viable Control plan |
| Seeing AGF tested on real patterns | **[Worked Example #1 (Batch Pipeline)](agf-docs/content/docs/overview/worked-example-smp.mdx)** & **[Worked Example #2 (Enterprise Decision Gate)](agf-docs/content/docs/overview/worked-example-enterprise-gate.mdx)** — candid scorecards + validated `GDR v1.1` receipts |
| A CISO or security architect | **[Security Profile](agf-docs/content/docs/profiles/security.mdx)** — threat modeling, OWASP mappings, three-level security |
| A platform engineer | **[Platform Profile](agf-docs/content/docs/profiles/platform.mdx)** — deployment modes, MCP integration, cost model |
| A compliance officer or auditor | **[GRC Profile](agf-docs/content/docs/profiles/grc.mdx)** — regulatory mappings, control crosswalks, maturity model |
| An AI engineer | **[AI Engineering Profile](agf-docs/content/docs/profiles/ai-engineering.mdx)** — primitives, composition patterns, checklists |
| An SRE or detection engineer | **[Observability Profile](agf-docs/content/docs/profiles/observability.mdx)** — event architecture, correlation rules, playbooks |

## Where AGF Proposes Something New

- **The Rings Model** — Four concurrent control loops (Execution → Verification → Governance → Learning) separating producer from verifier and preventing learning loops from self-enacting production changes.
- **Governance Decision Record (GDR)** — A canonical YAML/JSON record ([`docs/schemas/gdr.yaml`](docs/schemas/gdr.yaml)) for gate resolutions, release approvals, policy changes, and trust transitions — with approval expiry and context invalidation.
- **Trust Ladders** — Graduated, task-scoped runtime autonomy where trust builds slowly, degrades fast, and mandatory gates never relax.
- **19 Named Primitives** — Reusable governance patterns organized across the Rings and a cross-cutting fabric.

## Repository Structure

Content ownership follows [Decision #13](DECISIONS.md): living site pages live canonically in `agf-docs/content/docs/`; deep reference specifications, machine schemas, and governance records live in `docs/`.

```text
agf-docs/content/docs/            ← Living site content (canonical for agf.jessepike.dev)
  overview/                       ← Start Here, First 30 Days, Reference Walkthrough, Rings, Trust Ladders
  profiles/                       ← Security, Platform, GRC, AI Engineering, Observability
  reference/                      ← Source Guide + concise entry points to deep specs
  resources/                      ← Vocabulary, Diagrams, Standards Alignment
  transparency/                   ← Corrections, Decisions, Changelog, Roadmap, Contribute

docs/                             ← Deep specifications, schemas & repo operations
  agentic-primitives.md           ← Full 19-primitive catalog & Rings spec (~200 KB)
  governance-decision-record.md   ← GDR narrative spec
  schemas/gdr.yaml                ← GDR JSON Schema (draft-2020-12)
  agentic-governance-framework.md ← Top-level operating model
  agentic-observability.md        ← Capability layer: observability correlation
  decision-intelligence.md        ← Capability layer: governed decisions
  shared-vocabulary.md            ← Canonical terminology
  relationship-to-frameworks.md   ← Deep landscape analysis
  baseline/ · operations/ · reviews/ · findings-ledger.md

research/                         ← Dated public landscape research passes (e.g. research/2026-10/)
diagrams/                         ← Architecture diagrams + DIAGRAM-SPECS.md
```

## Philosophy

- **Humility before authority.** We synthesize, we don't decree. We acknowledge what came before.
- **Rigor before opinion.** Every claim is grounded in dated sources or clearly marked as a proposal.
- **Community > credit.** If this framework helps one organization build a safer agentic system, it has served its purpose.

Read the full philosophy and the four tests for judging AGF in [intent.md](intent.md).

## Contributing

We welcome challenges, evidence, proposals, and corrections. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines, or jump into [Discussions](https://github.com/jessepike/agf/discussions).

## Status

**Version:** v0.4.0 (see [CHANGELOG.md](CHANGELOG.md), [DECISIONS.md](DECISIONS.md), and [status.md](status.md)).

## License

[CC BY 4.0](LICENSE) for framework documentation; Apache-2.0 / MIT for reference implementations and tooling.

## About

AGF is developed and maintained by [Jesse Pike](https://jessepike.dev).
