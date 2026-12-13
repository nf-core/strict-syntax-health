# Workflow outputs migration: taxmarker

- Generated: 2026-12-13T00:17:16.707141+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 12 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/taxmarker/blob/802ba8d086f16b2eaef9721d42b3a5fca1f5dcda/conf/modules.config#L15) — 10 references
- [`tests/retry/main.nf`](https://github.com/nf-core/taxmarker/blob/802ba8d086f16b2eaef9721d42b3a5fca1f5dcda/tests/retry/main.nf#L18) — 2 references
