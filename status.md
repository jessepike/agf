---
updated: 2026-12-16
stage: operate (v0.4.0 tagged & live at https://agf.jessepike.dev)
---

# Status — AGF

Current state only. Keep this file under about 80 lines. Dated history from March to May 2026 is in `docs/archive/status-history-2026-03-to-05.md`. The October restart baseline is `docs/baseline/2026-10-28-current-state.md`.

## Where things stand (2026-12-16)

AGF `v0.4.0` shipped on 2026-12-16 and is live at https://agf.jessepike.dev (matching `main` on GitHub). No external organizations are known to be using AGF yet; treat it as a working reference architecture and practitioner's map, not an externally validated standard.

Purpose (reconfirmed 2026-11-10 and sharpened 2026-12-16): AGF is a **practitioner's map** stitching institutional agentic governance sources together, filling seams only where standards have not yet converged, and **gracefully relinquishing** bespoke specifics as institutional bodies mature. `intent.md` remains sacred (never auto-edited) and defines the four tests for judging AGF.

## Shipped in v0.3.0 (2026-11-10 to 2026-11-30)

- **Decisions #12–#14:** Returned positioning to Practitioner's Map (retiring "Layer 0" and "Prescribes"); split single-source-of-truth ownership (`agf-docs/content/docs/**.mdx` for living site content, `docs/` for deep specs & `gdr.yaml`); adopted GDR schema v1.1 (non-terminal `deferred_pending`/`escalated_pending`, bounded `due_at` fallbacks, `expired_reason`, fail-closed defaults) and retired the May 2026 5-doc RFC-2119 rewrite.
- **Live site & playbooks:** Full 3-family baseline council audit across 32 live pages; two-layer sidebar IA (`Start Here`, `Source Guide`, `Runtime Control Crosswalk`, `First 30 Days`, `Bought Agents & Shadow Discovery`, `Incident Response & Kill Switches`, `Worked Example #1: Security Market Pulse`).

## Shipped in v0.4.0 (2026-12-16)

- **Decision #15 (Graceful Relinquishment & Institutional Ceding Policy):** Added to `DECISIONS.md` and `transparency/decisions.mdx`, paired with the 3-state **Relinquishment & Coverage Status Matrix** (`Ceded to Institutional Standard` / `Watch / Ready to Cede` / `Active Gap-Fill Proposal`) across all constructs and 19 primitives in `source-guide.mdx` and `docs/relationship-to-frameworks.md`.
- **External source refresh:** Added Secure Controls Framework (`SCF` `AAT` domain & `STRM`) and updated MITRE ATLAS (2026 `Agentic AI` techniques & `AML.M0037`/`AML.M0038`), IETF SCITT (`RFC 9943`), and OpenID SSF/CAEP 1.0 checks.
- **Worked Example #2 (`worked-example-enterprise-gate.mdx`):** Enterprise multi-party runtime decision gate (`R3` new-destination payment hold + 5-Line Human Challenge Card + urgent clinical pre-signed contingency override), backed by three JSON Schema Draft 2020-12 validated `GDR v1.1` receipts and explicit EU AI Act Art. 14/12, NIST AI RMF (`MANAGE 4.1`), and ISO/IEC 42001 (`A.6.2.6`, Clause `9.1`) mappings.
- **Drift scrub, primer sync, & cleanup:** Scrubbed pre-D12 / v0.2.0 notices across deep `docs/`, refreshed `docs/agf-primer.md`, and removed four superseded numbered orphan PNGs from `diagrams/`.

## Next

1. Run a cold field trial of https://agf.jessepike.dev against the four tests in `intent.md` with 3–5 working security or risk leaders (closes F33 external adoption proof), paired with a repeatable **AGF Gap & First-30-Days Diagnostic** workflow (`BACKLOG.md` #10).
2. Consider a `gdr.yaml` `1.2` enhancement if field adopters confirm sub-day `valid_until` timestamps and life-safety contingency guidance (surfaced by Worked Example #2).
3. Keep the public release-evolution cadence active on `jessepike.dev` for every minor release (`v0.4.0` post published 2026-12-16; `intent.md` updated 2026-12-16 with Jesse's approval).

## Known housekeeping

- `.private/research/AAIF/` holds about 22 GB of trimmed MCP Dev Summit video (gitignored, local Mac only).
- Everything under `.private/` lives only on this Mac with no GitHub backup (`docs/operations/estate-map.md`).
- The repository is public. Never commit employer, client, or commercial strategy material outside `.private/`.
