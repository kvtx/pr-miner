# Decomposed Targets

This directory contains reviewed, scoped targets derived from mined history.

These are the only corpus artifacts that may be submitted to Cortex Autopilot or
self-improvement, and only through an explicit command or API call from the main
Cortex repository.

Suggested JSONL fields:

- `id`
- `source_candidate_id`
- `target_kind`
- `target_identifier`
- `goal`
- `evidence`
- `expected_tests`
- `review_status`
- `created_at`
