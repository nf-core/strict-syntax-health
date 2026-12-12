# Nextflow lint results

- Generated: 2026-12-12T00:19:51.030583+00:00
- Nextflow version: 26.11.0-edge
- Summary: 2 warnings

## :warning: Warnings

- Warning: `modules/nf-core/cnvkit/batch/main.nf:30:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^^
  ```

- Warning: `modules/nf-core/cnvkit/batch/main.nf:109:95`: Implicit closure parameter is deprecated, declare an explicit parameter instead

  ```nextflow
      def coverage_samples = ([sample] + (reference_exists ? [] : normals)).findAll().collect { it.BaseName }.unique()
                                                                                                ^^^^^^^^^^
  ```
