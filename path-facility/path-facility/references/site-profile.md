---
name: path-facility-site-profile
description: >-
  Every value specific to this access point (paths, OSDF prefix, policy
  limits, GPU floor, sites to avoid) in one table. The only file a site
  edits when it copies these skills. Read it with the path-facility and path-facility-run skills.
---

# Site profile: ap1.facility.path-cc.io

The `path-facility` and `path-facility-run` skills name these keys instead of spelling the
values, so a site that copies the skills edits this file and nothing else.

`<user>` is the user name `whoami` reports. Nothing here is per person.

| Key | Value on this access point | How it was checked |
|---|---|---|
| `access_point` | `ap1.facility.path-cc.io` | MCP server instructions |
| `login` | None. Everything goes through the MCP tools or the REST API | MCP server instructions |
| `logs_dir` | `/home/<user>/`. Every `log =` and the DAGMan nodes log must be under it | Submit refused, `SUBMIT_REQUIREMENT_ULogsInHomeDir` (1396375, 1396376) |
| `osdf_prefix` | `osdf:///path-facility/data/<user>/` | Writes under `.../data/outputs/` worked (1404371) |
| `osdf_readable_locally` | No (403 without a token). Read through a fetch job | 2026-12 |
| `job_duration_attr` | `+JobDurationCategory = "Medium"` or `"Long"` on every non-DAGMan job | Submit refused without it |
| `gpu_types` | A100 40 GB, compute capability 8.0 (CUDA arch `ampere80`) | `query_pool`, 2026-12 |
| `gpu_runtime_floor` | `gpus_minimum_runtime = 12.9` | Driver 525 / CUDA 12.0 failed with `named symbol not found` (1399748) |
| `sites_to_avoid` | `FIU-PATH-EP` when OSDF DNS fails: `requirements = (TARGET.GLIDEIN_ResourceName =!= "FIU-PATH-EP")` | Held, `lookup osg-htc.org ... server misbehaving` (1399207) |
| `max_input_mb` | 5000 MB per job, then held. Users cannot change it | `get_access_point_policy`, 2026-12-13 |
| `max_job_starts` | 10, then held (code 26, subcode 100) | `get_access_point_policy`, 2026-12-13 |
| `cpu_overuse` | Held after an hour above 1.8 x `request_cpus` (vanilla) | `get_access_point_policy`, 2026-12-13 |
| `default_memory` | 500 MiB when `request_memory` is unset | `get_access_point_policy`, 2026-12-13 |
| `held_removed_after` | 30 days | `get_access_point_policy`, 2026-12-13 |
| `submit_limits` | Refused above 20000 jobs in one submit or 50000 queued; DAGs at most 1000 idle nodes | `get_access_point_policy`, 2026-12-13 |
| `history_db` | Not available. Use `query_job_epochs`, and `get_job_stdout`/`get_job_stderr` while the job is still queued (about 10 days) | `query_history_db` errors, 2026-12 |
| `sandbox_download` | One file per job; a single ~2 GB download stopped at ~195 MB | 2026-12 |
| `upload` | Multi-GB parallel uploads failed with curl SSL errors; 100 MB parts, one at a time | 1397560 |

## Adapting this to another access point

1. Run `get_access_point_policy` and replace every row it covers.
2. Submit one job that breaks each submit requirement it lists, with
   `dry_run` where the tool has it, and record the refusal text.
3. Replace `osdf_prefix` with the namespace your users write to.
4. Delete rows that do not apply. A wrong row is worse than a missing one.
