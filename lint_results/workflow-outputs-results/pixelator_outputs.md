# Workflow outputs migration: pixelator

- Generated: 2026-12-09T00:13:46.019498+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 10 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.pna.config`](https://github.com/nf-core/pixelator/blob/5c180a754c36886788d18b08e473e7d7daca8d0b/conf/modules.pna.config#L25) — 7 references
- [`conf/modules.config`](https://github.com/nf-core/pixelator/blob/5c180a754c36886788d18b08e473e7d7daca8d0b/conf/modules.config#L16) — 3 references
