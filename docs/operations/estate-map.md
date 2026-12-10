# AGF Estate Map

**Last verified:** 2026-11-27

This page shows how the AGF source, GitHub, Vercel, the public site, and the local folders fit together. This repository is the single home for AGF. If anything below stops being true, fix this page in the same commit.

## The publishing chain

```
<repo-root>  (local working copy)
        │  git push
        ▼
github.com/jessepike/agf  (PUBLIC, default branch main)
        │  Vercel Git integration, every push to main
        ▼
Vercel project "agf"  (framework: Next.js, Node 24)
        │  builds agf-docs/ (Next.js + Fumadocs)
        ▼
https://agf.jessepike.dev  (production custom domain)
        │  after deploy
        ▼
.github/workflows/smoke.yml  (smoke test against agf.jessepike.dev)
```

- Production domains on the Vercel project are `agf.jessepike.dev` (custom, verified) and `agf-tau.vercel.app` (the Vercel default). Preview deployments are behind Vercel SSO. The custom domain is public.
- Every push to `main` is a production deploy. There is no staging step.
- The local pre-push hook (`.githooks/pre-push`, enabled with `git config core.hooksPath .githooks`) runs lint, link, and build checks before a push.
- `llms.txt` at the site root carries nearly the full doc set for machine readers.

## How content is owned inside the repo (Decision #13)

| Content class | Canonical home | How it publishes |
|---|---|---|
| Living site content (Start Here, Source Guide, playbooks, overview proposals, role profiles, transparency) | `agf-docs/content/docs/**.mdx` | Published directly by Next.js / Fumadocs (no `.md` twins under `docs/`) |
| Deep reference specs & schemas (`agentic-primitives.md`, `governance-decision-record.md`, `schemas/gdr.yaml`, operating model, capability layers, vocabulary) | `docs/*.md`, `docs/schemas/` | Concise web entry points in `agf-docs/content/docs/reference/` and `resources/` summarize and link to GitHub; drift monitored by `bin/drift-report.mjs` |
| Diagrams | `diagrams/*.png` | Mirrored to `agf-docs/public/diagrams/` via `bin/sync-to-site.sh` |
| Root governance logs | `CHANGELOG.md`, `DECISIONS.md`, `GOVERNANCE.md` | Summarized manually in `agf-docs/content/docs/transparency/` |

`agf-docs/scripts/sync-content.sh` was retired on 2026-11-27 (Decision #13). Only what is under `agf-docs/` is published on the site. Everything else in the repo is public on GitHub.

## What is in the repo

| Path | Tracked | What it is |
|---|---|---|
| `docs/` | yes | Canonical framework docs, profiles, white papers, reviews, findings ledger, GDR schema |
| `docs/baseline/` | yes | Dated current-state baselines |
| `docs/archive/` | yes | Retired context files kept for history |
| `docs/operations/` | yes | This map and other operating notes |
| `research/` | yes | Dated public research passes (for example `research/2026-10/`) |
| `diagrams/` | yes | Diagram sources and specs |
| `agf-docs/` | yes | The site (Next.js + Fumadocs) |
| `bin/`, `.githooks/`, `.github/` | yes | Release and check tooling |
| `docs/inbox/` | no (gitignored) | External PDFs and upstream repo clones used as research input (about 110 MB) |
| `data/` | no (gitignored) | Local knowledge-base and memory caches |
| `.private/` | no (gitignored) | Private drafts and raw research notes kept outside the public repository. |

## Related material outside this repo

Private operational workspaces, internal agent tooling, and commercial or client notes are maintained outside this public repository. The personal site at `jessepike.dev` links to AGF as a public project in a separate repository and deployment.
