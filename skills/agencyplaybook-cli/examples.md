# Canonical `apb` Workflows

16 examples covering the patterns CLI users actually run. Each one is dry-run-first and exit-code-safe.

---

## 1. First-time setup

```bash
# Generate an API key in the AgencyPlaybook UI at /api-keys, then:
export APB_API_KEY=apb_live_ent_a8f2c93b4d5e6f7g8h9i0j1k2l3m4n5o
# The binary already targets https://api.agencyplaybook.io.
# Local dev only: export APB_API_URL=http://localhost:3750

# Smoke test
apb auth test
# Exit 0 = connected. Exit 3 = bad/expired key (auth). Exit 2 = bad URL. Exit 5 = network.

# Connect Meta if you haven't already
apb auth connect-meta             # opens browser, polls for callback
```

## 2. Dry-run-then-execute (the universal pattern)

```bash
# 1. Dry run — never adds --execute on first attempt
apb campaign create --name "Q3 Launch" --objective OUTCOME_SALES --status PAUSED

# 2. Review the printed diff. If correct, re-run with --execute
apb campaign create --name "Q3 Launch" --objective OUTCOME_SALES --status PAUSED --execute
```

## 3. Plan create → validate → execute with rollback blueprint

For multi-entity workflows (campaign + adsets + ads), always use a plan — `plan validate` writes a rollback blueprint to disk (used by `plan doctor` for drift detection and audit).

```bash
PLAN_ID=$(apb plan create --spec-file my-plan.json --json | jq -r '.data.id')
apb plan validate --plan-id $PLAN_ID
apb plan execute-safe --plan-id $PLAN_ID --require-dry-run-pass --execute
# There is no one-shot replay command. To revert, pause/delete the created
# entities or author a reverse plan; inspect drift with: apb plan doctor --plan-id $PLAN_ID
```

## 4. Multi-account fan-out

```bash
# Run the same playbook across all authorized accounts
apb report insights --accounts all --days 30 --json

# Or specific accounts
apb report insights --accounts act_111,act_222 --days 30
```

## 5. Run a diagnostic playbook end-to-end

```bash
# Quick health check
apb playbook health-score --days 30 --json | jq '.data.composite_score'

# Deep waste audit with dollar projections
apb playbook waste-audit --days 30 --json > waste-report.json
jq '.data.recommendations[] | select(.projected_savings_usd > 100)' waste-report.json

# When health < 60, get a 4-phase rebuild plan
apb playbook reset-rebuild-advisor --days 30
```

## 6. Name-based ID resolution

Skip looking up Meta IDs — pass campaign / adset / ad names directly:

```bash
# Numeric IDs still work
apb campaign get --id 23847562834756123

# But names work too (auto-resolved; must match exactly one campaign)
apb campaign get --id "Q3 Launch"

# Or use aliases. Create one: apb alias set <name> <id>
apb campaign get --id @q3
```

## 7. Audience users-add closed loop (leadgen → custom audience)

```bash
# 1. Export leads from a form (Page Access Token required)
apb leadgen leads-export --form-id 1234567890 --output leads.csv

# 2. Keep only the columns you upload (one CSV column per --schema code, same
#    order), e.g. just the email column → leads-emails.csv. Then hash & upload:
apb audience users-add --id 9876543210 --schema EMAIL --data-file leads-emails.csv --execute

# PII discipline: apb logs only {audience_id, schema, row_count, batch_count, pre_hashed, expanded_rows}.
# Never the email/phone values.
```

## 7b. Upload a customer list (CSV) → lookalike

Customer-list upload is a **CLI job** (there is no MCP tool for it). Prerequisites — check before
running anything:

- The ad account belongs to a **Meta Business** (else Meta returns `1870050` "ad account must be added to a business").
- The **Custom Audience Terms** are accepted in Business Settings for that account.
- SaaS key: `audience create` / `create-lookalike` need `write:campaigns`; `users-add` needs
  **`write:audience-data`** (both Professional tier and up — see `reference/scopes.md`). BYO-token
  mode has no scope gate.

```bash
# 1. Create the customer-list audience. No --subtype needed: without --rule /
#    --engagement-source apb sends subtype=CUSTOM + customer_file_source=USER_PROVIDED_ONLY.
#    Run once without --execute to see the exact body, then add --execute.
apb audience create --name "Customers 2026" --description "CRM export" --execute
#    → note the new audience id (e.g. 1234567890)

# 2. Upload the CSV. One column per --schema code, in the same order. A first row
#    that matches the codes (EMAIL,PHONE,FN,LN) is skipped automatically; any other
#    header row needs --skip-header. Quoted cells are fine (RFC 4180).
#    list.csv:
#      EMAIL,PHONE,FN,LN
#      jane@example.com,+1 555 010 0100,Jane,Doe
apb audience users-add --id 1234567890 --schema EMAIL,PHONE,FN,LN --data-file list.csv
#    ↑ dry run: row_count + batch_count, nothing sent. Then:
apb audience users-add --id 1234567890 --schema EMAIL,PHONE,FN,LN --data-file list.csv --execute

# 3. Check the result: num_received / num_invalid_entries come from the LAST batch
#    (all batches run in one Meta upload session, whose counts are cumulative). A failed
#    batch STOPS the upload: success=false, failed_at_batch, non-zero exit; later batches
#    are not sent. Matching takes a while; then read the size:
apb audience get --id 1234567890
#    approximate_count_lower_bound / _upper_bound. A lookalike needs ~100 matched people.

# 4. Seed a lookalike from it
apb audience create-lookalike --source 1234567890 --ratio 0.01 --execute

# 4b. Or lookalike RANGES: --starting-ratio implies type custom_ratio (needs
#     0.01 <= starting-ratio < ratio; --lookalike-type similarity with it fails)
apb audience create-lookalike --source 1234567890 --starting-ratio 0.01 --ratio 0.03 --name "LAL 1-3%" --execute
apb audience create-lookalike --source 1234567890 --starting-ratio 0.03 --ratio 0.05 --name "LAL 3-5%" --execute
```

**Already-hashed list** (vendor file of SHA-256 digests, e.g. header
`EMAIL_SHA256,PHONE_SHA256,PHONE_SHA256` — auto-skipped):

```bash
apb audience users-add --id 1234567890 --pre-hashed \
  --schema EMAIL,PHONE,PHONE --data-file vendor.csv          # dry run: input/expanded/skipped rows + batches
apb audience users-add --id 1234567890 --pre-hashed \
  --schema EMAIL,PHONE,PHONE --data-file vendor.csv --execute
```

- `--pre-hashed`: digests are sent unchanged (64 hex or blank; hash-of-empty = blank). A bad
  cell fails naming its row + field code only. Without the flag, a column that is all digests
  fails ("looks already SHA-256-hashed; pass --pre-hashed") — never upload hash-of-hash.
- A repeated code (`PHONE,PHONE`) expands each person into one row per distinct phone; only
  ONE code may repeat.

What apb does with the data: values are normalized and **SHA-256 hashed locally** (or, with
`--pre-hashed`, validated and sent as-is; LTV/VALUE columns are numeric and sent unhashed), sent
in batches of 10,000 rows inside one upload session, and plaintext never leaves the machine or
reaches a log — logs carry only `{audience_id, schema, row_count, batch_count, pre_hashed,
expanded_rows}`.
Rule-based audiences are different: `--rule` / `--engagement-source` make a WEBSITE/ENGAGEMENT
audience and **no subtype is sent** (Meta v26+ rejects it); a contradictory `--subtype` (e.g.
`CUSTOM` with `--rule`) fails before anything is sent.

**Rename, re-describe or delete an audience** (apb 0.6.5+, `write:campaigns`):

```bash
# Dry run first (no network call), then --execute; the executed output reads the audience back
apb audience update --id 1234567890 --name "Customers - Lifetime" --description "CRM export, all-time"
apb audience update --id 1234567890 --name "Customers - Lifetime" --description "CRM export, all-time" --execute
apb audience update --id 1234567890 --description "" --execute     # clears the description

# Delete is IRREVERSIBLE: lookalikes built from it stop updating, ad sets using it lose it.
apb audience delete --id 1234567890 --confirm-destructive            # preview: names the audience + size
apb audience delete --id 1234567890 --execute --confirm-destructive
```

- `audience update` needs at least one of `--name` / `--description`; an empty `--name` is
  rejected (Meta requires a name). Retention, rule and lookalike specs are not editable here.
- `audience delete` without `--confirm-destructive` fails before any request. Show the user the
  preview (name, subtype, size) and get an explicit go-ahead before `--execute`.

## 8. Full-stack compose (campaign + adsets + creatives + ads in one shot)

```bash
# Spec file holds the full hierarchy
apb campaign compose-from-spec --spec-file q3-launch.json --with-estimates

# Execute with rollback on failure
apb campaign compose-from-spec --spec-file q3-launch.json --execute
# (Auto-pauses created entities in reverse order if any step fails.)
```

### Compose spec v2 — the SOP

A v2 spec (`"schema_version": 2`) lets you describe intent — `targeting_brief`,
`creative_brief`, `advantage`, `placements`, `schedule`, `bidding` — instead of
hand-writing Meta's nested JSON. v1 specs are unchanged and still work.

**Always follow this order.**

```bash
# 1. Compile locally. No API calls, no credentials needed. This is the review artifact.

# 2. Read what will actually be sent — never sign off on the brief alone.
jq '.ad_sets[0].targeting, .ad_sets[0].ads[0].creative.asset_feed_spec' compiled.json

# 3. Read the warnings. Do not skip this step.
jq '.compile_warnings // []' compiled.json
#   placement_removed_in_v26 → a v26-dead placement was dropped
#   unresolved_reference     → an audiences[]/lead_forms[] name; FATAL under --execute if still unresolved
#   creative_format_risk     → carousel/collection/format-automation was declared
#   ai_disclosure_not_sent   → recorded in the artifact only; Meta v25.0 has no field for it

# 4. Dry-run against the account (adds delivery estimates + the stage plan).
apb campaign compose-from-spec --spec-file brief.json --with-estimates

# 5. Only then execute, under the 4 write gates.
apb campaign compose-from-spec --spec-file brief.json --execute
```

**Things to tell the user before they run step 5:**

- `advantage.audience` (0 or 1) is **required** on every v2 ad set. Meta v26 rejects an ad-set
  create whose Advantage+ audience flag isn't explicit, so the compiler refuses to guess.
- Stage order is `audiences → lead_forms → campaign → per ad set → rules`. A failure rolls the
  campaign tree back by pausing in reverse and **deletes** created rules + audiences — but
  **lead-gen forms cannot be deleted by API**. Anything in `rollback.not_reversible` needs a
  human to archive it in Ads Manager.
- `schedule` (dayparting) still requires a **lifetime** budget — same rule as `--daypart-*`.
- Two sources of truth is always an error, never a merge: `targeting` + `targeting_brief`,
  `creative` + `creative_brief`, `schedule` + `adset_schedule`, or
  `advantage.detailed_targeting: true` with `advantage.audience: 0`.

Full field-by-field reference: `USAGE_GUIDE.md` § Workflow 5e.

## 9. JSON output for shell pipelines

```bash
apb --json report insights --days 30 | jq '.data.campaigns[] | select(.roas > 2)'
```

`--json` is a global flag — it works in any position (most examples here trail it).

## 10. Exit-code branching in bash

```bash
apb auth test --no-input --json
case $? in
  0) echo "OK" ;;
  2) echo "Bad input — e.g. malformed --url; fix and rerun" ;;
  3) echo "Auth failed — bad/expired key or insufficient scope; refresh/upgrade" ;;
  5) echo "Network / rate-limit — back off and retry" ;;
  *) echo "Unexpected (1 = general/unmapped)" ;;
esac
```

## 11. Handling 429s gracefully

The CLI honors Meta's `Retry-After` header automatically (Retry-After-aware backoff + a 10-minute cross-invocation cooldown). For shell scripts, the simplest pattern is to retry on **exit 5** (network/rate-limit):

```bash
for i in 1 2 3; do
  apb report insights --days 30 --no-input --json && break
  [ $? -eq 5 ] && sleep $((10 * i)) && continue
  break
done
```

Want a tighter loop? On a rate-limit failure the `--json` envelope carries `error.code = "rate_limited"` and a concrete wait in `error.details.retry_after_ms` — wait exactly that long instead of guessing:

```bash
for i in 1 2 3; do
  out=$(apb report insights --days 30 --no-input --json) && { echo "$out"; break; }
  code=$(jq -r '.error.code // ""' <<<"$out")
  if [ "$code" = "rate_limited" ]; then
    ms=$(jq -r '.error.details.retry_after_ms // 0' <<<"$out")
    sleep "$(awk "BEGIN{print ($ms/1000)+1}")" && continue
  fi
  break   # non-rate-limit failure — don't spin
done
```

The pre-emptive throttle is **on by default** — high-fanout agent loops automatically pre-sleep before Meta's usage ceiling, so you rarely see a 429 at all. It only ever delays; it never fails a correct request. Disable it for max-speed scripts with `export APB_NO_THROTTLE=1`.

Listing large accounts: `--limit` is the page size, not a cap. Pass `--all` on `campaign list` / `adset list` / `ad list` / `creative list` / `audience list` to follow cursors and get the complete set (no silent first-page truncation); `--after <cursor>` fetches one page manually.

```bash
apb ad list --all --status ACTIVE --json           # every active ad, not just the first page
apb audience list --all --json
```

## 12. Catalog product set CRUD (DPA / Advantage+ Shopping)

```bash
apb catalog list                                   # list catalogs
apb catalog get --id 1234                          # detail
apb catalog products --id 1234 --after <cursor>    # cursor pagination
apb catalog product-set-create --catalog-id 1234 --name "Bestsellers" --filter '{...}' --execute
```

## 13. Custom conversion (URL-rule event)

```bash
apb custom-conversion create \
  --name "Checkout-Complete-2024" \
  --rule '{"and":[{"url":{"i_contains":"thank-you"}}]}' \
  --custom-event-type OTHER \
  --execute
# Note: rule, custom_event_type, event_source_id are frozen at create time.
```

## 14. Split-test setup

```bash
apb split-test create \
  --name "Q3 creative test" \
  --variant-a-adset 23847001 --variant-a-ad 23847011 \
  --variant-b-adset 23847002 --variant-b-ad 23847012 \
  --objective OUTCOME_TRAFFIC \
  --duration-days 7 \
  --execute
apb split-test status --id abc123
apb split-test promote --id abc123 --winner B --scale 1.5 --execute --confirm-destructive
```

## 14b. Experiment (base-campaign A/B with a p-value verdict)

`experiment` wraps `split-test create` with a `--base-campaign-id` entry point
(auto-resolves the control variant) and a stats-backed `results` verdict:

```bash
apb experiment create \
  --base-campaign-id 23847000 \
  --traffic-split 50 \
  --hypothesis "New hook copy improves purchase rate" \
  --duration-days 14 \
  --execute
apb experiment results --id exp_abc123 --metric conversions --confidence 0.95
# {"verdict": "WINNER"|"LOSER"|"INCONCLUSIVE", "p_value": ..., "days_needed": ...}
apb experiment promote --id exp_abc123 --plan promote.json   # envelope action, not a direct mutation
apb experiment end --id exp_abc123 --plan end.json
apb plan apply --from-file promote.json --execute --confirm-destructive
```

## 15. Sync local state with Meta

When your on-disk state has drifted from Meta:

```bash
apb sync diff --account act_1234567890   # show drift between local and remote
apb sync pull --account act_1234567890   # refresh local state from Meta
```

## 16. Dayparting (ad scheduling) — requires a LIFETIME budget

Ad scheduling only works with a **lifetime budget** — Meta rejects daily budgets when day parting is on, and the budget *type* is frozen at create (you cannot convert a running daily-budget campaign to lifetime). So build a **fresh** campaign/ad set with a lifetime budget rather than editing a live daily-budget one:

```bash
# ABO: budget + bid strategy live on the AD SET (not the campaign).
# --budget-sharing false marks this as ABO; omit it and the CLI sends false anyway.
apb campaign create --name "Evening Sales" --objective OUTCOME_SALES \
  --status PAUSED --budget-sharing false --execute

# Lifetime budget + start/end window are mandatory for a schedule.
apb adset create --campaign <campaign_id> --optimization-goal OFFSITE_CONVERSIONS \
  --bid-strategy LOWEST_COST_WITHOUT_CAP \
  --lifetime-budget 200 \
  --start-time 2026-06-01T00:00:00 --end-time 2026-06-30T23:59:00 \
  --daypart-hours "9,12,16,19,21" --daypart-days "1,2,3,4,5" --daypart-timezone USER \
  --promoted-object '{"pixel_id":"<pixel>","custom_event_type":"ADD_TO_CART"}' \
  --status PAUSED --execute
```

The CLI merges consecutive hours into windows, builds `adset_schedule`, and sets `pacing_type: ["day_parting"]` for you. `--daypart-days` is 0–6 (0=Sunday, default all 7); `--daypart-timezone` is `USER` or `ADVERTISER` (default `USER`).

Three pre-flight guards fire on `--dry-run` with exit 2 (see `SKILL.md` → "Meta platform constraints" for the full list):

- `--daily-budget` together with day parting → *"adset_schedule (dayparting) requires a lifetime budget…"* → switch to `--lifetime-budget` + `--end-time`.
- Adding day parting to an existing **daily-budget** ad set (or its CBO parent campaign) on `adset update` → the CLI fetches the parent and rejects with the same message. Budget type is frozen at create — create a new entity instead.
- **Daypart windows past `end_time`** (e.g. windows up to 23:00 but `--end-time …T10:00`) → *"N daypart window(s) fall entirely outside the flight…"*, naming the dead windows. Extend `--end-time` (≥1 week is typical for a dayparted lifetime flight) or trim the schedule. Enforced for ADVERTISER-timezone windows; USER-tz is per-viewer-local and skipped.

The dry-run preview's `would_create` echoes the **full** request body so you can verify budget, targeting, `promoted_object`, `pacing_type`, schedule, and flight before `--execute`. The create/update result also carries a soft `advisories[]` array for short-flight (<24h), pre-learning (<6d), or no-`end_time` lifetime setups Meta accepts but that under-deliver — surface those to the user.

For full manual control, pass Meta's schedule JSON directly with `--adset-schedule '<json|file>'` (it overrides `--daypart-hours`).

---

## 17. Creative format auditor — catch unintended format expansion (v0.2.0)

A customer-account incident on 2026-05-23 surfaced a class of creative-spec failure: a single-image-intent creative whose `asset_feed_spec.ad_formats` carried `["CAROUSEL","COLLECTION"]` + `optimization_type: "FORMAT_AUTOMATION"` rendered as a carousel in delivery. The auditor (v0.2.0) catches this BEFORE any write.

```bash
# Inspect a spec without writing anything.
apb creative create-image --name "Review" --spec-file ./ad.json --audit-only --json | jq '.format_audit'

# Trap example: this spec lets Meta render the ad as carousel/collection.
cat >/tmp/trap.json <<'JSON'
{"object_story_spec":{"page_id":"P","link_data":{"image_hash":"H","link":"https://x"}},
 "asset_feed_spec":{"ad_formats":["CAROUSEL","COLLECTION"],"optimization_type":"FORMAT_AUTOMATION"}}
JSON

# Dry-run surfaces 3 findings (exit 0).
apb creative create-image --name "test" --spec-file /tmp/trap.json --json | \
  jq '.format_audit.findings | map(.kind)'
# → ["CarouselFormat", "CollectionFormat", "FormatAutomation"]

# --execute blocks with actionable error (exit 2) naming each flag that would unblock.
apb creative create-image --name "test" --spec-file /tmp/trap.json --execute
# → Creative format audit failed: CAROUSEL, COLLECTION, FORMAT_AUTOMATION detected …
#   Pass --allow-carousel --allow-collection --allow-format-automation to override.

# CI: --strict-format upgrades dry-run findings to errors.
apb creative create-image --name "ci" --spec-file ./ad.json --strict-format
```

## 18. Placement presets — Reels / Stories without hand-crafting JSON (v0.2.0)

`adset create` + `adset update-targeting` accept `--placements <preset>` — expands into v25 `publisher_platforms` / `facebook_positions` / `instagram_positions`. Fail-loud on conflict with operator's `--targeting`.

```bash
# Reels placement, merges with geo + age.
apb adset create --campaign 120... --name "Q2 reels" \
  --optimization-goal LINK_CLICKS --billing-event IMPRESSIONS --lifetime-budget 50 \
  --start-time 2026-06-01T00:00:00 --end-time 2026-06-08T00:00:00 \
  --targeting '{"geo_locations":{"countries":["US"]},"age_min":25,"age_max":54}' \
  --placements reels --advantage-audience 0 --execute

# Stories. Advantage+ Placements. Feed. Combinations.
apb adset create … --placements stories
apb adset create … --placements advantage-plus
apb adset create … --placements feed-stories-reels
```

## 19. Ergonomic creative builders — no JSON authoring (v0.2.0)

```bash
# Single image — image is hash or path (auto-uploaded).
apb creative create-image-simple --name "Promo" --page-id PAGE \
  --image ./hero.jpg --headline "Bold coffee" --body "Try Example Coffee" \
  --url https://www.example.com --cta SHOP_NOW --execute

# Lead-form ad — first lead_gen_form_id injection in the codebase.
apb creative create-lead-form-ad --name "Lead Q2" --page-id PAGE --form-id FORM_999 \
  --image ./hero.jpg --headline "Sign up" --body "Free coffee" --execute

# Catalog creative — --format auto-wires matching auditor --allow-* flag.
apb creative create-catalog-creative --name "DPA" --page-id PAGE \
  --catalog-id 123 --product-set-id 456 --hero-image ./hero.jpg \
  --format collection --execute
```

## 20. End-to-end leadgen ad-create (v0.2.0)

One command validates everything + creates the creative + ad + reverse-pauses on partial failure:

```bash
apb leadgen ad-create --name "Lead Q2" --campaign 120... --adset 120... \
  --form-id FORM_999 --image ./hero.jpg --headline "Sign up" --body "Free" \
  --execute --json
```

Pre-flight order: form-read (Page-token check) → campaign objective is `OUTCOME_LEADS` → image upload → creative create → ad create. On ad-create failure, the orphan creative is paused.

## 21. Built-in compose presets — full stacks from one command (v0.2.0)

```bash
# Lead-form stack (OUTCOME_LEADS + LEAD_GENERATION adset + form-attached creative).
apb campaign compose-from-spec --preset lead-form \
  --campaign-name "Lead Q2" --page-id PAGE --form-id FORM_999 --daily-budget 10

# Catalog-sales — pixel switches optimization goal to OFFSITE_CONVERSIONS.
apb campaign compose-from-spec --preset catalog-sales \
  --campaign-name "DPA" --page-id PAGE --catalog-id CAT --product-set-id PS \
  --pixel-id PX --daily-budget 50

# Other built-ins: sales-video, sales-carousel, reels-video, stories-video.
```

Built-in preset names are reserved — if a user-saved preset shares the name, `compose-from-spec --preset <name>` exits 2 with a shadowing error.

### Plan the build, apply it, undo it

```bash
# Plan — no mutation. Writes build.json (machine) + build.md (human review).
apb campaign compose-from-spec --spec-file brief.json --plan build.json

jq -r '.actions[] | "\(.id) \(.op) \(.target.resource)"' build.json
# a1 campaign.create  act_.../campaigns
# a2 adset.create     act_.../adsets      (params.campaign_id = "{{ref:a1}}")
# a3 creative.create  act_.../adcreatives
# a4 ad.create        act_.../ads

# Apply — atomic order, all five gates re-enforced regardless of the file.
READ_ONLY=false ALLOW_WRITES=true APB_ALLOW_MUTATIONS=true \
  apb plan apply --from-file build.json --execute --json > receipt.json
jq '.status, .completed_through' receipt.json     # "PARTIAL"  "a2"  (sandbox creative ceiling)

# Undo exactly what landed — reverse order, gate 5 required.
jq .rollback_envelope receipt.json > rollback.json
READ_ONLY=false ALLOW_WRITES=true APB_ALLOW_MUTATIONS=true \
  apb plan apply --from-file rollback.json --execute --confirm-destructive --json | jq .status
```

### Flip Advantage+ on an existing ad set

```bash
apb adset update --id 120... --advantage-audience on --execute
apb adset update --id 120... --advantage-placements on --execute
# --advantage-placements off is refused: pick an explicit set instead, e.g.
apb adset update-targeting --id 120... --spec '{"geo_locations":{"countries":["US"]}}' --placements feed --execute
```

## 22. Naming uploaded assets (v0.2.2)

Uploads default the asset name to the file's basename; override per asset:

```bash
# Standalone uploads — explicit asset name + (video) display title.
apb creative upload-image --path ./hero.jpg --name "Q2 Hero" --execute
apb creative upload-video --path ./promo.mp4 --name "Q2 Promo" --title "Watch now" --execute

# Builders — per-asset name flags (distinct from --name, which is the creative name).
apb creative create-video-simple --name "Promo creative" --page-id PAGE \
  --video ./promo.mp4 --video-name "Q2 Promo" \
  --thumbnail ./thumb.jpg --thumbnail-name "Q2 Promo thumb" \
  --headline "Bold" --url https://x.example --cta LEARN_MORE --execute

# Omit a *-name flag → the asset is named by the filename (e.g. promo.mp4).
```

## 23. "What happens if we add $X?" — delivery-estimate scenarios (v0.5.29+)

Before raising a budget, see what Meta actually expects to deliver — no mutation:

```bash
# From a spec, or a live ad set — defaults scenarios to the ad set's own
# daily budget × {0.5, 1, 1.5} when --budget-scenarios is omitted:
apb plan forecast --adset-id 120210000000000 --budget-scenarios 50,75,100

# Write the JSON + a self-contained scenario-table page:
apb plan forecast --adset-spec build/spec.v2.json --out forecast.json --plan forecast.html
```

Read-only: one Meta `delivery_estimate` call per scenario, on the v26-safe
field set only (`estimate_mau_lower_bound`/`_upper_bound`, `estimate_ready`).
An ad set with no manual targeting (Advantage+ /
fully-automated) can't be estimated against — every scenario comes back with
an honest `note` instead of a guessed number, `basis: "unavailable"`.

`budget simulate --adset-id <id> --daily-budget <usd>` uses the same estimate
when the ad set is forecastable (re-basing the old closed-form heuristic on
it) and always reports which it used: `basis: "delivery_estimate" | "heuristic"`.

## 24. Handing a plan to AgencyPlaybook, and picking one back up

**CLI → SaaS**: build a plan, hand it to the SaaS Plans page for a human approve:

```bash
apb recipe build --brief briefs/client.yaml --out build/          # writes build/plan.json, born PAUSED
curl -s -X POST https://api.agencyplaybook.io/api/v1/plans/import \
  -H "Authorization: Bearer $APB_API_KEY" -H "Content-Type: application/json" \
  --data-binary @build/plan.json                                  # -> { plan_id, ... }
# now approve/execute on /plans/<plan_id>, or via the MCP: agency_export_plan / meta_execute_plan
```

**SaaS → CLI**: pull an approved (or already-executed) plan back down and run or re-inspect it
from a terminal:

```bash
apb plan get --id pln_abc123 --format v2 > plan.json      # or: agency_export_plan over the MCP
apb plan validate --from-file plan.json                   # dry run first
apb plan apply --from-file plan.json --execute             # the four write gates, same as any plan apply
apb plan export --from-file plan.json --format html --out review.html   # human-readable render
```

`plan_hash` is re-verified on apply — a file you edited after export needs `--allow-edited-plan`,
and you should say so explicitly rather than adding the flag silently. If the envelope still
carries `{{ref:aN}}` / `{{account}}` placeholders, never substitute them by hand — the executor
(SaaS job runner or either CLI) binds them at run time from its own ref map for the run.

---

## Cross-references

- Full per-command reference: `commands.md`
- Tier/scope requirements: `reference/scopes.md`
- Exit codes: `reference/exit-codes.md`
- Setup walkthrough: `workflows/setup.md`
- Automation patterns: `workflows/automation.md`
- Diagnostic playbook picker: `workflows/diagnostics.md`
