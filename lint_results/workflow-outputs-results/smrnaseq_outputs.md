# Workflow outputs migration: smrnaseq

- Generated: 2026-12-08T00:16:40.396843+00:00
- Status: :warning: **warn** — uses the new `output {}` syntax but still has legacy `publishDir` references to migrate

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` block

Found 1 top-level `output {}` block:

- [`main.nf:259`](https://github.com/nf-core/smrnaseq/blob/ea1b2ad99ab49806032734e4b38ef2fe2a492ad7/main.nf#L259)

## Legacy `publishDir` references

Found 2 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/smrnaseq/blob/ea1b2ad99ab49806032734e4b38ef2fe2a492ad7/conf/modules.config#L239) — 1 reference
- [`tests/strand_orientation/main.nf`](https://github.com/nf-core/smrnaseq/blob/ea1b2ad99ab49806032734e4b38ef2fe2a492ad7/tests/strand_orientation/main.nf#L17) — 1 reference
