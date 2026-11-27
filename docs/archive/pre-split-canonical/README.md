# Pre-Split Canonical Archive (2026-11-27)

Archived untouched under **Decision #13** (`DECISIONS.md`), which retired `agf-docs/scripts/sync-content.sh` and established split single-source-of-truth ownership:

- **`agf-docs/content/docs/**.mdx`** is now the sole canonical home for living site content (Start Here, Source Guide, playbooks, overview proposals, role profiles, transparency).
- **`docs/*.md`** and **`docs/schemas/`** remain canonical for deep reference specifications (`agentic-primitives.md`, `governance-decision-record.md`, `schemas/gdr.yaml`, `agentic-governance-framework.md`, `decision-intelligence.md`, `agentic-observability.md`, `shared-vocabulary.md`, `relationship-to-frameworks.md`, `cross-concept-relationship.md`, `agf-reference-architecture.md`, `agf-primer.md`), plus governance/operations artifacts (`baseline/`, `operations/`, `reviews/`, `findings-ledger.md`).

## Inventory: Sections Present in These Earlier Drafts but Not on the Site MDX

These files are **longer earlier markdown drafts** (464–590 lines per profile vs. 190–375 lines in site MDX), not byte-for-byte duplicates. Preserved untouched for history and selective promotion — do **not** treat them as live canonical sources:

| Archived file | Notable sections absent from current site MDX |
|---|---|
| `profiles/security-profile.md` (590 lines) | OWASP MCP Top 10 table, Agent Environment as Attack Surface, MITRE ATLAS Alignment, **Red Team Scenarios (3 worked chains)**, **Incident Response Playbook Structure (`PB-01`–`PB-08`)**, Security Primitives Reference, Known Limitations & Open Questions. |
| `profiles/grc-profile.md` (469 lines) | Data Governance & Privacy, Risk Classification & Ring Activation decision tree, GRC Primitives Reference. *(Note: Control Crosswalks were restored to `agf-docs/content/docs/profiles/grc.mdx` on 2026-11-27.)* |
| `profiles/platform-profile.md` (464 lines) | Multi-Agent Coordination, Platform Primitives Reference. |
| `profiles/ai-engineering-profile.md` (543 lines) | Trust Ladders walkthrough, Environment Optimization Loop, Existing Work reading/tools list. |
| `profiles/observability-profile.md` (502 lines) | Known Limitations & Operational Realities, Observability Primitives Reference. |
| `white-papers/rings-model.md`, `trust-ladders.md` | Original long-form standalone white-paper drafts superseded by `agf-docs/content/docs/overview/{rings-model,trust-ladders}.mdx`. |
