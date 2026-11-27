# AGF — Agentic Governance Framework (Codex mirror)

Mirror of `CLAUDE.md` — Codex reads this file. Keep content synchronized with CLAUDE.md.

---

Reference architecture and operating model for organizations governing agentic systems. Synthesizes NIST, OWASP, CSA, ISO, EU AI Act, OpenTelemetry, and academic research into a coherent playbook.

**Version:** v0.2.0 (shipped 2026-04-22)
**License:** CC BY 4.0 (docs); Apache-2.0/MIT for reference implementations
**Governance:** BDFL (Jesse Pike, sole maintainer). See `GOVERNANCE.md`.
**Published site:** agf.jessepike.dev

## Start here

On session start, read `status.md`, the newest file in `docs/baseline/`, `BACKLOG.md`, and `lessons.md`. `docs/operations/estate-map.md` explains how the repo, GitHub, Vercel, and the site connect.

This repository is public. Commercial, client, employer, and strategy material goes in `.private/` only. Every push to `main` deploys the live site.

## Key locations

| Area | Path |
|---|---|
| Framework deep specs | `docs/` |
| Baselines | `docs/baseline/` |
| Estate map | `docs/operations/estate-map.md` |
| Research (public, dated) | `research/YYYY-MM/` |
| Archive | `docs/archive/` |
| Decision log | `DECISIONS.md` |
| Changelog | `CHANGELOG.md` |
| Diagrams | `diagrams/` |
| Site & living docs (canonical for map, playbooks, profiles) | `agf-docs/content/docs/` |
| Backlog / status / lessons | `BACKLOG.md` / `status.md` / `lessons.md` |
| Tooling guide | `docs/tooling-guide.md` |
| Release playbook | `docs/release-playbook.md` |
| Reviews (verbatim) | `docs/reviews/` |
| Findings ledger | `docs/findings-ledger.md` |
| Intent (sacred — read-only for agents) | `intent.md` |

## Single-source-of-truth boundary (Decision #13)

- **`agf-docs/content/docs/**.mdx`** is canonical for living site content: Start Here, Source Guide, playbooks, overview proposals, role profiles, and transparency pages. Edit directly there; do not maintain `.md` twins under `docs/`.
- **`docs/`** is canonical for deep reference specifications (`agentic-primitives.md`, `governance-decision-record.md`, `schemas/gdr.yaml`, operating model, capability layers, vocabulary, relationship docs) plus governance/ops artifacts. Read `docs/agentic-primitives.md` (~200 KB) by section.

## Confidence gradient (applied to content and findings)

- **Established** — clear evidence, multiple sources agree
- **Informed** — single-source synthesis, plausible
- **Open** — speculative, needs investigation

## Scoring rubric

8 dimensions, 0–10 each. Baseline v0.2.0 at 5.1/10 avg. Dimensions:
Clarity, Coherence, Defensibility, Differentiation, Actionability, Credibility, Public Readiness, Mechanical Integrity.

Full spec: `docs/reviews/README.md`.

## Commit conventions

- Conventional commits format
- F-ID refs in body when addressing findings: `Closes G5-F01.`
- DECISIONS.md entry for: new primitive, vocab change, semantic change, novel framing, architectural repositioning
- CHANGELOG.md entry for any release
- Do not commit `.private/research/` without explicit direction
- Commit identity (set 2026-11-10): agent-initiated commits for pre-approved/low-risk work use `Claude <noreply@anthropic.com>`; changes Jesse reviews and approves use `Jesse Pike <jp@jessepike.dev>`. Agents do not commit under Jesse's name or email.

## Constraints

- Content changes = editorial decisions, not code
- Factual claims need sources OR confidence labels
- Time-sensitive claims need dated sources
- `intent.md` is sacred — do not auto-edit
- Content production happens via pike-acm, not this repo

## Release pipeline

`Preflight → Sync+Lint → Build → Tag+Publish → Smoke`. Details: `docs/release-playbook.md`. Three automation layers: `/agf-release` skill (proactive), pre-push hook (requires `git config core.hooksPath .githooks` per clone), GitHub Actions smoke (auto post-push on main).
