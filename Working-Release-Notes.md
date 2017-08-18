Breaking Changes
=================
* #70 - Corrected resources being moved under `job.interface` in 0.0.6. It should have been a top-level `job` member.
* #71 - Addition of `job.maintainer` object. Refactored `author*` within `job.maintainer`.
* #72 - Corrected plurality of `job.tag` and `interface.inputData.mediaType`
* #75 - Renamed `results_manifest.json` to `seed.output.manifest.json`
* #77 - Shortened the names of of fundamental members:
  * `job.interface.inputData` -> `job.interface.inputs`
  * `job.interface.outputData` -> `job.interface.outputs`
  * `job.errorMapping` -> `job.errors`
  * `job.interface.cmd` -> `job.interface.command`

Enhancements
=============
* #51 - Made `job.interface.inputData.files.mediaType` optional.
* #68 - Documented additional reserved resource `sharedMem`
* #73 - Example manifests are now validated against spec at build time.
* #74 - `job.resources` and `job.interface` are now optional.
* #82 - Root GitHub Pages index.html now points to newest release instead of master.

Clarification
==============
* #25 - Added glossary of Seed specific terms
* #78 - Defined resource defaults unspecified and minimal settings