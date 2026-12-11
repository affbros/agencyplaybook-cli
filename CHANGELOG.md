# Changelog

All notable changes to the `apb` CLI binary distribution.

Format inspired by [Keep a Changelog](https://keepachangelog.com/). This file is mirrored to the public repo `affbros/agencyplaybook-cli` on every release tag.

## [Unreleased]

## [0.6.5] — 2026-12-11 (rename, re-describe and delete custom audiences)

Two commands added: 281 leaf commands across 42 domains.

### Added
- **`apb audience update --id <ID> [--name <TEXT>] [--description <TEXT>]`** (API `PATCH /api/v1/audiences/:id`): rename and/or re-describe a custom audience. Only the fields given are sent (`POST /{audience_id}`); at least one is required, an empty `--name` is rejected (Meta requires a name), and `--description ""` clears the description. The dry run makes no network call; after `--execute` the audience is read back uncached (`id`, `name`, `description`) — Meta can serve the old value for a moment, so the readback is retried up to 3 times and flagged `readback_lagging` if it never catches up. Scope `write:campaigns`.
- **`apb audience delete --id <ID> --execute --confirm-destructive`** (API `DELETE /api/v1/audiences/:id?execute=&confirm_destructive=`): hard-delete a custom audience (`DELETE /{audience_id}`). Irreversible — lookalikes built from it stop updating and ad sets using it lose it. `--confirm-destructive` is required; without `--execute` the preview reads the audience (name, subtype, approximate size) so you can see what would be deleted. Scope `write:campaigns`.

## [0.6.4] — 2026-12-11 (pre-hashed customer lists + lookalike ranges)

No CLI command was added or removed (279 leaf commands across 42 domains). New flag: `--pre-hashed` on `audience users-add` / `users-remove`.

### Fixed
- **Lookalike ranges work on Meta v27.** `apb audience create-lookalike --starting-ratio 0.01 --ratio 0.03` (and `POST /api/v1/audiences/lookalike` with `starting_ratio`) now sends `lookalike_spec.type = custom_ratio` — previously `similarity`, which Meta rejects with `(#2654) Invalid Lookalike Starting Ratio`. An explicit `--lookalike-type` other than `custom_ratio` together with `--starting-ratio` fails naming both, and `0.01 <= starting-ratio < ratio` is checked before any request. Single-ratio lookalikes are unchanged (`similarity`). The dry-run preview shows the type that will be sent.
- **Customer-list uploads run in one Meta upload session and stop on failure.** `audience users-add` wraps all batches in one session (`session_id`, `batch_seq`, `last_batch_flag`, `estimated_num_total`). A failed batch now stops the upload (later batches are not sent) and reports `success: false` + `failed_at_batch` with a non-zero exit — previously later batches kept going. `num_received` / `num_invalid_entries` are the last batch's values (Meta's cumulative session total), never summed. Meta's `invalid_entry_samples` are stripped from per-batch results. `users-remove` keeps one DELETE per batch and also stops at the first failure.

### Added
- **`--pre-hashed`** on `audience users-add` / `users-remove` (API body `pre_hashed: true`): upload lists that are already SHA-256-hashed (vendor files). Each identifier must be 64 hex characters or blank (the hash of the empty string counts as blank); values are sent unchanged, never re-hashed. A bad value fails naming the row number and field code only — never the value.
- **Double-hash guard:** without `--pre-hashed`, a column whose every non-blank value already looks like a SHA-256 digest fails ("looks already SHA-256-hashed; pass --pre-hashed") instead of uploading hash-of-hash.
- **Repeated schema columns:** one field code may repeat (`--schema EMAIL,PHONE,PHONE,PHONE`); each row expands into one row per distinct non-blank value of it, and Meta receives the code once. Rows with no identifier are skipped and counted. Results report `input_rows`, `expanded_rows`, `skipped_rows`, `batches_sent`.
- **Vendor CSV headers** `<CODE>_SHA256` / `<CODE>_HASH` / `SHA256_<CODE>` are auto-detected and skipped.

## [0.6.3] — 2026-12-08 (custom audiences on Meta v26/v27)

No CLI command was added or removed (279 leaf commands across 42 domains).

### Fixed
- **Custom audience create works on Meta Graph v26/v27.** Meta now rejects `subtype` on rule-based audiences and requires `subtype=CUSTOM` + `customer_file_source` on customer lists. `apb audience create`, `POST /api/v1/audiences`, compose `kind=custom|website|engagement` and `apb pixel create-audience` now send `subtype` only for customer lists: `--rule` / `--engagement-source` audiences omit it (Meta labels them WEBSITE/ENGAGEMENT), customer lists send `CUSTOM` + `customer_file_source` (default `USER_PROVIDED_ONLY`, unchanged). `--subtype` (and the API body's `subtype`) is now optional and inferred; a contradictory value — `CUSTOM` with a rule, `WEBSITE`/`ENGAGEMENT` without one, `--customer-file-source` with a rule, `LOOKALIKE` — fails before any request, naming both sides. The dry-run preview's `would_create` is now exactly the body that is sent, plus `audience_kind`. Lookalike creation is unchanged.

### Added
- **Customer-list (CSV) upload workflow in the `apb` skill** (`examples.md` § 7b): prerequisites, `audience create` → `audience users-add --data-file list.csv` → check size → `create-lookalike`.

## [0.6.2] — 2026-12-07 (Meta Graph v27.0)

The Graph/Marketing API default moves **v26.0 → v27.0**. No CLI command or flag was added or removed (279 leaf commands across 42 domains). Roll back with `META_GRAPH_VERSION=v26.0` (no rebuild).

### Changed
- **Lookalike audiences no longer take a country on v27.0+.** Meta v27.0 rejects `lookalike_spec.country` / `location_spec`, so `apb audience create-lookalike`, `POST /api/v1/audiences/lookalike` and compose `kind=lookalike` omit them. `--country` is now optional: on v27.0+ a supplied value is dropped and the result carries a `lookalike_country_ignored` warning (location comes from each ad set's targeting); on v26.0 it is still sent. The default lookalike name is `LAL_{pct}` (e.g. `LAL_1`).
- **Graph/Marketing API pinned to `v27.0`** everywhere: the Rust default and the minimal `apb` / `apb-api` configs (previously `v25.0` in the two minimal configs), the Express fallbacks, the MCP discovery constant and the console's version label. `META_GRAPH_VERSION` still overrides.

### Fixed
- **Two v27.0 default flips are kept off** so ad sets and creatives behave as before: ad sets with `user_device` / `user_os` targeting get `targeting_automation.individual_setting.device = 0` ("reach more people across other mobile devices" opt-out), and every creative body gets `degrees_of_freedom_spec.creative_features_spec.product_extensions.enroll_status = OPT_OUT` (product-extensions opt-out). Both apply on v27.0+ only, cover CLI, API, compose, plan documents and stored-plan apply, and never override a value the caller set explicitly.

## [0.6.1] — 2026-10-29 (genericized examples)

### Changed
- Genericized account ids and profile names in help-text examples, the shipped catalogue and test fixtures. No behaviour change.

## [0.6.0] — 2026-09-10 (compose v2, recipe build, planning twins, plannable creates, v26)

**279 leaf commands across 42 domains** (was 267/39). Headline: a Meta campaign can now be described as a brief and built end-to-end (`recipe build`), every op a v2 plan can carry is now executable from a plan file (`plan apply --from-file` handles creates, not just updates), plan documents can be merged/forecast/exported/read back (`plan merge|forecast|export|get`), A/B tests run through a new `experiment` domain, a multi-account budget allocator ships (`agency portfolio plan`), and the Graph/Marketing API default moves to **v26.0**.

### Added
- **`apb context init|show`** — new domain (2 leaves). Local per-account planning state (`$APB_HOME/context/<act_id>.json`, schema v2: `goals`/`brand`/`lists`/`recipes`/`applied_actions[]`) — the same document shape `apb-gads context` writes, so a Meta and a Google context file are structurally interchangeable. No Graph call, no write gate.
- **`apb recipe list|describe|build`** — new domain (3 leaves). `recipe build --brief brief.yaml [--execute] [--plan out.html]` turns a YAML brief into a full compose-v2 spec, runs it through the same compiler `--print-compiled` uses, and writes `spec.v2.json` / `plan.json` / `plan.md` / `plan.html` / `preview.html` / `summary.json` (+ `launch.json` on `--execute`). `--execute` applies through the same plannable-creates executor a hand-built plan does — four write gates, temp-ref binding, receipt, rollback blueprint. Reference brief: `rust/tests/fixtures/brief-sandbox-meta.yaml`.
- **`CampaignComposeSpec v2`** (`campaign compose-from-spec`) — a **strict superset** of v1 (`schema_version` absent/`1` is unchanged). `targeting_brief` / `creative_brief` compile through the SAME builders the flag-driven `adset create` commands use, so a brief-authored ad set and a flag-authored one produce byte-identical `targeting`. `ad_sets[].advantage.audience` is required and explicit under v2 (mirrors v26's server-side requirement). Fail-loud on any brief/flag collision (`targeting`+`targeting_brief`, etc. — errors name both sides). `--print-compiled` runs the compiler locally with zero API calls for CI/review use.
- **Plannable creates** — `PlanAction` gained the create/delete class (`campaign.create`, `adset.create`, `creative.create`, `creative.delete`, joining the pre-existing `ad.create`/`*.delete`), so every op the Meta v2 vocabulary carries now has an executor variant and a rollback blueprint. `plan apply --from-file` binds `{{account}}`/`{{ref:aN}}` placeholders and executes atomically in stage order (campaign → ad sets → creatives → ads), reporting `status` (`EXECUTED`/`PARTIAL`/`FAILED`), `completed_through`, and a `rollback_envelope` per run. Write gate 5 now also fires on a v2 envelope's own `destructive_for()` classification, not just the file's own `destructive` flag — a tampered/hand-edited plan can no longer bypass it.
- **`adset update --advantage-audience on|off` / `--advantage-placements on`** — read-modify-write Advantage+ toggles over the live ad set (previous `advantage.*` flags existed only on `create`).
- **`apb plan merge --from a.json --from b.json … [--mode growth|efficiency] [--horizon 14d] [--learning-window-days N] --out merged.json [--plan merged.html]`** — merges N Meta plan-envelope-v2 files (v1 lifted transparently) through the shared `apb_envelope::merge` core. Budget/target/bidding op classes are read from Meta's real executor table; LEARNING-class ad sets (incl. `LEARNING_LIMITED` and any future `LEARNING_*` status) gate a merge until cleared or `--learning-window-days` elapses (default 7d, Meta's ~50-event Smart-Bidding heuristic).
- **`wait-for-status` honoured at apply time** — `plan apply --from-file` / `plan validate --from-file` re-read live ad-set learning status for every `wait-for-status` pseudo-action (never trust the merge-time snapshot); a gated action is imported as `status: "waiting-on-learning"` / `"skipped_waiting"` rather than executed early or silently dropped. `plan validate --from-file` is the new read-only twin of `plan apply --from-file` (same gates, zero mutation).
- **`apb plan forecast --adset-spec spec.v2.json[#ad_sets[N]] | --adset-id <id> [--budget-scenarios 50,75,100] [--period 30d] [--out forecast.json] [--plan forecast.html]`** — delivery-estimate budget scenarios (`estimate_mau_lower_bound`/`_upper_bound`/`_ready` only — `bid_estimate` is live-verified deprecated pre-v3.0 and deliberately never requested). An Advantage+/fully-automated ad set (no explicit geo/audience/interest targeting) is marked `unforecastable` with a stated reason rather than guessed. Feeds `score.{growth_micros,confidence,reason}` on the synthetic plan action. `budget simulate --adset-id … --daily-budget … [--basis auto|heuristic]` re-bases the pre-existing closed-form simulator onto a live `delivery_estimate` scenario when the ad set is forecastable, falling back to the heuristic (both report their `basis`).
- **`apb plan export --from-file plan.json --format json|md|html [--fonts web]`** — export/re-render any stored or file-based plan through the shared renderer without needing a plan id.
- **`apb plan get --id [--format record|v2]`** — CLI twin of `GET /api/v1/plans/:id`.
- **`apb experiment create --base-campaign-id … --traffic-split 50 [--treatment-plan plan.json] [--hypothesis …] [--duration-days N] [--execute]` / `experiment results --id [--metric conversions|cost_per_conversion|conversion_value_per_cost] [--confidence 0.95]` / `experiment promote --id --plan p.json` / `experiment end --id --plan p.json`** — new domain wrapping the existing split-test service. `experiment results` runs a two-proportion z-test on conversions-per-click (gated at `p<0.05` AND a 14-day runtime floor) for a `WINNER`/`LOSER`/`INCONCLUSIVE` verdict with a `days_needed` extrapolation when inconclusive. `plan merge` now rewrites a `full` learning-reset-class change (`adset.update-targeting`/`-optimization-goal`/`-bid`/`-bidding`) into `experiment.create` when the target ad set's 30-day conversion volume clears the readiness floor (10 conversions), rather than applying a disruptive change directly against a delivering ad set.
- **`apb agency portfolio plan [--accounts act_a,act_b] [--objective …] [--max-step-pct N] [--budget-total N --currency USD]`** — local marginal-return budget allocator across ad sets: 30d/60d ROAS-slope scoring, LEARNING/low-spend ad sets excluded with reasons, `bid_constraints.roas_average_floor` gates increases donor-only, a live `budget simulate --basis auto` headroom probe fails open, per-currency group-median split (never cross-currency), one `adset.update-budget` plan action per move. `--meta-portfolio-out` writes a bridge file for `apb-gads portfolio plan --with-meta` to consume.
- **`--fonts system|web`** — global flag threaded into every HTML plan render site (`--plan out.html`, `plan forecast --plan`, `plan export --format html`, `recipe build`'s `plan.html`) for a consistent web-font choice across every plan document.

### Changed
- **Meta Graph / Marketing API default pinned to `v26.0`** (was `v25.0`), after reading the [v26.0 changelog](https://developers.facebook.com/docs/graph-api/changelog/version26.0) end-to-end on 2026-09-09. Breaking items absorbed: `delivery_estimate` no longer requests the removed `daily_outcomes_curve` / `budget_guardrail` / `estimate_dau` (nor `bid_estimate`); `instagram_positions: "explore"` and `messenger_positions: "story"` are dropped with a `placement_removed_in_v26` advisory on **every** ad-set create and update path (an emptied positions array is removed, not sent as `[]`); `targeting_automation.advantage_audience` is now emitted explicitly on `adset update-targeting` as well as every create path (carried forward from the live ad set when the spec omits it) so v26's `ADS_TARGETING__REQUIRE_EXPLICIT_ADVANTAGE_AUDIENCE_FLAG` can't fire. **Rollback:** set `META_GRAPH_VERSION=v25.0` — no rebuild; v25.0 is served until 2028-07-29. Full diff: `rust/docs/META_API_FIELDS.md` § "v25.0 → v26.0 diff".
- **Compose v2 creative briefs** gain a `shop_ads_default_v26` advisory when no `destination_spec` is set (v26 defaults an eligible creative to `WEBSITE_AND_SHOP` for advertisers with a shop; `WEBSITE_AND_SHOP_OPT_OUT` keeps website-only), and a `destination_type_unknown` advisory for values outside the documented set.
- **`budget simulate --basis auto|heuristic`** — see `plan forecast` above; every simulation now reports which basis produced its number.

### Fixed
- **`pixel list` / `pixel get` / `pixel health` no longer fail on accounts that can't serve `match_rate_approx`.** Meta answers the whole request with HTTP 500 `code: 1` on those accounts; the field is now requested optimistically and, on a field-class failure, retried without it — rows come back with `match_rate_approx: null` and `match_rate_note: "unavailable on this account"`. `pixel get` degrades once further, to identity + status fields with a `fields_note`, on accounts that also 500 on the pixel statistics fields.
- **Ad-Budget-Optimization (ABO) compose now sends an explicit `is_adset_budget_sharing_enabled`** on a campaign create with no campaign-level budget — previously 400'd on action 1 of every ABO compose ("You must specify True or False…").
- **`recipe build` places the bid strategy where the budget is** (campaign under CBO, ad set under ABO) — Meta refuses a campaign-level bid strategy on a budget-less campaign.
- **`learning_status_for_adset` now matches every `LEARNING_*` status**, not just the literal string `"LEARNING"` — `LEARNING_LIMITED` (ad set below the ~50-event/7d threshold, a common real-world status) previously fell through to `Unknown` and let `plan merge`/wait-for-status proceed against a still-learning ad set with no wait.

### Notes
- **Plannable creates ship without live dispatch for `experiment.promote`/`experiment.end`.** `plan apply --from-file --execute` recognizes `experiment.*` ops (imported as `status: "experiment_action"`, never a hard error) but does not yet dispatch them to the split-test service — never exercised live (no delivering sandbox account). A future release should either wire the dispatch or make `plan apply` refuse those ops explicitly until it does.
- **`apb-gads plan forecast`** ships alongside this release on the Google line (`gads-v0.3.0`+) — see `CHANGELOG-gads.md`.

## [0.5.28] — 2026-09-08 (plan envelope v2: Meta emits it, v1 still applies)

Plan files are now the **shared, versioned document** `apb` and `apb-gads` both speak — plan-envelope-v2 (spec: `ai/specs/plan-envelope-v2/product-spec.md`). `apb` **emits** v2; it **reads** v1 and v2, so nothing you already have stops working.

### Added
- **`apb-envelope` crate** — one implementation of the plan document (schema, canonical JSON, SHA-256 integrity digest, v1→v2 lift, op vocabularies), dependency-light so BOTH binaries link it. `apb` now builds every Meta plan through it, which is what makes a plan written by one CLI readable by the other, by the API, and by the web page.
- **`GET /api/v1/plans/:id`** — read one stored plan: the plan record plus an **additive** `envelope`, the stored row rendered as v2 (`schema_version: 2`). Stored rows are untouched on disk/DB and lifted on read, so the API and `apb plan export` hand back the same document. `envelope` is `null` with an `envelope_note` for a plan that has no envelope form (the `cap` bookkeeping plans).
- **CI gate `check_envelope_vocab.py`** (wired into `rust-quality.yml`) — every `op` an executor can run must exist in `public/data/cli-catalogue.json`, with an allowlist that is empty at introduction. A plan can never name a command the CLI doesn't have.
- **`rust/scripts/envelope_hash.py`** — verify any plan's integrity hash without a Rust toolchain (`python3 rust/scripts/envelope_hash.py plan.json`).

### Changed
- **`apb <command> --plan <path>` and `apb plan export` now write `schema_version: 2`.** In the file: `product: "apb"` + `channel: "meta"` (was `product: "meta"`); `account: {"ad_account_id": …}` (was a bare string); `integrity: {hash: "sha256:…", hashed_fields, plan_hash}` (the old top-level `plan_hash` hex survives as `integrity.plan_hash`); actions spell `op` / `target.resource` / `params` (was `action` / `target_id` / `payload`); and the document gains `source`, `summary`, `policy`, `approval`, `execution` blocks. **If you `jq` a plan file, update those paths.** Scripts that only pass the twin through to `apb plan apply` — every script in `scripts/apb/` — are unaffected.
- **The staleness baseline moved onto its action.** v1's top-level `prior_values[]` is now `actions[].prior`, which sits INSIDE `integrity.hashed_fields` — so the values the apply-time drift gate trusts are still hash-covered, and the unhashed top-level alias is left `null` precisely so it can't be mistaken for the covered copy.
- **A multi-target plan exports as one action per target** (v2 has no multi-target action; Meta already executes those per target). Re-importing such a plan therefore creates one CREATED plan per target instead of one multi-target plan. Applying the set is equivalent; the plan-id bookkeeping is not.
- **`plan export` fails loudly** rather than writing a document its own importer would refuse — the realistic cause is a non-integer float in a stored payload (see the number rule below); `--plan` prints the same warning at plan time.

### Compatibility
- **v1 plans still apply, unchanged.** `apb plan apply --from-file` and `POST /api/v1/plans/import` accept **v1 and v2**; each version is hashed by its own algorithm, and a v1 file imports exactly as it did in 0.5.26/0.5.27.
- **An older `apb` refuses a v2 file by name** (`envelope_version_unsupported`) instead of silently dropping actions — upgrade `apb` on any shared runner before handing it v2 files. This build applies the same coded refusal to a `schema_version` it doesn't know.
- **`carried` digests are re-verified, not laundered.** A v2 document whose `integrity.hashed_fields` is empty carries a hash lifted from a v1 file and cannot be recomputed in v2 terms — so import re-checks it with the **v1** algorithm against the v1 document the lift consumed, and refuses a lifted plan that was edited after it was signed with the same error (and the same `--allow-edited-plan` override) an edited v2 plan gets. A digest that passes is still reported as `integrity: "carried … re-verified under v1 rules"`, never `"verified"`, because it covers the v1 document rather than a v2 payload. Re-export the plan for a first-class v2 digest.
- **Number rule** — a hashed field may not contain a non-integer float. Money travels as integer micros (`amount_micros`) or minor units (`daily_budget` in cents), because Rust, Python and the browser do not agree on the shortest text form of an arbitrary float and the hash has to match in all three.
- **The envelope still carries no authority** (`rust/docs/SAFETY_MODEL.md`). `approval` is evidence for humans and audit; applying a plan re-runs all five write gates plus the SaaS write-policy/scope checks regardless of what the file says.

### Consumer audit
Every existing reader of the v1 envelope was inventoried before the switch: the 27 published batch scripts in `rust/scripts/public-scripts/` (only `plan-then-apply.sh` and `budget-rebalance.sh` touch a plan file, and both only locate the JSON twin and hand it to `apb plan apply` — no v1 field is read), the Express middleware (opaque `/api/v1/plans` proxy), the SPA, and the MCP server's `meta_*_plan` tools (they drive plan RECORDS through `/plans/:id/validate`, never the envelope document). **No consumer needed a change** — which is why this ships as a version bump and not a migration.

## [0.5.27] — 2026-07-16 (publish the distributable batch scripts)

No `apb` command/flag surface change — this release **publishes the batch-script library** to the public repo. On the next `v0.5.27` tag the `release.yml` workflow copies `rust/scripts/public-scripts/` into `affbros/agencyplaybook-cli` under `scripts/apb/` (beside the binaries), and the SPA's new **Scripts** page renders them from a generated catalogue.

### Added
- **`scripts/apb/` on the public repo** — the plan-first-cli-001 batch-script library (Tier 1 watchdogs, Tier 2 opportunity scans, Tier 3 reviews, generated `audit-*` bundles, the shared `lib/` + `thresholds.conf`, and `README.md`) now ships to end users. `release.yml` rsyncs the whole `public-scripts/` tree (`--delete`-scoped to `scripts/apb/` so removals propagate); nothing outside that subtree is published (never-publish list intact).
- **`public/data/scripts-catalogue.json`** — generated by the new `rust/scripts/gen_scripts_catalogue.py` (reads BOTH the apb and gads `public-scripts/` trees), one entry per script + library file with `{name, binary, tier, cadence, description, writes, file, sha256, download_url}`. `--check`-gated in `rust-quality.yml` so a manifest-header edit, a new/removed script, or a changed checksum can't drift from the catalogue.
- **Docs** — CLAUDE.md § Repository topology + AGENTS.md § Release process now record that the release workflows publish `scripts/{apb,gads}/` in addition to `bin/` and the CHANGELOGs; the apb Claude skill gains a "Batch scripts" section.

## [0.5.26] — 2026-07-16 (`plan apply --from-file` + `plan export` + `POST /plans/import`)

### Added
- **`apb plan apply --from-file <plan.json>`** — apply a plan-first envelope (from `--plan` or `plan export`) back through the existing plan framework. Imports every envelope action as a CREATED plan, validates it, and previews — **zero mutation by default**. Pass `--execute` (+ the four env/CLI write gates) to apply; delete-class / blast-radius-5 actions additionally require `--confirm-destructive`. Multi-action envelopes apply sequentially, stop-on-first-failure. The plan hash and any overrides are recorded in the execution trail.
- **Untrusted-input gates (gads parity)** — the plan file is input, not consent:
  - **Schema** — `schema_version` must be `1` (a newer one → "upgrade apb"); `product` must be `"meta"` (a Google plan is rejected with a clear cross-product message); `actions[]` must be non-empty.
  - **Integrity** — the recorded `plan_hash` is recomputed; a mismatch or missing hash is refused, naming both hashes, unless `--allow-edited-plan` (explicit, audited) is passed.
  - **Staleness** — when the envelope carries `prior_values`, each recorded field is re-read live at apply time; any drift (or an entity/field that can't be re-read → drift-unknown) is refused unless `--allow-stale-plan` (explicit, audited) is passed.
- **Prior-value capture at `--plan` time** — update-class actions (`campaign.update-status`, `adset.update-budget`, `adset.update-targeting`, `ad.update-status`) now embed `prior_values: [{index, action, target_id, fields: {<field>: <current>}}]` in the envelope before hashing, so the plan doc's Actions table shows **current → new** and the apply-time staleness gate has a baseline. Capture failure is non-fatal — the plan is written without prior values and the staleness gate skips with a note.
- **`apb plan export --id <plan-id> --out <path>`** — serialize a stored plan to a portable, hash-verified envelope file, re-appliable via `plan apply`. Export → apply round-trips.
- **`POST /api/v1/plans/import`** — HTTP parity: import an envelope (same schema/hash/staleness gates via the shared apb-core engine), returns `{plan_ids, validation, integrity, staleness}`. Execution stays on the existing `POST /plans/:id/execute[-safe]` endpoints (`WritePolicy` + scopes re-enforced there).
- The S3 plan document's "ships in v0.5.26 (S4)" caveat is removed — `plan apply` is live. (plan-first-cli-001 S4)

## [0.5.25] — 2026-07-16 (`--plan <path>`: plan it, don't do it)

### Added
- **Global `--plan <path>` flag** — "plan it, don't do it." Runs the full dry-run/validation pipeline exactly as a bare dry-run does, then writes TWO artifacts and performs **zero** API mutation:
  - `<path>.json` — the machine plan: an envelope (`schema_version` / `product: "meta"` / `binary_version` / `account` / `created_at` / `plan_hash`) wrapping `actions[]`, each action carrying the `PlanAction` fields (`action` slug / `target_id(s)` / `payload` / `blast_radius` / `destructive`). SHA-256 `plan_hash` over the compact JSON is the integrity primitive the S4 apply path will re-check.
  - `<path>.md` — a human-readable plan document a person (or a client) can read and approve: header (binary/account/timestamp/hash/redacted command line), summary, actions table (order · action · target · changed fields · blast · destructive), projected impact (playbooks only, never fabricated), guardrails-&-gates (apb's 5-layer write gate + SaaS write-policy/scope, re-enforced at apply), rollback, how-to-apply, staleness.
  - Path-twin rule mirrors the gads side: `scale.md` → `scale.md` + `scale.md.json`; `scale` → `scale.md` + `scale.json`.
  - **`--plan` + `--execute` is a hard error** (fail-loud, names both flags). Secret-bearing flag values are redacted from the recorded command line.
- **Mutation cohort v1** — `campaign update-status`/`duplicate`/`delete`, `adset update-budget`/`update-targeting`/`delete`, `ad update-status`/`create`/`delete`, `creative create-image`/`create-video` serialize their would-be mutation as one plan action. Mutating commands outside the cohort run a normal dry-run and note "not yet plannable — no plan files written"; pure reads note "nothing to plan."
- **Playbook cohort v1** — `playbook rebalance` (budget-neutral `adset.update-budget` reallocation), `playbook waste-audit` (pause flagged adsets/ads), and `playbook fatigue-index` (pause dead/fatigued ads) derive plan actions from their findings and include the playbook's own projected-impact numbers. Every other playbook writes the doc with its summary + an explicit "not yet plannable" section (no JSON twin). A playbook with no concrete per-entity action writes an explicit empty-plan doc — a valid, non-error outcome.
- Applying a plan file (`apb plan apply --from-file …`) ships in **v0.5.26 (S4)**; until then the JSON twin is a portable, hash-verified record. The plan file carries no authority — apb's full write-gate stack is re-enforced at apply time regardless. (plan-first-cli-001 S3)

## [0.5.24] — 2026-07-09 (ASC/AAC legacy write guard + deadline advisory)

### Added
- **Fail-loud guard on legacy Advantage+ (ASC/AAC) writes.** `campaign update`, `campaign update-status`, and `campaign duplicate` (including the `--plan` capture path) now pre-flight the target campaign's `smart_promotion_type` and reject legacy ASC (`AUTOMATED_SHOPPING_ADS`) and AAC (`SMART_APP_PROMOTION`) campaigns **before any Graph mutation** (in dry-run too), with an actionable message. Meta disabled API create/update/duplicate for these types on all Marketing API versions (2026-05-19); previously these paths surfaced Meta's raw 400. Remaining legacy campaigns are PAUSED at v26 (~Sep 2026); Existing Customer Budget Cap campaigns stay editable until v26.
- **`playbook advantage-adoption` deadline advisory.** When any live legacy ASC campaign is present, the result adds a top-level `deadline_advisory` (same facts as the write guard) and a `findings.legacy_asc_details` per-campaign list (`campaign_id`, `campaign_name`, `objective`, `smart_promotion_type`). Both absent/`null` when no legacy ASC exists. (july9-meta-compliance-001 S001)
- **Async-report failure diagnostics (Graph v25 fields).** `report insights-async status` now requests the five v25 error fields on the report-run node (`error_code`, `error_message`, `error_subcode`, `error_user_title`, `error_user_msg`); on a failed run, human output prominently shows the user-facing title/message and `--json` carries all fields. Success/in-progress output shape unchanged (fields are simply absent). Note: v25 changed `error_code` from uint to int — we parse via JSON so both work. (july9-meta-compliance-001 S002)
- **Creative AI-disclosure advisory.** Every `creative create-*`/`update` format audit (dry-run and `--execute` alike) now carries one non-fatal INFO-level advisory reminding the operator to confirm the Meta AI-disclosure toggle if any visual asset is AI-generated — apb cannot detect AI generation from the Graph API. Non-blocking, no new flag; surfaces in `format_audit.advisories`. Special Ad Category enforcement advisory deferred — see followups (no campaign context is available at the creative-audit call sites without a disproportionate new Graph fetch/plumbing change). (july9-meta-compliance-001 S003)

## [0.5.23] — 2026-07-07 (accurate invalid-key reporting in auth test)

### Fixed
- `apb auth test` with an invalid or expired `APB_API_KEY` no longer misreports *"API key is valid, but no Meta account is connected"* — it now says the key could not be validated, includes the actual resolve error (`resolve_error` / `key_valid:false` in JSON output), and points to https://agencyplaybook.io/api-keys. The valid-but-not-yet-connected onboarding message is unchanged. (july7-findings-001 S002)

## [0.5.22] — 2026-07-07 (invalid-key recovery URL fix)

### Fixed
- The invalid/expired API-key error message now points to the correct dashboard page — `https://agencyplaybook.io/api-keys` (previously `/dashboard/api-keys`, which is not a route and dead-ended users trying to recover). (july7-findings-001 F5)

## [0.5.21] — 2026-07-03 (just-signed-up onboarding + throttle & pagination)

### Fixed — the just-signed-up seam (valid API key, Meta not yet connected)
- **Fixed a catch-22**: `apb auth connect-meta` (and `auth test` / `auth status`) could not run before Meta was connected — the command you needed was blocked by not being connected. All `auth` subcommands now run in the not-yet-connected state.
- **Accurate messaging**: a valid key with no Meta connection now says *"Your API key is valid, but no Meta account is connected yet — run `apb auth connect-meta`"* instead of the misleading *"your APB_API_KEY could not be validated"*.
- **`apb auth login` now writes `~/.apb/.env`** (in addition to the local `.env`), so credentials work from any directory — previously login "succeeded" but commands run elsewhere failed with "no credentials configured". Login now also completes cleanly when Meta isn't connected yet.
- `apb auth test` short-circuits with a clear "Meta not connected — run `apb auth connect-meta`" (and a non-zero exit) instead of a raw Meta OAuth error.

### Changed
- **Pre-emptive rate-limit throttle is now ON by default** so long-running agent/automation loops don't walk into Meta 429 exhaustion. It only ever pre-*sleeps* under measured usage pressure — it never makes a correct request fail. Opt out with `APB_NO_THROTTLE=1` (the legacy `APB_THROTTLE=0` still works too) for maximum-speed scripts.
- **List pagination is now wired for `campaign` / `adset` / `ad` / `creative` / `audience list`.** `--all` drains every page (previously these silently truncated at the first page on large accounts); `--after <cursor>` fetches a single page from a cursor. `--json` output is unchanged (a bare array); human-readable mode prints a "next page" hint when more results exist.

## [0.5.20] — 2026-07-02 (safety & exit-code correctness)

### Fixed
- `apb doctor check` now exits non-zero (exit 1) when a diagnostic fails, so `apb doctor check && <next step>` chains stop on failure. The full JSON report still prints either way.
- `apb auth test` now exits non-zero (exit 3) when the resolved credential is invalid.
- `apb custom-conversion get` / `list` no longer request Meta's write-only `event_source_id` field, which returned `(#100) Tried accessing nonexisting field` and failed the entire read on Graph API v25.
- Disabled-workspace and disabled-user conditions now surface a clear, actionable message instead of a raw HTTP 403 body.
- Guardrail **WARN** verdicts now appear in `--json` output (previously visible only on stderr in human-readable mode).

### Changed
- `--dry-run` and `--execute` are now mutually exclusive — passing both is rejected at parse time (exit 2) instead of `--execute` silently taking precedence.

## [0.5.19] — 2026-06-18 (server-delivered guardrail profiles)

### Added
- **Server-delivered guardrail profiles** (agency-guardrails-001 Phase 2b). An agency authors a managed account's guardrail profile once (the in-app Agency → Guardrails editor) and **every `apb` CLI host that resolves that tenant's key automatically pulls + enforces it** — no need to touch `~/.apb/guardrails.json`.
  - The profiles ride along in the existing `/auth/resolve` response (no new round-trip) and are cached locally at `~/.apb/guardrails-server.json` (0600), refreshed on each resolve.
  - They apply as the **lowest-precedence floor**: `--guardrails`/`--allow-*` flags > `APB_GUARDRAIL_*` env > local `~/.apb/guardrails.json` > **server-delivered** > none. An operator's local profile still overrides the central one (more-specific wins).
- Deploy-order-independent: an older CLI ignores the new field; a newer CLI against an older server simply gets an empty floor (no enforcement) — fully backward compatible.

## [0.5.18] — 2026-06-18 (CLI-native write guardrails — `apb guardrails`)

### Added
- **`apb guardrails` domain** — author a local, per-account **write guardrail profile** (`~/.apb/guardrails.json`) and the CLI enforces it on create/mutate commands. Risk-proportional mistake-prevention for trusted operators + AI agents (wrong landing domain, off-brand copy, over-cap budget). **Local + honor-based** — the adversarial boundary (scope / tier / account access) stays server-side.
  - **`guardrails set --account act_… [--allowed-domains …] [--canonical-brands …] [--blocked-terms …] [--max-daily-budget N] [--currency …] [--enforcement block|warn|off]`** — create/update a profile (partial updates merge; written `0600`).
  - **`guardrails show [--account act_…]`** — the resolved profile (file + ENV + flags) and the stored profile, or list all stored profiles.
  - **`guardrails test --account act_… [--link …]… [--copy …]… [--budget N] [--currency …]`** — dry-check a hypothetical write (no API call, never errors).
  - **`guardrails clear --account act_…`** — remove a profile.
- **Enforcement** fires on a real write (`--execute`) to `creative create-*`, `adset create` / `update-budget`, and `campaign create` / `update` / `compose-from-spec` (compose + object-story specs are walked for every final URL, copy line, and daily budget). `block` (default) refuses the write with **exit code 4** (`guardrail_blocked`) before any Meta call; `warn` prints to stderr and proceeds; `off` skips. With no profile for the account, nothing is enforced (backward compatible).
- **Global override flags** (per command, each audited to `logs/apb.jsonl`): `--allow-domain <host>` (repeatable), `--allow-brand`, `--allow-budget` — all require `--guardrail-reason "<why>"`. `--guardrails on|warn|off` overrides the enforcement mode for one command.
- **`APB_GUARDRAIL_*` env vars** (`ALLOWED_DOMAINS`, `CANONICAL_BRANDS`, `BLOCKED_TERMS`, `MAX_DAILY_BUDGET`, `ENFORCEMENT`) for CI. Precedence: `--guardrails` flag > env > stored profile > none.

CLI leaves 261 → 265 (the guardrails leaves are local-only — `approved_cli_only`). agency-guardrails-001 Phase 2a.

## [0.5.17] — 2026-06-17 (agency CLI domain — `apb agency`)

### Added
- **`apb agency` domain** — drive the BYO-token cross-channel portfolio from the CLI (Agency tier). All three run **server-side** over the SaaS API (`/api/v1/saas/agency/*`); no Meta/Google token touches the CLI host.
  - **`agency connect-meta --token <…>`** — validate + store a Meta system-user token server-side (encrypted at rest); prints the connected account count.
  - **`agency accounts`** — list the ad accounts the connected token(s) can see.
  - **`agency portfolio [--days N] [--channel meta|google|all] [--compare]`** — per-currency totals (never FX-summed) + per-account rows with the server verdict (SCALE/OPTIMIZE/TIGHTEN/CAP/HOLD).
- `apb-core` gains `saas_api_post` (authed JSON POST against the SaaS API), the write counterpart to `saas_api_get`.

CLI leaves 258 → 261 (the agency leaves are SaaS-API-only — `approved_cli_only`). Part of the agency-portfolio-001 workstream (S004). The server endpoints shipped earlier (S001–S003b); this exposes them on the CLI.

## [0.5.14] — 2026-06-16 (decision queue + conditional cap — `verdict --queue`, `plan cap --until`)

### Added
- **`verdict --queue`** — ranks the per-campaign verdicts into a decision queue by **$ impact/day**, attaches the **next-action command** per verb (SCALE→`action autoplan`→`plan execute-safe`; CAP→`plan cap`; TIGHTEN→negatives/trim; CUT→archive), and a **reallocation** line (freed CAP'd budget → top SCALE candidate). Read-only; no new Meta calls.
- **`plan cap --campaign X --until "roas>=3.0"`** — conditional cap: freeze a campaign (pause) and hold until a release condition clears. `--until` (`<metric><op><value>`, metric ∈ roas|cpa|conv|spend) is **required + validated up front** so nothing freezes without a way out. Dry-run by default; `--execute` pauses (reversible → no `--confirm-destructive`). Persists as a `CAPPED` plan with a rollback blueprint.
- **`plan check-caps`** — re-evaluate every open cap against **current** metrics and **promote** (un-pause) the ones whose condition cleared (`--execute`); dry-run reports `promote_ready` / `still_capped`. The auto-promote — on demand, no daemon.
- HTTP equivalents: `GET /api/v1/verdict?queue=true`, `POST /api/v1/plans/cap`, `POST /api/v1/plans/check-caps`.

Part of the decision-verdict-001 S003 workstream; the apb-gads read-only `verdict --queue` ships in `gads-v0.1.4`.

## [0.5.13] — 2026-06-16 (decision verdict — `apb verdict` command)

### Added
- **`verdict` command** (`apb verdict --account act_… --target-roas 3.0`) — a per-campaign decision engine that emits one decisive verb (**SCALE / OPTIMIZE / TIGHTEN / CAP / HOLD / CUT**) for every ACTIVE campaign, from three platform-native gates: **Efficiency** (ROAS/CPA vs target, tiered), **Delivery+headroom** (budget-capped while efficient = the SCALE signal), and **Quality/signal** (maturity + conversion floor). Read-only; returns a queue ranked by spend with per-gate states, blockers, and a `next` action. `--target-roas`/`--target-cpa` set the efficiency target; `--min-age-days`/`--min-conversions` tune the maturity floor; `--days` the window. HTTP equivalent: `GET /api/v1/verdict`. Part of the cross-CLI decision-verdict framework (see the `verdict-framework.md` skill reference); the apb-gads twin ships in `gads-v0.1.3`.

## [0.5.12] — 2026-06-10 (CLI hardening: credential-file permissions + Retry-After-aware cooldown)

No new commands (still **254 leaves / 248 endpoints**). Security + reliability patch. No breaking changes.

### Security
- **Credential files under `~/.apb` are now created with restrictive permissions** (`0700` directory, `0600` files) on Unix. Previously `~/.apb/credentials.json` (your SaaS API key), `~/.apb/tenant_context.json` (the resolved Meta access token), `~/.apb/config.json`, and the `.env` written by `apb auth login` inherited the process umask (typically world/group-readable `0644`), so any other local user on a shared or CI host could read your live API key and Meta OAuth token. New files are created `0600` from the start (no world-readable window) and a pre-existing loose file is re-tightened on the next write. No-op on non-Unix (Windows ACLs unaffected). CWE-732.

### Changed
- **Post-429 rate-limit cooldown now honors Meta's `Retry-After`.** When Meta returns a `Retry-After` on a 429, the cross-invocation filesystem cooldown uses that window (already capped at `META_BACKPRESSURE_MAX_RETRY_AFTER_SECS`, default 60s) instead of always applying the fixed 600s default. A transient 429 with a short `Retry-After` no longer hard-blocks the account for 10 minutes across every subsequent `apb` invocation; the 600s default still applies when Meta sends no `Retry-After`.

## [0.5.11] — 2026-06-08 (CLI polish: cleaner `auth test` output)

No new commands (still **254 leaves / 248 endpoints**). Follow-up to v0.5.10 that makes the `auth test` output less confusing. Patch bump — no breaking changes.

### Changed
- **`apb auth test` now omits `app_id` and `scopes` entirely when they can't be introspected** (no `META_APP_ID`/`META_APP_SECRET` configured, or a token Meta won't let self-introspect) — instead of showing `app_id: -` / `scopes: []` alongside a verbose `introspection_note`. The note (which also leaked an internal "Config error:" label) is removed. Connection status is carried clearly by `is_valid: true` + `user` + `ad_accounts`; `app_id`/`scopes` appear only when introspection actually succeeds (app creds set). Skill + CLI-reference docs updated to match.

## [0.5.10] — 2026-06-08 (CLI fix: `auth test` no longer reports a false `is_valid: false`)

No new commands (still **254 leaves / 248 endpoints**). Fixes a confusing false-negative in `apb auth test`. Patch bump — no breaking changes.

### Fixed
- **`apb auth test` no longer reports `is_valid: false` (and `app_id: -`, `scopes: []`) for a working token.** Those three fields came solely from Meta's `/debug_token`, which Meta authorizes **only with an app access token** — a user or system-user token can't introspect itself (`(#100) You must provide an app access token, or a user access token that is an owner or developer of the app`), and the rejection was silently swallowed. Now:
  - `is_valid` reflects reality — it's `true` whenever `/me` resolves the token (the same call that populates `user` and `ad_accounts`). A genuinely bad token still errors out the command.
  - `app_id`/`scopes` are introspected with the **app access token** (`META_APP_ID`|`META_APP_SECRET`) when configured, so they now populate correctly (e.g. a connected OAuth token reports its real `ads_management`/`ads_read`/… scopes instead of an empty list).
  - When introspection isn't available (no app creds configured, or a token Meta won't let self-introspect), a new **`introspection_note`** field explains why `app_id`/`scopes` are empty — instead of empty values that read as "no permissions / unknown app". (System-user tokens legitimately have no classic OAuth scopes; they use Business-asset permissions.)

New `MetaClient::introspect_token()` performs the app-token-authorized introspection (uncached; the app secret is never logged). The legacy duplicate `commands/auth.rs::test` now delegates to the single diagnostics implementation. (`apb doctor check` was unaffected — it validates the token via connectivity, not `/debug_token`.)

## [0.5.9] — 2026-06-08 (CLI fixes: A-tail mechanical scoping flags)

No new commands (still **254 leaves / 248 endpoints**); continues the flag-wiring backlog (`docs/tasks/2026-06-08-cli-conformance-findings.md`). Seven more parsed-but-dropped flags now reach the request. Patch bump — no breaking changes.

### Fixed
- **`dataset pixel-events --days <N>`** and **`dataset pixel-signal --event <name>`** now reach the pixel service (the `PixelService` methods already supported these; the dataset-alias dispatch arms were passing `None`). Windowed event stats / single-event signal filtering now work from the `dataset` alias, matching the `pixel` domain commands.
- **`dataset pixel-quality --days <N>`** now windows the pixel stats it scores (`start_time`/`end_time`) instead of always scoring all-time data.
- **`dataset pixel-health --pixel-id <id>`** now narrows the account-wide health sweep to a single pixel instead of being ignored.
- **`dataset creative-pipeline --campaign <id>`** and **`dataset targeting-pack --campaign <id>`** now scope to that campaign's insights/adsets edge (via `DatasetService::scope_node()`) instead of reporting account-wide.
- **`action plan --campaign <id>`** now scopes the autoplan insights sweep to one campaign instead of always scanning the whole account.

Names/`@alias` resolve via `resolve_campaign_id`. The flag-wiring lint baseline shrank 35 → **31** grandfathered arms. CLI-side wiring (the matching API endpoints pass `None`/default for now — API-side scoping remains a tracked follow-up). Several flags bundled into the same arms remain **deliberately deferred** as unbuilt features or state-model risks (`creative_velocity`, `spec_file`, `sync --campaign/--path`, `creative asset-audit --campaign`, `action apply --action`, `dataset agency-ops --scope`, `action plan --plan-only`) — see the findings report §6b.

## [0.5.8] — 2026-06-08 (CLI fixes: dataset + playbook scoping flags)

No new commands (still **254 leaves / 248 endpoints**); continues the flag-wiring backlog (`docs/tasks/2026-06-08-cli-conformance-findings.md`). More parsed-but-dropped scoping flags now reach the request. Patch bump — no breaking changes.

### Fixed
- **`dataset readiness` / `learning-state` / `learning-velocity` / `report-contract-v2` `--campaign`** (and `--adset` where applicable) now scope to that entity's insights edge instead of being ignored and reporting account-wide. `dataset bundle` also scopes its readiness section to the bundle's campaign.
- **`dataset execution-plan --campaign`** now scopes (its `--mode`/`--strategy` remain unimplemented and are tracked separately).
- **`playbook evaluate --campaign`** now scopes the evaluation to one campaign (its `--scope` flag remains a tracked follow-up).

Shared `DatasetService::scope_node()` helper, mirroring `AnalyticsService`. Flag-wiring baseline shrank 39 → **35** grandfathered arms. CLI-side wiring (the matching API endpoints pass `None` for now — API-side scoping is a tracked follow-up).

## [0.5.7] — 2026-06-08 (CLI fixes: more silently-dropped analytics scoping flags)

No new commands (still **254 leaves / 248 endpoints**); continues the flag-wiring backlog from v0.5.6 (`docs/tasks/2026-06-08-cli-conformance-findings.md`). Six more arms where clap parsed a flag that `dispatch()` swallowed now actually scope the request. Patch bump — no breaking changes.

### Fixed
- **`metrics compute --campaign` and `metrics creative-quality --campaign`** now scope the metrics to that campaign's insights edge instead of being ignored and computing account-wide.
- **`learning diagnose` / `learning prescribe --campaign`/`--adset`** and **`learning scorecard --campaign`** now scope to that entity (precedence: ad set > campaign > account), matching how `learning volume` already behaved.
- **`account overview --days <N>`** now adds a windowed spend/delivery summary (`spend,impressions,clicks,reach` over the last N days) instead of dropping the flag.

The flag-wiring lint baseline shrank from 45 → **39** grandfathered arms. (CLI-side wiring; the matching API endpoints still query account-wide — API-side scoping for these is a tracked follow-up.)

## [0.5.6] — 2026-06-08 (CLI fixes: analytics scoping flags that were silently dropped)

No new commands (still **254 leaves / 248 endpoints**); three flags that clap parsed but `dispatch()` silently swallowed now actually reach the request. Surfaced by a full-surface CLI conformance + flag-wiring audit (`docs/tasks/2026-06-08-cli-conformance-findings.md`). Patch bump — no breaking changes. (More dropped-flag fixes are tracked in that report as a follow-up.)

### Fixed
- **`report insights --campaign <id>` / `--adset <id>` now scope the report** to that entity instead of being ignored and returning account-wide data. The flags existed but were dropped before the service ran; insights now query the `<campaign|adset>/insights` edge (ad set wins over campaign). The same `--campaign` scoping was wired into `report breakdown`. Mirrored on the HTTP API (`GET /api/v1/reports/{insights,breakdown}` accept `campaign`/`adset`).
- **`metrics funnel --event <action_type>` now scopes the conversion tally** to a single action type (e.g. `--event purchase`) instead of being ignored and always counting all conversions. Mirrored on `GET /api/v1/analytics/funnel` (`event` query param).
- **`creative update --name <name>` now applies the rename.** It was parsed but dropped; you previously had to use `--spec '{"name":"…"}'`. `--name` is now merged into the update payload (and is sufficient on its own).

## [0.5.5] — 2026-06-07 (CLI fixes: ad-account id normalization, CBO bid default, plan-create spec)

No new commands (still **254 leaves / 248 endpoints**); three CLI correctness fixes surfaced by an aggressive write-path test against a Meta Ads sandbox. Patch bump — no breaking changes.

### Fixed
- **Bare numeric ad-account IDs are normalized to `act_<id>`.** Setting `META_AD_ACCOUNT_ID=1476…` (the form Ads Manager shows) or passing `--account 1476…` previously sent every account-scoped call to `/1476…` instead of `/act_1476…`, failing with a cryptic `(#100) Tried accessing nonexisting field`. The `--account` flag, the env var, the `~/.apb/config.json` default, and the SaaS tenant default are all canonicalized now, and `apb account current` no longer falsely reports `reachable_by_token: false` for a bare-id active account.
- **`campaign create` no longer leaves CBO campaigns on a bid-cap strategy that breaks child ad sets.** When a campaign-level budget is set without an explicit `--bid-strategy`, Meta defaulted to `LOWEST_COST_WITH_BID_CAP` (which requires a bid cap), so the next `adset create` failed with "Invalid parameter: Bid …". `apb` now defaults the no-cap strategy (`LOWEST_COST_WITHOUT_CAP`) for budgeted campaigns. ABO campaigns (no campaign budget) are unchanged — bid strategy stays at the ad set.
- **`plan create --spec-file` now reads a file (or inline JSON) and honors the spec.** It previously treated the argument as an opaque payload string, hardcoded `action=custom`/`target=plan`, and ignored `--campaign`/`--strategy`/`--mode`/`--name`, so the resulting plan could never validate against a real target. It now accepts a file path **or** inline JSON of the form `{"action":"<domain.verb>","target_id":"<id>" (or "target_ids":[…]),"payload":{…}}`, validates the action against the known plan-action set, and falls back to `--campaign` for the target.

## [0.5.4] — 2026-06-03 (security: hardening tail)

No new commands (still **254 leaves / 248 endpoints**); **CLI behavior unchanged**. Server-side hardening compiled into `apb-core`, so the CLI binary is re-released for parity. Patch bump.

### Security
- **Binding an ad account now verifies it's reachable by the connection's Meta token** (`me/adaccounts`) before it's stored — fail-closed (SEC-M4). Previously the per-key account allowlist could name accounts the token couldn't actually use.
- **The unauthenticated OAuth device-status endpoint no longer echoes raw Meta error text** to the caller (status-only), and its 500 path is scrubbed (SEC-L4).
- Cosmetic: `docs/template.env` Stripe placeholder no longer looks like a real `pk_live_` key (SEC-L7).

## [0.5.3] — 2026-06-03 (security: per-tenant API state isolation)

No new commands (still **254 leaves / 248 endpoints**); **CLI behavior unchanged**. Server-side security hardening compiled into `apb-core`, so the CLI binary is re-released for parity. Patch bump.

### Security
- **Per-tenant isolation of file-backed state on the multi-tenant API server.** Plans, sync snapshots, and policy profiles are namespaced per tenant (`state/tenants/<id>/`) with `Plan` ownership stamping — closing a cross-tenant disclosure + approval-tampering gap on `/plans`, `/sync`, and `/policy` (SEC-C2 / SEC-H1). The CLI keeps its single-user flat layout, so local plans/policy are unaffected.
- **Internal 500 responses no longer echo raw database error text** to API clients (SEC-M2).
- **The API server refuses to start without `DATABASE_URL`** unless `APB_ALLOW_DEV_AUTH=true`, preventing an accidental full-access dev-auth fallback in production (SEC-L6).

## [0.5.2] — 2026-06-01 (CLI account resolution: SaaS re-rank + cache de-poisoning)

No new commands (still **254 leaves / 248 endpoints**). Fixes a stale machine-global `default_account` mis-targeting a SaaS key, and de-poisons account discovery. Patch bump — behavior fix + one new flag, no breaking changes.

### Fixed
- **A stale global `default_account` no longer mis-targets a SaaS key.** In SaaS mode (`APB_API_KEY` set), account resolution now follows `--account` → `META_AD_ACCOUNT_ID` → tenant default → token auto-discovery; the machine-global `~/.apb/config.json` `default_account` is consulted **only in legacy/BYO mode**. Previously a default set under one key outranked another key's identity and pointed it at an account it couldn't read — surfacing as a confusing Meta permission error on `apb campaign list`. Legacy/BYO precedence (`--account` → `.env` → global) is unchanged.
- **Account discovery is no longer cross-token-poisoned.** `me/adaccounts` (and other account-less endpoints) are namespaced in the response cache by a per-token fingerprint instead of a shared `__default__`, so switching API keys can't serve a stale account-discovery result.

### Changed
- **`apb` auto-uses your ad account only when there's exactly one.** When no account is specified and the token can reach a single account, it's used automatically; when it can reach several, `apb` lists them and asks you to choose (`--account` or set a default) instead of silently using the first.

### Added
- **`apb account set-default --clear`** removes the persisted global default (`--account` is now optional — required only when setting).
- **`apb meta cache --clear`** now also clears the cached tenant context (`~/.apb/tenant_context.json`), forcing a clean token + account re-resolve.
- On an account-access error for an *implicitly*-resolved account, `apb` prints a stderr hint naming where the account came from and how to override it.

## [0.5.1] — 2026-06-01 (CBO / campaign-budget awareness for delivery-pacing + bid-strategy)

No new commands (still **254 leaves / 248 endpoints**). Makes the two scaling playbooks useful on **CBO** accounts (budget set at the campaign level — the common agency setup), closing the v0.5.0 follow-up. Patch bump — behavior-only enrichment, no surface or breaking changes.

### Changed
- **`apb playbook delivery-pacing` now assesses CBO campaigns at the campaign level.** It previously read ad-set-level budgets only, so on CBO accounts (budget on the campaign, not the ad set) it returned `insufficient_data`. It now rolls each CBO campaign's ad-set spend up to the campaign budget and scores an "assessable unit" = an adset-budgeted (ABO) ad set **or** a campaign-budgeted (CBO) campaign. Findings gain a `campaigns[]` array (per-CBO-campaign pace + cause) alongside the existing `adsets[]`; `LEARNING_LIMITED` is rolled up from child ad sets into the campaign verdict. ABO accounts are unaffected.
- **`apb playbook bid-strategy` is now CBO-aware.** The "uncapped on a scaled budget" check uses the parent **campaign** budget as the basis when the ad set has none (CBO), and the effective bid strategy falls back to the campaign's when the ad set inherits it — so CBO ad sets report their real strategy + budget basis instead of `UNSET`/$0. The `COST_CAP` / `MIN_ROAS` per-ad-set verdicts are unchanged.

### Notes
- Supersedes the v0.5.0 note that `delivery-pacing` returns `insufficient_data` on CBO — it now produces a real campaign-level score. `insufficient_data` remains only when there is genuinely no adset-level or campaign-level budget on the active ad sets.
- Read-only; no writes. The bid-strategy "uncapped on a scaled budget" flag fires at a ≥ $100 budget basis (now reachable on CBO).

## [0.5.0] — 2026-06-01 (playbook intelligence expansion: +8 diagnostic playbooks, 24→32)

Eight new **read-only** diagnostic playbooks across the signal and scaling pillars, taking the catalog from **24 → 32**. All require `read:playbooks:full` (Agency+); the core (Professional) set is unchanged at 5. CLI grows **246 → 254 leaves**; the HTTP API grows **240 → 248 endpoints** and `POST /api/v1/playbooks/batch` now covers all 32. Minor version bump — meaningful additive feature batch, no breaking changes.

### Added
- **`apb playbook creative-velocity`** (signal, 30d) — fresh-creative cadence: net-new ads/week, % spend on creative <30d old, single-creative dependency, creative win-rate vs account-median CPA, and refresh-runway weeks. Flags accounts "starving for fresh creative."
- **`apb playbook video-engagement`** (signal, 14d) — per-video hook-vs-payoff diagnosis: hook rate (plays÷impressions), hold rate (thruplay÷plays), the p25→p100 retention curve, and which third of the video leaks.
- **`apb playbook funnel-leak`** (signal, 14d) — locates the leakiest conversion-funnel stage (CTR → LPV → ATC → IC → Purchase) and attributes it (creative / landing page / offer / checkout).
- **`apb playbook signal-quality`** (signal, structural) — measurement-quality sibling of `capi-dual-signal`: standard-event coverage, CAPI server/web split, advanced-matching breadth, and `match_rate_approx` when Meta returns it (graceful proxy when gated).
- **`apb playbook delivery-pacing`** (scaling, 7d) — per-ad-set under-delivery cause classification: budget-capped vs learning-limited vs bid/audience-constrained.
- **`apb playbook bid-strategy`** (scaling, 30d) — bid strategy vs realized CPA/ROAS: COST_CAP throttling, uncapped scaled spend, MIN_ROAS floor misses.
- **`apb playbook segment-performance`** (signal, 30d) — per-segment (device / placement / age / gender) waste audit with ready-to-attach `value_rule` bid-down specs; honors the iOS conversion-breakdown limit (age/gender = delivery-efficiency only).
- **`apb playbook advantage-adoption`** (scaling, 30d) — advisory audit of Advantage+ structure adoption (`smart_promotion_type` + Advantage+ Audience) with manual-sales migration candidates. Never writes (ASC creation was removed in Marketing API v25).

All eight return the standard `{ grade, score, summary, findings, recommendations }` envelope (or `insufficient_data` when there's nothing to analyze) and are read-only.

### Notes
- `delivery-pacing` / `bid-strategy` assess **ad-set-level** budgets; on CBO (campaign-budget) accounts `delivery-pacing` returns `insufficient_data` rather than a misleading score — campaign-level pacing is a planned follow-up.
- `signal-quality` uses an advanced-matching-breadth + coverage + CAPI proxy when Meta gates `match_rate_approx` (EMQ), and surfaces the real value automatically when a token has Dataset Quality access.

## [0.4.6] — 2026-05-31 (playbook metadata correction: all 24 valid & consistent)

No new commands (still 246 leaves). Corrects playbook metadata drift across the catalog, CLI, API, and frontend, and makes `/playbooks/batch` cover all 24. Most changes are metadata/docs with **zero behavior change**; the batch + scope items are API-side (additive, fail-closed).

### Fixed
- **`apb playbook catalog` default windows now match what actually runs.** The catalog advertised longer default lookbacks (e.g. fatigue-index 30d) than the CLI/API/UI actually use (28d). Lowered the catalog's `default_days` for 9 playbooks to the real runtime defaults — the displayed window now equals the executed window. (The CLI/API/UI defaults were already correct; only the catalog metadata was stale.)
- **`creative-mix` / `launch-check` no longer accept a `--days`/`--since` flag the engine silently ignored.** Both are structural audits (they inspect current creative/setup config, not a time window), so the no-op flags were removed and the phantom `default_days` dropped from the catalog for all 6 structural playbooks (also broad-targeting-audit, event-hierarchy-audit, capi-dual-signal, retargeting-compression).
- **Rate-limit cooldown test** updated to the v0.4.5 `MetaError::RateLimit` contract (a masked break — the cooldown short-circuit now returns the first-class variant; the test still asserted the old `Api{RateLimit}` shape and was skipped by the `--lib` test gate).

### Changed (API — server rebuild, no client impact)
- **`POST /api/v1/playbooks/batch` now runs all 24 playbooks** (was 10). Added the 14 missing dispatch arms + per-slug scope mappings (5 core / 19 agency, fail-closed on unknown slugs) and raised the per-request cap to 24.
- **`GET /api/v1/playbooks/catalog` is no longer agency-gated.** The static directory is now readable by any authenticated tenant (drives the upgrade/upsell UI); `summary` stays at the lowest playbook tier. Previously both fell through to the agency-only `read:playbooks:full` scope (a Professional-tier 403).

### Docs / internal
- `playbook evaluate` reference rewritten to the real 5-play model (SCALE / FATIGUE_RESET / CREATIVE_REFRESH / WAIT_FOR_SIGNAL / MAINTAIN) — the previous "9 triggers" never existed in code.
- Removed dead `apb-cli` `commands/playbook.rs::evaluate()` orphan; fixed the stale "Learning pillar (4)→(5)" comment and "15 playbooks" doc counts.
- New `check_playbook_parity.py` CI guard + committed `playbook-catalog.fixture.json` + strengthened frontend test — assert pillar / default_days / scope parity across catalog ↔ API ↔ frontend so this drift can't silently recur.

No command-surface change (still 246 leaves). Error-shape fix only; exit codes and HTTP statuses are unchanged.

### Fixed
- **Terminal Meta rate-limit errors now serialize as `code: "rate_limited"` (was `"api_error"`) in `--json`**, with the wait window surfaced as `error.details.retry_after_ms`. Previously the retry loops and backpressure-cooldown short-circuits in the Meta client returned a generic `Api{error_class: RateLimit}` error, so `--json` consumers saw `"api_error"` with no retry window — indistinguishable from an ordinary API failure. They now return the first-class `RateLimit` variant, so agents/CI scripts can branch on `rate_limited` and read `retry_after_ms` directly. As a side effect, the human-mode error gains the **"Wait ~Ns, then retry."** bullet (driven by the same `retry_after_ms`). Exit code stays `5` (network class) and the HTTP API stays `429` — only the JSON `code` token and `details` changed.

## [0.4.4] — 2026-05-31 (rate-limit UX: visible backoff + opt-in throttle)

No command-surface change (still 246 leaves). Behavioral/UX only, with safe defaults — behavior is unchanged unless `APB_THROTTLE` is set or a 429/5xx is hit in human mode.

### Added
- **Live backoff feedback.** On a Meta 429/5xx the CLI now prints a one-line stderr notice before each retry — e.g. `⚠️  Meta rate limit — retrying in 8s (retry 1/3)` — instead of pausing silently. Suppressed under `--json` / `--no-input` so captured output stays clean.
- **Actionable rate-limit error.** When retries are exhausted, the human-mode error appends guidance: how long to wait, that Meta's limit is an **ad-account-level rolling usage score (not a daily quota)**, `apb doctor quota` to check headroom, burst-reduction tips, the `APB_THROTTLE` opt-in, and the Ads-API-access-tier caveat. (`--json` already carried `retry_after_ms` in `error.details`.)
- **Opt-in preemptive throttle (`APB_THROTTLE=1`).** Off by default. When enabled, the CLI persists per-account peak Meta usage to `~/.apb/throttle/<acct>.usage.json` (120s TTL) and pre-sleeps before requests once pressure crosses the soft/hard thresholds (`META_BACKPRESSURE_SOFT/HARD_PCT`, default 60/80 → 250/2000ms). Works **within a run** (in-memory reading) and **across rapid back-to-back invocations** (persisted snapshot) — bringing the SaaS server's 60/80 backpressure model to the CLI for high-fanout agent loops.

### Notes
- Complements the existing reactive protections (Retry-After-aware exponential backoff + the 10-minute cross-invocation cooldown after a 429). The API server path is untouched — notices are CLI-human-mode only.

## [0.4.3] — 2026-05-30 (advantage-plus placements include Threads)

### Fixed
- **`--placements advantage-plus`** now includes **Threads** — `publisher_platforms` is `facebook, instagram, audience_network, messenger, threads` (was 4 platforms, silently excluding Threads — narrower than Meta's true automatic/Advantage+ default). Live-verified Meta accepts + persists it. No command-surface change (246 leaves).

## [0.4.2] — 2026-05-30 (Value Rules + targeting/upload fixes)

`cli_leaf_count` 242 → 246 (new `value-rule` domain). No new scopes (value rules use `read:campaigns` / `write:campaigns`).

### Added
- **Value Rules (bid multipliers)** — new `value-rule create | list | show | delete` domain. A `value_rule_set` raises/lowers the bid for users matching criteria (e.g. bid +20% for iOS users). Build a single rule from flags (`--adjust`/`--adjust-value`/`--criteria-type`/`--values`) or pass a full multi-rule array via `--spec-file`. Criteria types: `GENDER`/`AGE`/`OS_TYPE`/`LOCATION`/`PLACEMENT`/`DEVICE_PLATFORM`/`CONVERSION_LOCATION`/`OMNI_CHANNEL`/`URL`/`AUDIENCE_LABEL`. Schema reverse-engineered + live-verified against Meta v25 (`POST /act_<id>/value_rule_set`). HTTP equivalent at `/api/v1/value-rules`.
- **`adset create --value-rule-set-ids`** — attach value rule sets to an ad set (Meta's write-only `value_rule_set_ids` param; not read back via `adset get`).
- **Docs:** documented that the v25 ad set has **no separate "attribution model" field** — `attribution_spec` (windows) is the only lever, "Standard" = the default. Traffic performance goals (`--optimization-goal LANDING_PAGE_VIEWS` / `LINK_CLICKS`) and the cost-per-result goal (`--bid-strategy COST_CAP --bid-amount`) were already supported.

### Fixed
- **`targeting interest-validate --ids`** validated by interest *name* (Meta's `interest_list` param) instead of by ID, so it reported every interest invalid. Now uses `interest_fbid_list` — returns real validity + names and flags deprecated interests.
- **`creative upload-video` named every asset "Default"** — title/name were set in the resumable upload's `start` phase (which Meta ignores); moved to the `finish` phase. Now the asset name = `--name`, else the file basename.

### Known limitation
- Meta does not support deleting a `value_rule_set` through this API path on all accounts/tokens (returns "Unsupported delete request"); `value-rule delete` surfaces that error — delete in Ads Manager if rejected.

## [0.4.1] — 2026-05-29 (customer live-test fixes)

Fixes surfaced by an end-to-end live validation of the v0.4.0 write surface against a real Meta ad account (image + video DCO campaigns, paused). No new commands or scopes (`cli_leaf_count` stays 242).

### Fixed
- **Targeting builder `--interests` / `--exclude-interests` never resolved a NAME** — `resolve_interest_ids` indexed a `{"data":[…]}` envelope, but `interest_search` returns a bare array, so every interest name failed with "no interest found matching …" (only numeric IDs worked). Now indexes the array directly.
- **`creative upload-image` rejected an extensionless `--name`** — the asset name was used as the multipart filename with a hardcoded `application/octet-stream` MIME, so Meta returned `(#100) The type of file is not supported` for e.g. `--name "my-logo"`. Now sniffs the image magic bytes to set an accurate content-type and guarantees the multipart filename carries the right extension (png/jpg/gif/webp/bmp).
- **`adset get` couldn't read back several v0.4.0 write fields** — added `is_dynamic_creative`, `dsa_beneficiary`, `dsa_payor`, and `bid_constraints` to the requested field set so a created ad set's DCO/DSA/min-ROAS settings actually appear on read-back.
- **`--enhancements standard` broke creative-create** — Meta removed the umbrella `standard_enhancements` opt-in (now rejected with "… has been deprecated. Please choose to set individual features instead."). `standard` is now a no-op (with a deprecation note); CSV feature keys are upper-cased to match Meta's `creative_features_spec` enum (e.g. `IMAGE_ANIMATION`, `TEXT_OVERLAY_TRANSLATION`).
- **Inline DCO (`creative create-dynamic`) with `--video` failed** — the inline `asset_feed_spec` never set `ad_formats` and always emitted a separate `images` array, so combining `--image` + `--video` hit Meta "an asset feed can have exactly one ad format". Now derives exactly one format: a video feed is `SINGLE_VIDEO` (image hashes become per-video `thumbnail_hash`), an image-only feed is `SINGLE_IMAGE`.

### Internal
- Made `cli_resolver_cache_test` deterministic — its four tests mutate the process-global `HOME`, so they now serialize on an in-test async lock instead of relying on `--test-threads=1` (which `cargo test --workspace` doesn't pass), keeping the binding test gate green under default threading.

## [0.4.0] — 2026-05-29 (meta-v25-field-coverage)

Single batched release of the 3-tier Meta Marketing API v25 write-field-coverage workstream (correctness → capability → ergonomics). `cli_leaf_count` 241 → 242 (new `audience share`). No new scopes.

### Added — Meta v25 field coverage, Tier 1 (correctness) — `meta-v25-field-coverage`
- **Ad set:** `--dynamic-creative` (enables DCO — the CLI previously hardcoded it off), `--destination-type` (WhatsApp/Messenger/app/on-platform objectives), `--attribution-spec` (+ rejects v25-invalid 7d/28d view-through windows, removed 2026-01-12), `--dsa-beneficiary`/`--dsa-payor` (EU DSA; advisory when targeting EU countries without them).
- **Campaign:** `--special-ad-category-country` (Meta requires it when a special ad category is set — now fails loud locally instead of a Meta 400).
- **Creative:** `--instagram-user-id` (top-level v25 field) on the image/video simple builders; `--instagram-actor-id` kept as a deprecated alias (Meta deprecated it 2025-09-09).
- **CAPI:** per-field PII normalization in `hash_pii_fields` (phone→digits, US-5 zip, YYYYMMDD dob, city/state letters-only, gender f/m, ISO-2 country) — fixes silent match-rate (EMQ) loss from the prior generic lowercase.
- **Audience:** `customer_file_source` defaults to `USER_PROVIDED_ONLY` for `CUSTOM` audiences (was a hard `(#100)` failure when omitted).

### Added — Meta v25 field coverage, Tier 2 (capability) — `meta-v25-field-coverage`
- **Ad set Advantage+ relaxation:** `--advantage-detailed-targeting` (sets `targeting_automation.advantage_audience=1`), `--advantage-lookalike` / `--advantage-custom-audience` (build `targeting.targeting_relaxation`).
- **Ad set min-ROAS / bid caps:** `--bid-constraints` (raw JSON, e.g. `{"roas_average_floor":12000}`) with validation — `LOWEST_COST_WITH_MIN_ROAS` requires a positive floor; `COST_CAP`/`LOWEST_COST_WITH_BID_CAP` require `--bid-amount`.
- **Creative enhancements (Advantage+):** `--enhancements standard|none|<csv>` on the image/video simple builders → per-feature `degrees_of_freedom_spec.creative_features_spec.*.enroll_status` (the dead `enable_standard_enhancements` bundle is never emitted). A deliberate opt-in is whitelisted in the creative auditor; the carousel/collection/FORMAT_AUTOMATION format-expansion trap still blocks.
- **Inline DCO completeness:** `creative create-dynamic` gains `--description`, `--video` (pre-uploaded IDs), and `--optimization-type` on the inline `asset_feed_spec` path.
- **CAPI value optimization:** `pixel send-event` gains `--contents` (`custom_data.contents[]`), `--content-category`, `--predicted-ltv`, plus `--lead-id` / `--subscription-id` / `--fb-login-id` on `user_data` (unhashed IDs — closes the leadgen → offline-conversion loop).
- **Value-based audiences:** `audience create --value-based` (sets `is_value_based=true`) + `LTV` / `VALUE` schema codes for `audience users-add` (numeric, sent unhashed) — value-based audiences are now buildable end-to-end.
- **Leadgen quality:** `leadgen create` now pre-flights for a privacy policy (`privacy_policy{url,link_text}` or legacy `privacy_policy_url`) and fails loud without one. The example spec (`docs/examples/leadgen-form-spec.json`) gains `is_optimized_for_quality`, `context_card`, a qualifier question, structured `privacy_policy`, and `thank_you_page`.

### Added — Meta v25 field coverage, Tier 3 (ergonomics) — `meta-v25-field-coverage`
- **`--extra-fields` escape hatch** on `campaign create` + `adset create` — a raw JSON object shallow-merged into the request body for any Meta field apb doesn't expose as a flag. Bypasses validation (advisory) and **fails loud on a key collision** with an apb-managed field. Kills the "no full-body passthrough" gap class.
- **Targeting builder** on `adset create` — build the `targeting` spec from flags instead of hand-authored JSON: `--countries`/`--regions`/`--cities`/`--exclude-countries`, `--age-min`/`--age-max`/`--genders`, `--interests` (name→ID via search) / `--behaviors`, `--exclude-interests`, `--custom-audiences`/`--exclude-custom-audiences`, `--locales`/`--device-platforms`/`--user-os`. Mutually exclusive with `--targeting`/`--spec-file` (fails loud).
- **Campaign create/update parity:** `campaign create` gains `--spend-cap`, `--start-time`, `--stop-time`, `--promoted-object`; `--bid-strategy` is validated against the v25 enum on both campaign + ad set.
- **CAPI breadth + LDU:** `pixel send-event` gains `--first-name`/`--last-name`/`--external-id` (hashed), `--client-ip`/`--client-user-agent`/`--fbc`/`--fbp` (unhashed match signals), and Limited Data Use `--ldu`/`--dpo-country`/`--dpo-state` (CCPA `data_processing_options`).
- **Audience completeness:** `audience create` gains `--prefill`/`--opt-out-link`; `audience create-lookalike` gains `--starting-ratio` (range), `--lookalike-type`, `--is-financial-service`; new **`audience share`** subcommand shares a custom audience with another ad account (`POST /{id}/adaccounts`). One new CLI leaf (241 → **242**).

### Fixed
- **Compose** posted `special_ad_categories` as the literal string `"[]"` instead of a JSON array — migrated `ComposeSpecCampaign.special_ad_categories` to `Vec<String>`.
- **`apb-api` had not compiled on `main` since v0.3.0** — the v0.3.0 `objective_pack`/`volume`/`scenario` signature changes were never propagated to the HTTP routes (CI built `apb-cli` + ran parity scripts but never compiled `apb-api`). Routes fixed, and **`cargo build -p apb-api` added to `cli-parity.yml`** so it can't recur.

## [0.3.0] — 2026-05-29 (cli-account-switching + cli-flag-wiring)

### Added — ergonomic account switching (cli-account-switching)
Switch the active ad account by **name**, and — with a profile — switch its Meta token at the same time, so the "token can't reach this account" `(#200)` mismatch can't recur.
- **`apb account use <profile|name|act_…|123456>`** — set the active account by profile name, account-name substring, `act_` id, or numeric id; a bare name is matched against the accounts the current token can reach; prints the resolved account + a reachability hint.
- **`apb account profile add|list|remove`** — named profiles binding an account to its token. The token is referenced by the **name of an env var** (`--token-env ACME_TOKEN`), never stored in plaintext. In `META_OAUTH=DISABLED` mode the active profile's `token_env` supplies the BYO Meta token (an explicit `META_ACCESS_TOKEN` still wins).
- **`apb account current`** — shows the active account, its profile, and which accounts the token actually reaches — flagging a token/account mismatch before a command 403s.
- Net **+5 CLI leaves (236 → 241)**; CLI-local (no new API endpoints). `~/.apb/config.json` gains `account_profiles` + `active_profile`, both back-compatible with older binaries.

### Fixed — silently-dropped CLI flags (cli-flag-wiring)
Three documented flags were parsed by clap and then absorbed by a `{ .. }` rest-pattern in dispatch before reaching the service — the same bug class as the v0.2.2 `--name` fix. Found by a static drift audit (`docs/tasks/cli-audit.md`). Metric math is covered by new `apb-core` unit tests; **live behavioral validation against a real ad account is deferred to the operator** (the audit ran read-only, no Meta calls).
- **`metrics objective-pack --objective`** now returns the documented per-objective metric pack (sales / leadgen / engagement / awareness) instead of ignoring the flag; `--days` is honored (was hardcoded 30). With no `--objective`, the prior by-objective overview is preserved.
- **`learning volume`** now scopes by `--campaign` / `--adset` and filters by `--event`, reporting weekly optimization-event volume vs learning-phase exit thresholds (was account-wide entity *counts*, ignoring every flag).
- **`dataset scenario --budget`** now derives the projection multiplier from the target budget vs current daily spend (was a fixed 1.0/1.5/2.0× sweep that ignored `--budget`); adds the documented `--event` / `--creative-velocity` flags and emits risk flags + preconditions.

### Added
- **Flag-wiring CI lint** (`rust/scripts/check_flag_wiring.py`, wired into `cli-parity.yml`) fails CI on any *new* clap flag swallowed by a `{ .. }` dispatch pattern. Current known drops are grandfathered in `rust/tasks/ci/api-parity/flag-wiring-baseline.json` (51 arms) so the gate prevents regressions while the backlog is worked down.

## [0.2.2] — Unreleased (cli-asset-naming Sprint 1)

**Added — name uploaded assets.** Every image/video upload path now accepts an explicit asset name; when omitted it defaults to the file's basename (filename + extension), which was already the de-facto default.

### Added
- **Builders:** per-asset `--image-name` / `--video-name` / `--thumbnail-name` / `--hero-image-name` on `creative create-image-simple`, `create-video-simple`, `create-lead-form-ad`, `create-catalog-creative`, `create-story-template`, `create-reels-video-template` (distinct from the builders' `--name`, which is the *creative* name).
- **`creative upload-video --title`** — display title, separate from the asset `--name`; defaults to the asset name.
- **API:** `POST /api/v1/creatives/upload-image` and `/upload-video` accept an optional `name` multipart field (defaults to the uploaded filename).
- Videos now set Meta's advideos `name` field (was only `title`).

### Fixed
- **`creative upload-image --name` was silently ignored** (the dispatch dropped it; images were always named by basename). It now sets the asset name.
- **Robust image-upload hash extraction:** `resolve_image_input` now reads `result.hash`, else the `images.<name>.hash` envelope, else a single entry, and surfaces Meta's error message instead of a generic "no hash" — addressing the `upload_image returned no hash for <file>` failures on otherwise-valid images.

### Changed
- **`creative upload-video --name` now sets the asset name** (Meta advideos `name`) rather than the display title. Use `--title` for the display title. Behavior change.

No new commands/endpoints/scopes (flags only; stays 236/236).

Deferred (follow-up): explicit naming on raw `creative create-image`(DCO multi-image)/`create-video --thumbnail` and the single-image quick-create path — these keep the basename default for now (DCO needs a parallel name-list design).

## [0.2.1] — Unreleased (cli-account-precedence Sprint 1)

**Fixed — ad-account resolution precedence.** `META_AD_ACCOUNT_ID` (from the shell env or the `.env` the binary ran from) now **takes precedence over** the persisted global `~/.apb/config.json` `default_account`. Previously the hidden global file silently outranked the documented `.env`, so swapping the account in `.env` had no effect and commands kept targeting a stale default — often surfacing as a confusing `(#200) Ad account owner has NOT granted ads_management` when the token had no rights on the silently-chosen account.

### Changed
- **Account precedence is now:** `--account` flag → `META_AD_ACCOUNT_ID` (.env / env) → `~/.apb/config.json` `default_account` → SaaS tenant default → auto-discovery. (Was: flag → `~/.apb/config.json` → env.)
- The env-derived account also passes the SaaS `can_access_account` gate — if a tenant isn't authorized for the `.env` account, the command returns `account_not_authorized` (surfacing intent) instead of silently substituting the global default.

### Added
- **Transparent account reporting:** each run prints `[apb] account: <act_id> (source: --account flag | env META_AD_ACCOUNT_ID | ~/.apb/config.json default)` to stderr (suppressed under `--json`).
- **Override warning:** when `META_AD_ACCOUNT_ID` overrides a *differing* `~/.apb/config.json` default, `apb` prints a loud `note:` naming both accounts so the override is never silent.

No new commands, endpoints, or scopes (stays 236/236). Pure CLI resolution change; `apb-api` unaffected.

## [0.2.0] — 2026-05-27

**Agency-gaps-v2 workstream.** Four phases of the gap analysis at `docs/tasks/agency-gaps-may-26-v2.md` shipped together: creative format auditor, placement presets, ergonomic builders + leadgen ad-create, built-in compose presets. Net surface: **+7 CLI leaves, +7 API endpoints (229 → 236), zero new tier scopes, zero migrations.** 86 new unit tests pass.

### Added — Creative format auditor (Phase 1, Sprint 1)

- **`apb creative create-*` / `update` now audit specs for unintended Meta v25 format-expansion fields.** Detects 11 risks (CAROUSEL, COLLECTION, AUTOMATIC_FORMAT, CAROUSEL_IMAGE, CAROUSEL_VIDEO, FORMAT_AUTOMATION, degrees_of_freedom_spec, contextual_multi_ads, product_set_id, template_url, `{{product.*}}` syntax). When `--execute` is set with unwhitelisted findings, exits **2** with an actionable error naming each detected risk and the `--allow-*` flag that whitelists it. Fires BEFORE the env-var write gate so the spec-fix message surfaces first. CI use: `--strict-format` upgrades dry-run findings to errors. Spec-review: `--audit-only` runs the auditor and exits 0 without writing. The customer-account fix: a single-image creative whose `asset_feed_spec` carried `CAROUSEL/COLLECTION/FORMAT_AUTOMATION` is now blocked at dry-run. See `rust/docs/CREATIVE_AUDITOR.md`.
- 8 new flags on each affected creative command: `--allow-carousel`, `--allow-collection`, `--allow-automatic-format`, `--allow-format-automation`, `--allow-catalog-template`, `--strict-format`, `--audit-only`, `--creative-format <kind>`.
- API parity: matching `allow_*` / `strict_format` / `audit_only` JSON body fields on `POST /api/v1/creatives` + `/dynamic` + `/collection` + `PATCH /api/v1/creatives/{id}`.

### Added — Placement presets (Phase 2, Sprint 2)

- **`apb adset create` + `adset update-targeting` now accept `--placements <preset>`** — expands one of 6 curated shapes into v25 `publisher_platforms` / `facebook_positions` / `instagram_positions`. Presets: `feed`, `stories`, `reels`, `stories-reels`, `feed-stories-reels`, `advantage-plus`. Merges cleanly with operator `--targeting` JSON; **fails loud on conflict** (exit 2, message names both sides). IG's feed equivalent is named `stream` in v25 — the preset handles that.
- API parity: `placements` field on `CreateAdsetBody` + `UpdateTargetingBody` accepts the same kebab-case names via `PlacementPreset::parse_kebab`.

### Added — Ergonomic creative builders + leadgen ad-create (Phase 3, Sprint 3)

- **6 new `creative create-*-simple` / `*-template` builders.** Take operator-friendly flags (`--page-id --image --headline --body --url --cta` etc.) and build the v25 `AdCreative` spec internally — no JSON authoring. All `--image` / `--video` / `--thumbnail` / `--hero-image` flags accept Meta hashes/IDs or local file paths (auto-uploaded under `--execute`).
  - `creative create-image-simple`
  - `creative create-video-simple`
  - `creative create-lead-form-ad` — **first `lead_gen_form_id` injection in the codebase**
  - `creative create-catalog-creative --format <single|carousel|collection|automatic>` — auto-wires the matching auditor `--allow-*` flag so explicit format intent doesn't trip the auditor
  - `creative create-story-template` — emits `story_advisories` (9:16 reminder, safe-zone, ≤15s video)
  - `creative create-reels-video-template` — emits `reels_advisories` (9:16, ≤90s)
- **`apb leadgen ad-create` end-to-end orchestrator.** One command: validates campaign objective is `OUTCOME_LEADS`, verifies the form belongs to the page (Page-token check fires FIRST so token failures surface before any write), creates lead-form creative referencing `lead_gen_form_id` in `link_data.call_to_action.value`, creates the ad. **Reverse-pause rollback** if ad-create fails after creative succeeded.
- API parity: 7 paired endpoints — `POST /api/v1/creatives/{image-simple,video-simple,lead-form-ad,catalog,story-template,reels-video-template}` + `POST /api/v1/leadgen/ad-create`.
- Baseline `endpoint_count` + `cli_leaf_count` bumped **229 → 236** in lockstep with the +7 code change.

### Added — Built-in compose presets (Phase 4, Sprint 4)

- **`apb campaign compose-from-spec --preset <name>` now accepts 6 built-in preset names** — produces full campaign + adset + creative + ad stacks from operator-friendly args (`--campaign-name --page-id --daily-budget` + per-preset extras like `--form-id`, `--catalog-id`, `--product-set-id`, `--pixel-id`).
  - `sales-video`, `sales-carousel`, `lead-form`, `catalog-sales`, `reels-video`, `stories-video`
  - `catalog-sales` auto-switches optimization goal to `OFFSITE_CONVERSIONS` when `--pixel-id` is given, else falls back to `LINK_CLICKS`
  - `reels-video` / `stories-video` reuse Sprint 2's placement shapes
- **Built-in preset names take precedence over user-saved presets.** Shadow collision (user-saved preset with a built-in name) exits 2 with a clear shadowing message — NEITHER preset is silently used.
- API parity: `ComposeFromSpecBody` extended with `preset_name` + 7 preset arg fields. `spec` made optional. Same shadow-collision logic server-side.

### Changed

- Parity baseline counts: `endpoint_count` 229 → 236, `cli_leaf_count` 229 → 236, `route_module_count` unchanged at 25.
- `CLAUDE.md` + `rust/CLAUDE.md` surface-size references updated.
- API HTTP mapping in `rust/docs/API_REFERENCE.md` extended with the 7 new endpoint rows + a "v0.2.0 Ergonomic Builders" section.

### Pattern reference

All v0.2.0 pre-flight checks follow the v0.1.20 `validate_*()` / `*_advisories()` split established in `services/adset.rs:72,109,194` for the pacing/dayparting work. Pure functions, no I/O, run before any gate check, surface findings in dry-run preview AND in the actionable error on `--execute`.

## [0.1.20] — 2026-05-25

Pacing & scheduling alignment — close the gaps found in the 2026-05-25 live dayparting validation. Headline: catch the "$350 lifetime over a 10-hour flight" class of mistake before the API call.

### Added
- **Dayparting-windows-vs-flight guard.** `adset create`/`update` now reject (exit 2, during dry-run) a daypart `adset_schedule` whose window(s) fall entirely outside the flight (`start_time`→`end_time`) and could never deliver — the error names the dead windows. Enforced only for `timezone_type=ADVERTISER` windows (exact account-tz comparison); `USER`-tz windows are per-viewer-local and skipped (no false positives). Best-effort: absent/unparseable times, or a flight ≥ 7 days, pass through.
- **Pacing advisories (non-blocking).** Lifetime-budget setups Meta accepts but that under-deliver now surface an `advisories` array in the create/update result (visible in the dry-run preview): flight < 24h, flight < 6 days (learning phase), or a lifetime/dayparted ad set with no `--end-time`.
- **`pacing_type` in `adset list`.** List rows now show the raw pacing mode (`standard`/`day_parting`) alongside the existing `dayparting` flag.

### Changed
- **`adset create` dry-run preview now echoes the full request body.** `would_create` previously showed only a curated subset (name/campaign/optimization_goal/billing_event/status/schedule); it now includes `lifetime_budget`, `targeting`, `promoted_object`, `pacing_type`, `bid_strategy`, and the flight — so the budget/conversion wiring can be verified before `--execute`. (Targeting + promoted_object JSON are now also validated during dry-run.)

## [0.1.19] — 2026-05-25

Pre-flight create guards — catch two common Meta v25 rejections before the API call (during dry-run), with actionable messages, instead of learning the rule from a post-hoc Meta error.

### Added
- **Campaign objective must be ODAX.** `campaign create` (and `compose-from-spec`) now reject a non-v25 objective up front with a legacy→ODAX hint (e.g. `CONVERSIONS → OUTCOME_SALES`, `LINK_CLICKS → OUTCOME_TRAFFIC`). Valid: `OUTCOME_AWARENESS, OUTCOME_TRAFFIC, OUTCOME_ENGAGEMENT, OUTCOME_LEADS, OUTCOME_SALES, OUTCOME_APP_PROMOTION`.
- **Conversion ad set requires `promoted_object`.** `adset create` (and `compose-from-spec`) with `--optimization-goal OFFSITE_CONVERSIONS` (or `VALUE`) and no `--promoted-object` now fails fast (exit 2) telling you to pass a pixel + event (`{"pixel_id":"…","custom_event_type":"PURCHASE"}`), instead of Meta rejecting the create later.

Both guards are deterministic (no false positives on valid setups) and fire during dry-run. The `optimization_goal × billing_event` compatibility matrix is intentionally **not** hard-blocked (too broad to encode safely) — deferred to a future soft advisory.

## [0.1.18] — 2026-05-25

Dayparting **readback** fix — `adset get` couldn't see a schedule Meta had actually persisted.

### Fixed
- **`adset get` now returns the full ad-set state, including `pacing_type` and `adset_schedule`.** The field list previously omitted `pacing_type, adset_schedule, effective_status, updated_time` (plus `configured_status, budget_remaining, destination_type, attribution_spec`), so after a successful dayparting update `adset get` showed no schedule even though Meta had persisted it (a direct Graph fetch confirmed it was there). This was a **readback gap, not a persistence bug** — creation/update were working. Both the CLI and the HTTP API GET use the corrected field list.

### Added
- **Persisted-state verification on `adset update`.** After an executed update that sets a schedule, the response now carries a `verification` block read back fresh from Graph — `{verified, pacing_type, adset_schedule}` — so you get *confirmed persisted*, not optimistic success.
- **`adset list` now surfaces `lifetime_budget` and a `dayparting` flag.** Dayparted ad sets run on a lifetime budget, so the old summary (daily-budget only) rendered `-` and hid them.

## [0.1.17] — 2026-05-25

Day-parting safety: catch the daily-budget rejection during dry-run instead of on `--execute`.

### Fixed
- **`adset update` now pre-flights the budget type before adding a schedule.** Adding day parting (`--daypart-hours` / `--adset-schedule`) to a **live** ad set that's on a **daily budget** — or whose **CBO campaign** is on a daily budget — used to pass the dry-run and then be rejected by Meta (`Campaigns with day parting enabled do not support daily budgets`). The CLI now looks up the existing budget type and fails fast (exit 2) with an actionable message: create a **new** ad set/campaign with a **lifetime budget**, since Meta freezes budget *type* at create (`Changing from lifetime to daily budget or vice versa is not allowed`). The check is best-effort — a failed lookup never blocks the update; only a clearly daily-budget entity errors. (The create-time guard for `--daypart-hours` + `--daily-budget` was already present since 0.1.15; this extends it to the update path the dry-run couldn't see.)

## [0.1.16] — 2026-05-24

Workflow ergonomics found while building the dayparted campaign — three quality-of-life additions for the duplicate-and-optimize loop.

### Added
- **`targeting geo-resolve --regions "Connecticut,Indiana,Washington" [--cities …]`** — batch-resolves region/city **names → Meta keys** (wrapping `geo-search`, preferring an exact US match) and emits a ready-to-paste `geo_locations` fragment plus `resolved`/`unresolved` lists. No more one search per state.
- **`created_time` / `updated_time` in `ad list`** — so "the recent video/ad from the last 7-14 days" can be picked reliably. (Meta's ad *creative* object doesn't expose `created_time`; use `ad list` recency, since ads reference their creative.)

### Changed
- **Richer `campaign compose-from-spec` dry-run preview.** `would_create` now shows, per ad set: `status`, `daily/lifetime_budget`, `billing_event`, `promoted_object`, a `targeting_summary` (countries + region/city counts + age), and `adset_schedule`; per ad: `name`, `status`, and a creative brief (type + id/name); plus campaign `status`/budget and a PAUSED/ACTIVE note.

## [0.1.15] — 2026-05-24

Ad-set **dayparting / ad scheduling** support — the one Meta deployment surface APB couldn't reach. Validated end-to-end on a live account (lifetime-budget ad set + 4-window schedule accepted by Meta).

### Added
- **`adset_schedule` (dayparting) on `adset create`, `adset update`, and `campaign compose-from-spec`** (and the HTTP API `POST/PATCH /api/v1/adsets`). Pass an explicit Meta-format array via **`--adset-schedule`** (inline JSON or file), or build one from hours with **`--daypart-hours "9,12,16,19,21"`** (`--daypart-days 0-6`, `--daypart-timezone USER|ADVERTISER`). Consecutive hours merge into windows.
- The CLI **auto-sets `pacing_type=["day_parting"]`** when a schedule is present (Meta rejects a schedule otherwise), unless you pass an explicit `--pacing-type`.

### Fixed / Validation
- **Dayparting requires a lifetime budget.** A schedule combined with `--daily-budget` now fails fast: *"adset_schedule (dayparting) requires a lifetime budget; daily-budget ad sets can't use fixed daypart scheduling…"* — instead of an opaque Meta 400. Lifetime ad-set budgets pass; campaign-CBO (no ad-set budget) passes through for Meta to validate.
- Dry-run preview for `adset create` now includes the resolved `adset_schedule`.

## [0.1.14] — 2026-05-24

Targeting helper fixes found while building a duplicate-and-optimize workflow (top-15 states, dayparting, ADD_TO_CART) for a live account. The dry-run mutation path was fine; the targeting *lookup/estimate* helpers were broken.

### Fixed
- **`targeting geo-search --geo-type region` (and `city`, `geo_market`, …) no longer 400s.** The CLI was sending the location-type value straight through as Meta's `type=` param (`type=region`), which Meta rejects with "Unsupported get request". Location-type values now correctly run against `type=adgeolocation` with a `location_types` filter; only real Meta search types (`adgeolocation`, `adcountry`, `adzipcode`, …) are sent as `type=`. (apb-core → CLI + HTTP API.)
- **`targeting estimate --spec-file` / `delivery-estimate --spec-file` now read the file.** They were forwarding the literal *path* as the targeting spec, so Meta replied "Targeting spec must be an associative array". The file is now read to its contents (inline `--spec` unchanged). Same latent bug fixed in `adset create --spec-file`.

### Added
- **Pre-flight targeting validation.** A targeting spec whose `geo_locations.regions`/`cities` entries carry a name but no Meta `key` now fails fast with an actionable message (pointing to `geo-search --location-types`), instead of Meta's opaque "type integer is expected but a type NULL was received". Applied to `targeting estimate`, `delivery-estimate`, and `adset create`.

## [0.1.13] — 2026-05-24

Ad-set creation fix found while validating the operator BYO ad-creation flow against a live account — the third Meta-required-field gap in this series (after `is_adset_budget_sharing_enabled` in v0.1.10).

### Fixed
- **`adset create` and `campaign compose-from-spec` now send `targeting_automation.advantage_audience`.** Meta rejects an ad-set create unless this flag is explicitly `0` or `1` ("you need to enable or disable the Advantage audience feature"). The CLI never set it, so any ad-set/compose create with a minimal targeting spec failed mid-funnel. The service now **defaults it to `0` (off)** when absent — honoring whatever targeting you specified — and respects an explicit value already present in the targeting spec. (Shared apb-core fix → also applies to the HTTP API `POST /api/v1/adsets`.)

### Added
- **`adset create --advantage-audience <0|1>`** — opt into Advantage audience (`1`) or force it off (`0`). Overrides any value in `--targeting`. Spec/`targeting_automation` passthrough still works for `compose-from-spec`. Exposed on the HTTP API `POST /api/v1/adsets` body as `advantage_audience`.

## [0.1.12] — 2026-05-24

Access-control hardening for operator BYO mode (follow-up to `meta-static-token-001` / `admin-disable-enforcement-001`). Closes a path where an admin-disabled user/key could keep using the CLI.

### Changed
- **`META_OAUTH=DISABLED` now requires a valid `APB_API_KEY`.** Previously, setting `META_OAUTH=DISABLED` with a local `META_ACCESS_TOKEN` but **no** `APB_API_KEY` silently dropped the CLI into ungated legacy mode — it never contacted AgencyPlaybook, so disabling the user/key in the admin panel had no effect. BYO mode now fails fast with a clear error unless the platform key is present and resolves (login + tier/scope still enforced every run). Pure legacy mode (no `META_OAUTH`, no key — the standalone Meta tool) is unaffected.

### Fixed
- **BYO resolution no longer requires a platform Meta token.** A tenant that never connected Meta (the norm under operator-token mode) now resolves cleanly in BYO mode instead of failing with "Failed to parse TenantContext" — the local token is used, the platform key is still validated for access control.
- **(apb-api / `pg-store` only) Unbound user keys are rejected.** The resolver now refuses a `key_type='user'` API key whose `user_id` is NULL (a legacy key that escapes user-disable revocation); internal/tenant-scoped keys are unaffected. Companion server-side migration backfills and deactivates such keys.

## [0.1.11] — 2026-05-23

Operator bring-your-own Meta token mode (workstream `meta-static-token-001`) — a hidden escape hatch from the per-tenant OAuth broker for self-hosted / single-operator setups, validated end-to-end against a real account.

### Added
- **`META_OAUTH=DISABLED` + `META_ACCESS_TOKEN` (CLI):** when both are set, `apb` still validates your `APB_API_KEY` against the platform (login + tier/scope enforcement unchanged) but uses your **local** `META_ACCESS_TOKEN` for all Meta calls instead of the platform-resolved OAuth token. Lets an operator drive their own (or a client's) Meta account without completing the OAuth / app-review flow. Default-off — unset `META_OAUTH` for normal per-tenant OAuth behavior.

### Fixed
- **Null `meta_token` no longer breaks tenant resolution.** `PgTenantResolver` now decodes the legacy `meta_token` column as nullable, so a tenant that never connected Meta (the norm under operator-token mode) resolves cleanly instead of throwing a decode error. (apb-api / `pg-store` only.)

## [0.1.10] — 2026-05-22

Campaign-creation fixes found while building a live campaign + video ad against a real account (workstream `campaign-creation-fixes-001`). Two CLI gaps that each produced a Meta 400 mid-funnel.

### Fixed
- **`campaign create` now sends `is_adset_budget_sharing_enabled` for ABO campaigns.** Meta rejects a campaign with no campaign-level budget (the ad-set-budget model) unless this field is set explicitly (error subcode 4834011 — "You must specify True or False in the field is_adset_budget_sharing_enabled if you are not using campaign budget"). The CLI never sent it. It now defaults the field to `false` whenever no `--daily-budget`/`--lifetime-budget` is given; when a campaign budget *is* set the field is omitted. Locked in with a `resolve_budget_sharing` truth-table unit test. (Also exposed on the HTTP API `POST /api/v1/campaigns` body as `budget_sharing`.)

### Added
- **`campaign create --budget-sharing <bool>`** — opt into letting ad sets share 20% of their budget (`is_adset_budget_sharing_enabled: true`), or force `false`. Spec files may carry `is_adset_budget_sharing_enabled` / `budget_sharing`.
- **`creative create-video --thumbnail <path-or-hash>`** — video creatives require a thumbnail (`video_data.image_hash`), else Meta returns subcode 1443226 ("Your ad needs a video thumbnail"). The flag accepts a local image path (uploaded for you via `creative upload-image`) or an existing Meta image hash, and injects it as `object_story_spec.video_data.image_hash`. If no thumbnail is supplied (flag or in-spec `image_hash`/`image_url`), the CLI now fails fast with a clear validation error (exit 2) instead of letting the request 400 at Meta.

## [0.1.9] — 2026-05-21

Follow-up to the v0.1.8 review: two fixes that didn't fully take in 0.1.8, re-found on the shipped binary.

### Fixed
- **`playbook capi-dual-signal` now reports real server/browser event volume** (RT-3, take 2). The v0.1.8 rewrite correctly queried `SERVER_ONLY`/`WEB_ONLY` but summed `count` at the wrong level: Meta's `/stats?aggregation=event` returns **time buckets** (`{start_time, end_time, data:[{value,count}]}`), so the per-event counts are nested one level below `data`. Summing the outer rows always yielded `0`, so CAPI-active accounts still saw `server_events_7d:0` / `capi_active:false` / grade `F`. Now walks the nested `{value,count}` items (handling `count` as int or string). Locked in with a unit test (`sum_stats_event_counts`).
- **`playbook learning-accelerator` returns the insufficient-data state when ad sets have no conversions** (RT-5, completion). It still graded `F`/`0` when ad sets were running but recorded zero conversions in the window — there is no learning-phase trajectory to grade without conversions. Now returns `grade:"N/A"`, `score:null`, `insufficient_data:true` (matching `scale-roadmap` and the other diagnostics). The `total_adsets == 0` case was already handled; this adds the `total_conversions == 0` case.

## [0.1.8] — 2026-05-21

Behavioral/bugfix release from a live-account review (findings RT-1…RT-10). No command surface change.

### Security
- **Meta access tokens are now redacted from CLI stdout.** Meta Graph responses embed `access_token=EAA…` inside `paging.next`/`paging.previous` URLs; commands that print raw responses (e.g. `pixel stats`, `pixel events`, `catalog products`, and the CAPI `pixel send-event`/`send-batch` success output) leaked that token to terminal scrollback, CI logs, and piped captures. Tokens are now stripped from paging URLs at the source (so the HTTP API is covered too) and the CLI output formatter redacts any residual token. Opaque `paging.cursors` are preserved, so `--after` pagination is unaffected (RT-2).

### Fixed
- **`playbook capi-dual-signal` no longer reports a false "CAPI off / grade F"** on accounts where the Conversions API is actively firing. It sent the pixel `/stats` window as Unix epoch seconds (Meta expects `YYYY-MM-DD`) and read event counts from the wrong field, so it always saw zero server events. It now queries `SERVER_ONLY`/`WEB_ONLY` over a correct date range (RT-3).
- **Diagnostic playbooks now return a distinct "insufficient data" state** (`grade: "N/A"`, `score: null`, `insufficient_data: true`) when there is nothing to analyze, instead of disagreeing — some previously returned grade A/100 ("nothing flagged") and others grade F/0 ("zero average") for the same empty account (RT-1, RT-5).
- **`report insights --days` rejects `0` and negative values** with a clean "value must be ≥ 1" message instead of returning an ambiguous single-day window (`--days 0`) or a confusing `unexpected argument '-5'` (RT-8, RT-9).
- **`waste-audit` no longer prints `Best CPA adset:  at $0.00`** when no ad set had a conversion — it now says `N/A (no conversions in window)` (RT-10a).
- **`leadgen list` / `leadgen leads` give an actionable hint** when Meta returns `(#190) … Page Access Token` instead of surfacing the raw Graph error (RT-10c).

### Changed
- **Pixel-domain flags accept both `--id` and `--pixel-id` everywhere.** Previously `pixel get`/`stats`/`diagnostics` used `--id` while `pixel signal`/`quality`/`events` and `dataset pixel-*` used `--pixel-id`; both spellings now work across the whole pixel domain via aliases (RT-7).
- **Playbook ad-set counts now name their basis** so they reconcile across playbooks: "delivering in window" (health-score) vs "status-ACTIVE" (creative-mix/broad-targeting/event-hierarchy) vs "total" (duplicate-detect) (RT-6).
- **`apb campaign get --help`** now documents that `--id` accepts a numeric ID, an `@alias`, or an exact campaign name (auto-resolved) (NEW-2).

### Notes
- RT-4 (insights cache "ignores date range") was investigated and is **not a bug**: the response cache key already includes the full query (time range, level, increment). A regression test was added to lock this in. The reported identical spend across `--days 1/7/30` matched an account whose entire spend history fell within the shortest window.

## [0.1.7] — 2026-05-21

### Fixed
- **`apb plan` mutating commands now require the `write:campaigns` scope** (Agency tier+), matching the HTTP API. The CLI previously mapped every `plan` subcommand to `read:campaigns`, so a read-only–tier key could create/validate/execute/canary/approve plans from the CLI even though the API correctly rejected the same operations (`POST /plans/*` is gated `write:campaigns`). `plan list` and `plan doctor` remain `read:campaigns`. No change for Agency+ tiers.

## [0.1.6] — 2026-05-21

### Fixed
- **`apb auth login` now uses the baked production API URL.** It (and the stored-credential `base_url()` default) hardcoded `http://localhost:3000` and ignored the compile-time `APB_DEFAULT_API_URL`, so downloaded binaries failed `auth login` with "Failed to connect to SaaS API at http://localhost:3000" unless `--api-url` was passed. Both now fall back to `cli_resolver::DEFAULT_API_URL` (baked `https://api.agencyplaybook.io` in release builds; localhost only for local dev). Other commands were unaffected — they already resolved through that default.

## [0.1.5] — 2026-05-20

### Changed
- **macOS binary is now Developer ID-signed and notarized.** The `build-macos` CI job codesigns the universal binary (hardened runtime + secure timestamp) and submits it to Apple's notary service before publishing, so macOS no longer shows "Apple could not verify 'apb' is free of malware." A bare Mach-O can't be stapled, so Gatekeeper verifies the notarization ticket online by code hash.

## [0.1.4] — 2026-05-19

### Fixed
- **Linux binary glibc compatibility.** v0.1.3 built on `ubuntu-latest` (now Ubuntu 24.04, glibc 2.39), which made the Linux binary fail to run on Debian 12, Ubuntu 22.04 LTS, RHEL 9, and any older distro. Pinned `build-linux` and `publish` jobs to `ubuntu-22.04` (glibc 2.35) for broader compatibility. Same fix applied to the README's platform compatibility note.

## [0.1.3] — 2026-05-19

Adds a global config file so the downloaded binary works from any directory.

### Added
- `~/.apb/.env` global credentials file. The CLI loads it on every invocation after the project-local `.env`, so users with the downloaded binary set `APB_API_KEY` and `APB_API_URL` once and the CLI works from any cwd.
- Precedence order is now: shell env → CWD `.env` → `~/.apb/.env` → compile-time defaults. CWD wins on conflicts (per-project override pattern).
- Public README rewritten with platform-specific setup blocks (Linux/macOS bash + Windows PowerShell).

### Changed
- `rust/crates/apb-cli/src/main.rs` extended with `dotenvy::from_path(home/.apb/.env)` after the existing `dotenvy::dotenv()` call. Uses the existing `dirs` dep — no new deps added.

## [0.1.2] — 2026-05-19

Restores the Windows binary that was erroneously dropped in v0.1.1.

### Added
- `build-windows` job back in the release matrix (`windows-latest`, target `x86_64-pc-windows-msvc`). Produces `apb.exe` with `APB_DEFAULT_API_URL=https://api.agencyplaybook.io` baked in. RUSTFLAGS path-remap covers `C:\Users\runneradmin\.cargo`. Tee-to-file verification pattern matches Linux + macOS jobs.
- Publish job extended to handle 3 artifacts: writes to `bin/linux-x86_64/`, `bin/macos/`, `bin/windows-x86_64/`.

### Why
v0.1.1 dropped Windows after I misinterpreted "macOS/Linux version — which is what Claude Code does" as a directive to remove Windows entirely. It wasn't — the user was specifying the macOS distribution model (one universal binary instead of separate Intel/aarch64), not eliminating Windows. Windows was the one platform that built cleanly across every prior CI attempt; removing it solved no problem.

## [0.1.1] — 2026-05-19

First end-to-end CI release. Build matrix simplified to 2 jobs (Linux + macOS universal) following Claude Code's distribution model. Windows support deferred to WSL2 (run the Linux binary inside Ubuntu — no functionality loss).

### Changed
- Build matrix: 4 jobs → 2 jobs. `macos-x86_64` (Intel Mac runner, indefinitely queued due to GitHub macOS minutes quota) and `windows-x86_64` (deferred) both removed. macOS replaced with a single universal binary built on `macos-14` via `lipo -create` merging both arch slices.
- Public-repo layout: `bin/macos-x86_64/` and `bin/macos-aarch64/` collapsed into `bin/macos/`. `bin/windows-x86_64/` removed.

### Added
- macOS universal binary (Intel + Apple Silicon) shipped natively — runs on both architectures without Rosetta.
- Refreshed Linux x86_64 binary built by CI.

### Notes
- Binaries built with `APB_DEFAULT_API_URL=https://api.agencyplaybook.io` baked in.
- macOS verification step uses tee-to-file pattern (avoids `strings|grep -q` SIGPIPE under macOS toolchain).
- Windows users: see `docs/INSTALL.md` (or the public README) for WSL2 setup.

## [0.1.0] — 2026-05-19

Initial public release.

### Added
- Pre-built `apb` binary for Linux x86_64 (glibc 2.31+). macOS Intel, macOS Apple Silicon, and Windows x86_64 binaries arrive on the first CI tag build (`release.yml` workflow).
- Full CLI surface: 226 commands across 30 domains.
- Public docs: CLI reference, usage guide, safety model, API reference, automation patterns, campaign-composer guide, Meta API field reference.
- Example JSON specs: compose, carousel, lead-gen form, creative collection.
- MIT license on the public-binary repo.

### Notes
- Binary defaults `APB_API_URL` to `https://api.agencyplaybook.io` (the production API endpoint — currently in private beta). Override via the `APB_API_URL` env var for self-hosted endpoints or local development.
- All mutating commands require `--execute` (dry-run is default). Destructive ops additionally require `--confirm-destructive`. See `docs/SAFETY_MODEL.md`.
