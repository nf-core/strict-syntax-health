# Workflow outputs migration: methylseq

- Generated: 2026-12-08T00:14:18.747059+00:00
- Status: :x: **error** — no `output {}` block found; still relies on the legacy `publishDir` directive

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` blocks

No top-level `output {}` block found. See the docs for how to add one:
https://docs.seqera.io/nextflow/tutorials/workflow-outputs

## Legacy `publishDir` references

Found 85 `publishDir` references across 62 files that should be migrated to the workflow `output {}` block:

- [`conf/subworkflows/fastq_controls_bismark.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/subworkflows/fastq_controls_bismark.config#L5) — 6 references
- [`conf/modules/methylsieve.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/methylsieve.config#L11) — 5 references
- [`conf/subworkflows/bam_dedup_umi_fgumi.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/subworkflows/bam_dedup_umi_fgumi.config#L3) — 4 references
- [`conf/subworkflows/fastq_align_dedup_umi_bwamem3.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/subworkflows/fastq_align_dedup_umi_bwamem3.config#L7) — 4 references
- [`conf/modules/rastair2_call.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/rastair2_call.config#L9) — 3 references
- [`conf/subworkflows/fastq_align_dedup_bwamem.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/subworkflows/fastq_align_dedup_bwamem.config#L19) — 3 references
- [`conf/modules/methylation_summary.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/methylation_summary.config#L11) — 2 references
- [`conf/modules/preseq_lcextrap.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/preseq_lcextrap.config#L4) — 2 references
- [`conf/subworkflows/fastq_align_dedup_bismark.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/subworkflows/fastq_align_dedup_bismark.config#L17) — 2 references
- [`conf/subworkflows/fastq_align_dedup_bwameth.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/subworkflows/fastq_align_dedup_bwameth.config#L13) — 2 references
- [`conf/modules/bedtools_intersect.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bedtools_intersect.config#L4) — 1 reference
- [`conf/modules/bismark_align.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bismark_align.config#L40) — 1 reference
- [`conf/modules/bismark_coverage2cytosine.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bismark_coverage2cytosine.config#L4) — 1 reference
- [`conf/modules/bismark_deduplicate.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bismark_deduplicate.config#L6) — 1 reference
- [`conf/modules/bismark_genomepreparation.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bismark_genomepreparation.config#L10) — 1 reference
- [`conf/modules/bismark_methylationextractor.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bismark_methylationextractor.config#L24) — 1 reference
- [`conf/modules/bismark_report.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bismark_report.config#L4) — 1 reference
- [`conf/modules/bismark_summary.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bismark_summary.config#L4) — 1 reference
- [`conf/modules/bwa_index.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bwa_index.config#L3) — 1 reference
- [`conf/modules/bwamem3_index.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bwamem3_index.config#L8) — 1 reference
- [`conf/modules/bwamem3_mem.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bwamem3_mem.config#L10) — 1 reference
- [`conf/modules/bwamem_align.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bwamem_align.config#L4) — 1 reference
- [`conf/modules/bwameth_align.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bwameth_align.config#L4) — 1 reference
- [`conf/modules/bwameth_index.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/bwameth_index.config#L4) — 1 reference
- [`conf/modules/dupblaster.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/dupblaster.config#L11) — 1 reference
- [`conf/modules/fastqc.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/fastqc.config#L4) — 1 reference
- [`conf/modules/fgumi_extract.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/fgumi_extract.config#L9) — 1 reference
- [`conf/modules/fgumi_fastq.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/fgumi_fastq.config#L10) — 1 reference
- [`conf/modules/filter_cov_targets.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/filter_cov_targets.config#L4) — 1 reference
- [`conf/modules/gunzip.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/gunzip.config#L3) — 1 reference
- [`conf/modules/mako.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/mako.config#L9) — 1 reference
- [`conf/modules/merge_targets.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/merge_targets.config#L3) — 1 reference
- [`conf/modules/methurator_gtestimator.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/methurator_gtestimator.config#L9) — 1 reference
- [`conf/modules/methurator_plot.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/methurator_plot.config#L3) — 1 reference
- [`conf/modules/methyldackel_extract.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/methyldackel_extract.config#L10) — 1 reference
- [`conf/modules/methyldackel_mbias.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/methyldackel_mbias.config#L7) — 1 reference
- [`conf/modules/multiqc.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/multiqc.config#L4) — 1 reference
- [`conf/modules/parabricks_fq2bam.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/parabricks_fq2bam.config#L4) — 1 reference
- [`conf/modules/parabricks_fq2bammeth.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/parabricks_fq2bammeth.config#L5) — 1 reference
- [`conf/modules/picard_addorreplacereadgroups.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/picard_addorreplacereadgroups.config#L5) — 1 reference
- [`conf/modules/picard_bedtointervallist.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/picard_bedtointervallist.config#L4) — 1 reference
- [`conf/modules/picard_collecthsmetrics.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/picard_collecthsmetrics.config#L5) — 1 reference
- [`conf/modules/picard_createsequencedictionary.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/picard_createsequencedictionary.config#L4) — 1 reference
- [`conf/modules/picard_markduplicates.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/picard_markduplicates.config#L5) — 1 reference
- [`conf/modules/picard_removeduplicates.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/picard_removeduplicates.config#L5) — 1 reference
- [`conf/modules/qualimap_bamqc.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/qualimap_bamqc.config#L7) — 1 reference
- [`conf/modules/rastair2_mbias.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/rastair2_mbias.config#L15) — 1 reference
- [`conf/modules/rastair_call.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/rastair_call.config#L3) — 1 reference
- [`conf/modules/rastair_mbias.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/rastair_mbias.config#L3) — 1 reference
- [`conf/modules/rastair_mbiasparser.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/rastair_mbiasparser.config#L3) — 1 reference
- [`conf/modules/rastair_methylkit.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/rastair_methylkit.config#L3) — 1 reference
- [`conf/modules/riker_multi.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/riker_multi.config#L12) — 1 reference
- [`conf/modules/samtools_faidx.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/samtools_faidx.config#L4) — 1 reference
- [`conf/modules/samtools_flagstat.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/samtools_flagstat.config#L3) — 1 reference
- [`conf/modules/samtools_idxstats.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/samtools_idxstats.config#L3) — 1 reference
- [`conf/modules/samtools_index.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/samtools_index.config#L4) — 1 reference
- [`conf/modules/samtools_sort.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/samtools_sort.config#L4) — 1 reference
- [`conf/modules/samtools_stats.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/samtools_stats.config#L3) — 1 reference
- [`conf/modules/trimgalore.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/trimgalore.config#L65) — 1 reference
- [`conf/modules/widen_targets_cpg.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/modules/widen_targets_cpg.config#L3) — 1 reference
- [`conf/subworkflows/fastq_align_dedup_bwamem3.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/conf/subworkflows/fastq_align_dedup_bwamem3.config#L12) — 1 reference
- [`workflows/methylseq/nextflow.config`](https://github.com/nf-core/methylseq/blob/3100bf10541bdaaaa35c2406ebfe4c153d4e8113/workflows/methylseq/nextflow.config#L33) — 1 reference
