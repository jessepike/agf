# AGF — Agentic Governance Framework

Reference architecture and operating model for organizations governing agentic systems. Synthesizes NIST, OWASP, CSA, ISO, EU AI Act, OpenTelemetry, and academic research into a coherent playbook.

**Version:** v0.2.0 (shipped 2026-04-22)
**License:** CC BY 4.0 (docs); Apache-2.0/MIT for any reference implementations
**Governance:** BDFL (Jesse Pike, sole maintainer). See `GOVERNANCE.md`.
**Published site:** agf.jessepike.dev

---

## Start here

This root `CLAUDE.md` is the only authoritative instruction file. The gitignored `.claude/CLAUDE.md` just points back here.

On session start, read in order: `status.md` (current state, kept short), the newest file in `docs/baseline/`, `BACKLOG.md`, and `lessons.md`. Then read `docs/agf-primer.md` for the framework in brief. Read `intent.md` before any content work. For where things live and how the site gets published, see `docs/operations/estate-map.md`.

**This repository is public on GitHub.** Commercial, client, employer, and strategy material goes in `.private/` only, and is indexed in `.private/estate-index.md`. `.private/` exists only on this Mac.

**Every push to `main` deploys the live site.** There is no staging step.

## Key locations

| Area | Path | Purpose |
|---|---|---|
| Framework deep specs | `docs/` | Deep canonical specs (`agentic-primitives.md`, `governance-decision-record.md`, `schemas/gdr.yaml`, operating model, capability layers, vocabulary) |
| Baselines | `docs/baseline/` | Dated current-state baselines |
| Estate map | `docs/operations/estate-map.md` | How the repo, GitHub, Vercel, the site, and related folders connect |
| Research (public) | `research/YYYY-MM/` | Dated research passes |
| Archive | `docs/archive/` | Retired context files and pre-split `docs/profiles/` & `docs/white-papers/` drafts |
| Decision log | `DECISIONS.md` | Architectural decisions; every substantive change logs here |
| Changelog | `CHANGELOG.md` | Keep-a-Changelog per release |
| Diagrams | `diagrams/` | Architecture diagrams + `DIAGRAM-SPECS.md` |
| Site & living docs | `agf-docs/content/docs/` | Canonical home for Start Here, Source Guide, playbooks, overview proposals, role profiles, and transparency pages |
| Intent (sacred) | `intent.md` | North star. Do not auto-edit; surface proposed changes for Jesse |
| Backlog | `BACKLOG.md` | Prioritized work queue |
| Status | `status.md` | Current state only; history goes to `docs/archive/` |
| Lessons | `lessons.md` | Hot buffer of session insights |
| Private drafts | `.private/drafts/` | Proposals awaiting Jesse's decision |
| Change queue | `.private/change-queue.md` | Concepts workshopped privately, queued for promotion to public docs |
| Voice guide | `.private/voice.md` | Read before writing or revising framework content |
| Private research | `.private/research/` | Source extractions and raw research media (large, local only) |

**Single-source-of-truth boundary (Decision #13):** Edit living site content (`Start Here`, `Source Guide`, playbooks, overview proposals, role profiles, transparency) directly in `agf-docs/content/docs/**.mdx` — do not create duplicate `.md` twins under `docs/`. Edit deep specifications (`agentic-primitives.md`, `governance-decision-record.md`, `schemas/gdr.yaml`, `agentic-governance-framework.md`, `decision-intelligence.md`, `agentic-observability.md`, `shared-vocabulary.md`, `relationship-to-frameworks.md`) in `docs/`; their short site entry points under `agf-docs/content/docs/reference/` and `resources/` summarize and link to them. `docs/agentic-primitives.md` is about 200 KB, so read it by section.

## Release + review infrastructure

| Doc | Purpose |
|---|---|
| `docs/tooling-guide.md` | Scripts (`bin/`), pre-push hook, agf-architect agent, release skill — with sanity tests |
| `docs/release-playbook.md` | 5-stage release pipeline philosophy + per-stage detail + rollback |
| `docs/reviews/README.md` | Review ingest format, scoring rubric, confidence gradient |
| `docs/reviews/` | Verbatim reviews (external, internal, peer) — one file per review |
| `docs/findings-ledger.md` | Cross-review findings ledger with F-IDs, state, validation |

## Confidence gradient (dogfood discipline)

AGF's own vocabulary applied to both content claims AND review findings:

- **Established** — clear evidence; multiple sources would agree
- **Informed** — our synthesis; single-source; plausible but unverified at scale
- **Open** — flagged but speculative; needs investigation

Apply to: claims in canonical docs, findings in the ledger, crosswalk assertions. If you can't label it confidently, say so rather than asserting.

## Scoring rubric (reviews + validation)

Eight dimensions, 0–10 each. Baseline: v0.2.0 at 5.1/10 avg (GPT-5.4 review 2026-04-23).

Clarity · Coherence · Defensibility · Differentiation · Actionability · Credibility · Public Readiness · Mechanical Integrity

Full rubric + baseline in `docs/reviews/README.md`.

## Agent routing

| Task | Agent |
|---|---|
| Framework/vocabulary/primitive deep-dive or review | `agf-architect` (launch: `claude-agf-architect`) |
| Cross-framework crosswalk question | `agf-architect` — reads `docs/crosswalks/` when present |
| Release pipeline | `/agf-release` skill (spawns agf-architect as Stage 2 reviewer) |
| Content production (blog, social, Substack) | pike-acm (Campaign 03 + Drafter) — not this repo |
| GTM / positioning / market messaging | CMO portfolio agent |
| Product strategy decisions | CPO portfolio agent |
| Portfolio-wide security | CISO portfolio agent |

## Commit conventions

- Conventional commits: `type(scope): description`
- **F-ID references** in commit body when addressing findings: `Closes G5-F01.` or `Related: G5-F03 (partial).`
- **DECISIONS.md entry** required for: new primitive, vocabulary change, primitive semantic change, novel framing, architectural repositioning
- **CHANGELOG.md entry** required for any release (Added / Changed / Removed / Fixed)
- Never commit `.private/research/` extractions without explicit direction
- **Who the commit is from** (set 2026-11-10): a commit an agent makes on its own, for pre-approved or low-risk work, is authored and committed as `Claude <noreply@anthropic.com>`. A change Jesse reviews and approves is committed as `Jesse Pike <jp@jessepike.dev>`. Agents do not commit under Jesse's name or email.

## Project constraints

- Published reference architecture — content changes are editorial decisions, not code changes
- All factual claims must be substantiable with cited sources OR carry an explicit confidence label
- Time-sensitive claims need dated sources (per G5-F20 pattern)
- `intent.md` is sacred — surface proposed language for Jesse decision, don't auto-edit
- Content production happens via pike-acm (Campaign 03), not directly in this repo

## Release pipeline (high-level)

```
Preflight → Sync+Lint → Build → Tag+Publish → Smoke
```

Details in `docs/release-playbook.md`. **Three automation layers:** (1) `/agf-release` skill — proactive full pipeline with agent review. (2) Pre-push hook — local lint/links/build, **requires one-time activation per clone:** `git config core.hooksPath .githooks`. (3) GitHub Actions `smoke.yml` — post-deploy smoke on every push to `main`, catches production-only failures.

## When something new arrives

- **External review** → `docs/reviews/YYYY-MM-DD-<reviewer>.md` (verbatim) + findings extracted to `docs/findings-ledger.md` with `<prefix>-F##` IDs
- **New primitive / decision** → canonical doc in `docs/` + `DECISIONS.md` entry + `CHANGELOG.md` entry + MDX sync to `agf-docs/content/docs/`
- **New diagram** → `diagrams/` + spec in `DIAGRAM-SPECS.md` + `bin/sync-to-site.sh` mirrors to `agf-docs/public/diagrams/`

See `docs/tooling-guide.md` for the operational reference.
