# Telemetry

Telemetry records connect corpus candidates to Cortex Autopilot or
self-improvement runs. They are also the feedback input for the next Autopilot
iteration.

Write one JSON file per attempted decomposed target. If a candidate is rejected
before an Autopilot run, still record the review outcome here so Autopilot can
improve its decomposition policy.

After writing telemetry, Autopilot must read it back, analyze the outcome, select
the next loop action, and feed that decision into the next operator prompt or
target selection. Promotion gates still apply to code changes; telemetry only
guides the next iteration.

See `../prompts/self-iterating-pr-miner-loop.md` for the expected schema.
