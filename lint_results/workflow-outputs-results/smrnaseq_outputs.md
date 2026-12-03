# Workflow outputs migration: smrnaseq

- Generated: 2026-12-03T00:22:50.463770+00:00
- Status: :warning: **warn** — uses the new `output {}` syntax but still has legacy `publishDir` references to migrate

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` block

Found 1 top-level `output {}` block:

- [`main.nf:259`](https://github.com/nf-core/smrnaseq/blob/d75fc2d6b5c70fb7892968a28fb8dd98f707ef96/main.nf#L259)

## Legacy `publishDir` references

Found 2 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/smrnaseq/blob/d75fc2d6b5c70fb7892968a28fb8dd98f707ef96/conf/modules.config#L239) — 1 reference
- [`tests/strand_orientation/main.nf`](https://github.com/nf-core/smrnaseq/blob/d75fc2d6b5c70fb7892968a28fb8dd98f707ef96/tests/strand_orientation/main.nf#L17) — 1 reference
