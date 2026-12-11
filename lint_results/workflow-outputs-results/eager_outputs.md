# Workflow outputs migration: eager

- Generated: 2026-12-11T00:15:35.928221+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 115 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/eager/blob/3b68f5ac223ab39465789e9a6b2ae4bae88f16aa/conf/modules.config#L15) — 114 references
- [`subworkflows/nf-core/fastq_align_bwaaln/nextflow.config`](https://github.com/nf-core/eager/blob/3b68f5ac223ab39465789e9a6b2ae4bae88f16aa/subworkflows/nf-core/fastq_align_bwaaln/nextflow.config#L7) — 1 reference
