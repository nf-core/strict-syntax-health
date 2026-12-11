# Workflow outputs migration: mag

- Generated: 2026-12-11T00:16:37.255179+00:00
- Status: :warning: **warn** — uses the new `output {}` syntax but still has legacy `publishDir` references to migrate

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` block

Found 1 top-level `output {}` block:

- [`main.nf:381`](https://github.com/nf-core/mag/blob/2f907882f48156b9909ebc27c051f4422089d6ca/main.nf#L381)

## Legacy `publishDir` references

Found 1 `publishDir` reference across 1 file that should be migrated to the workflow `output {}` block:

- [`modules/nf-core/dastool/dastool/tests/nextflow.config`](https://github.com/nf-core/mag/blob/2f907882f48156b9909ebc27c051f4422089d6ca/modules/nf-core/dastool/dastool/tests/nextflow.config#L3) — 1 reference
