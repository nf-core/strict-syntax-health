# Workflow outputs migration: taxmarker

- Generated: 2026-12-03T00:23:14.258205+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 15 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/taxmarker/blob/fbc29df399e546114b81dd61ede7e2e131659d36/conf/modules.config#L15) — 13 references
- [`tests/retry/main.nf`](https://github.com/nf-core/taxmarker/blob/fbc29df399e546114b81dd61ede7e2e131659d36/tests/retry/main.nf#L18) — 2 references
