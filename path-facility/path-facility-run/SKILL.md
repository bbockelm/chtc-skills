---
name: path-facility-run
description: >-
  Take a user's work to finished, fetched results on the PATh Facility access
  point ap1.facility.path-cc.io: code and environment into a container, data
  onto OSDF, a smoke run, the DAG or job, watches and follow-up, fetching
  outputs back. Use for "run this on PATh" or "on OSG", a new campaign, a resubmit, a
  status check on running work, or pulling results. Load the path-facility skill first:
  its hard rules apply to every step.
field_reports: golang-htcondor#1374 (Preshanth Jagannathan)
metadata:
  version: "1.0"
  system: ap1
  facility: path
  scheduler: htcondor
  checked: "2026-12-13"
---

# Run a user's work on ap1

The path is always the same: understand the work, get the **code** and its
**environment** into the job, put the **data** on OSDF, prove it with a
**smoke** node, submit the **DAG**, **watch** it, **fetch** the results and
record them. Load the `path-facility` skill first. Site values (`logs_dir`,
`osdf_prefix`, ...) are in `path-facility-site-profile`.

## 1. Find out what the work is

Read the user's run notes, the code and the previous run directory before
asking. Answer from them:

| Question | Where the answer usually is |
|---|---|
| Entry command; does it end by itself? | The run script in the previous run directory |
| What does it call (git, python, curl, compilers)? | The script itself, line by line |
| GPU? Which CUDA arch? | `gpu_types` in the profile |
| Inputs and outputs: size, where now? | Run directory; OSDF names in the run notes |
| Runtime of one task | The previous run's wall time |
| How many tasks, which seeds or rows? | The manifest in the run directory |

Ask the user only what none of these settle, one plain question.

## 2. Code: a tarball or a build node

| The code is | Do this |
|---|---|
| Scripts plus small files | One inputs tarball staged to OSDF (`stage-to-osdf.sub`) |
| A git repository that needs a compile | A BUILD node that clones a pinned commit and writes a runtime tarball to OSDF (`dag-build-tasks.dag`) |
| A compiled runtime that already exists | Its OSDF URL in `transfer_input_files` |
| A Python package | Code tarball = commit plus a diff of uncommitted changes, pip install pinned inside `python:3.12-slim` |

Pin commits and image tags. Record the commit in the run directory.

## 3. Environment: what the image really has

1. List every command the job script runs.
2. `podman run --rm <image> sh -c 'for c in <cmds>; do command -v $c || echo MISSING $c; done'`.
3. Each MISSING tool: a URL input (pixi:
   `https://github.com/prefix-dev/pixi/releases/latest/download/pixi-x86_64-unknown-linux-musl.tar.gz`,
   holds a bare `pixi`), or install it with pixi or conda inside the job. No
   apt-get: jobs are not root.
4. Run the script in that image locally, non-root, in a scratch directory
   laid out like the job sandbox (same inputs, same `arguments`). Builds run
   to the end: third-party Makefiles call tools the script never names
   (Pythia8 install called rsync, 1404373, failed after 904 s).

## 4. Data in, results out

| Size | Use |
|---|---|
| Under 100 KB in total | `upload_job_input` after `submit_job`, plain text (not base64) |
| One file up to ~100 MB | `create_input_upload_url` and `curl -T`, one at a time |
| Larger | 100 MB parts and a sha256 list, uploaded one at a time, joined and checked in the job |
| Shared by many jobs | A staging job writes it to OSDF once (`stage-to-osdf.sub`) |
| A changed file already on OSDF | A new name (OSDF never overwrites); repack on a worker from the old URL |

Results go to OSDF with `transfer_output_remaps`, small summaries back to the
sandbox. Keep the old local file as `X_<old cluster>` before editing it.

## 5. Smoke first

Every campaign has a one-task SMOKE node between BUILD and the other tasks.
The tasks start only if the smoke exits 0. When a node's memory or disk is a
guess, say so in the run notes and read the smoke's real usage (`get_job`:
`MemoryUsage`, `DiskUsage`) before the next campaign.

## 6. Many tasks: one DAG

- One DAG per campaign, inline SUBMIT-DESCRIPTIONs, one node per task with
  its seed or row in `VARS`, and `RETRY` on each task node.
- Never `queue N` inside a node: one failed proc fails the node, DAGMan
  removes the rest, and a retry or the rescue DAG runs them all again. For
  thousands of tasks, have a node write the task lines to a `.dag` file and
  run it as a SUBDAG.
- Dataset, train and audit steps chain in the same DAG.
- Each task writes its own output name (row or seed in the name), so a retry
  never overwrites another.

## 7. Check, show, submit

1. `submit_dag` with `dry_run: true` and the `append` from `dag-append.txt`.
   No errors; read every note.
2. Show the user: nodes, procs, CPU, memory, GPU, disk, images, OSDF outputs,
   what is untested.
3. Submit on their go.

## 8. Follow up (do not skip)

Right after submit, in the same turn:

1. `watch_jobs` with `event: held` and `event: failed`, constraint
   `DAGManJobId == <dag>` (single jobs: `ClusterId == <c>`),
   `ttl_seconds = 604800`.
2. Run notes: DAG id, node clusters, OSDF names, watch ids, untested parts.
3. About 10 minutes later: `aggregate_jobs` grouped by
   `DAGNodeName, JobStatus`, constraint `ClusterId >= <dag>`; then
   `get_job_stderr` of the first node to see that setup got through.

Every later status check:

- `check_watches` and the `aggregate_jobs` count. Watches have vanished
  before; the queue is the truth.
- Never poll `query_jobs` in a loop; `check_watches` with `wait_seconds` 30
  to 45.
- Report per node: status, counts, wall time, host. Held or failed: cluster,
  node, exit code, wall time, host, `HoldReason`, first error line of stderr.
  Then the fix, then ask before resubmitting.

## 9. Fetch and record

1. A fetch job per OSDF file (`fetch-from-osdf.sub`).
2. Per proc: `create_output_download_url`, `curl` into
   `<run dir>/results/<campaign>/p<N>/`, and log `p<N> ok=1 <file>`.
3. `tar -tzf` or sha256 on each file before using it.
4. Record the run directory and the numbers in the run notes.

## Reference skills

- `path-facility-run-gotchas`: symptoms, causes and fixes seen on this access point.
- `path-facility-templates`: the submit files and DAG named above.
