# Nextflow lint results

- Generated: 2026-12-10T00:17:30.437133+00:00
- Nextflow version: 26.11.0-edge
- Summary: 2 warnings

## :warning: Warnings

- Warning: `modules/nf-core/phyclone/run/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

    ```nextflow
        when:
        ^^^^^
    ```

- Warning: `modules/nf-core/phyclone/run/main.nf:39:9`: Variable was declared but not used

    ```nextflow
        def clusters_arg = clusters ? "--cluster-file ${clusters}" : ''
            ^^^^^^^^^^
    ```
