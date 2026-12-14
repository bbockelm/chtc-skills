---
name: path-facility-run-gotchas
description: >-
  Symptom, cause and fix for failures seen on ap1.facility.path-cc.io, each
  with the cluster id where it happened. Read when a job is held, fails, or
  sits idle.
---

# Gotchas

| Symptom | Cause and fix |
|---|---|
| Exit 127, `command not found` in `.err` | Tool missing in the image. URL input or pixi; `path-facility-run` step 3 (1403790) |
| Exit 127 deep inside a build (`make ... Error 127`) | A third-party Makefile calls a missing tool. Add it with pixi; full local build in the image first (1404373, rsync) |
| `get_job_stderr` shows no error, `truncated: true` | Only the first 100 KB comes back. `create_output_download_url`, `curl \| tar x`, then grep for the error |
| Held: `local file ... does not exist` on output transfer | The job died before writing it; read `.err` for the real error (1403790) |
| Held: `remote object already exists` | OSDF does not overwrite. New name; update every node's input and `tar -xzf` (1404370) |
| Submit refused: event logs must be in the home directory | `log =` or the nodes log outside `logs_dir` (1396375) |
| Held: `lookup osg-htc.org ... server misbehaving` | DNS at one site. Exclude it (`sites_to_avoid`) and resubmit; `edit_job` cannot fix it (1399207) |
| GPU job: `CUDA error: named symbol not found` | Old driver. `gpu_runtime_floor` (1399748) |
| GPU job idle for hours | Every GPU is claimed. `analyze_job_match`, then wait (1397567) |
| Held right after `submit_job`, "Spooling input data files" | Waiting for `upload_job_input`. A custom `JobStatus == 5` watch fires on this; use event watches after the upload |
| Parallel multi-GB uploads fail with curl SSL errors | Upload one at a time, 100 MB parts (1397560) |
| A large sandbox download stops at ~195 MB | One file per fetch job, one download at a time |
| `query_history_db` errors: no htcondordb | No history mirror here (`history_db`). `get_job_stdout`/`get_job_stderr`, `query_job_epochs` |
| Held: Excessive CPU usage | More threads than `cpu_overuse` allows. Set `OMP_NUM_THREADS` to `request_cpus` |
