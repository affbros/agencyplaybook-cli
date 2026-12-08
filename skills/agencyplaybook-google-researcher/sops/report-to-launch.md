# SOP: From report to launch

Triggered by: "build a launch plan from this report", "turn opportunity X into a campaign", "build
a campaign from that expansion theme", "what would it cost to run this", "review this plan before
we launch it". Pipeline, in order:
`report (or gads_research_report) -> build plan -> review -> approve -> execute PAUSED -> enable ->
experiment tracking`.

This is the bridge between the READ-ONLY research surface (this skill) and the write-capable
launch surface (`apb-gads` / `agencyplaybook-planner` / the MCP `gads_execute_plan` handshake).
Nothing in this SOP itself ever touches a live ad account -- the last two steps (approve/execute)
belong to a different tool with its own consent gate, named explicitly below so you never blur the
line.

```
1. Get a bundle       Either run the local battery -- `report --customer <ID> --target-cpa <$>
                     --out <dir> [--market on|off|cached] [--competitors known|known+discovered|off]
                     [--expand on|off] [--clean-anomalies]` -- or, on the SaaS product, start one
                     server-side with the MCP `gads_research_report` (returns {run_id, job_id,
                     state}) and poll it with `gads_research_report_get` (returns the finished
                     bundle's summary, data_quality, and a `report_url` to view it in the web app).
                     Either way you end up with a report id (or a local `report.json`) that names
                     the opportunities, and -- if `--expand on` ran -- expansion themes, available
                     to build from.

2. Build a plan       For ONE opportunity, a SET of compatible opportunities (one combined campaign,
                     one ad group per opportunity), or an expansion theme set: on the SaaS product,
                     the MCP `gads_research_build_plan` (or the web app's "Build launch plan"
                     button on the report) takes {report_id, opportunity_ids? and/or
                     expansion_theme_ids?, budget_usd?, include_conquesting?} and queues a server
                     job: researcher `plan` -> `apb-gads recipe build --spec ... --format all`
                     (dry-run, validate) -> `POST /api/v1/gads/plans/import` with
                     `source_kind:"researcher"`, linking the report and the named
                     opportunity/theme ids in the plan summary. Locally (no SaaS), the equivalent
                     is `plan <id> --customer <ID> --out <dir>` (this skill's own hand-off, see
                     `sops/opportunity-hunt.md`) followed by `apb-gads recipe build --spec
                     <dir>/spec.v2.json --format all` yourself.

3. Review            The resulting plan lands PAUSED / pending -- read it back (the SaaS Plans
                     page, `agency_get_plan`, or `gads_export_plan`) before recommending anything
                     further. It carries: the evidence links back to the report/opportunity dossier
                     that justified it, the `recipe build` validate result, a cost estimate, and the
                     experiment rules (hypothesis, eligible inventory, exclusions, kill/scale
                     criteria, minimum duration) -- the same shape `plan`'s own `experiment.md`
                     produces. Never recommend approving a plan you haven't read back in full, and
                     never soften a failed validate result into "should be fine."

4. Approve + execute  Out of scope for this skill -- it belongs to the write-capable pipeline's own
   (PAUSED)          consent handshake: a human approval + `apb-gads` / the MCP `gads_execute_plan`
                     (approval-token + `operator_confirmation`), exactly as
                     `agencyplaybook-google-brain` documents for any other write. Everything this
                     plan builds launches PAUSED -- nothing serves an impression until a human
                     explicitly enables it.

5. Enable +           After a human reviews the paused campaign in the account itself and enables
   experiment         it, track it against the plan's OWN experiment rules (the kill/scale criteria
   tracking          and minimum duration from step 3) -- not generic account-wide judgment. If the
                     user asks you to check on it later, re-read the SAME plan's experiment sheet
                     before commenting on performance, so "is this working" is answered against the
                     criteria it was built to be judged by.
```

## Known competitors feed every build

Both `report`'s `--competitors known|known+discovered` and `plan`/`gads_research_build_plan`'s
`include_conquesting` option draw on the SAME known-competitor set `sops/opportunity-hunt.md`
describes (`competitors add/remove/list` locally, or the tenant-wide list Settings -> Competitors /
`gads_research_competitors_list` manage on the SaaS side) -- a domain the operator has already
confirmed as a real competitor, added once, then shows up consistently in every later bundle and
every conquesting-enabled build. Adding or removing a known competitor is a SESSION-ONLY,
owner/admin action in the web app (see below) -- never something this skill or the MCP can do on
the operator's behalf.

## Known competitors are session-only to add/remove

`gads_research_competitors_add` and `gads_research_competitors_remove` (the MCP tools) ALWAYS
refuse with a structured `write_requires_web_app` error and make no network call -- mutating the
tenant's competitor list requires a session-authenticated owner/admin in the web app (an API key,
which is all this MCP server ever authenticates with, carries no user identity). If the user asks
you to add or remove a known competitor:
- Tell them plainly that this needs a human in the web app (Settings -> Competitors, or the "Add as
  known competitor" button inline on a discovered-domain list) -- don't retry the tool or imply it
  might work with different arguments.
- `gads_research_competitors_list` (read) and the local `competitors add/remove/list` CLI leafs are
  unaffected -- reading the list works everywhere, and the CLI's own `add`/`remove` write straight
  to the local workspace file (no session gate -- they're not the SaaS tenant-wide list).

## What to state back to the user

The bundle id (and its `report_url` when it came from the SaaS side) you built from, exactly which
opportunity/theme ids you asked to build, and the plan id the build produced. Quote the validate
result and the cost estimate verbatim -- never round a failed validate into "looks launchable."
When a human is ready to approve/execute, name the exact next tool (`gads_execute_plan`, or the web
app's Plans page) rather than attempting it yourself.
