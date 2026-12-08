# Changelog — apb-gads (Google Ads CLI)

All notable changes to the `apb-gads` CLI binary distribution.

Format inspired by [Keep a Changelog](https://keepachangelog.com/). This file is mirrored to the public repo `affbros/agencyplaybook-cli` (as `CHANGELOG-gads.md`, beside `apb`'s `CHANGELOG.md`) on every `gads-v*` release tag. apb-gads has its own version line (`0.1.x`) and tags (`gads-vX.Y.Z`), independent of `apb`.

## [0.3.9] — 2026-12-07 (Google Ads API v26)

Prepared in-repo; no `gads-v0.3.9` tag is pushed yet (the release waits for the owner).

### Changed

- **API pin v25 → v26.** `config.api_version()` now defaults to `v26`. A `google-ads.yaml` that sets
  `api_version:` explicitly keeps its value. Google's v26 changes that touch this CLI are one removed
  field; everything else the CLI reads or writes is unchanged (v25-vs-v26 schema diff and the sandbox
  sweep — 387 cases, 0 failures — both checked). See `rust/gads/docs/tasks/2026-12-v26-delta.md`.
- **`playbook conversion-tracking-audit` uses the new enhanced-conversions fields.** v26 removed
  `customer.conversion_tracking_setting.enhanced_conversions_for_leads_enabled`; the audit now reads
  `enablement_setting` and `effective_enablement_setting`. `tag_health` swaps the key
  `enhanced_conversions_for_leads_enabled` (boolean) for `enhanced_conversions_setting` and
  `enhanced_conversions_effective_setting` (raw enum strings `ON` / `OFF` / `UNSPECIFIED`). The finding
  `enhanced_conversions_leads_no_terms` keeps its code and now fires when the effective setting is `ON`
  and `customer_data_terms_accepted` is false; its message reads "Enhanced conversions is ON but
  customer_data_terms_accepted=false — enhanced data won't be processed."
  **Script impact:** anything that read `tag_health.enhanced_conversions_for_leads_enabled` must read
  `tag_health.enhanced_conversions_effective_setting == "ON"` instead.
- Help text that named v25 for the `ExperimentType` enum (`mutate experiment-create --type`) and the
  `CallToActionType` check now names v26 or drops the version — both enums are identical in v26. The
  `invalid_call_to_action` error no longer says "v25".

### Not changed

- No command, flag or gated mutation was added or removed (still 30 groups, 307 commands, 124 gated
  mutations, 68 playbooks, 24 reports). v26 additions such as `MESSAGE_LEAD` conversions, Search Lift
  metrics and budget-network settings are not adopted.

## [0.3.8] — 2026-10-30 (complete PMax plans, full Editor CSV export, plan approval bound to the spec)

### Fixed

- **`--plan` for `orchestrate pmax-build` / `demand-gen-build` and `recipe build --type pmax` now lists the whole
  build.** A build with a sequential tail (e.g. brand exclusions) used to write a plan holding only the tail;
  the atomic build itself (budget, campaign, criteria, assets, asset groups, links, signals) was missing from
  the review document, while `recipe build`'s `apply-plan --execute` still ran it. The plan now lists the atomic
  build first, then the tail, all in atomic group `g1`.
- PMax text and call-to-action asset creates now map to the `pmax-asset-attach` leaf, so a PMax plan with real
  copy can be written at all (it previously failed with "cannot map the Google mutate operation assetOperation/create").
- **Google Ads Editor CSV export** (`recipe build`, `plan export --format editor-csv`):
  - negatives, sitelinks, callouts and structured snippets from a launch plan are exported (the launch's
    nested param shapes were skipped before), each row tied to its campaign through `campaign-asset-attach`;
  - negative keywords carry Editor's scoped criterion types (`Campaign Negative Phrase`, `Negative Exact`, …);
  - `campaigns.csv` shows the campaign's real bid strategy (from `campaign-update-bidding-strategy`) and its
    locations / languages, instead of the create-time Manual CPC with empty location.

### Security

- `mutate apply-plan --execute` on a `recipe build` plan now refuses (`plan_spec_mismatch`, nothing submitted) when
  the build spec it would re-drive no longer matches the approved, integrity-hashed `source.spec_hash`. Before,
  an edit to that (unhashed) spec that kept the same operation names passed the consistency check.

## [0.3.7] — 2026-10-29 (removed legacy hardcoded verify defaults; genericized examples)

### Changed

- `verify pmax-launch` no longer carries built-in asset defaults. Its asset configuration comes only from
  `safety.profiles.<customer>.live_verify_policy.pmax_asset_config`; without it the command fails with the
  existing "no PMAX asset config" error (run `verify bootstrap-pmax-assets` or configure the profile).
- Genericized built-in example values in the Search / RSA lifecycle verify chains and in help text.
- Test fixtures use placeholder names and ids throughout.

## [0.3.6] — 2026-10-29 (Search planner depth: assets, goals, tracking, 2 RSAs, per-group copy, grouping control)

**BEHAVIOUR CHANGE: `plan campaign search` now emits 2 RSAs per ad group by default (was 1).** Pass
`--rsa-per-ad-group 1` to reproduce the 0.3.5 single-RSA output. Everything else is additive; a spec or
brief without the new fields is byte-identical to 0.3.5. gads-build-gaps-001 S3.

### Added

- `plan campaign search`: `--sitelinks-file`, `--callouts-file`, `--snippets-file` (JSON, the brief's `assets`
  schema), `--tracking-template`, `--final-url-suffix`, `--rsa-per-ad-group <1-3>` (default 2), `--brand`.
  The asset, tracking and conversion-goal blocks are built by the SAME functions `recipe build` uses, so the
  two paths cannot drift. With no asset file the spec carries no sitelinks/callouts/snippets (nothing is
  invented) and the `_generation.warnings[]` list gains `missing_sitelinks` / `missing_callouts` /
  `missing_snippets`. `--goals` now lands in the spec: a goals JSON may carry `conversion_actions` (ids or
  resource names) and `customer_acquisition` -> `conversion_goals`.
- Extra RSAs are variants of the ad group's own copy (lead keyword headline kept, next headlines and first
  descriptions rotated out) - never new wording. A group with too little copy for a variant is reported
  (`rsa_variant_skipped`).
- Brand pin: in a brand-intent ad group, RSA #1 pins the brand headline to `HEADLINE_1` (RSA #2+ unpinned,
  no other auto-pins); `brand_pin_skipped` when no `--brand` / no matching headline.
- `plan structure --intent-split <on|off>` (default `on` = unchanged; `off` = one `campaign-all` campaign with
  intent-named ad groups) and `--grouping-file <json>` (`{ad group: [keywords]}` replaces clustering exactly;
  `grouping_unknown_keyword` warning; unlisted keywords reported under `dropped[]`).
- Brief: `copy.by_ad_group {<ad group name>: {headlines, descriptions}}` (`copy.provider: agent`; groups with
  no entry reuse the shared copy and warn `shared_copy_reused`) and `claims[]`. `structure.rsa_per_ad_group`
  is now honoured (it was parsed but ignored).
- Claim filter (pure, unit-tested): heuristic starter copy no longer asserts "best", "#1" / "no. 1", "free
  shipping", price/currency amounts or "guarantee(d)" unless the advertiser lists the claim (`claims[]`,
  `plan rsa --claim`). The heuristic provider also guarantees each ad group's top keyword theme in >= 3
  headlines.

## [0.3.5] — 2026-10-27 (PMax launch completeness: video, portrait, CTA, asset automation, asset-group tracking)

**A patch bump — additive, optional spec fields; a spec without them behaves exactly as before.**
gads-build-gaps-001 S2. One `PmaxLaunchPlanSpec` / `PmaxLaunchSpec` can now describe a complete PMax
campaign, and `mutate pmax-launch` (atomic and `--legacy-sequential`), `orchestrate pmax-build` and
`recipe build --type pmax` apply it.

### Added

- **Asset-group media + CTA** (per asset group in `asset_groups[]`, and the flat single-group fields):
  `youtube_video_asset_resources` (<=5, `YOUTUBE_VIDEO`), `portrait_marketing_image_asset_resources`
  (<=20, `PORTRAIT_MARKETING_IMAGE`), `call_to_action` (v25 `CallToActionType`; a `callToActionAsset` is created
  and linked as `CALL_TO_ACTION_SELECTION`). Assets must already exist (same contract as the image fields).
- **Asset-group tracking** (v25.2): `tracking_url_template`, `final_url_suffix`, `url_custom_parameters`
  written on the asset-group create op. `recipe build --type pmax` maps `business.url_template` /
  `final_url_suffix` / `custom_params` onto them (no longer refused for PMax; still refused for Demand Gen).
- **`asset_automation` block** on the PMax spec -> `Campaign.asset_automation_settings`:
  `final_url_expansion` (`FINAL_URL_EXPANSION_TEXT_ASSET_AUTOMATION`), `text_asset_automation`
  (`TEXT_ASSET_AUTOMATION`), `automated_video_crawl {enabled, urls[{url, source_platform}]}`
  (`AUTOMATED_VIDEO_CRAWL`, v25.2). Field paths verified against the v25 protos; SERVER_VALIDATED at create
  (no follow-up update needed on the atomic path; the legacy sequential path writes it as one update).
  A hand-written spec without the block is byte-for-byte unchanged.
- `plan campaign pmax` flags: `--youtube-video-asset`, `--portrait-marketing-image-asset` (repeatable),
  `--call-to-action`, `--final-url-expansion <bool>`, `--text-asset-automation <bool>`,
  `--automated-video-crawl <bool>`, `--video-crawl-url` (repeatable), `--tracking-url-template`,
  `--final-url-suffix`, `--url-custom-parameter key=value` (repeatable).
- **Planner default rule (behaviour change, owner decision 2026-10-27):** the planner ALWAYS emits `asset_automation`
  explicitly. `final_url_expansion` = the flag / brief value / MCP param; else `true` (Google's default) plus an info
  warning `final_url_expansion_defaulted_on`. Lead-gen / single-landing-page operators opt out with
  `--final-url-expansion false` (brief: `settings.url_expansion: false`).
- `validate pmax-spec`: warnings `pmax_no_video` (actionable) and `pmax_no_portrait`; errors
  `invalid_call_to_action`, `youtube_video_count`, `portrait_image_count` (exit code behaviour unchanged:
  warnings never fail).
- `mutate pmax-launch --execute --validate-only` now returns `status: "validated"` instead of failing on the
  empty validate-only response.
- `verify pmax-launch` (code only; the LIVE run was declined for this release, validate-only): the chain now
  also sets and reads back video / portrait / CTA / `final_url_expansion=false`; `pmax_asset_config` gains the
  optional `youtube_video_asset_ids` / `portrait_marketing_image_asset_ids`. The CTA asset-create + link ops
  are appended last and the default chain spec now carries `LEARN_MORE` + `final_url_expansion=false`
  (op count 14 -> 16).
- Brief (`recipe build --type pmax`): `assets.youtube_videos`, `assets.portrait_images`,
  `assets.call_to_action`, `settings.url_expansion`, `settings.text_asset_automation`,
  `settings.video_crawl_urls` (refused by name on Search / Demand Gen).

### QA harness

- `qa_test_account.sh` expected counts: no change needed (no manifest case asserts the PMax verify-chain op count).

## [0.3.4] — 2026-10-27 (Search launch correctness: language deprecation + explicit network settings)

**A patch bump — two documented behaviour changes, no new commands.** gads-build-gaps-001 S1.
A Search launch built by `apb-gads` no longer emits a request Google rejects, and no longer
inherits network defaults the operator did not choose.

### Changed (behaviour)

- **Search language criterion is skipped.** Google deprecated manual `CampaignCriterion.language`
  on SEARCH campaigns (Sept 2026; `ContextError.OPERATION_NOT_PERMITTED_FOR_CONTEXT`). `orchestrate
  campaign-launch` (plan, receipt, `--validate-only`) and `recipe build --type search` no longer emit a
  `campaign-language-add` step; they raise the warning
  `{"code":"language_criterion_skipped","reason":"google_deprecated_2026_09","language_ids":[...]}`.
  PMax and Demand Gen language handling is unchanged. `validate campaign-spec` no longer *requires*
  `language_ids` and only warns when a Search spec carries them.
- **Search network settings are always explicit.** `plan campaign search`, `plan campaign full --type search`
  and `recipe build` Search output always emit `settings.search_partners` / `settings.display_expansion`
  (default `false`/`false`; the brief wins). A Search launch spec with `settings` absent or a network
  field unset gets `false` filled in and a `network_setting_defaulted` warning naming the field.

### Added

- `plan campaign search|full`: `--search-partners <bool>` / `--display-expansion <bool>`. `--language` /
  `--language-id` keep scoping keyword research but are no longer copied into the Search launch spec.
- `mutate campaign-language-add` refuses a SEARCH campaign pre-flight (message cites the deprecation and
  `campaign-criterion-remove`; no mutate call is made).
- `playbook targeting-coverage`: SEARCH campaigns are no longer flagged `missing_language_targeting`;
  SEARCH campaigns still carrying a language criterion get the info flag `legacy_language_criterion`.
- `docs/tasks/version-bump-checklist.md`: dated "Current API changes" ledger.

### QA harness

- `qa_test_account.sh` expected counts: no manifest case asserts a Search `campaign-language-add`, so no
  expected-count change was needed.

## [0.3.3] — 2026-09-16 (developer_token optional)

**A patch bump — config/docs change, no new commands.** google-devtoken-sunset-001 gd-003:
Google stopped enforcing `developer-token` on 2026-09-09 and will reject it in a future major
version; API access level is now bound to the OAuth client's Cloud project instead. `apb-gads`
no longer requires or unconditionally sends `developer_token` — the field stays parseable so
every existing `google-ads.yaml` keeps working unchanged.

### Changed

- **`Config.developer_token`** is now `#[serde(default)]` — a `google-ads.yaml` that omits the
  key entirely loads cleanly (previously required, if empty-string-tolerant). Existing yamls
  that still carry the key keep working (back-compat).
- **Every `.header("developer-token", …)` call site** in `ads-core/src/client/` now goes through
  a `with_dev_token` helper that sets the header only when the value is non-empty, instead of
  sending an empty header unconditionally.
- **`--config` explicit-credential precedence** (`ads-cli/src/main.rs`) now requires only a
  non-empty `refresh_token` — `developer_token` dropped out of the predicate, since Google
  ignores it either way.
- **`GoogleSaasContext` parsing** (`ads-core/src/saas.rs`) confirmed to tolerate a resolve
  payload that omits `developer_token` entirely (already true since gd-002/gd-005; a test now
  pins it).
- **Docs**: removed "obtain a developer token" as a setup prerequisite across
  `docs/getting-started.md`, `docs/configuration.md`, `docs/troubleshooting.md`,
  `docs/public/GETTING_STARTED.md`, `docs/public/CLI_AUTOMATION.md`, and the skill's
  `references/automation.md`; added guidance pointing at Cloud Console → Google Ads API →
  Overview → Access level instead. `google-ads.example.yaml` now comments the
  `developer_token` line out with an explanatory note.

## [0.3.2] — 2026-09-16 (Disconnect UX: fail-loud "reconnect" message)

**A patch bump — parity fix, no new commands.** google-devtoken-sunset-001 gd-005: when a
tenant's Google Ads connection is missing/revoked/errored, `apb-gads` no longer sends the
operator's `apb_…` API key as a bearer straight to `googleads.googleapis.com` (which surfaced
as Google's raw `401`, pointing at Google's own sign-in docs). It now fails loud and
actionable at bootstrap instead, mirroring `apb`'s existing not-connected message.

### Fixed

- **Managed-mode bootstrap** (`ads-cli/src/main.rs`) now checks `ctx.connected` after `resolve()`
  succeeds and, on the fall-through of the explicit-`--config` precedence check (an explicit yaml
  with real Google credentials still wins), fails with a clear reconnect message instead of
  proceeding with a broken credential.
- **Proxy-mode bearer** (`ads-core/src/config.rs::apply_saas`) — `access_token_override` (the
  `APB_API_KEY`) is now set **only** when the endpoint was actually rewritten to the SaaS proxy
  (`proxy_base` present, `saas_proxy_active == true`). Previously the key could be set even when
  `proxy_base` was absent, sending it straight to Google's default endpoint as an OAuth bearer.
- **Stale disconnected cache** (`ads-core/src/saas.rs::resolve`) — a `connected:false` resolve
  response is no longer cached at `~/.apb/tenant_context.google_ads.json`. Previously a
  disconnected result could sit in the 30s-TTL cache and keep failing the connected check for
  up to 30s after a tenant actually reconnected.
- **One message, one place** — `ads_core::saas::not_connected_message()` (new) is now the single
  source of the "Google Ads is not connected for this API key" text, used by both the fatal
  bootstrap check and the existing `auth login` NOTE, so the wording can never drift between them.
- **Machine-readable** — the JSON error document for this failure carries
  `"code": "google_not_connected"` (new typed error `ads_core::saas::GoogleNotConnected`), exit
  code `1` (the existing runtime/auth-failure code — no new exit code added). Documented in
  `docs/troubleshooting.md` and the skill's `references/automation.md` error table.

## [0.3.1] — 2026-09-10 (Planning verbs: merge · forecast · experiments · portfolio — executor-facing fixes)

**A patch bump:** ships **30 groups · 307 leaf commands · 124 gated mutations ·
68 diagnostic playbooks · 24 reports** against Google Ads API **v25** — the g07–g10 planning-001
lane consolidated into one binary release, on top of everything shipped in `gads-v0.3.0`.

### Added

- **`plan merge`** — merges N Google plan-envelope-v2 files (from separate `--plan`/`recipe
  build`/`recipe search-terms` runs) into ONE reviewable envelope: dedupes byte-identical actions,
  isolates contradictory bidding/target/budget changes as unresolved conflicts, ranks survivors
  (growth/efficiency), and sequences them behind the learning-window guard — inserting
  `wait-for-status` pseudo-actions where a campaign is still learning. Honoured end-to-end by
  `mutate apply-plan`, which now respects `waiting[]`/`expired[]` from a merged plan.
- **`plan forecast`** — forecasts a campaign build via `GenerateKeywordForecastMetrics` (the real
  v25 proto); `--target-scenarios` sweeps daily target spend, `--campaign-id` forecasts against a
  live campaign, forecast scores fold into `--plan` output. New global `--debug` flag surfaces
  inter-call pacing (1 QPS/CID) on stderr.
- **`experiment results`** — `--metric conversions|cost_per_conversion|conversion_value_per_cost`
  + `--confidence` now compute a top-level `verdict` (`WINNER`/`LOSER`/`INCONCLUSIVE`) with
  `p_value` + `days_needed`, resolved against `metric_policy.experiment.{p_value, min_runtime_days}`.
- **`experiment promote`** and **`mutate experiment-promote`** — graduate an experiment's treatment
  into the live change (`GraduateExperiment`, a dedicated RPC, not a batched `googleAds:mutate` op
  — refuses `--execute --validate-only`). `apply-plan` dispatches both `experiment-promote` and
  merge-produced `experiment-create` actions. `mutate experiment-create --treatment-plan <path>`
  applies a plan-envelope-v2 file to the treatment campaign once it exists, via a resource-
  substitution convention (author against the base campaign; apply-time swaps in the resolved
  treatment resource).
- **`plan merge` routes qualifying `full` resets through `experiment-create`** — bidding-strategy-
  type changes (always) and budget deltas > 20% (`LearningThresholds::budget_full_pct`), gated on
  the campaign clearing `metric_policy.experiment.min_30d_conversions` (default 10). Target-class
  (tCPA/tROAS) deltas are a documented, deliberate gap — no live per-strategy field extractor exists
  yet; see `CONTRACTS.md` § 10.10.
- **`portfolio plan`** — marginal-return budget allocator across an MCC: `0.6·slope30 + 0.4·slope60`
  scoring, global floor/ceiling policy, `insufficient_data`-reasoned nulls, `--with-meta` reads the
  lenient `meta-portfolio.json` bridge file `apb agency portfolio plan --meta-portfolio-out` writes
  (report-only — Meta actions are listed, never added to this binary's envelope).
- **`pmax-brand-share`** — per-campaign PMAX search-term insight playbook: true ROAS/CPA broken out
  by brand vs. non-brand search terms, `insufficient_data` verdict when volume is too thin.
- **`feed-health-audit`** — account-level Merchant Center listing-group cross-reference using the
  real v25 `ProductStatus` enum.
- **Seasonality / data-exclusion guardrails** — `bidding_seasonality_adjustment_create_plan` /
  `bidding_data_exclusion_create_plan` gained hard T1.4 pre-check refusals: 14-day window, modifier
  band, and live-overlap-against-existing-adjustments checks, reported via the same `GateRefusal`
  exit-3 envelope as `mutation_guard`. `--allow-long-window` / `--allow-overlap` override them.
  `validate campaign-spec`'s `spec.seasonality[]` block reuses the window + modifier checks
  statically. Distinct from the pre-existing advisory `seasonality_guardrails()`, still emitted
  alongside.
- **Gate-refusal JSON + stable exit-code table** — every refusal-class outcome (`gate_refused`,
  `plan_envelope_mismatch`, `plan_not_invertible`, spec/plan validation failures, `doctor check`'s
  auth-failure case) now exits **3** with exactly one JSON document on stdout carrying
  `"status": "refused"` and a `"code"`. `mutation_guard`'s 4 direct checks (write-policy floor,
  `read_only`, `allow_writes`, `require_mutation_env`) emit the new `gate_refused` shape
  (`blocked_reasons[]` + a `gates` snapshot); `blocked_reasons[0]` stays byte-identical to the
  pre-existing `"mutations blocked: …"` stderr line so text-matching callers are unaffected. Exit 0
  = success, 1 = tool/runtime error, 2 = clap usage error (never reached by application code), 3 =
  refused. **BREAKING for any script that parsed stderr to detect a gate block** — a refusal is now
  a typed exit code + stdout JSON, not just prose; the stderr line is preserved for backward
  compatibility but should not be the parse target going forward. See `CONTRACTS.md` § 10.9.
- **`orchestrate rollback --from-receipt … --plan <path>`** — a flat (non-launch) `apply-plan
  --execute` receipt can now be inverted into its own tagged plan-envelope-v2 document
  (`source.kind = "rollback:<sha256 of the receipt>"`), reviewable/re-runnable via `mutate
  apply-plan` instead of executing immediately. `create`-verb operations invert; `update`/`remove`
  ops (no prior-state capture in a flat receipt) are named non-invertible rather than silently
  dropped — refuses cleanly with `plan_not_invertible` when nothing inverts.
- **`--no-color`** global flag — disables ANSI color in any output this invocation writes
  (`NO_COLOR=1` equivalent). No-op today (nothing in this binary colors output yet); forward-looking
  so scripts/CI can pass it unconditionally.

### Changed

- **`mutate apply-plan`'s envelope/spec consistency recompute (the `plan_envelope_mismatch` gate)
  now runs in dry-run, not only `--execute`** — a build-plan document that has drifted from its
  source spec is refused before a human approves it, not only when someone runs `--execute` on an
  already-stale approval.

### Fixed

- **`rust/gads/scripts/public-scripts/` generator drift** — `audit-full.sh` / `audit-pmax.sh` were
  stale and `audit-other.sh` was missing entirely (the q01/q03 playbooks landed without a
  `gen_scripts.py` regen); regenerated (10 audit bundles) and CI's `gen_scripts.py --check` /
  `check_scripts_parity.py` gates added to the release checklist so this can't recur silently.
- **Skill reference-page sync gap** (sprint-g07 finding, recurred once more before this release) —
  `rust/gads/skills/agencyplaybook-cli-google/references/commands/` is meant to be a byte-identical
  copy of `docs/cli-documentation/` but the sync was a manual, ungated `cp`; it had drifted again
  (missing `experiment promote`, `mutate experiment-promote`, `--treatment-plan`, sprint-g09's
  additions). Re-synced, and `check_skill_parity.py` now asserts the two trees match — a future
  regen-without-copy fails CI instead of shipping a stale skill.

### Notes

- v25 pin unchanged since `gads-v0.2.0` (sprint-u11/u12).
- Sandbox-only testing per the usual discipline — see `AGENTS.md` § Testing Surface.

## [0.3.0] — 2026-09-09 (Recipes framework · complete launch envelope · Editor CSV / HTML plan export · apply-plan execute)

**A minor bump, not a patch:** ships **30 groups · 300 leaf commands · 123 gated mutations ·
66 diagnostic playbooks · 24 reports** against Google Ads API **v25** — everything the Google lane
landed since `gads-v0.2.0` (sprints g01–g05b), consolidated into one binary release.

### Added

- **`recipe` command group** (`recipe list|describe|build|search-terms`) — a Recipe trait + runtime
  layered over the existing planning primitives. `recipe build --brief <yaml> --out <dir> --format
  spec|plan|review|html|editor-csv|all` turns a structured brief into an 8-stage build (keyword
  research → structure curation → RSA drafting → negatives → validate → plan/review/editor-csv
  artifacts), with structure-curation knobs (`--max-ad-groups`, `--exclude-intents`,
  `--competitors`, EXACT top-N) and `--seed-url` domain grounding. `recipe search-terms` is the
  first concrete recipe (search-term-to-negative harvesting) built on the same trait.
- **`context` schema v2** and **`gaql_query_all` pagination** — per-customer goal/context state and
  a paginated GAQL helper used throughout the new recipe + report code paths.
- **plan-envelope-v2 emission everywhere** — every `create` op across campaign/ad-group/ad/asset
  mutations now emits the shared `apb_envelope` v2 document (schema, canonical-JSON SHA-256 digest);
  `--plan <path>.json|.md|.html` works on every write-gated command; a Google vocabulary gate
  (`check_envelope_vocab.py`) asserts every emitted op resolves to a real catalogue leaf.
- **`plan export --format editor-csv|html|md`** — a read-only renderer that shells any saved plan
  envelope into a Google Ads Editor-importable CSV bundle, a standalone HTML review page, or
  Markdown. New global `--fonts system|web` flag controls whether `.html` output (this flag, or
  `recipe build`'s `plan.html`) links Google Fonts or stays fully offline-safe.
- **Editor CSV bundle** (`recipe build --format editor-csv|all`) — writes `<out>/editor/*.csv`
  directly from a completed recipe build, alongside the existing spec/plan/review/research
  artifacts.
- **Complete launch envelope** — the dry-run branch of `campaign_launch_plan` (and the PMAX /
  Demand Gen twins) now emits the FULL step-6-through-9 tail (geo, language, negatives,
  bidding-strategy actions) from the same `launch_steps()` table the execute path calls — a step
  added to the table can no longer be silently omitted from either side.
- **`mutate apply-plan --execute` now executes build plans**, not just previews them — driven off
  the recovered build spec, with a `plan_envelope_mismatch` refusal gate: if a plan's stored
  `actions[]` no longer match what its recovered spec would perform (edited/tampered plan file),
  execution refuses with exit code **3** before any Google mutate call is attempted.
- **Launch head-step partial-failure receipt** — a failure partway through the launch head steps
  now emits a structured receipt describing exactly which steps completed, instead of a bare error.
- **`orchestrate rollback --from-receipt`** accepts `apply-plan`'s own execute-receipt shape
  directly, so a failed or unwanted `apply-plan --execute` can be rolled back from its own output.
- **Tier-4 harness chains**: `recipe-build-lifecycle` and `apply-plan-build-lifecycle`
  (build → list-targeting → every-action-grouped → validate-only → tampered-plan-refused →
  no-write-on-refusal → execute-receipt → receipt-has-geo-and-language → verify →
  rollback-from-receipt → keeper-only-after-rollback), both exercised end-to-end against the
  sandbox test child.

### Changed

- `envelope_out::actions_from_result` now reads `atomic_plan.operations` for PMAX and Demand Gen
  builds (previously under-emitted vs. the Search path — the producer-side fix, not a consumer
  workaround).
- Operator-visible JSON: negative-keyword-list routing carries version-agnostic `api_routing`.

### Fixed

- PMAX / Demand Gen `atomic_plan.operations` emission — the two campaign types were missing
  actions in their `campaign_launch_plan` dry-run output that Search already emitted; both now
  reuse the same complete `launch_steps()` table as Search.
- Clippy: clean across `ads-core` + `ads-cli` at `-D warnings`.

### Notes

- Google Ads API pin stays **v25** — no wire-version change in this release.
- Write testing for this release, as always, ran ONLY against the sandbox test child
  (`6338615768`, `customer.test_account = true`) via `scripts/sandbox-check.sh --google` and
  `qa_test_account.sh` — never a live/production account. See `AGENTS.md` § Sandbox & Test
  Accounts and Hard Rule #11.

## [0.2.0] — 2026-09-09 (Google Ads API v25 · AI Max · synthetic-content attestation · typed experiments · plan-envelope v2)

**A minor bump, not a patch:** the Google Ads API pin moves v24 → **v25** (a BREAKING wire change for
customer-acquisition goals), and `mutate apply-plan` starts accepting a new plan-document generation.
Surface grows to **295 commands across 29 groups · 123 gated mutations · 66 playbooks · 24 reports**
(was 290 / 28 / 119 / 66 / 24).

### 🔴 BREAKING — Google Ads API pinned to v25, and the `Goal` migration

- **Google Ads API pinned to v25** (was v24; `crates/ads-core/src/config.rs::api_version()`). v24 stays
  served by Google until **May 2027**; override per-account with `api_version:` in `google-ads.yaml`.
  For every command except the one below, the CLI surface is unchanged — same commands, same flags,
  same enum spellings.
- **`mutate campaign-update-customer-acquisition` migrated to the v25 unified goals schema.** v25
  removed `CustomerLifecycleGoal` / `CampaignLifecycleGoal`, their services, and the
  `CustomerAcquisitionOptimizationMode` enum; the v24 endpoint
  `campaignLifecycleGoal:configureCampaignLifecycleGoals` now returns **HTTP 404** (proven live: same
  body, same credentials, v24 → 200, v25 → 404). The command — and the `orchestrate campaign-launch` /
  `orchestrate pmax-build` customer-acquisition tail — is now a **two-step** sequence:
  `customers/{cid}/Goals:mutate` resolves (or provisions) the account-level `NEW_CUSTOMER_ACQUISITION`
  `Goal`, then `customers/{cid}/CampaignGoalConfigs:mutate` creates or updates the campaign link.
  - 🔴 **The REST collections are Capitalized** — `Goals:mutate` and `CampaignGoalConfigs:mutate`,
    unlike every other Google Ads collection. The lowercase spellings 404. Pinned by a unit test.
  - `--optimization-mode` keeps the v24 vocabulary and is mapped on the wire:
    `TARGET_ALL_EQUALLY` / `BID_HIGHER_FOR_NEW_CUSTOMER` → `TARGET_ALL`,
    `TARGET_NEW_CUSTOMER` → `TARGET_SPECIFIC`.
  - 🔴 `GoalService` has **no remove operation** — an account-level Goal this command provisions is
    **permanent** on that account. The campaign link (`CampaignGoalConfig`) *is* removable.
  - The `precondition_advisory` now rides on **every** mode (v24 exempted `TARGET_ALL_EQUALLY`): v25
    deleted the error enum that owned `CUSTOMER_ACQUISITION_MISSING_EXISTING_CUSTOMER_DEFINITION`, so a
    missing existing-customer definition arrives as an unmapped `requestError: UNKNOWN` / "The error
    code is not in this version".
  - Dry-run output is now a two-entry `steps[]` plan (was a single `operation`), still I/O-free.

Delta doc with the live-probe evidence, the REST-path quirks and the not-yet-adopted v25 additions:
`rust/gads/docs/tasks/2026-09-v25-delta.md`.

### Added

- **AI Max** (v25.1). Reads on `campaign list` / `campaign get`:
  `campaign.ai_max_setting.enable_ai_max`, `.bundling_required`, `campaign.aca_migration_date_time`,
  `campaign.broad_match_migration_date_time`; on `ad-group list`:
  `ad_group.ai_max_ad_group_setting.disable_search_term_matching`. Two new gated mutations:
  - `mutate campaign-update-ai-max --campaign-id <id> --enable {true|false}`
  - `mutate ad-group-update-ai-max-search-term-matching --ad-group-id <id> --disable {true|false}`
  - `playbook campaign-bid-strategy-audit` gained the **auto-migration guardrail**: per-campaign
    `ai_max_enabled` / `aca_migration_date_time` / `broad_match_migration_date_time`, and a non-null
    timestamp emits a HIGH `ai_max_migrations[]` finding — Google moved an ACA/BROAD_MATCH campaign onto
    AI Max without an operator request.
- **Synthetic-content attestation** (v25; EU AI Act, in force 2026-08-02). Two new gated mutations
  writing `*.synthetic_content_info.advertiser_attestation`:
  - `mutate asset-update-synthetic-content --asset-id <id> --ai-generated {true|false}` (IMAGE,
    MEDIA_BUNDLE, YOUTUBE_VIDEO)
  - `mutate ad-update-synthetic-content --ad-id <id> --ai-generated {true|false}` (HTML5_UPLOAD_AD,
    DYNAMIC_HTML5_AD, IMAGE_AD)
  - 🔴 Two live-proven wire rules Google documents nowhere: `advertiser_attestation.source` is **not
    optional** (`status` alone is rejected `fieldError: INVALID_VALUE` at `…source`, so the CLI always
    emits `source: ADVERTISER_ATTESTED`), and the update mask must name **both** leaves — a
    parent-message mask is rejected `fieldMaskError: FIELD_HAS_SUBFIELDS`.
  - `system_attestation` (Google's own verdict) stays OUTPUT ONLY and is never written.
- **`mutate experiment-create --type <ExperimentType>`** — accepts every member of the v25
  `ExperimentType` enum (`SEARCH_CUSTOM`, `ADOPT_AI_MAX`, `ADOPT_BROAD_MATCH_KEYWORDS`,
  `OPTIMIZE_ASSETS`, `PMAX_REPLACEMENT_SHOPPING`, `COMPARE_CAMPAIGNS`,
  `PMAX_TEXT_CUSTOMIZATION_FINAL_URL_EXPANSION`, and the classic types), case- and dash-insensitively.
  **Defaults to `SEARCH_CUSTOM`** — the value the command hardcoded before v25 — so omitting the flag
  reproduces the previous wire shape byte-for-byte. An unknown value is rejected locally, before any
  API call, naming every accepted value.
  - 🔴 **The create `status` is type-dependent and undocumented.** Live-probed against every enum
    member: the classic types must be created `SETUP`; `ADOPT_AI_MAX`, `ADOPT_BROAD_MATCH_KEYWORDS`,
    `OPTIMIZE_ASSETS`, `SMART_MATCHING`, `COMPARE_CAMPAIGNS`,
    `PMAX_TEXT_CUSTOMIZATION_FINAL_URL_EXPANSION` and `DISPLAY_AND_VIDEO_360` must be created
    `ENABLED`. The wrong one is `experimentError: INVALID_STATUS`, which names neither the right
    status nor the fact that it depends on the type. The CLI picks it and reports `create_status`.
  - 🔴 `Experiment.suffix` is `IMMUTABLE_FIELD` for `PMAX_REPLACEMENT_SHOPPING` and
    `PMAX_TEXT_CUSTOMIZATION_FINAL_URL_EXPANSION`; for those two the CLI does not send it and says so
    (`suffix_sent: false` plus a note) rather than dropping operator input silently.
- **`experiment results --experiment-id <id>`** — a new read-only group (`experiment`). Returns the
  control arm's metrics, the treatment arm's metrics and, per metric, Google's `point_estimate`,
  `margin_of_error` and `p_value`, plus `significant` (p < 0.05) and the arm/campaign/traffic-split
  layout. An unknown id answers `found: false` with a note — not an error — so scripts branch on the
  JSON. 🔴 The experiment-statistics metrics are selectable **only** on the `experiment` resource;
  `campaign` and `experiment_arm` reject them with `PROHIBITED_METRIC_IN_SELECT_OR_WHERE_CLAUSE`.
- **`mutate apply-plan` accepts a plan-envelope **v2** document** (`schema_version: 2`) alongside v1
  envelopes and legacy no-schema plans. Validation is delegated to the shared `apb-envelope` crate that
  `apb` also links, so the two CLIs cannot drift: strict field parsing, the identity/channel match,
  unique action ids, blast radius 0..5, `temp_ref` only inside an `atomic_group`, implied
  `requires_confirm`, an acyclic `depends_on` graph, and the `integrity.hash` digest. The document is
  then lifted into the existing apply path, so there is exactly **one** submit path for all three plan
  generations, and the hash + staleness gates keep their existing `--allow-edited-plan` /
  `--allow-stale-plan` overrides. `schema_version: 3` is refused with "upgrade apb-gads".
  - A **carried** v1 digest (a lifted plan, `integrity.hashed_fields` empty) is **refused**, not
    reported verified — apb-gads cannot re-verify it under v1 rules and will not treat an unverifiable
    hash as verified. Re-emit the plan, or re-stamp it as a native v2 envelope.
  - Plan **emission** stays v1 (`--plan` is unchanged) — v2 emission is a later phase.
  - Linking `apb-envelope` does not change the binary's dynamic dependencies (`ldd` identical
    before/after): the crate depends only on serde/serde_json/sha2/chrono/thiserror by contract.
- **`playbook conversion-value-tier-audit` gained a value-RULE arm** (v25 `metrics.original_conversion_value`,
  the unadjusted biddable value): per-campaign `value_rule_inflation[]` = adjusted − original, flagged
  above 10%, with `campaigns_analyzed_for_inflation` and `value_rule_inflation_threshold_pct`. Money is
  never summed across currencies — each finding carries its own `currency_code` and is compared only to
  that campaign's own baseline.
- **`playbook device-performance` now also emits `mobile_device_platform_rows[]`** (+ a `_note`) from
  `segments.mobile_device_platform`, additively rather than as the `--by-platform` swap. It has to be a
  second query: v25 rejects that segment alongside `segments.device` **and** alongside the
  impression/cost-class metrics (`PROHIBITED_SEGMENT_WITH_METRIC_IN_SELECT_OR_WHERE_CLAUSE`). Supported
  companions are `conversions`, `conversions_value`, `all_conversions`, `all_conversions_value` — there
  is no cost in that block, by Google's rule, and the recommendation text says so.

### Changed

- Operator-visible JSON: the negative-keyword-list routing key `v24_routing` is now version-agnostic
  `api_routing`.
- `scripts/gen_cli_docs.py` reads the default API version from `Config::api_version()` instead of a
  hardcoded `v24`, so a future pin bump can't leave the generated reference claiming the old version.

### Security

- 🔴 **`scripts/qa_smoke.sh` is now fail-closed.** It refuses to start (exit 2) unless *all* of:
  `APB_API_KEY` is empty/unset, an explicit `--config` is supplied whose file carries
  `safety.allow_writes: false`, and the target customer reports `customer.test_account = true`. There is
  no override flag, by design. The first two checks are I/O-free; the identity probe is the only
  pre-flight network call. A second hole was closed in the same change: every `run_case` invoked a bare
  `$BIN` with no `--config`, so a caller who passed a write-blocking config would have had it discarded
  (dotenv walks the cwd ancestors, finds a repo `.env`, and SaaS-resolves) — the vetted config is now
  bound to every case. Context and impact: `ai/specs/incidents/2026-09-09-qa-smoke-prod-writes/INCIDENT.md`.
- Docs that described the harness as "read-only by construction" were corrected in all four places that
  said so (`AGENTS.md`, `rust/gads/AGENTS.md`, `rust/gads/CLAUDE.md`,
  `docs/tasks/version-bump-checklist.md`), and the version-bump checklist's step 8 now runs
  `scripts/sandbox-check.sh --google`, which is identity-gated on `test_account`.

## [0.1.21] — 2026-09-09 (CampaignLaunchSpec v2 + orchestrator tail stages)

`orchestrate campaign-launch` now produces a **finished** Search campaign instead of a skeleton plus a hand-run checklist. `CampaignLaunchSpec` grows into **v2** — a strict superset of v1, every new field optional — and the orchestrator gains **eight sequential tail stages** that apply those blocks through mutations that already ship. **Zero new API surface and zero new leaf commands** (still **290 commands / 28 groups / 119 mutations / 66 playbooks / 24 reports**): every tail stage calls the same guarded `*_plan` method the hand-run `mutate <slug>` path calls, so a pipeline op body is byte-identical to the hand-run one by construction. Google Ads API still pinned to **v24**.

### Added
- **Spec v2 blocks** on `CampaignLaunchSpec`: `ad_groups[].rsas[]` (extra RSAs; the primary `rsa` also takes `pins` / `path1` / `path2`), `geo_exclude_ids`, `geo_target_type`, `location_modifiers`, `proximity`, `ad_schedules`, `device_modifiers`, `audiences.observation`, `demographics.exclude`, `shared_sets.{create,attach}`, `brand_exclusion`, `assets.{sitelinks,callouts,snippets,call,price,promotion,image_resources}`, `tracking.{url_template,final_url_suffix}`, `settings.{search_partners,display_expansion,ad_rotation,url_expansion_opt_out,frequency_cap}`, `conversion_goals.{actions,customer_acquisition}`, and `bidding_strategy.portfolio_resource`. Spec-field → v24 API-path map: `docs/campaign-settings-matrix.md` § 8a.
- **Eight tail stages**, fixed order `ads → targeting → negatives-extra → assets → tracking → settings → goals → portfolio-bidding`, appended after step 9 and run against the real campaign id. Dry-run lists every planned stage and op payload under `sequential_tail`.
- **`validate campaign-spec` covers every new block** — sitelink 25/35/35, callout 25, snippet values, RSA paths 15, day-of-week and geo-type enums, bid-modifier ranges, ≤ 3 RSAs per ad group, and pins that must reference copy present in the same RSA. Exit **3** naming the offending field, as before.
- **`plan campaign search --negatives-file <json>`** — merges a `[{text, match_type}]` list into the exported spec's `campaign_negative_keywords` (deduped against the keywords-plan seeds), so global exclusions no longer have to be hand-injected after export.
- **Launch receipt + `orchestrate rollback --from-receipt <file>`.** The `--execute` receipt carries `campaign_id`, `campaign_resource`, `spec_summary.v2_blocks`, `sequential_tail_steps`, `tail_completed_through` and `tail_resources[] = {stage, resource_name, kind}` — each tail resource recorded the moment its create returns. `rollback --from-receipt` removes everything the launch created in one atomic batch, **children first**, detaching shared sets before removing them (`SHARED_SET_IN_USE`), skipping a DEVICE campaign criterion (`CANNOT_REMOVE_CRITERION` — it is removed with its campaign) and flagging assets `unsupported` (v24 `AssetService` has no `remove`). Mutually exclusive with `--resource`.
- **`verify search-lifecycle` is now a v2 chain.** CREATE is a 14–16-op atomic batch that adds a sitelink + callout asset (created, or **reused** from the library when a matching one exists) with their campaign links, an ad schedule, a device bid modifier, a shared-set attach, a `final_url_suffix` and explicit network settings; VERIFY grew 17 → **24 GAQL assertions**, each v2 entity matched by the resource name CREATE returned; CLEANUP is a 13-op atomic remove; the manifest and ledger row record which v2 blocks the run proved. LIVE_VERIFIED on the sandbox test child 2026-09-09.
- **`apb-gads plan --help`** carries a one-line pointer to the `agencyplaybook-planner` skill (expert copy + brief authoring) — see `/downloads`.

### Changed
- **`campaign-launch --validate-only --execute` now submits the head AND every tail op**, not just steps 1+2. Two live Google constraints shape the batching: a temp resource name resolves as an UPDATE target only once an earlier op in the *same* request has referenced it (so each solo batch carries an anchor op), and `ID_EXISTS_IN_MULTIPLE_MUTATES` forbids two mutates of the same campaign in one request (so each campaign-setting update gets its own batch). Nothing is created.
- **The `--validate-only` verdict no longer over-reports.** Top-level `status` is `validated` only when every planned op reached Google; any per-stage `skipped[]` entry now degrades it to **`validated-partial`**, and the `note` names each skipped op class (derived from the skip set, not hardcoded). Three classes cannot be validated against a temp campaign resource and are validated at execute time instead: `campaign-update-customer-acquisition` (a separate v24 service), `campaign-conversion-goal-set` (composite resource key) and `campaign-brand-list-exclude` (eligibility needs a real campaign). Contract: `CONTRACTS.md` § 10.3.
- **`verify search-lifecycle`'s residual postcheck is scoped to `TEST-verify-%`.** The old `LIKE '%TEST%'` sweep matched an operator's sanctioned sandbox keeper campaign (GAQL `LIKE` is case-insensitive), so every `--execute` run reported `cleanup_partial` even when cleanup removed everything it created. It still catches residue from any chain, including a prior crashed run.

### Fixed
- **Four v2 fields have no mutation surface and are now refused pre-flight, loudly, before any write** (dry-run and `--execute` alike), instead of being silently dropped from the launch: `tracking.custom_params` (`campaign.url_custom_parameters` is unwritten), `audiences.targeting` (needs `campaign.targeting_setting.target_restrictions`), `demographics.include` (campaign demographics are exclusion-only — Google returns `FIELD_INCOMPATIBLE_WITH_NEGATIVE_TARGETING`) and `conversion_goals.customer_acquisition.value_bid_micros` (the mutation writes only `optimizationMode`). Each message names the field, the missing surface, and the workaround.
- Receipt fidelity in the `assets` stage: every created asset is pushed into `tail_resources` the moment its create returns, before any subsequent fallible call — a failure mid-stage no longer loses un-removable assets from the only record of them. `failed_stage` reports the stage that was actually executing rather than guessing from the static stage list, and the internal op-retargeting helper fails loud instead of returning an un-rewritten placeholder id. Contract: `CONTRACTS.md` § 10.2.

### Compatibility — read this before handing a v2 spec to an older binary
- **v2 is a strict superset: every v1 spec deserializes and launches unchanged.**
- **`CampaignLaunchSpec` is NOT `#[serde(deny_unknown_fields)]` and carries no `schema_version`.** A v2 spec given to **0.1.20 or older** therefore parses successfully and **silently drops every v2 block** — you get the v1 skeleton back with no error. Check `apb-gads --version` (≥ 0.1.21) before handing a v2 spec to a binary you did not build, and confirm the output carries `spec_summary.v2_blocks`.
- **A partial-failure launch still exits 0** (the outcome is `"status": "partial-failure"` in the receipt), matching the existing `pmax-build` envelope. A `set -e` script must read `.status`.
- **`campaign-update-customer-acquisition` still calls the v24 `configureCampaignLifecycleGoals` service**, which Google removes in v25 in favour of the unified `Goal` resource. The `goals` tail stage migrates with the v25 bump.

### Not in v2 on purpose
`seasonality[]` (guardrails first), `ai_max` (needs v25), and anything requiring name→resource resolution — v2 takes resource names / ids only.


## [0.1.20] — 2026-07-23 (portfolio reporting: MCC-wide per-currency roll-ups)

Adds a new top-level **`portfolio`** command group (3 leaves) — the CLI equivalent of the web UI's S002 portfolio reporting endpoints, closing the "every capability has a CLI command" parity gap (analytics-upgrade-001 S007). Leaf count **287 → 290 commands / 27 → 28 groups**; playbooks (66) and reports (24) unchanged. All three commands are **READ-ONLY** — no three-gate safety, no mutations.

### Added
- **`portfolio summary`** — MCC-wide account summary: per reportable child-account totals (cost, conversions, conversions_value, clicks, impressions, ctr, cpa, roas) plus a per-currency roll-up (`totals_by_currency`). `--compare` adds an equal-length prior window, per-account `delta`, and a `previous_totals_by_currency` sibling. Mirrors `/gads/accounts/summary?compare=true`.
- **`portfolio breakdown --dimension <device|network|campaign_type>`** — metrics segmented by one dimension, grouped per currency (`rows_by_currency`, each currency's rows sorted by cost desc, cpa/roas/ctr derived). Mirrors `/gads/reports/breakdown`.
- **`portfolio trend`** — per-currency daily cost / conversions / conversions_value time-series (`series_by_currency`). Mirrors the portfolio `/gads/reports/trend`.
- All three fan out **sequentially** per account (Google one-ops/day per-developer-token accounting — no parallel fan-out) through the standard `gaql_query` pacing/backoff path. **Money is never summed across currencies** — every roll-up is grouped by `customer.currency_code` (no FX). Window size is the global `--lookback-days` (default 30). With `--customer`, the fan-out scopes to that single child; without it, every non-manager child of the configured MCC (`login_customer_id`). A per-account read failure soft-degrades (summary marks the account `reachable: false`; breakdown/trend skip it) rather than failing the whole portfolio; a `--customer`-scoped single account surfaces the error.

### Unchanged
- No mutation surface, no new config fields, no new env vars, no safety-model change. Google Ads API still pinned to **v24**.

## [0.1.19] — 2026-07-16 (publish the distributable batch scripts)

No command/flag surface change to the leaf count — still **287 commands / 27 groups / 66 playbooks / 24 reports**. This release **publishes the batch-script library** to the public repo. On the next `gads-v0.1.19` tag the `release-gads.yml` workflow copies `rust/gads/scripts/public-scripts/` into `affbros/agencyplaybook-cli` under `scripts/gads/` (beside the binaries and apb's `scripts/apb/`).

### Added
- **`scripts/gads/` on the public repo** — the plan-first-cli-001 Google Ads batch-script library (Tier 1 watchdogs, Tier 2 opportunity scans incl. `scan-search-terms`, Tier 3 reviews, generated `audit-*` bundles incl. `audit-pmax`/`audit-keywords`/`audit-audience`, the shared `lib/` + `thresholds.conf`, and `README.md`) now ships to end users. `release-gads.yml` rsyncs the whole `public-scripts/` tree (`--delete`-scoped to `scripts/gads/` so removals propagate); it never touches apb's `scripts/apb/`, binaries, or `CHANGELOG.md`.
- **`public/data/scripts-catalogue.json`** — the shared `gen_scripts_catalogue.py` (apb-side; reads BOTH trees) emits the gads entries with GitHub-raw `download_url`s into `scripts/gads/`. `--check`-gated in `rust-quality.yml` (covers both trees in one run; `gads-quality.yml`'s `rust/gads/scripts/public-scripts/**` changes re-trigger it).
- **Docs/skill** — the `apb-gads` Claude skill gains a "Batch scripts" section; AGENTS.md/CLAUDE.md record that `scripts/gads/` is published on the `gads-v*` line.

## [0.1.18] — 2026-07-16 (plan-first apply hardening: schema + hash + staleness gates)

No command/flag surface change to the leaf count — still **287 commands / 27 groups / 66 playbooks / 24 reports**. Adds two subcommand-scoped override flags to `mutate apply-plan`. Second sprint of `plan-first-cli-001` (Track B of `docs/July16-update.md`). Plan files are now treated as **untrusted input** at apply time.

### Added
- **`mutate apply-plan` envelope validation** — an envelope plan (written by `--plan`) must be `schema_version: 1`; an unknown/newer `schema_version` is rejected with an "upgrade apb-gads" error. Legacy plans (no `schema_version`, e.g. `--save-plan` files or `inverse-plan` output) still apply unchanged, tagged `"integrity": "legacy-v1 (no hash/staleness gates)"`.
- **Integrity (hash) gate** — apply recomputes the `plan_hash` and refuses on mismatch (or a missing hash on an envelope plan), naming the expected and actual hashes. New **`--allow-edited-plan`** override (explicit, audited) applies a hand-edited plan anyway.
- **Staleness (drift) gate** — when the plan carries `prior_values`, apply re-reads each targeted field live (reported in dry-run too) and refuses on drift, listing `resource · field: recorded → current`. New **`--allow-stale-plan`** override (explicit, audited). Plans with no prior values (create/remove-only, or capture failed) skip with a note; a resource that can't be re-read is treated as drift-unknown (fatal by default).
- **Prior-value capture at plan time** — `--plan` now embeds a `prior_values` array in the envelope (audit-v3 shape) for any `update` operation, captured **before** the `plan_hash` so it is integrity-protected. Create/remove-only plans capture nothing (no network). Capture failure degrades gracefully — the plan is written without prior values and the apply-time staleness gate skips.
- **Audit linkage** — every executed `apply-plan` write records `plan_hash`, `plan_path`, and any `overrides` used, so `audit list` can answer "what plan produced this write".

### Unchanged
- All existing gates are enforced exactly as before at apply time: dry-run default, `--execute`, config gate, `APB_GADS_ALLOW_MUTATIONS`, per-customer profile / sandbox policy. An override unlocks only the gate it names — never a write gate. The plan file carries no authority.

## [0.1.17] — 2026-07-16 (plan-first `--plan`: human plan document + versioned envelope)

No command/flag surface change to the 287 leaves — still **287 commands / 27 groups / 66 playbooks / 24 reports**. Adds one global flag (`--plan`) and deprecates `--save-plan` in favor of it. First sprint of `plan-first-cli-001` (Track A of `docs/July16-update.md`).

### Added
- **Global `--plan <path>` flag** — "plan it, don't do it." On any mutating command, orchestrator, or playbook it runs the full dry-run pipeline and writes **two** artifacts, performing **zero** API mutations:
  - `<path>.md` — a human-readable **plan document** (header with binary version + customer + timestamp + plan hash + redacted source command; summary; actions table with `current → new` per field where the dry-run captured prior values, new-only otherwise — never fabricated; projected-impact section only when the source carries it; guardrails/gates note; rollback pointer; copy-paste apply command; staleness note).
  - `<path>.json` — the machine plan in a new versioned envelope, re-playable via `mutate apply-plan --from-file <path>.json --execute`.
  - **`--plan` + `--execute` is a hard error** naming both flags (clap `conflicts_with` — no silent precedence).
  - **Path twins**: a `.md` path keeps its name and the JSON twin is `<path>.md.json`; any other path gets `.md`/`.json` appended (`waste` → `waste.md` + `waste.json`).
  - **Playbook with no actionable operations** writes only the `.md` with an explicit empty-plan section (not an error); no JSON twin.
  - **Pure reads**: warns `nothing to plan` and runs the read normally; writes no files.
- **Versioned plan envelope** — the machine plan is now a superset of the version-1 plan (still consumed byte-compatibly by `mutate apply-plan`): the existing `version: 1` / `action` / `customer_id` / `timestamp` / `operation_count` / `operations` fields are preserved, plus `schema_version: 1`, `product: "google-ads"`, `binary_version`, `created_at` (RFC3339), and `plan_hash` (SHA-256 hex of the compact JSON with `plan_hash` absent). Apply-side hash + staleness gate enforcement is deferred to the next sprint (S2) — this release only emits the fields.

### Changed
- **`--save-plan` is deprecated** in favor of `--plan` (help text prefixed `(deprecated — use --plan)`). Behavior is unchanged — it writes only the machine plan JSON (the JSON half of `--plan`), no document — and is kept for back-compat and the QA harness. If both flags are given, both fire independently.

## [0.1.16] — 2026-07-15 (explicit --config credential precedence)

No command/flag surface change — still **287 commands / 27 groups / 66 playbooks / 24 reports**.

### Fixed
- **An explicit `--config <path>` now beats ambient `APB_API_KEY` SaaS resolution for Google credentials** (july15-findings-001 P2). Previously the `--config` flag had a static `default_value`, so an explicit path was indistinguishable from the default: in managed mode (`APB_API_KEY` present) the CLI always injected the server-minted SaaS Google token and read the named yaml only for its `safety:` block. Because `dotenvy` walks cwd ancestors, running `apb-gads --config google-ads.test.yaml … ` from inside the repo silently picked up the repo `.env`'s `APB_API_KEY` and operated as the **SaaS tenant's** Google connection instead of the credentials in the yaml you named — the documented footgun (workaround was prefixing `APB_API_KEY=`). Now, when an explicit `--config` is given AND the yaml at that path carries real Google credentials (non-empty `developer_token` + `refresh_token`), the CLI uses those yaml credentials (mirroring BYO: the `APB_API_KEY` still governs tier/scope/entitlement, but the server token is never injected). An explicit `--config` that carries only a `safety:` block (no credentials) keeps the managed SaaS injection as before.
- **The CLI now announces the winning credential source on stderr** whenever an explicit `--config` and an ambient `APB_API_KEY` could conflict, e.g. `credential source: explicit --config <path> (ambient APB_API_KEY ignored for Google auth; used for entitlement only)` or `credential source: SaaS (APB_API_KEY); --config <path> used for safety block only (no credentials in yaml)`. The line goes to **stderr**, so the JSON-on-stdout output contract is untouched.

### Changed
- The `--config` flag lost its clap `default_value` (it is now `Option<PathBuf>` internally, resolving to `google-ads.yaml` when omitted) so the CLI can distinguish an explicit `--config google-ads.yaml` from the implicit default. No behavior change for the default (no-`--config`) path. `--help` still documents the `[default: google-ads.yaml]`.

## [0.1.15] — 2026-07-09 (v24.2 adoption)

**287 commands / 27 groups / 66 playbooks / 24 reports** (+1 command vs 0.1.14).

Google Ads API v24.2 (2026-06-24) is a non-breaking minor on our v24 major. **REST versioning finding:** minor versions do NOT get their own URL path — `googleAds:search`/`:mutate` stay on `/v24/...` regardless of 24.0/24.1/24.2; `config.rs::api_version()`'s `v24` default is correct as-is, so this was a documentation-only "bump" (no code change to the version constant). Confirmed against the v24.2 developer-blog announcement and the REST interface design doc.

### Added
- **`report pmax-network-placements`** — new report reading `performance_max_placement_view` segmented by `segments.ad_network_type` (v24.2), aggregated into a channel-mix breakdown (Search/Display/partner networks). Sibling of the existing `report pmax-placements` (same underlying view, aggregated by `placement_type` instead, for brand-safety) — impressions-only, same API limits apply. Live-verified against a customer account (365d): valid empty-data response, confirms the query shape is accepted by v24.2. `pmax-audit` playbook placement-waste-section wiring deferred to followups (cheap-if-done bar not met this sprint; both reports are equally one CLI call away for now).
- **`ad list --with-attestation`** / **`asset list --with-attestation`** — attempt to surface `Ad.synthetic_content_info` / `Asset.synthetic_content_info` (advertiser + system AI-content attestation, ahead of the EU AI Act's 2026-08-02 deadline). **Live finding (2026-07-09): not actually queryable yet.** `advertiser_attestation` / `system_attestation` are recognized field names (not `UNRECOGNIZED_FIELD`) but both reject with `PROHIBITED_FIELD_IN_SELECT_CLAUSE` — the schema is visible in v24.2 but GAQL search access isn't open, consistent with Google's note that write support doesn't land until v25 (evidently read access is gated the same way). Both flags now degrade gracefully: on that specific rejection they fall back to the base list plus an `attestation_unavailable` advisory field, instead of surfacing the raw 400. Revisit at the v25 bump.
- **`playbook device-performance --by-platform`** — v24.1 `segments.mobile_device_platform` (iOS/Android) split. **Live findings (2026-07-09) that changed the original design:** (1) Google rejects `segments.device` and `segments.mobile_device_platform` together (`PROHIBITED_FIELD_COMBINATION_IN_SELECT_CLAUSE`) — this is a dimension SWAP, not an additive split; (2) `segments.mobile_device_platform` also rejects `metrics.impressions` specifically (`PROHIBITED_SEGMENT_WITH_METRIC_IN_SELECT_OR_WHERE_CLAUSE`) while clicks/cost/conversions/conversions_value are fine — the by-platform query omits impressions. Live-verified: ANDROID/IOS/DESKTOP breakdown returned correctly. Base (no-flag) output is byte-identical to 0.1.14.

### Deferred (see `docs/tasks/followups.md` or the equivalent workstream followups file)
- `CartDataSalesView` was already shipped (`report cart-data-sales`, pre-dates this sprint) — no action needed, confirmed still current under v24.2.
- `pmax-audit` playbook does not yet ingest `pmax-network-placements` as a placement-waste input.
- Synthetic-content attestation reads (`--with-attestation`) are wired but non-functional against live v24.2 — Google hasn't opened GAQL read access yet. Re-probe at the next version bump (v25 major, per the checklist).

## [0.1.14] — 2026-07-09 (Google API retry/backoff)

No command/flag surface change — still **286 commands / 27 groups / 66 playbooks**.

### Added
- **Automatic retry + capped exponential backoff for all Google Ads REST calls.** The client previously had zero rate-limit handling — any non-success response bailed immediately. Every read, report, playbook, planning, `--validate-only`, and mutate call now issues through a single retry wrapper (full-jitter backoff, 1s → 2s → 4s, max 3 retries) that classifies transient failures. Google publishes no `Retry-After`; there is one shared ops/day quota, so agent-driven loops (MCP brains, playbook fan-outs) no longer burn it and fail hard on the first 429.
  - **Retryable:** HTTP 429 / `RESOURCE_EXHAUSTED` / `QuotaError` (all call kinds — rejected pre-execution, so safe); HTTP 5xx / `INTERNAL` / `UNAVAILABLE` / `DEADLINE_EXCEEDED` and transport drops (**reads + `--validate-only` only**).
  - **Never retried:** auth errors, 4xx request validation, `CUSTOMER_NOT_ALLOWLISTED_*`.
  - **Real `--execute` mutations never retry a 5xx / transport error** — they fail with a classified "verify state before re-running" error so a partially-applied write is never double-applied.
- **New env tunables:** `APB_GADS_RETRY_MAX` (default 3), `APB_GADS_RETRY_BASE_MS` (default 1000), and `APB_GADS_NO_RETRY=1` kill-switch. Each retry emits a structured `gads_api_retry …` stderr line. Docs: `docs/configuration.md` § *API retry & backoff*.

### Changed
- Exhausted / non-retryable failures now surface a classified error naming the cause (rate-limit vs. server error) and, for quota, that the shared ops/day quota may be exhausted — replacing the terse `google ads api error <status>`.

### Fixed
- **`verify pmax-launch` is now truly portable across customers.** The with-config branch of `PmaxLaunchSpec::from_policy()` previously hardcoded one customer's final URL, `$5` budget, and USA geo even for any other customer with a valid `pmax_asset_config`, so a portability run built a PMAX campaign pointed at the wrong site. `pmax_asset_config` gains three campaign-level fields — `final_url`, `budget_micros`, `geo_target_id` — that the launch path now reads; a missing one **fails loud naming the field** rather than substituting a hardcoded value. `verify bootstrap-pmax-assets` emits the three fields in its ready-to-paste YAML (`budget`/`geo` default to `$5`/USA; `final_url` empty on purpose so the launch blocks until you set it). The original customer's no-config fallback is unchanged and remains the only path carrying those literals. (Closes the last open portability P2 from `gads-write-gate-portability-001`; the sibling `audience-create` AGE-dimension P1 was already closed in gads-v0.1.12.)

## [0.1.13] — 2026-07-02 (correctness & gate-consistency patch)

No command/flag surface change — still **286 commands / 27 groups / 66 playbooks**.

### Fixed
- **HTTP client now has connect + request timeouts.** The Google Ads API client previously had no timeout at all, so a stalled endpoint could hang the CLI indefinitely (the worst-case CI failure mode). Added a bounded connect-timeout and request-timeout.
- **`validate demand-gen-spec` now exits 3 when the spec fails validation**, matching its own `--help` contract and its sibling validators (it previously always exited 0).
- **`doctor check` no longer discards offline portability diagnostics on an auth failure.** Portability is computed first; an auth error is captured as `auth_ok: false` + `auth_error` instead of aborting the whole command — exactly when a misconfigured first run needs those diagnostics.
- **`auth test` now returns a structured result** (`{valid, customer_count, resourceNames}`) instead of a raw passthrough of Google's `resourceNames`.
- **Clearer first-run errors.** A missing credentials file now names `google-ads.example.yaml` and `apb-gads auth login` instead of a raw "failed to read config".
- **`doctor check` now reports `binary_version`** (a top support-diagnostic field).

### Changed
- **Uniform write-gate output.** All three write gates now emit the same `advisories` key and a `decision` field (previously the key drifted between `local_gate_advisories`/`advisories`, and the sandbox gate omitted `decision`). The asset-path safety gate now follows the same advisory-by-default posture as the campaign gates instead of hard-failing — consistent with the gw1 model.
- Updated the CLI `about` string (dropped a stale "read-only … MVP" description; the 116 gated mutations shipped many versions ago).

### Security / CI
- Added a **public-repo mirror leak guard** (`check_public_mirror_leaks.py`), enforced in CI: only the curated public docs + skill directories are mirror-eligible, and the check fails if a live account identifier appears in any mirror-eligible path.
- The gads `cargo fmt --check` step is now a hard CI gate (previously advisory).

## [0.1.12] — 2026-07-02 (write-gate portability + PMAX pre-flight validators + audience/demographic fixes)

Ships the full `gads-write-gate-portability-001` workstream (Tier 1 + Tier 2 + follow-up fixes). No command/flag surface change — still **286 commands / 27 groups / 66 playbooks**. Safety-model behavior changed (see below).

### Changed — the binary no longer polices itself (Tier 1)
- **Local write/read gates are advisory by default.** The binary's own `permitted_operations` allowlist, `read_only`/`allow_writes`/`require_mutation_env` flags, budget caps, and sandbox rules no longer *block* an operation — they surface as advisories in the JSON output. The dry-run→live `--execute` toggle and the `audit.jsonl` write are unchanged. Authority/consent lives at the server/proxy (tier · scope · `write_policy`) and the MCP handshake + Skill — not baked into the tool. Opt back into strict local enforcement with `safety.enforce_local_gates: true`.
- **The server write-policy floor is enforced where it's actually enforceable.** In managed mode the SaaS `write_policy` (e.g. Starter = read-only) is re-checked server-side by the apb-api Google proxy, so the binary treats its local copy as advisory when the request is proven proxy-routed. BYO mode (no proxy in its path) keeps the local floor as its only backstop.

### Changed — managed-mode portability (Tier 1)
- **Stable `~/.apb-gads` state home.** With only `.env`/`APB_API_KEY` and no `google-ads.yaml`, `audit` logging, `context`, and `schedule` now work (they previously silently broke) — state resolves under `~/.apb-gads/` instead of erroring.
- **`verify pmax-launch` is portable.** PMAX bootstrap asset IDs come from the tenant's server profile; the hardcoded legacy fallback is scoped to its original customer only — every other account gets a clear "bootstrap assets first" error instead of a cross-account `RESOURCE_NOT_FOUND`.
- **`doctor check` gained a `portability` block** — reports the config source (managed/byo/legacy), whether a local `google-ads.yaml` is loaded, and warns if one is silently shadowing managed mode.

### Added — PMAX pre-flight validators (Tier 2)
- **YouTube-only video attach** — `pmax-asset-attach --field-type YOUTUBE_VIDEO --asset-id <id>` best-effort-confirms the asset is actually a YouTube video before submitting; a confirmed mismatch points at `asset-create-youtube-video` (no MP4 upload path exists).
- **New-customer acquisition precondition** — `campaign-update-customer-acquisition --optimization-mode {TARGET_NEW_CUSTOMER|BID_HIGHER_FOR_NEW_CUSTOMER}` surfaces a `precondition_advisory` (needs an account-level existing-customer definition, else Google rejects the goal).
- **Demographic-signal-type guidance** — a demographic-looking `pmax-audience-signal-attach --signal-type` (e.g. `AGE_RANGE_35_44`) points at the real `audience-create` → `--signal-type AUDIENCE` workflow instead of a generic error.
- **Portrait aspect ratio** — an undersized `asset-create-image --field-type PORTRAIT_MARKETING_IMAGE` names the expected 4:5 ratio alongside the pixel minimums.
- **`INCOME_RANGE` on PMAX** — a household-income exclusion on a confirmed PERFORMANCE_MAX campaign is blocked pre-API (income isn't a PMAX control — only an Audience signal). `campaign-device-modifier-set --bid-modifier` help now documents `0.0` = exclude/opt-out.

### Fixed
- **Age-segmented audiences now work.** `audience-create --age-range AGE_RANGE_*` previously always failed against Google — the age dimension was serialized as bare enum strings, but the v24 `AgeDimension.age_ranges` is a repeated `AgeSegment` message of numeric bounds. Each `--age-range` now maps to its `{minAge, maxAge}` bucket (`AGE_RANGE_65_UP` → min-only; `AGE_RANGE_UNDETERMINED` → `includeUndetermined`). Gender/parental-status were already correct.
- **Positive campaign-level demographic targeting is blocked with clear guidance.** `campaign-demographic-add` without `--negative` (any demo type, any channel) previously produced a confusing raw Google `FIELD_INCOMPATIBLE_WITH_NEGATIVE_TARGETING` reject — campaign demographic criteria are exclusion-only. It now fails pre-API pointing at `campaign-demographic-exclude` (to exclude) or `ad-group-demographic-add` (for positive ad-group-level demographic bid adjustments).

## [0.1.11] — 2026-06-20 (competitive IS + smart-bidding misapplication — analysis-expansion S4–S5)

### Added
- **Competitive impression-share intelligence** — `playbook competitor-pressure` enhanced into an N-window impression-share competitive proxy: trends top-of-page erosion (`search_top_impression_share` + `search_absolute_top_impression_share`) alongside rank-lost IS over `--windows N`, decomposes "losing ground" into **rank-lost** (raise bid / improve Quality Score / tighten match) vs **budget-lost** (raise budget), and localizes with `--level campaign|ad_group|keyword`. Handles Google's IS clamping sentinels (`<10%` / `>90%`). **Honest about the API limit:** named-competitor / overlap / outranking data is NOT available via the Google Ads API — the playbook output and docs say so and point to the manual Google Ads UI Auction Insights report.
- **Smart-bidding misapplication diagnostic** — `playbook bid-strategy-mismatch` gains 3 conversion-volume rules: Target CPA under 30 conv → Maximize Conversions; Target ROAS under 15 conv (the documented Search/Shopping floor, **not** 50) → Maximize Conversion Value (or Maximize Conversions if value tracking is unhealthy); plus the symmetric Maximize-Conversion-Value case. Framed as the correct **entry** strategy for the volume tier (not a retreat); the manual switch is `mutate campaign-update-bidding-strategy`. New `--tcpa-min-conversions` / `--troas-min-conversions` / `--max-conv-value-min-conversions` flags.

No safety-model change; surface unchanged at **286 commands / 27 groups / 66 playbooks** (both sprints add flags/rules to existing playbooks).

## [0.1.10] — 2026-06-19 (search-term analysis suite — analysis-expansion S1–S3)

### Added
- **`playbook search-term-analysis`** — consolidated search-term analysis: ties each search term to its triggering keyword (text + match type), computes per-term CPA/ROAS, and emits BOTH promote candidates (high-ROI terms not yet keywords → keyword adds) and negate candidates (high-cost / zero-conversion → negatives) in **one combined `--output-spec`** for the dry-run-first apply pipeline (`plan from-audit` → `changes from-plan` → `changes apply`).
- **`playbook search-term-ngram-audit`** — decomposes search terms into 1/2/3-grams, aggregates spend/clicks/conversions per n-gram, and flags the most wasteful + most efficient patterns. Emits the wasteful **multi-word** n-grams as shared-negative candidates (`--shared-set <resource|id>`); 1-grams are surfaced but only emitted as negatives with `--include-unigram-negatives`.
- **Shared-negative-list action routing** — the actionable pipeline can now write **shared** negative-keyword lists (previously ad-group / campaign only). New `--negatives-to ad-group|campaign|shared` (default `ad-group`, behavior unchanged) + `--shared-set` on `waste-cluster-audit` and `search-term-analysis`; bad-term candidates route to a shared negative list via the existing guarded `apply_plan`.

### Changed
- Surface grows to **286 commands across 27 groups · 66 diagnostic playbooks**.

No safety-model change — every new write rides the existing three-gate + `apply_plan` guard. The shared-criterion *add* is auto-apply-eligible; shared-set *create* + campaign *attach* stay review-gated.

## [0.1.9] — 2026-06-18 (server-delivered guardrail profiles)

### Added
- **Server-delivered guardrail profiles** (agency-guardrails-001 Sprint 005). An agency authors a managed customer's guardrail once in the web app (**Agency → Guardrails**, `channel=google`: allowed domains + a daily-budget cap), and every `apb-gads` host that resolves the tenant's `APB_API_KEY` **applies it automatically** — no `google-ads.yaml` edit per customer.
  - The profiles ride along in the existing `/auth/resolve?provider=google_ads` response (no new round-trip) and are overlaid onto the customer's `SafetyProfile` + `LiveVerifyPolicy`: the central allowed-domains + daily-budget cap become the write authorization, with new ads forced **PAUSED**.
  - A local `google-ads.yaml` profile, where present, **always wins** (more-specific) — the central profile only fills the gap. Only `enforcement: block` profiles with a non-empty domain allowlist are applied; `warn`/`off` are advisory for now (gads' preflight is hard-fail).
- No new command or flag — this reuses gads' existing three-gate + `LiveVerifyPolicy` enforcement.

## [0.1.8] — 2026-06-18 (retail/Shopping PMax — `plan campaign pmax --merchant-id`)

### Added
- **`plan campaign pmax --merchant-id <N> [--feed-label <label>]`** — first-class retail (Shopping) Performance Max: the planner now emits a `shopping_setting` (Merchant Center account + optional feed label) in the launch spec, so `mutate pmax-launch` creates a PMax campaign that serves product ads from the linked feed. Previously the only way to set it was hand-editing the spec JSON. Pair with a fully-partitioned listing group (`mutate pmax-listing-group-filter-*`, with an "Other" node) so every product is covered.

No mutation-surface change — `pmax_mutations` already honored `shopping_setting`; this exposes it on the `plan campaign pmax` builder.

### Added
- **`verdict --include-paused`** — reactivation / post-mortem lens. By default `verdict` judges only ENABLED campaigns; with this flag PAUSED campaigns are judged too (their G1 Efficiency + G3 Quality history is still informative), each tagged with a per-entry `status`. Paused campaigns carry delivery **"n/a"** (no current pacing) so **SCALE can never fire** for a paused campaign; the output adds `mode: "reactivation"` and a `reactivation_note` reinterpreting the verbs — OPTIMIZE = was efficient, relaunch as-is · TIGHTEN = fix before relaunch · CAP/CUT = correctly killed, leave off · HOLD = ran too briefly to judge. The pure decision engine is unchanged; default (no-flag) output is byte-identical. Mirrors `apb verdict --include-paused` (apb `v0.5.16`). Part of decision-verdict-001.

### Fixed
- **Latent integer overflow in the `verdict` decision engine** — the zero-conversion quality check computed `cost_micros >= 3 * aov_micros.unwrap_or(i64::MAX)`, which overflowed (`i64::MAX * 3`) for **any** mature campaign with zero conversions (panic in debug, silent wrap in release). It was never hit before because earlier live checks ran against accounts whose active campaigns had conversions; an all-paused / zero-conversion account surfaced it. Fixed to treat an unknown AOV as "threshold unreachable" (no false CUT), matching the floating-point side's `f64::INFINITY` semantics.

## [0.1.6] — 2026-06-17

### Added
- **Conditional campaign caps** — `mutate campaign-cap --customer <CID> --campaign <ID> --until "<metric><op><value>"` freezes a campaign (pauses it via the guarded `campaign-update-status` path) and records a release condition (`metric` ∈ `roas|cpa|conv|spend`); `--until` is **required and validated up front** so nothing is frozen without a way out. `campaign-check-caps` re-fetches current metrics and un-pauses the campaigns whose condition has cleared; `campaign-list-caps` shows open caps. Caps persist to `~/.apb-gads/caps.json` (`0700`/`0600`). The condition grammar is byte-aligned with apb's `plan cap --until` (apb `v0.5.14`); gads has no plan framework, so the freeze is a direct guarded mutation rather than a `CAPPED` plan. Part of decision-verdict-001 S005.

## [0.1.5] — 2026-06-17

### Added
- **`campaign-type-advisor`** — prescriptive Search vs Performance Max vs Demand Gen recommendation: given a goal, demand state, conversion-signal strength, and daily budget it returns the primary engine plus the maturity-ordered sequence (Search captures existing demand · PMax scales it · Demand Gen creates new demand). Pure; pass `--customer` to ground the signal in the account's trailing-30-day conversions.
- **`playbook campaign-type-fit`** — scores an account's existing campaigns as `good_fit` / `misaligned` / `premature` against the advisor's doctrine and the verdict G3 maturity gate.
- **Demand Gen greenfield builder** — `plan campaign demand-gen` → `validate demand-gen-spec` → `orchestrate demand-gen-build`: an atomic, born-PAUSED Demand Gen campaign build with dry-run + `--validate-only` (SERVER_VALIDATED) support, reusing the existing responsive-video ad spec and gated campaign-create path. Part of decision-verdict-001 S004.

## [0.1.4] — 2026-06-16

### Added
- **`verdict --queue`** — ranks the per-campaign verdicts into a decision queue by **$ impact/day**, each with a next-action command (SCALE → `growth scale-up` / `playbook pmax-scaling-plan`; TIGHTEN → `playbook waste-cluster-audit` → negatives; CAP/CUT → `mutate campaign-update-status`) and a reallocation line (freed CAP'd budget → top SCALE candidate). Read-only — gads has no plan framework, so there is no conditional `plan cap` here (that's apb's `v0.5.14`); the freeze is a manual `mutate`. Part of the cross-CLI decision-verdict framework (decision-verdict-001 S003).

## [0.1.3] — 2026-06-16

### Added
- **`verdict` command** (`apb-gads verdict --customer <CID>`) — a per-campaign decision engine that emits one decisive verb (**SCALE / OPTIMIZE / TIGHTEN / CAP / HOLD / CUT**) for every ENABLED campaign across all channel types, from three platform-native gates: **Efficiency** (CPA/ROAS vs target, tiered), **Delivery+headroom** (budget-capped while efficient = the SCALE signal), and **Quality/signal** (maturity + conversion floor). Generalizes the `pmax-maturity-gate` readiness rollup to the whole account. Read-only; returns a queue ranked by spend with per-gate states, blockers, and a `next` action. `--target-roas`/`--target-cpa` set the efficiency target; `--min-age-days`/`--min-conversions` tune the maturity floor; `--lookback-days` the window. Part of the cross-CLI decision-verdict framework (see the `verdict-framework.md` skill reference).

## [0.1.2] — 2026-06-16

### Added
- **`account` command group** (`list` / `use` / `current` / `clear`) — persistent operating-account selection for agencies managing many accounts under one manager (MCC). Pick a current child account once (`apb-gads account use <customer_id>`, persisted to `~/.apb-gads/state.json` with `0600` perms) and every later command targets it **without repeating `--customer`**. Resolution precedence: `--customer` flag > persisted selection > config/SaaS default. The manager account (`login_customer_id`) is never switched — only the operating account. `account use` validates the id against your accessible accounts in SaaS mode, and `account current` reports the resolved account and where it came from.

### Changed
- Internal hardening: the gads crates now build clean under `cargo clippy -- -D warnings` and `rustfmt --check`, both CI hard-gated.

## [0.1.1] — 2026-06-12

### Added
- **Proxy auth mode (S008b)** — when the tenant is in proxy mode, `apb-gads` calls the AgencyPlaybook API edge authenticated with its `APB_API_KEY`; the real Google access/developer tokens are injected server-side and never disclosed to the binary.
- **Docs + Claude skill at `apb` parity** — full `apb-gads` command/flag reference, the `agencyplaybook-cli-google` Claude skill, and an in-app `/cli-reference/google` page. CI hard-gates skill / catalogue / generated-doc drift against the binary.

## [0.1.0] — 2026-06-11 (first public release)

The first published `apb-gads` binary — operator-grade Google Ads account management (reads, reports, agency "playbooks", and safe gated mutations), authenticated with your existing AgencyPlaybook API key.

### Added
- **3-platform binaries** published to `affbros/agencyplaybook-cli` (`bin/{linux-x86_64,macos,windows-x86_64}/apb-gads[.exe]`), beside `apb`. Downloaded binaries default to `https://api.agencyplaybook.io`.
- **SaaS authentication** — set one `APB_API_KEY` and `apb-gads` resolves Google Ads credentials from the AgencyPlaybook API (`/auth/resolve?provider=google_ads`); the Google refresh token never leaves the server. `apb-gads auth login` writes the shared `~/.apb/.env` (one login serves both `apb` and `apb-gads`); `auth status` and `auth connect-google` (OAuth device flow) round out the flow.
- **Two credential modes** — managed OAuth (server-held refresh token) or BYO local `google-ads.yaml` (`GOOGLE_ADS_OAUTH=DISABLED`); both require `APB_API_KEY` so tier/scope/entitlement are enforced.
- **Entitlement-aware** — the Google Ads add-on (Professional+) gates access; reads need Professional+, writes need Agency+. A read-only plan can't execute writes regardless of local config (the write-policy floor).
- **Safety preserved** — the contract-tested 3-gate write model (dry-run default; `--execute` + config + env gates; per-customer profiles / sandbox) is intact. Mutations are dry-run unless explicitly gated.
- `apb-gads --version`; `--pretty` JSON output; provider-namespaced credential cache (`~/.apb/tenant_context.google_ads.json`).

### Notes
- The **public binary refuses to run without `APB_API_KEY`** — Google Ads access is a paid add-on on the AgencyPlaybook platform.
- Surface: 28 command groups (`customer`, `campaign`, `report`, `playbook`, `mutate`, `plan`, `verify`, `auth`, …). See the bundled docs / `apb-gads --help`.
