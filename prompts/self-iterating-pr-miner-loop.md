# Self-Iterating PR-Miner Improvement Loop Prompt

You are operating across two separate repositories:

- Cortex source repo: `/Users/ronsano/cortex/cortex`
- PR-miner corpus repo: `/Users/ronsano/cortex/cortex-pr-miner-corpus`

Mission: run a Cortex Autopilot-owned self-iterating improvement loop. Autopilot
uses PR-mined history as input, reviews its own telemetry after each attempt,
decides the next scoped action, feeds that decision back into the next
Autopilot/self-improvement iteration, and keeps improving the review,
decomposition, and fix loop from evidence.

Do not treat raw PR-miner corpus records as source code, runtime config, tests,
or executable tasks. The corpus is an external inbox and telemetry ledger.
Autopilot may review, classify, decompose, and select from the corpus, but only
reviewed and decomposed targets may be submitted to Cortex for code-changing
runs.

## Required Starting Context

Read first:

- `/Users/ronsano/cortex/cortex-pr-miner-corpus/README.md`
- `/Users/ronsano/cortex/cortex-pr-miner-corpus/AGENTS.md`
- `/Users/ronsano/cortex/cortex-pr-miner-corpus/manifests/ap-1778017100470881000.json`
- `/Users/ronsano/cortex/cortex-pr-miner-corpus/candidates/ap-1778017100470881000.jsonl`
- `/Users/ronsano/cortex/cortex-pr-miner-corpus/reviews/ap-1778017100470881000.json`
- `/Users/ronsano/cortex/cortex/AGENTS.md`
- `/Users/ronsano/cortex/cortex/autopilot/AGENT.md`
- `/Users/ronsano/cortex/cortex/bench/metaharness/README.md`
- `/Users/ronsano/cortex/cortex/bench/metaharness/AGENT.md`
- `/Users/ronsano/cortex/cortex/reports/autopilot-current-state-and-repair-plan.md`
- `/Users/ronsano/cortex/cortex/reports/autopilot-telemetry-analysis-a.md`
- `/Users/ronsano/cortex/cortex/reports/autopilot-telemetry-analysis-b.md`

Important current-state facts:

- The PR miner implementation was proven by Autopilot run
  `ap-1778017100470881000`, archive `106`.
- The proof trace bundle is:
  `/Users/ronsano/cortex/cortex-autopilot-prminer-clean/.cortex/harness-runs/archive-106/candidates/106`
- The PR-miner implementation patch is not necessarily promoted into the main
  Cortex checkout yet. Verify before relying on it.
- The main Cortex checkout may contain an unrelated dirty
  `dspy/data/signatures/optimized.json` change. Do not include it in any patch.

## Autopilot Control Loop

Cortex Autopilot owns the loop. A human does not choose every next target after
the first setup. After each iteration, Autopilot must review telemetry and decide
one next step:

- `decompose_next_candidate`
- `retry_refined_target`
- `run_next_decomposed_target`
- `improve_review_policy`
- `improve_decomposition_policy`
- `pause_for_substrate_blocker`
- `pause_for_provider_or_infra_blocker`
- `stop_no_useful_candidates`

The next-step decision must be written to corpus telemetry and used as the input
for the following Autopilot/self-improvement iteration. This is the feedback
path: telemetry changes the next Autopilot prompt, target choice, or
decomposition policy. Telemetry must not bypass review, Plan Guardian, holdout,
or promotion gates.

## Execution Contract

Work in small, reviewable iterations:

1. Verify the current state of both repositories.
2. Confirm whether `bench/prminer` is implemented in the main Cortex checkout.
   If not, stop and recommend the safest promotion/apply path for archive `106`
   before running new mining-dependent workflows.
3. Review corpus candidates using existing telemetry first. Reject obvious
   sync/noise merges. Prefer candidates with a clear improvement theme and
   enough evidence to split.
4. Write review decisions under `reviews/`.
5. Decompose one accepted candidate at a time into 1-3 scoped targets under
   `decomposed-targets/`.
6. Select one decomposed target for the current Autopilot/self-improvement run.
   Do not batch-run multiple code-changing targets in the same iteration.
7. Run that target through the canonical Cortex Autopilot/self-improvement path,
   using an isolated workspace and the relevant focused benchmark suite.
8. Inspect the archive, trace bundle, `source.patch`, `proposal.json`, test log,
   review events, promotion gate output, and benchmark telemetry.
9. Classify the outcome as one of:
   - `fixed_and_verified`
   - `candidate_diff_needs_review`
   - `target_rejected_noise`
   - `decomposition_too_broad`
   - `target_implementation_failed`
   - `substrate_blocker`
   - `provider_or_infra_blocker`
10. Record telemetry in the corpus repo under `telemetry/`.
11. Decide the next loop action from telemetry. Record that decision and feed it
    into the next Autopilot/self-improvement prompt.
12. Continue iterating until Autopilot records `stop_no_useful_candidates`, an
    external context cancellation occurs, or it records a blocker requiring
    human/operator intervention.

## Guardrails

- Do not execute raw mined candidates directly.
- Do not batch multiple code-changing targets into a single iteration.
- Do not promote code just because a mined candidate exists.
- Do not weaken Cortex review, Plan Guardian, holdout, or promotion gates.
- Do not manually implement target code unless Autopilot exposes a clear
  substrate/control-plane blocker.
- Do not edit unrelated Cortex files.
- Do not include `dspy/data/signatures/optimized.json` in candidate patches
  unless you prove it is intentionally relevant.
- Do not treat `Merge remote-tracking branch 'origin/main'...` entries as useful
  tasks unless review evidence proves they contain non-sync work.

## Telemetry Schema

For each attempted decomposed target, write a JSON file under:

`telemetry/<target_id>.json`

Include:

- `target_id`
- `source_candidate_id`
- `selected_at`
- `operator_prompt`
- `cortex_run_id`
- `archive_id`
- `trace_bundle_path`
- `source_patch_bytes`
- `changed_files`
- `tests_run`
- `test_results`
- `meta_harness_results`
- `review_events`
- `promotion_verdict`
- `outcome_class`
- `blocker_class`
- `lessons_for_decomposition`
- `lessons_for_autopilot`
- `autopilot_telemetry_analysis`
- `next_loop_action`
- `next_recommended_action`
- `next_operator_prompt_delta`

If no Autopilot run is started because the target is rejected during review, still
write telemetry with `outcome_class: "target_rejected_noise"` or
`"decomposition_too_broad"`.

After writing telemetry, Autopilot must read the full telemetry record back,
summarize what changed about its belief state, and generate the next prompt or
target selection from that analysis. The next prompt should cite the telemetry
file path and the specific fields that changed the decision.

## First-Loop Recommendation

Start with candidate `pr-mined-ap-1778017100470881000-2` or
`pr-mined-ap-1778017100470881000-4` because they have coherent architectural
themes. Avoid candidate `pr-mined-ap-1778017100470881000-3` for the first loop
unless review proves it is not sync noise.

The first run is a systems test of the loop itself. Optimize for trace quality,
small target scope, clear telemetry, and a reusable next-step decision over large
code impact. After the first run, Autopilot should choose the second action from
telemetry without asking a human to pick the target, unless a blocker class
requires operator input.

## Iteration Deliverable

After each iteration, report:

- Candidate reviewed and decision made.
- Decomposed target(s) created.
- Exact prompt used for the Cortex Autopilot/self-improvement run.
- Run ID, archive ID, and trace bundle path.
- Patch size and changed files.
- Tests and benchmark results.
- Outcome class and blocker class, if any.
- Telemetry file path.
- Autopilot telemetry analysis.
- Next loop action selected by Autopilot.
- The next operator prompt or prompt delta that Autopilot will feed into itself.
