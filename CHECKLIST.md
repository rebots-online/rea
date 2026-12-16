---
project: rea
repository: rebots-online/rea
default_branch: main
baseline_commit: 92b082bcaf3e224fd0d03d7279728516fcbd45e7
document_date: 2026-12-16
scope: GitHub Actions scheduling only
architecture: DOCS/ARCHITECTURE.md
assigned_role: coder
change_type: temporary schedule-only remediation
---

# Checklist — calm recurring failure notifications

1. Read the repository guidance, confirm the default branch and inspect the baseline workflow source.
2. Record the scheduling decision and failure evidence in `DOCS/ARCHITECTURE.md`; use this checklist as the bounded implementation recipe.
3. Remove only each exact `on.schedule` stanza in `.github/workflows/ci.yml` and `.github/workflows/mutation.yml`. Do not change job logic, suppress outcomes, or disable the whole workflow.
4. Verify the remaining workflow bytes equal the baseline bytes after deleting the exact cron stanza, and check all surviving event triggers. Retain the successful CI timings workflow and CodeQL production workflow unchanged.
5. Commit the documentation and targeted changes together; verify the commit and installed default-branch sources.
6. Do not rerun the currently failing workflows for this change. Report validation limits and retain the actual failure diagnostics.
7. Later: fix the recorded underlying errors, pass a manual run, then restore the exact original cron stanza.
