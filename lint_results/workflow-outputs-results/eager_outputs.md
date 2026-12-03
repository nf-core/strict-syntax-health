# Workflow outputs migration: eager

- Generated: 2026-12-03T00:17:42.463174+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 115 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/eager/blob/08cf18e4c38eb2a0a4d67963e00f21d78be8b5ab/conf/modules.config#L15) — 114 references
- [`subworkflows/nf-core/fastq_align_bwaaln/nextflow.config`](https://github.com/nf-core/eager/blob/08cf18e4c38eb2a0a4d67963e00f21d78be8b5ab/subworkflows/nf-core/fastq_align_bwaaln/nextflow.config#L7) — 1 reference
