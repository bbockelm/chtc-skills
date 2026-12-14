---
name: path-facility-policies
description: >-
  What ap1.facility.path-cc.io does to jobs: holds, refusals, defaults and
  limits, from get_access_point_policy. Read when a job is held or a submit
  refused by a rule the user did not write.
---

# What the access point does to jobs

From `get_access_point_policy` on 2026-12-13. The values are rows of
`path-facility-site-profile`; this page says what each one does to a job.

| Condition | Result | Profile key |
|---|---|---|
| Input files total above the limit | Held; the user may not change the limit | `max_input_mb` |
| More job starts than the limit | Held, code 26 subcode 100 | `max_job_starts` |
| Vanilla job above the CPU factor for over an hour | Held, "Excessive CPU usage". Set `OMP_NUM_THREADS` and friends to `request_cpus` | `cpu_overuse` |
| Held too long | Removed | `held_removed_after` |
| No `request_memory` | The default | `default_memory` |
| `submit_job` with `upload_job_input` pending | Held "Spooling input data files" until the upload | |
| OSDF transfer | The `PelicanRetry` transform adds retries | |
| Too many jobs in one submit, or queued | Refused | `submit_limits` |
| DAG | Idle nodes capped per workflow | `submit_limits` |
| `log =` outside the home directory | Refused at submit | `logs_dir` |
| Non-DAGMan job without a duration category | Refused at submit | `job_duration_attr` |

Past attempts: `history_db` in the profile says which tools work here.
