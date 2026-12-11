# Nextflow lint results

- Generated: 2026-12-11T00:15:00.149606404Z
- Nextflow version: 26.11.0-edge
- Summary: 194 warnings

## :warning: Warnings

- Warning: `main.nf:171:74`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      callers = params.peakcaller ? params.peakcaller.split(',').collect { it.trim().toLowerCase() } : ['seacr']
                                                                           ^^
  ```

- Warning: `main.nf:181:29`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          params.blacklist ? (Channel.from(file(params.blacklist, checkIfExists: true))) : Channel.empty(),
                              ^^^^^^^
  ```

- Warning: `main.nf:181:90`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          params.blacklist ? (Channel.from(file(params.blacklist, checkIfExists: true))) : Channel.empty(),
                                                                                           ^^^^^^^
  ```

- Warning: `modules/local/for_patch/bedtools/sort/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/for_patch/deeptools/bamcoverage/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/for_patch/samtools/view/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/gtf2bed.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/linux/awk.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/linux/awk_script.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/linux/cut.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/linux/sort.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/peak_counts.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/peak_frip.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/python/find_unique_reads.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/python/frag_len_hist.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/python/igv_session.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/python/igv_session.nf:33:36`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          file_list = beds.collect { it.toString() }.sort()
                                     ^^
  ```

- Warning: `modules/local/python/igv_session.nf:34:47`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          file_list += secondary_beds.collect { it.toString() }.sort()
                                                ^^
  ```

- Warning: `modules/local/python/igv_session.nf:35:39`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          file_list += bigwig.collect { it.toString() }.sort()
                                        ^^
  ```

- Warning: `modules/local/python/igv_session.nf:38:64`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          file_list = (bigwig + secondary_beds + beds).collect { it.toString() }.sort()
                                                                 ^^
  ```

- Warning: `modules/local/python/merge_sample_metadata.nf:16:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/python/peak_reprod.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/local/samtools_custom_view.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bedtools/bamtobed/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bedtools/complement/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bedtools/genomecov/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bedtools/intersect/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bedtools/merge/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bowtie2/align/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/bowtie2/build/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/cat/fastq/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/cat/fastq/main.nf:21:9`: Variable was declared but not used

  ```nextflow
      def args = task.ext.args ?: ''
          ^^^^
  ```

- Warning: `modules/nf-core/cat/fastq/main.nf:23:59`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      def readList = reads instanceof List ? reads.collect{ it.toString() } : [reads.toString()]
                                                            ^^
  ```

- Warning: `modules/nf-core/cat/fastq/main.nf:54:59`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      def readList = reads instanceof List ? reads.collect{ it.toString() } : [reads.toString()]
                                                            ^^
  ```

- Warning: `modules/nf-core/custom/getchromsizes/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/custom/getchromsizes/main.nf:23:9`: Variable was declared but not used

  ```nextflow
      def args = task.ext.args ?: ''
          ^^^^
  ```

- Warning: `modules/nf-core/deeptools/computematrix/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/deeptools/multibamsummary/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/deeptools/plotcorrelation/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/deeptools/plotfingerprint/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/deeptools/plotheatmap/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/deeptools/plotpca/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/fastqc/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/gunzip/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/gunzip/main.nf:43:9`: Variable was declared but not used

  ```nextflow
      def args = task.ext.args ?: ''
          ^^^^
  ```

- Warning: `modules/nf-core/macs2/callpeak/main.nf:23:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/macs2/callpeak/main.nf:33:40`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          def id = args_list.findIndexOf{it=='--format'}
                                         ^^
  ```

- Warning: `modules/nf-core/multiqc/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/picard/markduplicates/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/preseq/lcextrap/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/faidx/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/flagstat/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/flagstat/main.nf:21:9`: Variable was declared but not used

  ```nextflow
      def args = task.ext.args ?: ''
          ^^^^
  ```

- Warning: `modules/nf-core/samtools/idxstats/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/idxstats/main.nf:21:9`: Variable was declared but not used

  ```nextflow
      def args = task.ext.args ?: ''
          ^^^^
  ```

- Warning: `modules/nf-core/samtools/index/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/sort/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/stats/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/samtools/stats/main.nf:22:9`: Variable was declared but not used

  ```nextflow
      def args = task.ext.args ?: ''
          ^^^^
  ```

- Warning: `modules/nf-core/samtools/view/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/seacr/callpeak/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/tabix/bgziptabix/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/trimgalore/main.nf:25:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/ucsc/bedclip/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/ucsc/bedclip/main.nf:23:9`: Variable was declared but not used

  ```nextflow
      def args = task.ext.args ?: ''
          ^^^^
  ```

- Warning: `modules/nf-core/ucsc/bedgraphtobigwig/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `modules/nf-core/ucsc/bedgraphtobigwig/main.nf:23:9`: Variable was declared but not used

  ```nextflow
      def args = task.ext.args ?: ''
          ^^^^
  ```

- Warning: `modules/nf-core/untar/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^
  ```

- Warning: `subworkflows/local/align_bowtie2.nf:19:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/align_bowtie2.nf:24:34`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_index = index.map { [[id: it.baseName], it] }
                                   ^^
  ```

- Warning: `subworkflows/local/align_bowtie2.nf:24:48`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_index = index.map { [[id: it.baseName], it] }
                                                 ^^
  ```

- Warning: `subworkflows/local/align_bowtie2.nf:27:28`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_index.collect { it[1] },
                             ^^
  ```

- Warning: `subworkflows/local/align_bowtie2.nf:36:50`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_spikein_index = spikein_index.map { [[id: it.baseName], it] }
                                                   ^^
  ```

- Warning: `subworkflows/local/align_bowtie2.nf:36:64`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_spikein_index = spikein_index.map { [[id: it.baseName], it] }
                                                                 ^^
  ```

- Warning: `subworkflows/local/align_bowtie2.nf:39:36`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_spikein_index.collect { it[1] },
                                     ^^
  ```

- Warning: `subworkflows/local/consensus_peaks.nf:14:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/deduplicate_linear.nf:23:14`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_bam = Channel.empty()
               ^^^^^^^
  ```

- Warning: `subworkflows/local/deduplicate_linear.nf:24:18`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_metrics = Channel.empty()
                   ^^^^^^^
  ```

- Warning: `subworkflows/local/deduplicate_linear.nf:25:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/deduplicate_linear.nf:26:28`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_linear_duplicates = Channel.empty()
                             ^^^^^^^
  ```

- Warning: `subworkflows/local/deeptools_qc.nf:17:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/extract_fragments.nf:15:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/extract_metadata_awk.nf:15:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/extract_metadata_awk.nf:16:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_metadata = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/fastqc_trimgalore.nf:15:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/fastqc_trimgalore.nf:17:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      fastqc_html = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/fastqc_trimgalore.nf:18:18`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      fastqc_zip = Channel.empty()
                   ^^^^^^^
  ```

- Warning: `subworkflows/local/fastqc_trimgalore.nf:24:17`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      trim_html = Channel.empty()
                  ^^^^^^^
  ```

- Warning: `subworkflows/local/fastqc_trimgalore.nf:25:16`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      trim_zip = Channel.empty()
                 ^^^^^^^
  ```

- Warning: `subworkflows/local/fastqc_trimgalore.nf:26:16`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      trim_log = Channel.empty()
                 ^^^^^^^
  ```

- Warning: `subworkflows/local/fastqc_trimgalore.nf:27:17`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      trim_json = Channel.empty()
                  ^^^^^^^
  ```

- Warning: `subworkflows/local/mark_duplicates_picard.nf:18:14`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_bam = Channel.empty()
               ^^^^^^^
  ```

- Warning: `subworkflows/local/mark_duplicates_picard.nf:19:14`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_bai = Channel.empty()
               ^^^^^^^
  ```

- Warning: `subworkflows/local/mark_duplicates_picard.nf:20:18`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_metrics = Channel.empty()
                   ^^^^^^^
  ```

- Warning: `subworkflows/local/mark_duplicates_picard.nf:21:16`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_stats = Channel.empty()
                 ^^^^^^^
  ```

- Warning: `subworkflows/local/mark_duplicates_picard.nf:22:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_flagstat = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/mark_duplicates_picard.nf:23:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_idxstats = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/mark_duplicates_picard.nf:24:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/peak_qc.nf:28:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:30:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:31:24`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_spikein_fasta = Channel.empty()
                         ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:41:20`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          ch_fasta = Channel.from(file(params.fasta)).map { row -> [[id: "fasta"], row] }
                     ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:53:32`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
              ch_spikein_fasta = Channel.from(file(params.spikein_fasta)).map { row -> [[id: "spikein_fasta"], row] }
                                 ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:61:14`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_gtf = Channel.empty()
               ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:63:61`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_gtf = GUNZIP_GTF([[:], params.gtf]).gunzip.map { it[1] }
                                                              ^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:67:18`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
          ch_gtf = Channel.from(file(params.gtf))
                   ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:70:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_gene_bed = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:76:75`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_gene_bed = GUNZIP_BED([[:], params.gene_bed]).gunzip.map { it[1] }
                                                                            ^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:80:27`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
              ch_gene_bed = Channel.from(file(params.gene_bed))
                            ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:128:62`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_chrom_sizes = TARGET_CHROMSIZES(ch_fasta).sizes.map { it[1] }
                                                               ^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:134:79`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      ch_spikein_chrom_sizes = SPIKEIN_CHROMSIZES(ch_spikein_fasta).sizes.map { it[1] }
                                                                                ^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:139:20`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_bt2_index = Channel.empty()
                     ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:140:28`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_bt2_spikein_index = Channel.empty()
                             ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_genome.nf:174:33`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_genome_include_regions = Channel.empty()
                                  ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_peakcalling.nf:21:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_peakcalling.nf:22:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_bedgraph = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/prepare_peakcalling.nf:42:49`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  def denominator = row[3].find { it.key == "bt2_total_aligned" }?.value.toInteger()
                                                  ^^
  ```

- Warning: `subworkflows/local/prepare_peakcalling.nf:77:25`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  .map { [it[0].id, it[0].group, it[2]] }
                          ^^
  ```

- Warning: `subworkflows/local/prepare_peakcalling.nf:77:35`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  .map { [it[0].id, it[0].group, it[2]] }
                                    ^^
  ```

- Warning: `subworkflows/local/prepare_peakcalling.nf:77:48`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  .map { [it[0].id, it[0].group, it[2]] }
                                                 ^^
  ```

- Warning: `subworkflows/local/prepare_peakcalling.nf:157:25`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  .map { [it[0].id, it[0].group, it[3]] }
                          ^^
  ```

- Warning: `subworkflows/local/prepare_peakcalling.nf:157:35`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  .map { [it[0].id, it[0].group, it[3]] }
                                    ^^
  ```

- Warning: `subworkflows/local/prepare_peakcalling.nf:157:48`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  .map { [it[0].id, it[0].group, it[3]] }
                                                 ^^
  ```

- Warning: `subworkflows/local/samtools_view_sort_stats.nf:17:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/local/utils_nfcore_cutandrun_pipeline/main.nf:192:46`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      def referenced_controls = rows.collect { it[0].control_group }.findAll { it } as Set
                                               ^^
  ```

- Warning: `subworkflows/local/utils_nfcore_cutandrun_pipeline/main.nf:192:78`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      def referenced_controls = rows.collect { it[0].control_group }.findAll { it } as Set
                                                                               ^^
  ```

- Warning: `subworkflows/nf-core/bam_sort_stats_samtools/main.nf:16:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `subworkflows/nf-core/bam_stats_samtools/main.nf:15:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_versions = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:98:23`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      def ch_versions = Channel.empty()
                        ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:99:28`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      def ch_multiqc_files = Channel.empty()
                             ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:154:92`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(FASTQC_TRIMGALORE.out.fastqc_zip.collect { it[1] }.ifEmpty([]))
                                                                                             ^^
  ```

- Warning: `workflows/cutandrun.nf:155:90`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(FASTQC_TRIMGALORE.out.trim_zip.collect { it[1] }.ifEmpty([]))
                                                                                           ^^
  ```

- Warning: `workflows/cutandrun.nf:156:91`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(FASTQC_TRIMGALORE.out.trim_json.collect { it[1] }.ifEmpty([]))
                                                                                            ^^
  ```

- Warning: `workflows/cutandrun.nf:164:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_orig_bam = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:165:27`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_orig_spikein_bam = Channel.empty()
                            ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:166:22`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_bowtie2_log = Channel.empty()
                       ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:167:30`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_bowtie2_spikein_log = Channel.empty()
                               ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:168:23`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_samtools_bam = Channel.empty()
                        ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:169:23`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_samtools_bai = Channel.empty()
                        ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:170:28`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_samtools_flagstat = Channel.empty()
                             ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:171:31`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_samtools_spikein_bam = Channel.empty()
                                ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:172:31`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_samtools_spikein_bai = Channel.empty()
                                ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:173:33`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_samtools_spikein_stats = Channel.empty()
                                  ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:174:36`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_samtools_spikein_flagstat = Channel.empty()
                                     ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:175:36`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_samtools_spikein_idxstats = Channel.empty()
                                     ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:200:87`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_multiqc_files = ch_multiqc_files.mix(ALIGN_BOWTIE2.out.stats.collect { it[1] }.ifEmpty([]))
                                                                                        ^^
  ```

- Warning: `workflows/cutandrun.nf:201:90`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_multiqc_files = ch_multiqc_files.mix(ALIGN_BOWTIE2.out.idxstats.collect { it[1] }.ifEmpty([]))
                                                                                           ^^
  ```

- Warning: `workflows/cutandrun.nf:210:30`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_metadata_bt2_target = Channel.empty()
                               ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:211:31`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_metadata_bt2_spikein = Channel.empty()
                                ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:243:58`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              PREPARE_GENOME.out.allowed_regions.collect { it[1] }.ifEmpty([]),
                                                           ^^
  ```

- Warning: `workflows/cutandrun.nf:251:82`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(FILTER_READS.out.stats.collect { it[1] }.ifEmpty([]))
                                                                                   ^^
  ```

- Warning: `workflows/cutandrun.nf:252:85`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(FILTER_READS.out.idxstats.collect { it[1] }.ifEmpty([]))
                                                                                      ^^
  ```

- Warning: `workflows/cutandrun.nf:265:89`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(PRESEQ_LCEXTRAP.out.lc_extrap.collect { it[1] }.ifEmpty([]))
                                                                                          ^^
  ```

- Warning: `workflows/cutandrun.nf:271:33`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_markduplicates_metrics = Channel.empty()
                                  ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:286:92`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(MARK_DUPLICATES_PICARD.out.stats.collect { it[1] }.ifEmpty([]))
                                                                                             ^^
  ```

- Warning: `workflows/cutandrun.nf:287:95`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(MARK_DUPLICATES_PICARD.out.idxstats.collect { it[1] }.ifEmpty([]))
                                                                                                ^^
  ```

- Warning: `workflows/cutandrun.nf:308:88`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(DEDUPLICATE_PICARD.out.stats.collect { it[1] }.ifEmpty([]))
                                                                                         ^^
  ```

- Warning: `workflows/cutandrun.nf:309:91`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(DEDUPLICATE_PICARD.out.idxstats.collect { it[1] }.ifEmpty([]))
                                                                                            ^^
  ```

- Warning: `workflows/cutandrun.nf:317:37`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_metadata_picard_duplicates = Channel.empty()
                                      ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:333:25`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_linear_metrics = Channel.empty()
                          ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:347:88`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(DEDUPLICATE_LINEAR.out.stats.collect { it[1] }.ifEmpty([]))
                                                                                         ^^
  ```

- Warning: `workflows/cutandrun.nf:348:91`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(DEDUPLICATE_LINEAR.out.idxstats.collect { it[1] }.ifEmpty([]))
                                                                                            ^^
  ```

- Warning: `workflows/cutandrun.nf:349:101`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(DEDUPLICATE_LINEAR.out.linear_metrics_mqc.collect { it[1] }.ifEmpty([]))
                                                                                                      ^^
  ```

- Warning: `workflows/cutandrun.nf:352:19`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_bedgraph = Channel.empty()
                    ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:353:17`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_bigwig = Channel.empty()
                  ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:354:22`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_seacr_peaks = Channel.empty()
                       ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:355:22`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_macs2_peaks = Channel.empty()
                       ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:356:24`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_peaks_primary = Channel.empty()
                         ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:357:26`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_peaks_secondary = Channel.empty()
                           ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:358:24`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_peaks_summits = Channel.empty()
                         ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:359:26`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_consensus_peaks = Channel.empty()
                           ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:360:33`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      ch_consensus_peaks_unfilt = Channel.empty()
                                  ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:595:48`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  PREPARE_GENOME.out.fasta.map { it[1] },
                                                 ^^
  ```

- Warning: `workflows/cutandrun.nf:596:54`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  PREPARE_GENOME.out.fasta_index.map { it[1] },
                                                       ^^
  ```

- Warning: `workflows/cutandrun.nf:598:44`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  ch_peaks_primary.collect { it[1] }.filter { it -> it.size() > 1 }.ifEmpty([]),
                                             ^^
  ```

- Warning: `workflows/cutandrun.nf:599:46`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  ch_peaks_secondary.collect { it[1] }.filter { it -> it.size() > 1 }.ifEmpty([]),
                                               ^^
  ```

- Warning: `workflows/cutandrun.nf:600:37`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  ch_bigwig.collect { it[1] }.ifEmpty([]),
                                      ^^
  ```

- Warning: `workflows/cutandrun.nf:611:27`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                  .filter { it[0].is_control == false }
                            ^^
  ```

- Warning: `workflows/cutandrun.nf:686:44`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      ch_bigwig_no_igg.map { it[1] }.toSortedList().map { [[id: 'all_genes'], it] },
                                             ^^
  ```

- Warning: `workflows/cutandrun.nf:686:93`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
                      ch_bigwig_no_igg.map { it[1] }.toSortedList().map { [[id: 'all_genes'], it] },
                                                                                              ^^
  ```

- Warning: `workflows/cutandrun.nf:709:99`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_multiqc_files = ch_multiqc_files.mix(DEEPTOOLS_QC.out.correlation_matrix.collect { it[1] }.ifEmpty([]))
                                                                                                    ^^
  ```

- Warning: `workflows/cutandrun.nf:710:89`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_multiqc_files = ch_multiqc_files.mix(DEEPTOOLS_QC.out.pca_data.collect { it[1] }.ifEmpty([]))
                                                                                          ^^
  ```

- Warning: `workflows/cutandrun.nf:711:99`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_multiqc_files = ch_multiqc_files.mix(DEEPTOOLS_QC.out.fingerprint_matrix.collect { it[1] }.ifEmpty([]))
                                                                                                    ^^
  ```

- Warning: `workflows/cutandrun.nf:755:92`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_multiqc_files = ch_multiqc_files.mix(PEAK_QC.out.primary_frip_mqc.collect { it[1] }.ifEmpty([]))
                                                                                             ^^
  ```

- Warning: `workflows/cutandrun.nf:756:93`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_multiqc_files = ch_multiqc_files.mix(PEAK_QC.out.primary_count_mqc.collect { it[1] }.ifEmpty([]))
                                                                                              ^^
  ```

- Warning: `workflows/cutandrun.nf:757:95`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_multiqc_files = ch_multiqc_files.mix(PEAK_QC.out.consensus_count_mqc.collect { it[1] }.ifEmpty([]))
                                                                                                ^^
  ```

- Warning: `workflows/cutandrun.nf:758:91`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
              ch_multiqc_files = ch_multiqc_files.mix(PEAK_QC.out.reprod_perc_mqc.collect { it[1] }.ifEmpty([]))
                                                                                            ^^
  ```

- Warning: `workflows/cutandrun.nf:803:90`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(FRAG_LEN_HIST.out.frag_len_mqc.collect { it[1] }.ifEmpty([]))
                                                                                           ^^
  ```

- Warning: `workflows/cutandrun.nf:807:22`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      multiqc_report = Channel.empty()
                       ^^^^^^^
  ```

- Warning: `workflows/cutandrun.nf:809:74`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(ch_bowtie2_log.collect { it[1] }.ifEmpty([]))
                                                                           ^^
  ```

- Warning: `workflows/cutandrun.nf:810:82`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(ch_bowtie2_spikein_log.collect { it[1] }.ifEmpty([]))
                                                                                   ^^
  ```

- Warning: `workflows/cutandrun.nf:811:80`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(ch_samtools_flagstat.collect { it[1] }.ifEmpty([]))
                                                                                 ^^
  ```

- Warning: `workflows/cutandrun.nf:812:85`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
          ch_multiqc_files = ch_multiqc_files.mix(ch_markduplicates_metrics.collect { it[1] }.ifEmpty([]))
                                                                                      ^^
  ```

- Warning: `workflows/cutandrun.nf:918:98`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

  ```nextflow
      return ch_versions.unique().map { version -> processVersionsFromYAML(version) }.unique().mix(Channel.of(workflowVersionToYAML()))
                                                                                                   ^^^^^^^
  ```
