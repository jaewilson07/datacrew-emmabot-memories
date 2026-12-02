---
description: rss-feed-factory trigger.dev feed Sweep — where the Feed Registry actually lives (infra-cubby, NOT the code repo), deploy-bakes-registry so feed changes need a redeploy, the gated mdrag provider-watch mirror (mdrag#2897), and the domo-docs-hub feed's path_filter.
---
# rss-feed-factory (trigger.dev feed Sweep)

Weekly Sweep over a Feed Registry — watch sources → mdrag annotations → Concept_Proposals → proposed-by-ai GitHub issues for triage. Born 2026-10-12 grill session (Jae + IdrisBot).

## Where things actually live (verified 2026-12-01 — I got this wrong once)

- **Code:** `jaewilson07/rss-feed-factory` (`~/GitHub/rss-feed-factory`), deployed to self-hosted trigger.dev at `triggers.datacrew.space` (v4).
- **Feed Registry = `infra-cubby/apps/rss-feed-factory/feeds.yaml`** — NOT in the code repo. Moved there in the registry-moves-to-infra-cubby PR (Oct 2026); the code repo's old root `feeds.yaml` was deleted in that era (commit ecfc524 "Feed Registry and IaC record move to infra-cubby"). Edit the infra-cubby copy.
- **A feed change goes live only on redeploy** — the registry is baked into the trigger build: `infisical run --env=prod --path=/rss-feed-factory -- apps/rss-feed-factory/deploy.sh` (Infisical path `/rss-feed-factory`, needs TRIGGER_PAT). Validate-only: `deploy.sh --validate-only` (runs the code's own loader, `npm run validate:registry`).
- **Dual registry source (issue #72/#73, Nov 2026):** Sweep reads Feeds from `FEED_REGISTRY_SOURCE=file` (default, what prod runs) or `mdrag` (provider watches = mdrag SavedSearches at `GET /api/v1/saved-searches/provider-watches`). The file→mdrag mirror import (`npm run import:feeds`) is **gated**: `HELD_BACK_MARKER` is empty on purpose, refuses to run until mdrag#2897 lands (else watches are double-collectable by factory + mdrag scheduler). So the file is the single source of truth; parity check = `npm run parity:feeds`.

## Domains I know

- **domo-docs-hub feed (Feed #2):** commits Atom on `DomoApps/domo-documentation-hub` main, watermark = commit SHA, `path_filter` = portal/**, s/article/**, kb-release-notes/**, kb-release-notes-external/** (added 2026-12-01, PR infra-cubby#566, Jae DM 1796157159.309179), docs.json, openapi/** → collection `6a34c922...` (domo-official-docs). 144 in-scope commits/30d as of 2026-12-01.
- Monitor adapters: youtube (channel Atom), github (commits Atom + path_filter via commit API), sitemap (lastmod-sorted urlset). New source = one adapter in `src/monitors/`.
- ADRs in `docs/adr/` (0001–0013); ADR 0010 = authoritative sync moves to mdrag Providers, factory keeps scope/schedule/detection.
- Untracked `scripts/` in local checkout (merge-domo-collections.py etc.) — not mine to commit.

## Validation gotcha

Local checkout may be behind origin/main and missing `tsx` — `npm i -D tsx` to run `npm run validate:registry -- <path>` (REVERT the package.json change after — validator-only tooling).
