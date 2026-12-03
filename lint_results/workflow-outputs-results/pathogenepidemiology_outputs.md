# Workflow outputs migration: pathogenepidemiology

- Generated: 2026-12-03T00:20:07.455562+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 29 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/pathogenepidemiology/blob/aeaf7f39ca839f9a33e1f68da53931ae96c9d73e/conf/modules.config#L15) — 24 references
- [`tests/nextflow.config`](https://github.com/nf-core/pathogenepidemiology/blob/aeaf7f39ca839f9a33e1f68da53931ae96c9d73e/tests/nextflow.config#L23) — 5 references
