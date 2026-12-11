# Workflow outputs migration: taxmarker

- Generated: 2026-12-11T00:20:38.487165+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 14 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/taxmarker/blob/68c0bf2dcdd6d8889cf9c7782fc4f3b9cf022d5a/conf/modules.config#L15) — 12 references
- [`tests/retry/main.nf`](https://github.com/nf-core/taxmarker/blob/68c0bf2dcdd6d8889cf9c7782fc4f3b9cf022d5a/tests/retry/main.nf#L18) — 2 references
