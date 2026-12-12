# Nextflow lint results

- Generated: 2026-12-12T00:19:51.022695+00:00
- Nextflow version: 26.11.0-edge
- Summary: 2 warnings

## :warning: Warnings

- Warning: `modules/nf-core/bullseye/glm/main.nf:18:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^^
  ```

- Warning: `modules/nf-core/bullseye/glm/main.nf:23:5`: Variable was declared but not used

  ```nextflow
      args   = task.ext.args   ?: ''
      ^^^^^^^^^^
  ```
