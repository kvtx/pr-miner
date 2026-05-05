# Agent Contract

This repository is a corpus/inbox, not Cortex source code.

Agents working here may organize mined records, add review notes, and produce
decomposed targets. They must not treat raw or candidate JSONL records as core
implementation files, runtime configuration, tests, or prompt policy for the
main `cortex` repository.

Before submitting anything back to Cortex:

- Keep raw miner output immutable except for adding new dated files.
- Mark broad merge commits as `needs_decomposition`, not as executable tasks.
- Drop sync/noise merges during review when they do not describe a useful
  self-improvement opportunity.
- Write decomposed targets as small, scoped JSONL records with a target kind,
  target identifier, goal, evidence, expected tests, and review status.
- Do not launch Autopilot or self-improvement directly from this corpus.
  Cortex review and promotion gates apply only after a decomposed target is
  intentionally submitted to Cortex.
