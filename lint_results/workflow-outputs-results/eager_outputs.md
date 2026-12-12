# Workflow outputs migration: eager

- Generated: 2026-12-12T00:15:20.088597+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 91 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/eager/blob/8932963a024160bec0efd39c2d570b6fee06229c/conf/modules.config#L15) — 90 references
- [`subworkflows/nf-core/fastq_align_bwaaln/nextflow.config`](https://github.com/nf-core/eager/blob/8932963a024160bec0efd39c2d570b6fee06229c/subworkflows/nf-core/fastq_align_bwaaln/nextflow.config#L7) — 1 reference
