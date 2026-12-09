# Workflow outputs migration: sarek

- Generated: 2026-12-09T00:16:21.210774+00:00
- Status: :warning: **warn** — uses the new `output {}` syntax but still has legacy `publishDir` references to migrate

This report tracks migration from the legacy `publishDir` directive to the new [workflow outputs](https://docs.seqera.io/nextflow/tutorials/workflow-outputs) syntax.

## Workflow `output {}` block

Found 1 top-level `output {}` block:

- [`main.nf:420`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/main.nf#L420)

## Legacy `publishDir` references

Found 208 `publishDir` references across 45 files that should be migrated to the workflow `output {}` block:

- [`conf/modules/varlociraptor.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/varlociraptor.config#L22) — 24 references
- [`conf/modules/prepare_genome.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/prepare_genome.config#L18) — 21 references
- [`conf/modules/post_variant_calling.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/post_variant_calling.config#L24) — 10 references
- [`conf/modules/umi.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/umi.config#L22) — 9 references
- [`conf/modules/alignment_to_fastq.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/alignment_to_fastq.config#L21) — 8 references
- [`conf/modules/joint_germline.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/joint_germline.config#L23) — 8 references
- [`conf/modules/modules.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/modules.config#L18) — 8 references
- [`conf/modules/mutect2.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/mutect2.config#L25) — 8 references
- [`conf/modules/annotate.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/annotate.config#L22) — 7 references
- [`conf/modules/sentieon_joint_germline.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/sentieon_joint_germline.config#L21) — 7 references
- [`conf/modules/aligner_parabricks.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/aligner_parabricks.config#L27) — 6 references
- [`conf/modules/freebayes.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/freebayes.config#L20) — 6 references
- [`conf/modules/markduplicates.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/markduplicates.config#L20) — 6 references
- [`conf/modules/recalibrate.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/recalibrate.config#L29) — 6 references
- [`conf/modules/controlfreec.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/controlfreec.config#L19) — 5 references
- [`conf/modules/haplotypecaller.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/haplotypecaller.config#L24) — 5 references
- [`conf/modules/cnvkit.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/cnvkit.config#L20) — 4 references
- [`conf/modules/mpileup.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/mpileup.config#L19) — 4 references
- [`conf/modules/prepare_intervals.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/prepare_intervals.config#L25) — 4 references
- [`conf/modules/sentieon_dnascope.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/sentieon_dnascope.config#L20) — 4 references
- [`conf/modules/deepsomatic.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/deepsomatic.config#L17) — 3 references
- [`conf/modules/muse.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/muse.config#L21) — 3 references
- [`conf/modules/sentieon_haplotyper.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/sentieon_haplotyper.config#L20) — 3 references
- [`conf/modules/tiddit.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/tiddit.config#L21) — 3 references
- [`conf/modules/varnet.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/varnet.config#L20) — 3 references
- [`conf/modules/aligner.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/aligner.config#L37) — 2 references
- [`conf/modules/deepvariant.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/deepvariant.config#L24) — 2 references
- [`conf/modules/download_cache.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/download_cache.config#L20) — 2 references
- [`conf/modules/indexcov.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/indexcov.config#L8) — 2 references
- [`conf/modules/lofreq.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/lofreq.config#L21) — 2 references
- [`conf/modules/ngscheckmate.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/ngscheckmate.config#L7) — 2 references
- [`conf/modules/parabricks_deepsomatic.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/parabricks_deepsomatic.config#L12) — 2 references
- [`conf/modules/parabricks_deepvariant.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/parabricks_deepvariant.config#L21) — 2 references
- [`conf/modules/parabricks_haplotypecaller.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/parabricks_haplotypecaller.config#L26) — 2 references
- [`conf/modules/prepare_recalibration.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/prepare_recalibration.config#L20) — 2 references
- [`conf/modules/sentieon_dedup.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/sentieon_dedup.config#L31) — 2 references
- [`conf/modules/sentieon_tnscope.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/sentieon_tnscope.config#L23) — 2 references
- [`conf/modules/strelka.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/strelka.config#L21) — 2 references
- [`conf/modules/ascat.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/ascat.config#L31) — 1 reference
- [`conf/modules/contamination.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/contamination.config#L9) — 1 reference
- [`conf/modules/manta.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/manta.config#L20) — 1 reference
- [`conf/modules/msisensor2.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/msisensor2.config#L19) — 1 reference
- [`conf/modules/msisensorpro.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/msisensorpro.config#L18) — 1 reference
- [`conf/modules/parabricks_mutectcaller.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/parabricks_mutectcaller.config#L25) — 1 reference
- [`conf/modules/trimming.config`](https://github.com/nf-core/sarek/blob/57344f2177808d781e1b200969e4e1579e08bf0e/conf/modules/trimming.config#L35) — 1 reference
