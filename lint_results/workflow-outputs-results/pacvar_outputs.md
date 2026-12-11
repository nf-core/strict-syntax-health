# Workflow outputs migration: pacvar

- Generated: 2026-12-11T00:17:55.798493+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 14 `publishDir` references across 4 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/pacvar/blob/f2da76942d755e0ea1f6a75ae74c9e25c5c6fc11/conf/modules.config#L14) — 8 references
- [`conf/modules/ensemblvep.config`](https://github.com/nf-core/pacvar/blob/f2da76942d755e0ea1f6a75ae74c9e25c5c6fc11/conf/modules/ensemblvep.config#L18) — 4 references
- [`conf/modules/fibertools.config`](https://github.com/nf-core/pacvar/blob/f2da76942d755e0ea1f6a75ae74c9e25c5c6fc11/conf/modules/fibertools.config#L3) — 1 reference
- [`modules/nf-core/lima/tests/nextflow.config`](https://github.com/nf-core/pacvar/blob/f2da76942d755e0ea1f6a75ae74c9e25c5c6fc11/modules/nf-core/lima/tests/nextflow.config#L3) — 1 reference
