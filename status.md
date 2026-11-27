---
updated: 2026-11-27
stage: operate (v0.2.0 published; D12 practitioner's map & D13 split ownership live)
---

# Status — AGF

Current state only. Keep this file under about 80 lines. Dated history from March to May 2026 is in `docs/archive/status-history-2026-03-to-05.md`. The full current-state baseline is `docs/baseline/2026-10-28-current-state.md`.

## Where things stand (2026-10-28)

AGF v0.2.0 is live at https://agf.jessepike.dev. The site matches `main` on GitHub. No content work has happened since 2026-05-02. Jesse started a new full-time role in late May and the project went dormant.

On 2026-10-28 the project restarted with three steps. The first is a cleanup and baseline, which is this session. The second is an October 2026 landscape research pass, which goes in `research/2026-10/`. The third is a future-state and roadmap conversation once the research is in.

Nobody outside Jesse is known to be using AGF. It has never been marketed. Treat it as a working reference architecture, not a production system.

On 2026-11-10 the future-state conversation was held. Jesse restated the purpose: AGF is a practitioner's map that stitches the leading sources together, bridges them, and fills or names gaps, for a security or risk leader who is early in building the program. `intent.md` has said this since March and now also names the reader and four tests for judging AGF. AGF is not parked.

## In flight

- Decision #12 was accepted on 2026-11-10 and is in `DECISIONS.md`. AGF is a practitioner's map across the agentic governance sources, with gap-fills. Scope stays agentic. The "Layer 0 substrate" wording of decision #4 is superseded.
- A "Start Here" page was added on 2026-11-10 and is the site's front door. Its versions, dates and counts were checked against the linked sources that day, then checked again by a separate reviewer, and the findings were fixed.
- Layer 0 wording was removed on 2026-11-10 from the site and from `docs/relationship-to-frameworks.md` and `docs/agf-primer.md`. A new diagram, `governance-landscape-map.png`, replaces the seven-layer image on the site. Other long documents under `docs/` may still say "substrate" in passing.
- Decision #13 was accepted on 2026-11-27 and is in `DECISIONS.md`. Living site content (`Start Here`, `Source Guide`, playbooks, overview proposals, role profiles, transparency) lives canonically in `agf-docs/content/docs/**.mdx`; deep reference specs and schemas live in `docs/`. `agf-docs/scripts/sync-content.sh` was retired, and longer earlier markdown drafts from `docs/profiles/` and `docs/white-papers/` were archived untouched under `docs/archive/pre-split-canonical/`.
- Phase 0 factual, schema, audit-integrity, and public/private cleanup landed on 2026-11-27 (verified by a cross-family council review using `claude-opus-5-5[1m]` and `gpt-6.2-astra`) and is being pushed to `main` alongside the 2026-11-10 D12 restart and the `v0.2.0` tag.
- The October 2026 landscape research is in `research/2026-10/`, with dated correction notes from 2026-11-10. A landscape and revival review dated 2026-11-10 is in `.private/reviews/`.
- Three older proposals are still undecided: the runtime integration contract (ten forks), the seven-layer stack clarification, and the intent and voice position, all in `.private/drafts/`. Decision #12 overtakes most of the second.

## Next

1. Run a Week-1 field trial of `Start Here` and `Source Guide` against the four tests in `intent.md` with 3–5 working security or risk leaders (using one concrete real-world decision task) before building new guides or crosswalks.
2. Publish a worked example: Security Market Pulse scored against the primitives, patterns only, limits and AGF misses stated. A draft scorecard is in the private `agf-applied` catalog.
3. Close the three older drafts (adopting the four aligned GDR/contract items and deferring the rest; retiring the RFC-2119 rewrite) once validated against field-trial or worked-example needs.
4. Refresh `docs/agf-primer.md` in full and add a clear dated posture banner to Layer 2 deep specs.

## Known housekeeping

- `.private/research/AAIF/` holds about 22 GB of MCP Dev Summit video (trimmed copies and session clips). It is gitignored and lives on this Mac only. The two untrimmed originals (about 12.5 GB) were deleted on 2026-11-10.
- Everything under `.private/` lives only on this Mac and has no backup through GitHub. See `docs/operations/estate-map.md` for what it holds.
- The repository is public. Never commit employer, client, or commercial strategy material outside `.private/`.
