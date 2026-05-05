# Cortex PR Miner Corpus

This repository stores mined pull-request and merge-history artifacts outside the
core `cortex` codebase.

The corpus is an input and review boundary. Raw mined records are not executable
self-improvement tasks, and they are not promoted directly. A record must be
triaged, reviewed, and decomposed into scoped targets before Cortex Autopilot or
self-improvement can act on it.

## Layout

- `raw/mined-prs/` - exact miner output, preserved for audit.
- `candidates/` - normalized mined candidates for triage.
- `reviews/` - review decisions, filtering notes, and decomposition guidance.
- `decomposed-targets/` - small targets that may be submitted to Autopilot or self-improvement.
- `manifests/` - run manifests tying corpus artifacts back to miner/autopilot evidence.

## Promotion Boundary

The promotion path is:

1. Mine local PR or merge evidence into `raw/mined-prs/`.
2. Normalize records into `candidates/`.
3. Review candidates and drop sync/noise merges.
4. Decompose accepted candidates into small targets.
5. Submit only decomposed targets to Cortex Autopilot/self-improvement.
6. Promote only resulting candidate diffs through Cortex trace, review, holdout,
   and promotion gates.

Mined PR records themselves are never promoted as code changes.
