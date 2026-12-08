# Nextflow lint results

- Generated: 2026-12-08T00:14:56.060801610Z
- Nextflow version: 26.11.0-edge
- Summary: 4 errors, 24 warnings

## :x: Errors

- Error: `main.nf:18:1`: Module could not be parsed: '/home/runner/work/strict-syntax-health/strict-syntax-health/pipelines/popgenetics/workflows/popgenetics.nf'

    ```nextflow
    include { POPGENETICS  } from './workflows/popgenetics'
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    ```

- Error: `main.nf:41:5`: `POPGENETICS` is not defined

    ```nextflow
        POPGENETICS (
        ^^^^^^^^^^^
    ```

- Error: `main.nf:50:22`: `POPGENETICS` is not defined

    ```nextflow
        multiqc_report = POPGENETICS.out.multiqc_report // channel: /path/to/multiqc_report.html
                         ^^^^^^^^^^^
    ```

- Error: `workflows/popgenetics.nf:215:50`: Unexpected input: '+'

    ```nextflow
                                                     + (params.pca_plot_3d ? [ 'plot3d_pop', 'plot3d_cluster' ] : []),
                                                     ^
    ```


## :warning: Warnings

- Warning: `modules/local/collect_cv/main.nf:34:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/custom/treemixplot/main.nf:25:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/custom/treemixprep/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/custom/treemixselect/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/custom/treemixvalidate/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/optm/main.nf:22:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/plink_freq/main.nf:51:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/plot_pca/main.nf:25:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/popgen_report/main.nf:30:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/popmap_check/main.nf:41:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/popmap_from_fam/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/popmap_min_size_filter/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/qc_metrics/main.nf:29:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/qc_summary/main.nf:17:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/roh_summary/main.nf:33:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/local/treemix/main.nf:24:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/nf-core/admixture/main.nf:26:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/nf-core/multiqc/main.nf:20:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/nf-core/plink/extract/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/nf-core/plink/homozyg/main.nf:23:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/nf-core/plink/indeppairwise/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/nf-core/plink2/filter/main.nf:23:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/nf-core/plink2/makepgen/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```

- Warning: `modules/nf-core/plink2/pca/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^
    ```
