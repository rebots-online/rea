---
project: rea
repository: rebots-online/rea
default_branch: main
baseline_commit: 92b082bcaf3e224fd0d03d7279728516fcbd45e7
document_date: 2026-12-16
scope: GitHub Actions scheduling only
status: temporary remediation
owner: rebots-online
role: architect
implementation_recipe: CHECKLIST.md
---

# Architecture — scheduled Actions admission

## Decision

Remove only the automatic calendar triggers from the repeatedly failing workflows below. Preserve the workflow definitions, every other event trigger, permissions, tests, jobs and error handling. Manual execution must still report its real outcome; never suppress failures or replace tests with no-ops.

Retain the successful CI timings workflow and CodeQL production workflow unchanged.

## Observed failure and schedule snapshot

### `.github/workflows/ci.yml`

Scheduled CI's built-dependent test shard 12 fails in tests/boundary/cli/cliOptionAliases.test.ts: the test rejects multi-character short flags.

Cron configuration at baseline (UTC):

```yaml
  schedule:
    - cron: "23 1,5,7,11,13,17,19,23 * * *"
    - cron: "23 9,15,21 * * *"
    - cron: "23 3 * * *"
```

Required surviving events: `push`, `pull_request`, `workflow_dispatch`, `workflow_call`.

### `.github/workflows/mutation.yml`

Mutation sweep fails when Stryker reports no watcher for src/rizin/RizinDebugEvidence.ts.

Cron configuration at baseline (UTC):

```yaml
  schedule:
    - cron: "47 4 * * *"
```

Required surviving events: `workflow_dispatch`.

## Operating behavior and recovery

Ordinary code-triggered runs continue wherever previously configured. Re-enable the exact cron stanza only after the diagnosed failures are corrected and the corresponding workflow passes a manual run. This change does not fix the underlying tests or sync error and is not a release-readiness declaration. The baseline commit and the cron snapshot above preserve the exact rollback information.

## Acceptance

The only workflow-byte difference is removal of each top-level `on.schedule` stanza; all other files and workflow behavior remain unchanged apart from the accompanying architecture/checklist documentation.
