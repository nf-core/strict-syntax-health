# Workflow outputs migration: mag

- Generated: 2026-12-03T00:18:33.549812+00:00
- Status: :warning: **warn** — uses the new `output {}` syntax but still has legacy `publishDir` references to migrate

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` block

Found 1 top-level `output {}` block:

- [`main.nf:381`](https://github.com/nf-core/mag/blob/13eaebdc46be0b8d797258e67929a0b195511a9b/main.nf#L381)

## Legacy `publishDir` references

Found 1 `publishDir` reference across 1 file that should be migrated to the workflow `output {}` block:

- [`modules/nf-core/dastool/dastool/tests/nextflow.config`](https://github.com/nf-core/mag/blob/13eaebdc46be0b8d797258e67929a0b195511a9b/modules/nf-core/dastool/dastool/tests/nextflow.config#L3) — 1 reference
