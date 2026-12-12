# Workflow outputs migration: proteinfamilies

- Generated: 2026-12-12T00:16:51.015759+00:00
- Status: :warning: **warn** — uses the new `output {}` syntax but still has legacy `publishDir` references to migrate

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` block

Found 1 top-level `output {}` block:

- [`main.nf:181`](https://github.com/nf-core/proteinfamilies/blob/0555548f27f4ddce0cbfaaa8a672bec9716341fe/main.nf#L181)

## Legacy `publishDir` references

Found 82 `publishDir` references across 3 files that should be migrated to the workflow `output {}` block:

- [`conf/modules.config`](https://github.com/nf-core/proteinfamilies/blob/0555548f27f4ddce0cbfaaa8a672bec9716341fe/conf/modules.config#L15) — 80 references
- [`modules/nf-core/mmseqs/cluster/tests/nextflow.config`](https://github.com/nf-core/proteinfamilies/blob/0555548f27f4ddce0cbfaaa8a672bec9716341fe/modules/nf-core/mmseqs/cluster/tests/nextflow.config#L3) — 1 reference
- [`modules/nf-core/mmseqs/linclust/tests/nextflow.config`](https://github.com/nf-core/proteinfamilies/blob/0555548f27f4ddce0cbfaaa8a672bec9716341fe/modules/nf-core/mmseqs/linclust/tests/nextflow.config#L3) — 1 reference
