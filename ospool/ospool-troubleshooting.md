---
name: ospool-troubleshooting
description: Use when an ap40 job is held, exits nonzero, sits idle, or a submit is refused — OSPool-specific symptoms, their causes, and the fix for each.
sources:
  - user-documentation:documentation/htc_workloads/workload_planning/jobdurationcategory.md
  - user-documentation:documentation/htc_workloads/managing_data/osdf.md
field_reports: golang-htcondor#1374
upstream_reviewed: 2026-12-14
---

# Troubleshooting on ap40

The generic causes (missing inputs, memory or disk over the request) are in
`doc_guide` topic `troubleshooting`. These are the ones the OSPool adds.

| Symptom | Cause and fix |
| --- | --- |
| Exit 127, `command not found` in stderr | The image lacks the tool. Bring it in as a URL input or install it in user space; check the image locally first (`ospool-run`) |
| Exit 127 inside a build (`make: ... Error 127`) | A build script calls a tool the image lacks. Run the whole build locally in the image as non-root |
| Held: "remote object already exists" | The `osdf:///` output name is taken; OSDF does not overwrite. New name, and update every job that reads it |
| Held: "local file ... does not exist" on output | The program died before writing it. The real error is in stderr |
| Jobs read an old version of an input | OSDF cached the old object under that name. Stage the new one under a new name |
| Held at 20 or 40 hours | Over the `JobDurationCategory` maximum. Split the work or checkpoint before resubmitting; do not release it unchanged |
| Held: "Excessive CPU usage", or far slower than expected | More threads than cores requested. Set `OMP_NUM_THREADS` (and MKL, OpenBLAS, numba equivalents) to `request_cpus` |
| Held: a DNS or lookup error naming one site | That site, not the job. Exclude it: `requirements = (TARGET.GLIDEIN_ResourceName =!= "<site>")`, then resubmit |
| GPU job: `CUDA error: named symbol not found` | The site's driver is older than the container's CUDA. Set `gpus_minimum_runtime` |
| GPU job idle for hours | Every matching GPU is busy. `analyze_job_match`, then wait or relax `gpus_minimum_capability` / `gpus_minimum_memory` |
| `NumJobStarts` above 1 | Evicted and restarted elsewhere; normal here. The job must restart cleanly or checkpoint |
| `get_job_stderr` shows no error and `truncated: true` | Only the first 100 KB comes back. `create_output_download_url`, then search the whole file |
| Held right after `submit_job`: "Spooling input data files" | Waiting for `upload_job_input`. Upload and it continues |
| Submit refused by a requirement the user did not write | `get_access_point_policy` lists them; fix what the message names |

To find the site a job ran at, project `MachineAttrGLIDEIN_ResourceName0` with
`query_job_archive` or `get_job`.

## Related skills

`ospool-overview`, `ospool-run`
