# Nextflow lint results

- Generated: 2026-12-05T00:15:57.287898107Z
- Nextflow version: 26.11.0-edge
- Summary: 16 warnings

## :warning: Warnings

- Warning: `modules/local/tracy/assemble/main.nf:22:52`: Implicit closure parameter is deprecated, declare an explicit parameter instead

    ```nextflow
        def assembly_inputs = ab1_files.collect { "\"${it}\"" }.join(' ')
                                                       ^^
    ```

- Warning: `modules/nf-core/fastqc/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/nf-core/multiqc/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/nf-core/vuegen/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:44:5`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

    ```nextflow
        Channel.fromPath(input_samplesheet, checkIfExists: true).set { samplesheet_ch }
        ^^^^^^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:45:5`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

    ```nextflow
        Channel.fromPath(params.reference_fasta, checkIfExists: true).set { reference_fasta_ch }
        ^^^^^^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:46:5`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

    ```nextflow
        Channel.fromPath(params.data_dir, checkIfExists: true, type: 'dir').set { data_dir_ch }
        ^^^^^^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:56:9`: Variable was declared but not used

    ```nextflow
        def sample_tasks_ch = PREPARE_INPUTS.out.samples_tsv
            ^^^^^^^^^^^^^^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:67:12`: Parameter was not used -- prefix with `_` to suppress warning

    ```nextflow
        .map { reference_id, sample_id, ab1_file, reference_file ->
               ^^^^^^^^^^^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:80:16`: Parameter was not used -- prefix with `_` to suppress warning

    ```nextflow
            .map { sample_id, json_file -> json_file }
                   ^^^^^^^^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:103:24`: Implicit closure parameter is deprecated, declare an explicit parameter instead

    ```nextflow
                .findAll { it }
                           ^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:104:43`: Implicit closure parameter is deprecated, declare an explicit parameter instead

    ```nextflow
                .collect { staged_dir.resolve(it) }
                                              ^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:114:12`: Parameter was not used -- prefix with `_` to suppress warning

    ```nextflow
        .map { reference_id, assembly_group, sample_id_joined, ab1_files, reference_file ->
               ^^^^^^^^^^^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:154:80`: Implicit closure parameter is deprecated, declare an explicit parameter instead

    ```nextflow
            .filter { f -> ['.align1', '.align2', '.align3'].any { f.name.endsWith(it) } }
                                                                                   ^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:178:9`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

    ```nextflow
            Channel.value('directory'),
            ^^^^^^^
    ```

- Warning: `workflows/dsp_bulk_sangerseq.nf:180:9`: The use of `Channel` to access channel factories is deprecated -- use `channel` instead

    ```nextflow
            Channel.value(params.vuegen_report_type),
            ^^^^^^^
    ```
