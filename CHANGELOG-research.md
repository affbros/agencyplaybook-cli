# Changelog — apb-gads-researcher

All notable changes to `apb-gads-researcher` (the read-only Google Ads history,
market and opportunity workbench; `historical-alpha-001`) are documented here.

This is a **separate release line** from `apb` (`CHANGELOG.md`, tags `v*`) and
`apb-gads` (`CHANGELOG-gads.md`, tags `gads-v*`). `apb-gads-researcher` ships
on its own `0.1.x` version line with tags `gads-research-v*`
(`.github/workflows/release-research.yml`), mirroring `apb-gads`'s pattern —
see `rust/gads/crates/ads-research/Cargo.toml`.

Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [0.4.1] — 2026-12-07

Google Ads API **v26** pin. The researcher shares `ads-core` with `apb-gads`, so it follows the same
default (`config.api_version()` is now `v26`); a `--config` yaml that sets `api_version:` keeps its
value. No command, flag or output field changed. Verified on the Google test child: `inspect` and a
bounded `extract --months 2 --monthly-years 1` (all 37 datasets, exit 0) on v26. A default-depth
`extract` on the sandbox was stopped by the operator after ~60 min (runtime, not an error: 16 datasets
done with zero errors). The v25-vs-v26 schema diff found no removed or retyped field in any
dataset the extractor pulls. v26 adds `ConversionActionCategory.MESSAGE_LEAD`; it is not a rung of the
conversion-basis ladder yet (see `rust/gads/docs/tasks/2026-12-v26-delta.md`). No tag pushed with this
release (version prep only).

## [0.4.0] — 2026-09-30

`conversion-basis-001` (sprints cb-01 through cb-06): conversion figures are now computed on an
explicit, reported **basis** instead of Google's raw primary-set count, which accounts that mark
micro-events (page views, engagement) as primary inflate. No tag pushed with this release
(docs/version prep only). **Deploy order:** ship this researcher before the SPA "Count conversions
as" selector is promoted; a run that sets a basis against an older researcher fails loud
(`researcher_outdated`).

- **Conversion-quality guard** — `report` detects an unreliable conversion basis (page-view share
  of conversions >= 0.50, an active month with conversions/clicks > 1.0, or mostly zero-value
  conversions when value-bearing ones exist). When it fires, conversion-based sections are skipped
  with the typed reason `conversion_basis_unreliable` (spend/clicks/impressions stay); the
  data-sufficiency panel gains `conversion_breakdown` and `conversion_basis_check`. Thresholds are
  overridable with `report --guard-page-view-share` and `--guard-max-cvr` and recorded in the
  report and run params.
- **Per-action companion datasets** — `extract` collects a `<name>_conv` companion for 15
  datasets (same keys, tier and window as the parent, plus `segments.conversion_action` and
  category). A committed support matrix records what Google accepts; the creative asset view is
  unsupported and reported `not_available_for_basis`. `extract --resume` back-fills companions
  without re-pulling parents.
- **`--conversion-basis`** — global flag: Google conversion-action categories and/or numeric
  action ids. Default `auto` is the category ladder **Purchase → leads/sign-up → Add To Cart →
  Begin Checkout**, never Page View; the first rung with a conversion in the window wins.
- **One shared accessor** — `conversions::BasisReader` serves every analysis (`analyze
  regimes|decline|compare|readiness`, `waste`, `geo`, `qs`, `audiences`, `intents`, `creative`,
  `opportunities`, `expand` history priors) and the report battery, so all sections agree.
- **Basis labels** — the report header states the basis and why; Conv / CPA / CVR / ROAS columns,
  KPIs and chart headings carry it (`Conv (Purchase)`); `report.json -> data.conversion_basis`
  holds the resolved basis, per-dataset availability, guard verdicts and reconciliation.
- **Reconciliation** — per-dataset basis totals are checked against the account-level basis
  total: campaign-grain datasets must match (1% / 0.5 conversion floor); partial Google views (ad
  group, search term, geo, demographics) must not exceed it and report `coverage_ratio`. A basis
  that holds every primary action (a single-primary-action account) reports `pass` with
  `pass_through: true` instead of `not_applicable`.
- **Direction** — a `fix_conversion_basis` move when the raw primary set trips the guard but the
  basis is clean (report figures are unaffected; Google's own counts and bidding signals are
  inflated). **Expand** history priors now read through the basis.
- **Fixed:** step-level `conversion_basis` blocks (intents, qs, audiences, creative, waste, geo)
  now say `default_ladder` (rung and reason) when the report resolved the default ladder, instead
  of claiming an explicit `--conversion-basis`.
- **New typed reason** `not_available_for_basis` alongside `conversion_basis_unreliable`; both
  listed in `report --help`.
- **Server** (apb-api, not the binary): run/estimate param `conversion_basis` and
  `GET /api/v1/gads/research/conversion-actions`.

## [0.3.0] — 2026-09-28

`research-parity-001` (sprints rp-01 through rp-09b): extract coverage and the FA/import
parity gaps it exposed, plus the server-side run budget and report presentation this
version's SaaS surface depends on. No tag pushed with this release (docs/version prep only,
P-R13).

- **Extract coverage** — `extract` now pulls the recent window (≤37 months) for keyword,
  age/gender/income/parental/audience datasets in addition to years 4–11 (disjoint month
  chunks, never double-counted), and registers `campaign`, `campaign_device`,
  `adgroup_device` and `conv_action` performance datasets under the same names/columns the
  FA importer writes, so analyses that read them (at-a-glance, regimes, economics, qs,
  audiences) work unchanged on an extract-only workspace. `extract --resume` back-fills
  only the newly registered datasets/windows on an existing workspace.
- **Ads + creative** — `extract` writes ad-level `ads` metrics (clicks, impressions, cost,
  conversions, value by ad × period) and an `ads_all` text snapshot; the `creative` section
  is `ok` on an extract-only workspace, spend tying to campaign spend within 2%.
- **Structure snapshots in extract** — campaign settings/criteria, ad groups, keywords,
  shared sets and negatives are now registered as Snapshot chunks (importer-identical
  names/columns), so readiness/expand/plan/report inputs are present on an extract-only
  workspace, not just an imported one.
- **Fixed — waste evidence:** `waste` now cites every emitted number, including
  below-threshold aggregates that used to be silently uncited; new regression tests for
  empty and all-below-threshold inputs.
- **Real competitor discovery** — with zero known competitors, `report --competitors
  known+discovered` (and `landscape`) runs discovery seeded from search terms and keywords
  (expansion seeds when history is thin), filters platforms, and produces discovered
  domains with landscape rows; spend recorded and capped.
- **Data-sufficiency panel + typed section reasons** — every report opens with a
  data-sufficiency panel (active months, spend, conversions, rows per dataset, coverage
  window), evidence-cited, in HTML and JSON; when campaign data is absent every panel field
  falls back consistently to search-term data and is labelled with its source
  (`*_source = campaigns|search_terms`) instead of going self-contradictory.
- **Direction section** — a new evidence-cited report section with rich and sparse modes
  (thresholds on read conversions / clicks), a budget formula, and typed reasons for why a
  section is sparse.
- **Branded report header** — the HTML report template embeds the AgencyPlaybook logo,
  CSP-safe (no external asset fetch).
- **`report --with-planner` / `--planner-customer`** — forwards the report to the Planner
  pipeline, with an explicit customer override for accounts whose own Keyword Planner
  access is disabled (sandbox fallback).
- **Fixed — target forwarding:** `report` now forwards `--target-cpa`/`--target-roas` into
  its `expand` step; previously `expand` refused with `NoTarget` on runs that had explicit
  targets set only at the report level.
- **Fixed — import double-count:** import workspaces no longer tile weekly + monthly
  campaign tiers as if the ranges never overlapped; the data-sufficiency and
  account-at-a-glance readers now de-duplicate the overlapping months, so spend/conversions
  match true totals instead of coming out ~1.99×.
- **Fixed — decline/regimes monthly fallback:** `analyze decline` and `analyze regimes` fall
  back to the monthly `campaign` tier when the only analysable run is monthly-grain (a
  dormant account's history previously refused with a misleading "history has 0 runs").
- **Fixed — quality detector week/month grain:** the data-quality detector now flags
  week- and month-grain value glitches, not only the tier it originally shipped against.
- **Fixed — expand spend accounting:** the `expand` step's reported `spent_usd` now equals
  metered spend (previously always reported the remaining cap regardless of actual network
  calls).
- **Keywords truncation fallback:** the `keywords` structure snapshot falls back to a
  per-campaign/paged pull when the single-query pull would truncate past its row cap.
- **`extract --resume` back-fill:** correctly re-splits a `keywords` "all" chunk recorded as
  truncated by an older build.
- **SaaS API (`apb-api`)** — `POST /gads/research/runs` and `POST /gads/research/estimate`
  take an operator-specified `max_cost_usd` (required when a paid step — market,
  competitors or expand — is on), bounded only by the tenant's monthly
  `tenants.market_budget_usd` for platform-key runs and unbounded by code for BYO
  DataForSEO logins; `/estimate` adds `remaining_budget_usd` and
  `exceeds_remaining_budget` so the Start dialog can warn before a run refuses itself. A
  no-params server run for an account with no conversions in the trailing 90 days derives
  targets from a longer/lifetime window instead of refusing (`params.server.target_history_window`
  records which window was used).

## [0.2.0] — 2026-09-27

`research-expansion-001` (sprints rx-00 through rx-18): the researcher grows a full
report/expand/quality/landscape pipeline, resilient market data, a plans/experiments
lifecycle, and the SaaS API/MCP surface that runs it server-side.

- **`report`** — new top-level command: battery orchestration into a single JSON bundle
  (`report.json` + `manifest.json`) with auto decline windows and a plan-validation hook,
  plus an HTML render of the same data (deterministic template). Depth is tunable via
  `--rows-per-domain`, `--max-domains`, `--serp-sample`, `--expansion-cap`, all threaded
  through to the landscape and expansion steps (and to the SPA's expansion-cap default).
- **`expand`** — new top-level command: keyword expansion across sources S1–S7 with
  filters, an expected-CVR prior and tiers, and named themes; cache-aware preflight with
  `spent_usd` accounting.
- **`quality`** — new top-level command: workspace-level data-quality detector with a
  `--clean-anomalies` rule, recorded on the workspace.
- **`competitors`** — landscape analyses (organic+paid footprint, trend, ranked keywords,
  overlap/gap, share of voice, ad wall, landing pages, comparison intent); `analyze`
  without an explicit domain now falls back to your added domains, then discovered
  domains by score, excluding platforms the discover filter drops.
- **Market resilience** — `landscape` survives per-call DataForSEO task errors instead of
  failing the whole run; `--market-backend direct|proxy|auto` lets direct DataForSEO calls
  work even with `APB_API_KEY` set (needed for the SaaS proxy path); a `--planner-customer`
  fallback and a verified live Google Keyword Planner leg; `market refresh --scope
  opportunities` now actually prices the stored opportunities (previously skipped every
  term matching its own cluster id).
- **`plan`** — expansion test ad groups (15% cap, own rules), conquesting opt-in
  (trademark note), multi-opportunity and multi-ad-group `brief.yaml` structures for
  expansion/conquesting/combined plans; target ROAS carried through to experiment
  kill/scale thresholds and bidding-strategy text; RSA headlines/descriptions
  de-duplicated post-truncation; prohibited intent clusters (payday/title/pawn loans)
  rejected with `policy_blocked` instead of silently emitted.
- **Fixed — competitors evidence (X-R22):** `competitors add`, `competitors remove` and
  `competitors list` referenced stored discovery evidence ids without re-emitting the
  evidence records themselves, so downstream consumers saw dangling citations that failed
  `evidence::validate()`. All three now present the stored discovery evidence as proper
  references alongside the citing ids (committed on main 2026-09-26 as `0608ee64`,
  unreleased until this version).
- **SaaS API (`apb-api`)** — `research_runs`/`research_reports` (migration 040),
  `tenant_competitors` (041), `research_experiments` (042), `competitor_snapshots` (043);
  20+ `/api/v1/gads/research/*` routes (run/report lifecycle, cancel, cost estimate,
  discovered-competitor summaries, opportunities→plan-build→enable, experiments,
  opt-in weekly competitor monitoring + alerts) behind the new `read:research`
  Pro+/Google-add-on scope, per-tenant workspace isolation, a subprocess queue/runner
  with memory (`RESEARCH_MAX_RSS_MB`) and concurrency (`RESEARCH_MAX_CONCURRENT`) limits,
  and a platform-admin metadata-only listing.
- **MCP** — `gads_research_report` (start/get), `gads_research_competitors`
  (list/add/remove), `gads_research_build_plan`, `gads_research_experiments` tools; SPA
  Research UI (list, sandboxed report viewer, start dialog with live cost estimate,
  re-run, compare, download) and a Settings → Competitors panel.

## [0.1.4] — 2026-09-25

- Policy: intent clusters about payday / title / pawn loans (prohibited by Google Ads in the US) are rejected with `policy_blocked` (visible in `rejected_alternatives` with the matched rule, `n_policy_blocked`); `plan` refuses them with exit 3, and never emits a keyword its own negatives would block.
- `competitors analyze` without a domain picks your added domains, then discovered domains by score, excluding platforms the discover filter drops.
- ROAS plans: target ROAS carried from `--target-roas`, experiment kill/scale thresholds in ROAS terms, and text that matches the spec's bidding strategy.

## [0.1.3] — 2026-09-25

- `plan`: RSA headlines and descriptions are de-duplicated (case-insensitively) after they are fitted to length; truncation could make two seeds identical, which `apb-gads recipe build` rejects (`rsa_headline_unique`).

## [0.1.2] — 2026-09-25

- `market refresh --scope opportunities` priced nothing on real workspaces: it skipped every label equal to its cluster id, but the cluster id is the representative search term. It now enriches those terms.

## [0.1.1] — 2026-09-25

Fixes from the first full real-account run of 0.1.0.

- `plan`: intent-cluster, device and hour opportunities now get the account's historically targeted, policy-permitted geos (previously none, so `apb-gads recipe build` rejected them with `geo_required`). Keywords and headlines come from the account's mined search terms; campaign names use readable labels instead of raw ids.
- `opportunities`: each opportunity appears once (duplicates across grain tiers are merged; `n_duplicates_merged`). Conversion value now flows into segment ROAS (it was always 0). New `--target-roas` (also on `economics` and `analyze readiness`). The market block reads fresh cached DataForSEO data without needing credentials.
- `analyze readiness`: checks the workspace's own account instead of the SaaS default, reads what it can from the workspace, and reports `not_assessed` instead of `ok` when there is no data.
- `market refresh`: the cost estimate now matches what DataForSEO charges and the cap is enforced after every call; new `--scope opportunities` prices the stored opportunities' terms.
- `competitors discover`: requests organic and paid results, parses the real response shape, filters out platforms/marketplaces/government/encyclopedia/social/news domains (`n_filtered`), and every candidate cites valid evidence.
- `explain` / `opportunity` / `plan` given a rejected-candidate key explain that only confirmed opportunities have ids.
- `--config` help text: `APB_API_KEY` is still required for entitlement on public builds.

## [0.1.0] — 2026-09-25

First public release of `apb-gads-researcher` (historical-alpha-001, 31 sprints).
Note: `market` via the SaaS proxy requires the `/gads/market/*` API rollout; local DataForSEO credentials work now.

- `rust/gads/docs/researcher/` — the complete `--help`-derived CLI reference,
  generated by `rust/gads/scripts/gen_researcher_docs.py` (19 pages: README +
  18 top-level commands, 28 leaf commands total). `--check` drift mode wired
  into `.github/workflows/gads-quality.yml` as a hard gate.
- `.github/workflows/release-research.yml` added (copy of `release-gads.yml`,
  tag prefix `gads-research-v*`, binary `apb-gads-researcher`) — **not yet
  tagged**; no `gads-research-v*` tag has been pushed.

No tagged release yet. The crate (`ads-research`, `apb-gads-researcher`
binary) has shipped incrementally across `historical-alpha-001` sprints
ha-01 through ha-19 without a version bump; the first tagged release will
open this file's first dated entry.
