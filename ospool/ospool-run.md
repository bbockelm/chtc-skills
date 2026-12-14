---
name: ospool-run
description: Use to take a user's work on ap40 from code to fetched results — packing code and environment, staging data to OSDF, a smoke run, the DAG, watches, and pulling outputs back — and for resubmits and status checks on a running campaign.
sources:
  - user-documentation:documentation/htc_workloads/managing_data/osdf.md
  - user-documentation:documentation/htc_workloads/workload_planning/preparing-to-scale-up.md
  - user-documentation:documentation/htc_workloads/automated_workflows/dagman-workflows.md
field_reports: golang-htcondor#1374
upstream_reviewed: 2026-12-14
---

# Running a campaign on ap40

Read `ospool-overview` first; its rules apply to every step. `<user>` is the
name `whoami` reports, and `<osdf>` below is `osdf:///ospool/ap40/data/<user>`.

## 1. Find out what the work is

Read the user's notes, the code and any previous run before asking. Settle:
the entry command and whether it ends by itself; every program it calls;
GPU or not; input and output sizes; the runtime of one task; how many tasks.
Ask only what none of these answer.

## 2. Code and environment

| The code is | Do this |
| --- | --- |
| Scripts and small files | One inputs tarball, staged to OSDF |
| A repository that needs compiling | A BUILD node that compiles a pinned commit and writes a runtime tarball to OSDF |
| A Python package | Its commit plus a diff of local changes, pip-installed inside a pinned image |

Pin commits and image tags. Then check the image has every command the
script runs, locally and as a non-root user:

    podman run --rm --user 1000 <image> sh -c 'for c in curl git python3; do command -v $c || echo MISSING $c; done'

Bring a missing tool in as a URL in `transfer_input_files`, or install it in
user space inside the job (pip `--user`, pixi, micromamba). A job that builds
software gets a full local build in the image first: Makefiles call tools the
script never names.

## 3. Data in, results out

| Size | Route |
| --- | --- |
| Under 100 KB in total | `upload_job_input` after `submit_job` |
| One file up to about 100 MB | `create_input_upload_url`, then `curl -T` |
| Larger | ~100 MB parts with a sha256 list, uploaded one at a time, joined and checked in the job |
| Read by many jobs | Staged to OSDF once (template below) |
| A changed file already on OSDF | Staged again under a new name |

Parallel multi-GB uploads have failed with TLS errors; upload one at a time.
Results go to OSDF with `transfer_output_remaps`; small summaries come back in
the sandbox.

## 4. Smoke, then one node per task

A campaign is one DAG: BUILD (when there is something to build), SMOKE (one
task of the real work), then one node per remaining task, each a child of
SMOKE. The tasks start only if the smoke succeeds. Read the smoke's
`MemoryUsage` and `DiskUsage` with `get_job` and size the tasks from them.

Keep one job per node, never `queue N` inside a node: one failed proc fails
the whole node, DAGMan removes the rest, and `RETRY` or the rescue DAG runs
them all again. With a node per task, `RETRY 2` on each task and the rescue
DAG redo only what failed. For thousands of tasks, have a node write the
task lines to a `.dag` file and run it as a SUBDAG.

## 5. Check, show, submit

1. `submit_dag` with `dry_run: true`. No errors; read every note.
2. Show the user nodes, procs, CPU, memory, GPU, disk, images, OSDF outputs,
   and what is untested.
3. Submit on their go.

## 6. Follow up

Right after submitting:

1. `watch_jobs` with `event: "held"` and with `event: "failed"`, constraint
   `DAGManJobId == <dag>` (a single job: `ClusterId == <c>`).
2. About 10 minutes later, `aggregate_jobs` grouped by `DAGNodeName,
   JobStatus`, then `get_job_stderr` on the first node to see setup got
   through.

On every later check, `check_watches` and the `aggregate_jobs` counts; do
not poll `query_jobs` in a loop. For a held or failed job report cluster,
node, exit code, wall time, host, `HoldReason` and the first error line of
stderr, then the fix, and ask before resubmitting.

## 7. Fetch

OSDF here is not readable from this conversation. A fetch job brings each
object into a job sandbox; `create_output_download_url` then gives a URL for
that sandbox. One file per fetch proc, one download at a time. Check each
file (`tar -tzf`, sha256) before using it.

## Templates

### Stage a file to OSDF

Submit, then `upload_job_input` the file. `<name>` must be new.

    executable = /bin/sh
    transfer_executable = false
    arguments = "-c 'sha256sum <file>'"
    transfer_input_files = <file>
    transfer_output_files = <file>
    transfer_output_remaps = "<file> = <osdf>/<name>"
    +JobDurationCategory = "Medium"
    log = /home/<user>/<campaign>_stage.log
    output = stage.out
    error = stage.err
    request_cpus = 1
    request_memory = 1GB
    request_disk = 2GB
    queue

To change one file inside a tarball already on OSDF, add its old `osdf:///`
URL to `transfer_input_files` and repack under a new name in `arguments`.

### Fetch OSDF files back

One proc per file. Then, per proc, `create_output_download_url` and `curl`.

    container_image = docker://ubuntu:24.04
    executable = /bin/ls
    transfer_executable = false
    arguments = -l
    transfer_input_files = <osdf>/$(obj)
    transfer_output_files = $(obj)
    +JobDurationCategory = "Medium"
    log = /home/<user>/<campaign>_fetch.log
    output = fetch_$(ProcId).out
    error = fetch_$(ProcId).err
    request_cpus = 1
    request_memory = 1GB
    request_disk = <largest file plus 1GB>
    queue obj from (
    run7_s0.tar.gz
    run7_s1.tar.gz
    )

### BUILD, SMOKE, one node per task

SMOKE and every task node share one description; `VARS` gives each its seed.

    SUBMIT-DESCRIPTION build {
      container_image = docker://<build_image>
      executable = /bin/sh
      transfer_executable = false
      arguments = "-c 'tar -xzf inputs_v1.tar.gz && ./build.sh'"
      transfer_input_files = <osdf>/inputs_v1.tar.gz
      transfer_output_files = runtime.tar.gz
      transfer_output_remaps = "runtime.tar.gz = <osdf>/<campaign>_runtime_v1.tar.gz"
      +JobDurationCategory = "Medium"
      log = /home/<user>/<campaign>.log
      output = build.out
      error = build.err
      request_cpus = 4
      request_memory = 8GB
      request_disk = 10GB
      queue
    }
    SUBMIT-DESCRIPTION task {
      container_image = docker://<run_image>
      executable = /bin/sh
      transfer_executable = false
      arguments = "-c 'tar -xzf <campaign>_runtime_v1.tar.gz && ./run.sh $(seed)'"
      transfer_input_files = <osdf>/<campaign>_runtime_v1.tar.gz
      transfer_output_files = result.tar.gz
      transfer_output_remaps = "result.tar.gz = <osdf>/<campaign>_s$(seed).tar.gz"
      +JobDurationCategory = "Medium"
      log = /home/<user>/<campaign>.log
      output = s$(seed).out
      error = s$(seed).err
      request_cpus = 1
      request_memory = <estimate>
      request_disk = <estimate>
      queue
    }
    JOB BUILD build
    JOB SMOKE task
    VARS SMOKE seed="0"
    JOB T1 task
    VARS T1 seed="1"
    JOB T2 task
    VARS T2 seed="2"
    # ... one JOB and VARS line per task
    RETRY T1 2
    RETRY T2 2
    PARENT BUILD CHILD SMOKE
    PARENT SMOKE CHILD T1 T2

If `submit_dag` is refused over where the DAGMan or node logs go, pass this
`append`. It replaces the DAGMan job's whole environment, so it repeats the
variables DAGMan needs (`<dag>` is the DAG file name without `.dag`):

    log = /home/<user>/<campaign>_dagman.log
    environment = "PATH=/usr/bin:/bin:/usr/local/bin _CONDOR_DAGMAN_LOG=<dag>.dagman.out _CONDOR_MAX_DAGMAN_LOG=0 _CONDOR_DAGMAN_DEFAULT_NODE_LOG=/home/<user>/<campaign>_nodes.log"

## Related skills

`ospool-overview`, `ospool-troubleshooting`
