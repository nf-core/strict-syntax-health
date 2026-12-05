# Workflow outputs migration: taxmarker

- Generated: 2026-12-05T00:16:52.792059+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 15 `publishDir` references across 2 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/taxmarker/blob/11592ee63bc6d92c4967b1ff67f4fd6a77db53a0/conf/modules.config#L15) — 13 references
- [`tests/retry/main.nf`](https://github.com/nf-core/taxmarker/blob/11592ee63bc6d92c4967b1ff67f4fd6a77db53a0/tests/retry/main.nf#L18) — 2 references
