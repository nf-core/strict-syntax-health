# Workflow outputs migration: smrnaseq

- Generated: 2026-12-02T00:19:55.063156+00:00
- Status: :warning: **warn** — uses the new `output {}` syntax but still has legacy `publishDir` references to migrate

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` block

Found 1 top-level `output {}` block:

- [`main.nf:253`](https://github.com/nf-core/smrnaseq/blob/3a08f1d99e96e1a58a151576657cd1514cbdb0a6/main.nf#L253)

## Legacy `publishDir` references

Found 2 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/smrnaseq/blob/3a08f1d99e96e1a58a151576657cd1514cbdb0a6/conf/modules.config#L192) — 1 reference
- [`tests/strand_orientation/main.nf`](https://github.com/nf-core/smrnaseq/blob/3a08f1d99e96e1a58a151576657cd1514cbdb0a6/tests/strand_orientation/main.nf#L17) — 1 reference
