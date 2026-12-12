# Nextflow lint results

- Generated: 2026-12-12T00:15:19.844327697Z
- Nextflow version: 26.11.0-edge
- Summary: 425 warnings

## :warning: Warnings

- Warning: `modules/local/build_intervals.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/collect_genotypes.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/filter_bam_fragment_length.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/host_removal.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/print_contamination_angsd.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/samtools_view_genome.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/samtools_view_genome.nf:21:9`: Variable was declared but not used

  ```nextflow
      def args = task.ext.args ?: ''
          ^^^^
  ```

- Warning: `modules/nf-core/adapterremoval/main.nf:28:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/amps/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/angsd/contamination/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/angsd/docounts/main.nf:25:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/angsd/gl/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bamutil/trimbam/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bbmap/bbduk/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bcftools/index/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bcftools/stats/main.nf:25:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bcftools/view/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bedtools/coverage/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bedtools/maskfasta/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bowtie2/align/main.nf:32:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bowtie2/build/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bwa/aln/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bwa/index/main.nf:23:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bwa/mem/main.nf:28:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bwa/sampe/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bwa/samse/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/cat/cat/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/cat/fastq/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/circularmapper/circulargenerator/main.nf:26:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/circularmapper/realignsamfile/main.nf:26:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/damageprofiler/main.nf:23:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/dedup/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/eigenstratdatabasetools/eigenstratsnpcoverage/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/endorspy/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/falco/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/fastp/main.nf:28:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/fastqc/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/freebayes/main.nf:26:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/gatk/indelrealigner/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/gatk/realignertargetcreator/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/gatk/unifiedgenotyper/main.nf:27:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/gatk4/haplotypecaller/main.nf:28:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/gunzip/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/haplogrep3/classify/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/kraken2/kraken2/main.nf:27:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/krakenuniq/preloadedkrakenuniq/main.nf:29:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/malt/run/main.nf:23:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/maltextract/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/mapad/index/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/mapad/map/main.nf:28:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/mapdamage2/main.nf:38:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/megan/rma2info/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/metaphlan/metaphlan/main.nf:25:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/mtnucratio/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/multiqc/main.nf:23:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/multivcfanalyzer/main.nf:41:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/picard/createsequencedictionary/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/picard/markduplicates/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/pmdtools/filter/main.nf:23:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/preseq/ccurve/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/preseq/lcextrap/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/prinseqplusplus/main.nf:23:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/qualimap/bamqc/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/collatefastq/main.nf:25:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/depth/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/faidx/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/fastq/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/flagstat/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/idxstats/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/index/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/merge/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/mpileup/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/sort/main.nf:25:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/view/main.nf:31:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/seqkit/split2/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/sequencetools/pileupcaller/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/sexdeterrmine/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/tabix/bgzip/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/taxpasta/merge/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/taxpasta/standardise/main.nf:23:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/untar/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `subworkflows/local/bamfiltering.nf:21:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files  = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/bamfiltering.nf:22:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_flagstats_file = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/bamfiltering.nf:77:49`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          SAMTOOLS_FASTQ_METAGENOMICS ( bam.map{[ it[0], it[1] ]}, false )
                                                  ^^
  ```

- Warning: `subworkflows/local/bamfiltering.nf:77:56`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          SAMTOOLS_FASTQ_METAGENOMICS ( bam.map{[ it[0], it[1] ]}, false )
                                                         ^^
  ```

- Warning: `subworkflows/local/bamfiltering.nf:81:100`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_paired_fastq_for_cat_metagenomics = SAMTOOLS_FASTQ_METAGENOMICS.out.fastq.filter { !it[0].single_end }
                                                                                                     ^^
  ```

- Warning: `subworkflows/local/bamfiltering.nf:86:50`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                                          .filter{ it[0].single_end }
                                                   ^^
  ```

- Warning: `subworkflows/local/bamfiltering.nf:94:37`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          ch_fastq_for_metagenomics = Channel.empty()
                                      ^^^^^^^
  ```

- Warning: `subworkflows/local/calculate_damage.nf:17:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files  = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/calculate_damage.nf:23:39`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              addNewMetaFromAttributes( it, "id" , "reference" , false )
                                        ^^
  ```

- Warning: `subworkflows/local/calculate_damage.nf:29:39`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                        ^^
  ```

- Warning: `subworkflows/local/calculate_damage.nf:36:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, meta2, fasta_, fasta_fai_ ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/calculate_damage.nf:36:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, meta2, fasta_, fasta_fai_ ->
                                        ^^^
  ```

- Warning: `subworkflows/local/calculate_damage.nf:36:44`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, meta2, fasta_, fasta_fai_ ->
                                             ^^^^^
  ```

- Warning: `subworkflows/local/circularmapper.nf:19:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files  = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/circularmapper.nf:20:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_realigned_bams = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/circularmapper.nf:21:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_realigned_bais = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/circularmapper.nf:22:5`: Variable was declared but not used

  ```nextflow
      ch_realigned_csis = Channel.empty()
      ^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/circularmapper.nf:22:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_realigned_csis = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/circularmapper.nf:30:43`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                      meta, index, reference, elongated_chr_list ->
                                            ^^^^^
  ```

- Warning: `subworkflows/local/circularmapper.nf:35:63`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                                      addNewMetaFromAttributes( it, "id" , "reference" , false )
                                                                ^^
  ```

- Warning: `subworkflows/local/circularmapper.nf:47:63`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                                      addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                                                ^^
  ```

- Warning: `subworkflows/local/circularmapper.nf:51:37`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                      ignore_me, meta, bam, ref_meta, ref_fasta, elongated_chr_list ->
                                      ^^^^^^^^^
  ```

- Warning: `subworkflows/local/consensus_sequence.nf:18:24`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files = Channel.empty()
                         ^^^^^^^
  ```

- Warning: `subworkflows/local/consensus_sequence.nf:23:29`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  meta, vcfs, vcf_index ->
                              ^^^^^^^^^
  ```

- Warning: `subworkflows/local/consensus_sequence.nf:27:42`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes(it, "reference", "reference", true)
                                           ^^
  ```

- Warning: `subworkflows/local/consensus_sequence.nf:33:50`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                          addNewMetaFromAttributes(it, "vcf_reference_id", "reference", true)
                                                   ^^
  ```

- Warning: `subworkflows/local/consensus_sequence.nf:38:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  merge_meta, vcfs ->
                  ^^^^^^^^^^
  ```

- Warning: `subworkflows/local/consensus_sequence.nf:45:42`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes(it, "id", "reference", true)
                                           ^^
  ```

- Warning: `subworkflows/local/consensus_sequence.nf:47:33`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .map { meta, fasta, fai, dict, mapindex ->
                                  ^^^
  ```

- Warning: `subworkflows/local/consensus_sequence.nf:47:38`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .map { meta, fasta, fai, dict, mapindex ->
                                       ^^^^
  ```

- Warning: `subworkflows/local/consensus_sequence.nf:47:44`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .map { meta, fasta, fai, dict, mapindex ->
                                             ^^^^^^^^
  ```

- Warning: `subworkflows/local/consensus_sequence.nf:53:42`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes(it, "id", "reference", true)
                                           ^^
  ```

- Warning: `subworkflows/local/deduplicate.nf:23:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files  = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/deduplicate.nf:28:35`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          addNewMetaFromAttributes( it, "id" , "reference" , false )
                                    ^^
  ```

- Warning: `subworkflows/local/deduplicate.nf:45:39`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              addNewMetaFromAttributes( it, "id" , "reference" , true )
                                        ^^
  ```

- Warning: `subworkflows/local/deduplicate.nf:52:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/deduplicate.nf:59:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, regions ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/deduplicate.nf:74:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/deduplicate.nf:81:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, meta2, fasta_, fasta_fai_ ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/deduplicate.nf:81:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, meta2, fasta_, fasta_fai_ ->
                                        ^^^
  ```

- Warning: `subworkflows/local/deduplicate.nf:97:28`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  meta, bam, bai ->
                             ^^^
  ```

- Warning: `subworkflows/local/deduplicate.nf:117:51`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  def meta2 = meta.clone().findAll{ it.key != 'genomic_region' }
                                                    ^^
  ```

- Warning: `subworkflows/local/deduplicate.nf:123:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:16:29`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files      = Channel.empty()
                              ^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:17:29`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_circular_reference = Channel.empty()
                              ^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:18:29`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_elongated_unzipped = Channel.empty()
                              ^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:19:29`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_elongated_chr      = Channel.empty()
                              ^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:24:33`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index ->
                                  ^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:24:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index ->
                                        ^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:24:88`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index ->
                                                                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:31:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index ->
                                        ^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:31:88`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index ->
                                                                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:41:41`: Variable was declared but not used

  ```nextflow
                                      def final_fasta = unzipped_fasta ?: circularmapper_elongated_fasta
                                          ^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:57:33`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index ->
                                  ^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:73:59`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                                  addNewMetaFromAttributes( it, "id", "id", false )
                                                            ^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:80:56`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index, fasta, fai, dict, mapindex ->
                                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:80:88`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index, fasta, fai, dict, mapindex ->
                                                                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:80:127`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index, fasta, fai, dict, mapindex ->
                                                                                                                                ^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:80:132`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index, fasta, fai, dict, mapindex ->
                                                                                                                                     ^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:80:138`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index, fasta, fai, dict, mapindex ->
                                                                                                                                           ^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:84:33`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, fasta, circular_target ->
                                  ^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:94:33`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  ignore_me, chr_list, meta, fasta, fai, dict, mapindex ->
                                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:94:60`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  ignore_me, chr_list, meta, fasta, fai, dict, mapindex ->
                                                             ^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:94:67`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  ignore_me, chr_list, meta, fasta, fai, dict, mapindex ->
                                                                    ^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:94:72`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  ignore_me, chr_list, meta, fasta, fai, dict, mapindex ->
                                                                         ^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:94:78`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  ignore_me, chr_list, meta, fasta, fai, dict, mapindex ->
                                                                               ^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:103:56`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index, fasta, fai, dict, mapindex ->
                                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:103:88`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index, fasta, fai, dict, mapindex ->
                                                                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:103:127`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index, fasta, fai, dict, mapindex ->
                                                                                                                                ^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:103:132`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index, fasta, fai, dict, mapindex ->
                                                                                                                                     ^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:103:138`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index, fasta, fai, dict, mapindex ->
                                                                                                                                           ^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:122:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index ->
                                        ^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:122:88`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index ->
                                                                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/elongate_reference.nf:135:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, circular_target, circularmapper_elongated_fasta, circularmapper_elongated_index ->
                                        ^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/estimate_contamination.nf:17:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files  = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/estimate_contamination.nf:23:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "id" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/estimate_contamination.nf:28:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/estimate_contamination.nf:35:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, meta2, hapmap ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/estimate_contamination.nf:35:44`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, meta2, hapmap ->
                                             ^^^^^
  ```

- Warning: `subworkflows/local/estimate_contamination.nf:43:35`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                              .map{ it[1] } //remove meta
                                    ^^
  ```

- Warning: `subworkflows/local/genotype.nf:28:42`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files                   = Channel.empty()
                                           ^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:29:42`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_pileupcaller_genotypes          = Channel.empty()
                                           ^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:30:42`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_eigenstrat_coverage_stats       = Channel.empty()
                                           ^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:31:42`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_angsd_genotype_likelihoods      = Channel.empty()
                                           ^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:32:42`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_genotypes_vcf                   = Channel.empty()
                                           ^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:33:42`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_bcftools_stats                  = Channel.empty()
                                           ^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:42:23`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              .filter { it[0] != [] }
                        ^^
  ```

- Warning: `subworkflows/local/genotype.nf:53:45`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ref_meta, fasta, fai, dict, empty ->
                                              ^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:59:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "id" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:65:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, ["reference", "strandedness"] , ["reference", "strandedness"] , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:69:42`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  combo_meta, metas, bams, bais ->
                                           ^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:77:47`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      addNewMetaFromAttributes( it, "reference", "reference" , false )
                                                ^^
  ```

- Warning: `subworkflows/local/genotype.nf:81:27`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  .filter { it[7] != []}
                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:83:21`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      ignore_me, combo_meta, bams, ref_meta, fasta, fai, dict, bed, snp ->
                      ^^^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:83:72`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      ignore_me, combo_meta, bams, ref_meta, fasta, fai, dict, bed, snp ->
                                                                         ^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:83:83`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      ignore_me, combo_meta, bams, ref_meta, fasta, fai, dict, bed, snp ->
                                                                                    ^^^
  ```

- Warning: `subworkflows/local/genotype.nf:96:47`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      addNewMetaFromAttributes( it, "reference", "reference" , false )
                                                ^^
  ```

- Warning: `subworkflows/local/genotype.nf:100:21`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      ignore_me, meta, mpileup, ref_meta, fasta, fai, dict, bed, snp ->
                      ^^^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:100:47`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      ignore_me, meta, mpileup, ref_meta, fasta, fai, dict, bed, snp ->
                                                ^^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:100:57`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      ignore_me, meta, mpileup, ref_meta, fasta, fai, dict, bed, snp ->
                                                          ^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:100:64`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      ignore_me, meta, mpileup, ref_meta, fasta, fai, dict, bed, snp ->
                                                                 ^^^
  ```

- Warning: `subworkflows/local/genotype.nf:100:69`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      ignore_me, meta, mpileup, ref_meta, fasta, fai, dict, bed, snp ->
                                                                      ^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:100:75`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      ignore_me, meta, mpileup, ref_meta, fasta, fai, dict, bed, snp ->
                                                                            ^^^
  ```

- Warning: `subworkflows/local/genotype.nf:116:47`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                                ^^
  ```

- Warning: `subworkflows/local/genotype.nf:120:33`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      combo_meta, metas, geno, snp, ind ->
                                  ^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:145:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:152:23`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              .filter { it[0] != [] }
                        ^^
  ```

- Warning: `subworkflows/local/genotype.nf:161:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "id" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:167:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:167:72`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                                                                         ^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:187:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:191:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, intervals, ref_meta, fasta, fai, dict, dbsnp ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:191:83`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, intervals, ref_meta, fasta, fai, dict, dbsnp ->
                                                                                    ^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:209:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:213:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:248:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:255:23`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              .filter { it[0] != [] }
                        ^^
  ```

- Warning: `subworkflows/local/genotype.nf:264:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "id" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:270:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:298:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:307:23`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              .filter { it[0] != [] }
                        ^^
  ```

- Warning: `subworkflows/local/genotype.nf:316:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "id" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:322:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:322:66`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                                                                   ^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:322:72`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                                                                         ^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:353:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:358:25`: Variable was declared but not used

  ```nextflow
                      def new_map = [:]
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:372:23`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              .filter { it[0] != [] }
                        ^^
  ```

- Warning: `subworkflows/local/genotype.nf:381:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "id" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:388:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:388:44`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                                             ^^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:388:54`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                                                       ^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:388:61`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                                                              ^^^
  ```

- Warning: `subworkflows/local/genotype.nf:388:66`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                                                                   ^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:388:72`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta, fai, dict, dbsnp ->
                                                                         ^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:411:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/genotype.nf:415:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, vcf, tbi, ref_meta, fasta, fai, dict, dbsnp ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:415:61`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, vcf, tbi, ref_meta, fasta, fai, dict, dbsnp ->
                                                              ^^^
  ```

- Warning: `subworkflows/local/genotype.nf:415:66`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, vcf, tbi, ref_meta, fasta, fai, dict, dbsnp ->
                                                                   ^^^^
  ```

- Warning: `subworkflows/local/genotype.nf:415:72`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, vcf, tbi, ref_meta, fasta, fai, dict, dbsnp ->
                                                                         ^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:24:32`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_rescaled_bams         = Channel.empty()
                                 ^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:25:32`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_pmd_filtered_bams     = Channel.empty()
                                 ^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:26:32`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_trimmed_bams          = Channel.empty()
                                 ^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:27:32`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_pmd_filtered_flagstat = Channel.empty() // Only run flagstat on pmd filtered bam, since rescaling and trimming does not change the number of reads
                                 ^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:33:39`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              addNewMetaFromAttributes( it, "id" , "reference" , false )
                                        ^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:39:39`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                        ^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:46:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:46:34`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta ->
                                   ^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:46:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta ->
                                        ^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:46:44`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta ->
                                             ^^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:46:54`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta ->
                                                       ^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:53:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:53:44`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta ->
                                             ^^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:53:54`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta ->
                                                       ^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:59:17`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta ->
                  ^^^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:59:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta ->
                                        ^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:59:44`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  ignore_me, meta, bam, bai, ref_meta, fasta ->
                                             ^^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:78:25`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, masked_fasta, bed, fasta ->
                          ^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:78:50`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, masked_fasta, bed, fasta ->
                                                   ^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:86:31`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, masked_fasta, bed, fasta ->
                                ^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:96:45`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, masked_fasta, bed, fasta ->
                                              ^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:96:50`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, masked_fasta, bed, fasta ->
                                                   ^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:102:31`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, masked_fasta, bed, fasta ->
                                ^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:102:45`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, masked_fasta, bed, fasta ->
                                              ^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:109:51`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                          addNewMetaFromAttributes( it, "id" , "reference" , false )
                                                    ^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:113:54`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      .map { addNewMetaFromAttributes( it, "reference" , "reference" , false ) }
                                                       ^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:116:25`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          combine_meta, meta, bam, bai, ref_meta, fasta ->
                          ^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:116:55`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          combine_meta, meta, bam, bai, ref_meta, fasta ->
                                                        ^^^^^^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:136:32`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      meta, bam, bai ->
                                 ^^^
  ```

- Warning: `subworkflows/local/manipulate_damage.nf:142:32`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      meta, bam, bai ->
                                 ^^^
  ```

- Warning: `subworkflows/local/map.nf:28:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files  = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/map.nf:53:57`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
          ch_index_for_mapping = index.map{ meta, index_, fasta -> [ meta, index_ ] }
                                                          ^^^^^
  ```

- Warning: `subworkflows/local/map.nf:86:64`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                              .combine( index.map{ meta, index_, fasta -> [ meta, index_ ] } )
                                                                 ^^^^^
  ```

- Warning: `subworkflows/local/map.nf:103:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, elongated_fasta, elongated_index ->
                                        ^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/map.nf:112:64`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                              .combine( index.map{ meta, index_, fasta -> [ meta, index_ ] } )
                                                                 ^^^^^
  ```

- Warning: `subworkflows/local/map.nf:151:74`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                                      def new_meta = meta.clone().findAll{ it.key !in ['lane', 'colour_chemistry', 'shard_number'] }
                                                                           ^^
  ```

- Warning: `subworkflows/local/map.nf:162:37`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                      meta, bam ->
                                      ^^^^
  ```

- Warning: `subworkflows/local/merge_lanes_inputbam.nf:15:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files  = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/merge_lanes_inputbam.nf:18:77`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                                  .map { meta, bam -> [ meta.clone().findAll{ it.key !in ['lane', 'colour_chemistry', 'shard_number'] }, bam ] }
                                                                              ^^
  ```

- Warning: `subworkflows/local/merge_lanes_inputbam.nf:21:37`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                      meta, bam ->
                                      ^^^^
  ```

- Warning: `subworkflows/local/merge_libraries.nf:17:24`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files = Channel.empty()
                         ^^^^^^^
  ```

- Warning: `subworkflows/local/merge_libraries.nf:20:42`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          .map { addNewMetaFromAttributes( it, ["id", "sample_id", "strandedness", "reference"], ["id", "sample_id", "strandedness", "reference"], false ) }
                                           ^^
  ```

- Warning: `subworkflows/local/merge_libraries.nf:24:19`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              meta, lib_metas, bam, bai ->
                    ^^^^^^^^^
  ```

- Warning: `subworkflows/local/merge_libraries.nf:24:35`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              meta, lib_metas, bam, bai ->
                                    ^^^
  ```

- Warning: `subworkflows/local/metagenomics.nf:14:39`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files                = Channel.empty()
                                        ^^^^^^^
  ```

- Warning: `subworkflows/local/metagenomics.nf:37:85`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_multiqc_files = ch_multiqc_files.mix( METAGENOMICS_PROFILING.out.mqc.collect{it[1]}.ifEmpty([]) )
                                                                                      ^^
  ```

- Warning: `subworkflows/local/metagenomics.nf:47:94`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix( METAGENOMICS_POSTPROCESSING.out.mqc.collect{it[1]}.ifEmpty([]) )
                                                                                               ^^
  ```

- Warning: `subworkflows/local/metagenomics_postprocessing.nf:15:24`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files = Channel.empty()
                         ^^^^^^^
  ```

- Warning: `subworkflows/local/metagenomics_postprocessing.nf:37:23`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  rma6:[it[0],it[1]]
                        ^^
  ```

- Warning: `subworkflows/local/metagenomics_postprocessing.nf:37:29`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  rma6:[it[0],it[1]]
                              ^^
  ```

- Warning: `subworkflows/local/metagenomics_postprocessing.nf:38:26`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  tax_list:it[2]
                           ^^
  ```

- Warning: `subworkflows/local/metagenomics_postprocessing.nf:39:26`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  ncbi_dir:it[3]
                           ^^
  ```

- Warning: `subworkflows/local/metagenomics_postprocessing.nf:46:54`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_amps_input = MALTEXTRACT.out.results.map{ it[1] }
                                                       ^^
  ```

- Warning: `subworkflows/local/metagenomics_postprocessing.nf:77:13`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              meta, report ->
              ^^^^
  ```

- Warning: `subworkflows/local/metagenomics_postprocessing.nf:89:26`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              standardise: it[2] == 1
                           ^^
  ```

- Warning: `subworkflows/local/metagenomics_postprocessing.nf:93:84`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_standardise_input = ch_postprocessing_input.standardise.map{ meta, reports, count ->
                                                                                     ^^^^^
  ```

- Warning: `subworkflows/local/metagenomics_postprocessing.nf:99:72`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_merge_input = ch_postprocessing_input.merge.map{ meta, reports, count ->
                                                                         ^^^^^
  ```

- Warning: `subworkflows/local/metagenomics_profiling.nf:21:31`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files        = Channel.empty()
                                ^^^^^^^
  ```

- Warning: `subworkflows/local/metagenomics_profiling.nf:22:31`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_postprocessing_input = Channel.empty()
                                ^^^^^^^
  ```

- Warning: `subworkflows/local/metagenomics_profiling.nf:30:16`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          untar: it ==~ /.*.tar.gz/
                 ^^
  ```

- Warning: `subworkflows/local/metagenomics_profiling.nf:35:50`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_untar_input = ch_database.untar.map{ [[], it] }
                                                   ^^
  ```

- Warning: `subworkflows/local/metagenomics_profiling.nf:38:57`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_untar_output = UNTAR_METAGENOMICS.out.untar.map{ it[1] }
                                                          ^^
  ```

- Warning: `subworkflows/local/metagenomics_profiling.nf:68:132`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          ch_tmp_groups =  params.metagenomics_malt_group_size > 0 ? ch_reads.collate(params.metagenomics_malt_group_size).count() : Channel.of(1)
                                                                                                                                     ^^^^^^^
  ```

- Warning: `subworkflows/local/metagenomics_profiling.nf:111:21`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                      meta,log -> log
                      ^^^^
  ```

- Warning: `subworkflows/local/preprocessing.nf:17:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files  = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/preprocessing_adapterremoval.nf:16:29`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files      = Channel.empty()
                              ^^^^^^^
  ```

- Warning: `subworkflows/local/preprocessing_adapterremoval.nf:20:49`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                                          single: it[0].single_end
                                                  ^^
  ```

- Warning: `subworkflows/local/preprocessing_adapterremoval.nf:21:50`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                                          paired: !it[0].single_end
                                                   ^^
  ```

- Warning: `subworkflows/local/preprocessing_adapterremoval.nf:38:27`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          ch_concat_fastq = Channel.empty()
                            ^^^^^^^
  ```

- Warning: `subworkflows/local/preprocessing_adapterremoval.nf:64:27`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          ch_concat_fastq = Channel.empty()
                            ^^^^^^^
  ```

- Warning: `subworkflows/local/preprocessing_fastp.nf:14:24`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files = Channel.empty()
                         ^^^^^^^
  ```

- Warning: `subworkflows/local/preprocessing_fastp.nf:17:17`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          single: it[0]['single_end'] == true
                  ^^
  ```

- Warning: `subworkflows/local/preprocessing_fastp.nf:18:17`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          paired: it[0]['single_end'] == false
                  ^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:59:30`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      .filter{ it[1] != "" }
                               ^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:62:30`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      .filter{ it[1] != "" }
                               ^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:66:25`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, pmd_masked_fasta ->
                          ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:72:25`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, pmd_masked_fasta ->
                          ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:81:25`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, pmd_bed_for_masking ->
                          ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:87:25`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, pmd_bed_for_masking ->
                          ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:99:25`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, capture_bed ->
                          ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:105:25`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                          meta, capture_bed ->
                          ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:113:31`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      .filter { it[1] != "" || it[2] != "" } // They go together or not at all.
                                ^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:113:46`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      .filter { it[1] != "" || it[2] != "" } // They go together or not at all.
                                               ^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:116:30`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      .filter{ it != null } // Remove null channel which arises if empty cause error returns null.
                               ^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:119:31`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      .filter { it[1] != "" }
                                ^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:122:31`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      .filter { it[1] != "" }
                                ^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:125:19`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          .filter { it[1] != "" }
                    ^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:131:9`: Variable was declared but not used

  ```nextflow
          ch_elongated_for_gunzip = ch_reference_to_elongate
          ^^^^^^^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:133:29`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                              meta, circular_target, circularmapper_elongatedfasta, circularmapper_elongatedindex ->
                              ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:133:52`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                              meta, circular_target, circularmapper_elongatedfasta, circularmapper_elongatedindex ->
                                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:133:83`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                              meta, circular_target, circularmapper_elongatedfasta, circularmapper_elongatedindex ->
                                                                                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing.nf:145:33`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          ch_elongated_chr_list = Channel.empty()
                                  ^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:20:41`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_splitreferencesheet_for_branch = Channel
                                          ^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:73:75`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_gunzip = ch_input_from_referencesheet.generated.branch { meta, fasta, fai, dict, mapper_index ->
                                                                            ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:73:88`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_gunzip = ch_input_from_referencesheet.generated.branch { meta, fasta, fai, dict, mapper_index ->
                                                                                         ^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:73:93`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_gunzip = ch_input_from_referencesheet.generated.branch { meta, fasta, fai, dict, mapper_index ->
                                                                                              ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:73:99`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_gunzip = ch_input_from_referencesheet.generated.branch { meta, fasta, fai, dict, mapper_index ->
                                                                                                    ^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:96:60`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_faidx = ch_fasta_for_faiindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                             ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:96:66`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_faidx = ch_fasta_for_faiindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                                   ^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:96:78`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_faidx = ch_fasta_for_faiindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                                               ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:96:84`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_faidx = ch_fasta_for_faiindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                                                     ^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:102:74`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_faidx_input = ch_fasta_for_faidx.forfaidx.multiMap { meta, fasta, fai, dict, mapper_index ->
                                                                           ^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:124:60`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_dict = ch_fasta_for_dictindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                             ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:124:66`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_dict = ch_fasta_for_dictindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                                   ^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:124:73`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_dict = ch_fasta_for_dictindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                                          ^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:124:84`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_dict = ch_fasta_for_dictindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                                                     ^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:129:76`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_dict_input = ch_fasta_for_dict.fordict.multiMap { meta, fasta, fai, dict, mapper_index ->
                                                                             ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:151:67`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_mapperindex = ch_dict_formapperindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                                    ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:151:73`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_mapperindex = ch_dict_formapperindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                                          ^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:151:80`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_mapperindex = ch_dict_formapperindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                                                 ^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:151:85`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_mapperindex = ch_dict_formapperindexing.branch { meta, fasta, fai, dict, mapper_index ->
                                                                                      ^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_multi.nf:156:94`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_mapindex_input = ch_fasta_for_mapperindex.forindex.multiMap { meta, fasta, fai, dict, mapper_index ->
                                                                                               ^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:28:21`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          ch_gz_ref = Channel.fromPath(fasta).map{[[id: clean_name], it]}
                      ^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:28:68`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_gz_ref = Channel.fromPath(fasta).map{[[id: clean_name], it]}
                                                                     ^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:32:23`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          ch_ungz_ref = Channel.fromPath(fasta).map{[[id: clean_name], it ]}
                        ^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:32:70`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_ungz_ref = Channel.fromPath(fasta).map{[[id: clean_name], it ]}
                                                                       ^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:37:149`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_fasta_fai = SAMTOOLS_FAIDX ( ch_ungz_ref.map{ meta, ref_fasta -> [ meta, ref_fasta, [] ] }, false ).fai.map{[ [id: clean_name - '.fai'], it[1] ] }
                                                                                                                                                      ^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:39:24`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          ch_fasta_fai = Channel.fromPath(fasta_fai).map{[[id: clean_name], it ]}
                         ^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:39:75`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_fasta_fai = Channel.fromPath(fasta_fai).map{[[id: clean_name], it ]}
                                                                            ^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:44:121`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_fasta_dict = PICARD_CREATESEQUENCEDICTIONARY ( ch_ungz_ref ).reference_dict.map{[ [id: clean_name - '.fai'], it[1] ] }
                                                                                                                          ^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:46:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          ch_fasta_dict = Channel.fromPath(fasta_dict).map{[[id: clean_name], it ]}
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:46:77`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_fasta_dict = Channel.fromPath(fasta_dict).map{[[id: clean_name], it ]}
                                                                              ^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:55:39`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
              ch_fasta_mapperindexdir = Channel.fromPath(fasta_mapperindexdir).map{[[id: clean_name], it ]}
                                        ^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:55:101`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_fasta_mapperindexdir = Channel.fromPath(fasta_mapperindexdir).map{[[id: clean_name], it ]}
                                                                                                      ^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:63:39`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
              ch_fasta_mapperindexdir = Channel.fromPath(fasta_mapperindexdir).map{[[id: clean_name], it ]}
                                        ^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:63:101`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_fasta_mapperindexdir = Channel.fromPath(fasta_mapperindexdir).map{[[id: clean_name], it ]}
                                                                                                      ^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:71:39`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
              ch_fasta_mapperindexdir = Channel.fromPath(fasta_mapperindexdir).map{[[id: clean_name], it ]}
                                        ^^^^^^^
  ```

- Warning: `subworkflows/local/reference_indexing_single.nf:71:101`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_fasta_mapperindexdir = Channel.fromPath(fasta_mapperindexdir).map{[[id: clean_name], it ]}
                                                                                                      ^^
  ```

- Warning: `subworkflows/local/run_sex_determination.nf:17:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_multiqc_files  = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `subworkflows/local/run_sex_determination.nf:26:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "id" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/run_sex_determination.nf:32:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes( it, "reference" , "reference" , false )
                                            ^^
  ```

- Warning: `subworkflows/local/run_sex_determination.nf:37:41`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                  combo_meta, metas, bam, bai, ref_meta, bed ->
                                          ^^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:121:41`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                          meta, r1, r2, bam, vcf ->
                                          ^^^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:121:47`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                          meta, r1, r2, bam, vcf ->
                                                ^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:121:51`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                          meta, r1, r2, bam, vcf ->
                                                    ^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:129:51`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                      meta, r1, r2, bam, vcf ->
                                                    ^^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:129:56`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                      meta, r1, r2, bam, vcf ->
                                                         ^^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:136:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, r1, r2, bam, vcf ->
                                        ^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:136:43`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, r1, r2, bam, vcf ->
                                            ^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:136:52`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, r1, r2, bam, vcf ->
                                                     ^^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:144:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, r1, r2, bam, vcf ->
                                        ^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:144:43`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, r1, r2, bam, vcf ->
                                            ^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:144:47`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, r1, r2, bam, vcf ->
                                                ^^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:189:5`: Variable was declared but not used

  ```nextflow
      ch_samplesheet_test = ch_samplesheet
      ^^^^^^^^^^^^^^^^^^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:191:39`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, r1, r2, bam, vcf ->
                                        ^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:191:43`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, r1, r2, bam, vcf ->
                                            ^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:191:47`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, r1, r2, bam, vcf ->
                                                ^^^
  ```

- Warning: `subworkflows/local/utils_nfcore_eager_pipeline/main.nf:191:52`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
                                  meta, r1, r2, bam, vcf ->
                                                     ^^^
  ```

- Warning: `workflows/eager.nf:118:29`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .filter { meta, reads ->
                              ^^^^^
  ```

- Warning: `workflows/eager.nf:130:83`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
          ch_paired_end_reads = SAMTOOLS_CONVERT_BAM_INPUT.out.fastq.filter { meta, reads ->
                                                                                    ^^^^^
  ```

- Warning: `workflows/eager.nf:160:73`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(FALCO.out.txt.collect { it[1] }.ifEmpty([]))
                                                                          ^^
  ```

- Warning: `workflows/eager.nf:164:74`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(FASTQC.out.zip.collect { it[1] }.ifEmpty([]))
                                                                           ^^
  ```

- Warning: `workflows/eager.nf:174:81`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(PREPROCESSING.out.mqc.collect { it[1] }.ifEmpty([]))
                                                                                  ^^
  ```

- Warning: `workflows/eager.nf:183:84`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_reference_for_mapping = REFERENCE_INDEXING.out.reference.map { meta, fasta, fai, dict, index ->
                                                                                     ^^^
  ```

- Warning: `workflows/eager.nf:183:89`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_reference_for_mapping = REFERENCE_INDEXING.out.reference.map { meta, fasta, fai, dict, index ->
                                                                                          ^^^^
  ```

- Warning: `workflows/eager.nf:189:67`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_multiqc_files = ch_multiqc_files.mix(MAP.out.mqc.collect { it[1] }.ifEmpty([]))
                                                                    ^^
  ```

- Warning: `workflows/eager.nf:218:78`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(FILTER_BAM.out.mqc.collect { it[1] }.ifEmpty([]))
                                                                               ^^
  ```

- Warning: `workflows/eager.nf:232:96`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_deduplication = REFERENCE_INDEXING.out.reference.multiMap { meta, fasta, fai, dict, index ->
                                                                                                 ^^^^
  ```

- Warning: `workflows/eager.nf:232:102`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_deduplication = REFERENCE_INDEXING.out.reference.multiMap { meta, fasta, fai, dict, index ->
                                                                                                       ^^^^^
  ```

- Warning: `workflows/eager.nf:253:79`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_multiqc_files = ch_multiqc_files.mix(MERGE_LIBRARIES.out.mqc.collect { it[1] }.ifEmpty([]))
                                                                                ^^
  ```

- Warning: `workflows/eager.nf:261:38`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              addNewMetaFromAttributes(it, "id", "reference", false)
                                       ^^
  ```

- Warning: `workflows/eager.nf:264:31`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .map { meta, bam, bai ->
                                ^^^
  ```

- Warning: `workflows/eager.nf:268:42`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes(it, "reference", "reference", false)
                                           ^^
  ```

- Warning: `workflows/eager.nf:274:23`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .branch { ignore_meta, meta, bam, meta2, snp_capture_bed ->
                        ^^^^^^^^^^^
  ```

- Warning: `workflows/eager.nf:274:36`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .branch { ignore_meta, meta, bam, meta2, snp_capture_bed ->
                                     ^^^^
  ```

- Warning: `workflows/eager.nf:274:42`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .branch { ignore_meta, meta, bam, meta2, snp_capture_bed ->
                                           ^^^
  ```

- Warning: `workflows/eager.nf:274:47`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .branch { ignore_meta, meta, bam, meta2, snp_capture_bed ->
                                                ^^^^^
  ```

- Warning: `workflows/eager.nf:278:71`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
          ch_qualimap_input_with = ch_qualimap_input.withbed.multiMap { ignore_meta, meta, bam, meta2, snp_capture_bed ->
                                                                        ^^^^^^^^^^^
  ```

- Warning: `workflows/eager.nf:278:95`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
          ch_qualimap_input_with = ch_qualimap_input.withbed.multiMap { ignore_meta, meta, bam, meta2, snp_capture_bed ->
                                                                                                ^^^^^
  ```

- Warning: `workflows/eager.nf:284:67`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
          ch_qualimap_input_without = ch_qualimap_input.nobed.map { ignore_meta, meta, bam, meta2, snp_capture_bed ->
                                                                    ^^^^^^^^^^^
  ```

- Warning: `workflows/eager.nf:284:91`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
          ch_qualimap_input_without = ch_qualimap_input.nobed.map { ignore_meta, meta, bam, meta2, snp_capture_bed ->
                                                                                            ^^^^^
  ```

- Warning: `workflows/eager.nf:284:98`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
          ch_qualimap_input_without = ch_qualimap_input.nobed.map { ignore_meta, meta, bam, meta2, snp_capture_bed ->
                                                                                                   ^^^^^^^^^^^^^^^
  ```

- Warning: `workflows/eager.nf:305:42`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes(it, meta_attributes, meta_attributes, false)
                                           ^^
  ```

- Warning: `workflows/eager.nf:313:46`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      addNewMetaFromAttributes(it, meta_attributes, meta_attributes, false)
                                               ^^
  ```

- Warning: `workflows/eager.nf:320:20`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .map { meta_join, meta_bam, bam, bai, meta_fastq, fastqs ->
                     ^^^^^^^^^
  ```

- Warning: `workflows/eager.nf:355:38`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              addNewMetaFromAttributes(it, "id", "reference", false)
                                       ^^
  ```

- Warning: `workflows/eager.nf:359:42`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes(it, "reference", "reference", false)
                                           ^^
  ```

- Warning: `workflows/eager.nf:365:25`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .multiMap { ignore_meta, meta, bam, bai, meta2, mito_header ->
                          ^^^^^^^^^^^
  ```

- Warning: `workflows/eager.nf:365:49`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .multiMap { ignore_meta, meta, bam, bai, meta2, mito_header ->
                                                  ^^^
  ```

- Warning: `workflows/eager.nf:370:77`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          MTNUCRATIO(mtnucratio_input.bam, mtnucratio_input.mito_header.map { it[1] })
                                                                              ^^
  ```

- Warning: `workflows/eager.nf:371:79`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(MTNUCRATIO.out.json.collect { it[1] }.ifEmpty([]))
                                                                                ^^
  ```

- Warning: `workflows/eager.nf:410:73`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_multiqc_files = ch_multiqc_files.mix(ENDORSPY.out.json.collect { it[1] }.ifEmpty([]))
                                                                          ^^
  ```

- Warning: `workflows/eager.nf:417:57`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          PRESEQ_CCURVE(ch_reads_for_deduplication.map { [it[0], it[1]] })
                                                          ^^
  ```

- Warning: `workflows/eager.nf:417:64`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          PRESEQ_CCURVE(ch_reads_for_deduplication.map { [it[0], it[1]] })
                                                                 ^^
  ```

- Warning: `workflows/eager.nf:418:85`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(PRESEQ_CCURVE.out.c_curve.collect { it[1] }.ifEmpty([]))
                                                                                      ^^
  ```

- Warning: `workflows/eager.nf:421:59`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          PRESEQ_LCEXTRAP(ch_reads_for_deduplication.map { [it[0], it[1]] })
                                                            ^^
  ```

- Warning: `workflows/eager.nf:421:66`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          PRESEQ_LCEXTRAP(ch_reads_for_deduplication.map { [it[0], it[1]] })
                                                                   ^^
  ```

- Warning: `workflows/eager.nf:422:89`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(PRESEQ_LCEXTRAP.out.lc_extrap.collect { it[1] }.ifEmpty([]))
                                                                                          ^^
  ```

- Warning: `workflows/eager.nf:432:38`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              addNewMetaFromAttributes(it, "id", "reference", false)
                                       ^^
  ```

- Warning: `workflows/eager.nf:437:42`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  addNewMetaFromAttributes(it, "reference", "reference", false)
                                           ^^
  ```

- Warning: `workflows/eager.nf:443:20`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .map { ignore_meta, meta, bam, bai, meta2, bedtools_feature ->
                     ^^^^^^^^^^^
  ```

- Warning: `workflows/eager.nf:443:49`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .map { ignore_meta, meta, bam, bai, meta2, bedtools_feature ->
                                                  ^^^^^
  ```

- Warning: `workflows/eager.nf:446:23`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .branch { meta, bedtools_feature, bam, bai ->
                        ^^^^
  ```

- Warning: `workflows/eager.nf:446:47`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .branch { meta, bedtools_feature, bam, bai ->
                                                ^^^
  ```

- Warning: `workflows/eager.nf:446:52`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
              .branch { meta, bedtools_feature, bam, bai ->
                                                     ^^^
  ```

- Warning: `workflows/eager.nf:476:100`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_damagecalculation = REFERENCE_INDEXING.out.reference.multiMap { meta, fasta, fai, dict, index ->
                                                                                                     ^^^^
  ```

- Warning: `workflows/eager.nf:476:106`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
      ch_fasta_for_damagecalculation = REFERENCE_INDEXING.out.reference.multiMap { meta, fasta, fai, dict, index ->
                                                                                                           ^^^^^
  ```

- Warning: `workflows/eager.nf:483:84`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(CALCULATE_DAMAGE.out.mqc.collect { it[1] }.ifEmpty([]))
                                                                                     ^^
  ```

- Warning: `workflows/eager.nf:494:85`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(RUN_SEXDETERRMINE.out.mqc.collect { it[1] }.ifEmpty([]))
                                                                                      ^^
  ```

- Warning: `workflows/eager.nf:505:90`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(ESTIMATE_CONTAMINATION.out.mqc.collect { it[1] }.ifEmpty([]))
                                                                                           ^^
  ```

- Warning: `workflows/eager.nf:514:90`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(MANIPULATE_DAMAGE.out.flagstat.collect { it[1] }.ifEmpty([]))
                                                                                           ^^
  ```

- Warning: `workflows/eager.nf:520:94`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(MERGE_LIBRARIES_GENOTYPING.out.mqc.collect { it[1] }.ifEmpty([]))
                                                                                               ^^
  ```

- Warning: `workflows/eager.nf:531:102`: Parameter was not used -- prefix with `_` to suppress warning

  ```nextflow
          ch_reference_for_genotyping = REFERENCE_INDEXING.out.reference.map { meta, fasta, fai, dict, mapindex ->
                                                                                                       ^^^^^^^^
  ```

- Warning: `workflows/eager.nf:541:76`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(GENOTYPE.out.mqc.collect { it[1] }.ifEmpty([]))
                                                                             ^^
  ```
