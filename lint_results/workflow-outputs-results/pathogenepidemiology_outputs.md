# Workflow outputs migration: pathogenepidemiology

- Generated: 2026-12-10T00:15:39.053062+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 33 `publishDir` references across 3 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/pathogenepidemiology/blob/d7a2363c09d66abd6e1af162b3fda8e58257f28e/conf/modules.config#L15) — 27 references
- [`tests/nextflow.config`](https://github.com/nf-core/pathogenepidemiology/blob/d7a2363c09d66abd6e1af162b3fda8e58257f28e/tests/nextflow.config#L23) — 5 references
- [`subworkflows/local/annotation/tests/nextflow.config`](https://github.com/nf-core/pathogenepidemiology/blob/d7a2363c09d66abd6e1af162b3fda8e58257f28e/subworkflows/local/annotation/tests/nextflow.config#L5) — 1 reference
