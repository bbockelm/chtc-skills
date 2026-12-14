---
name: path-facility-templates
description: >-
  Submit templates for ap1.facility.path-cc.io as Markdown, each copied from a
  submit that worked: stage to OSDF, fetch from OSDF, a BUILD-SMOKE DAG with one node per task,
  and the submit_dag append.
---

# Templates

Fill `<logs_dir>` and `<osdf_prefix>` from `path-facility-site-profile`
and the other `<...>` fields from the work.

## stage-to-osdf.sub

```
# Put a small input on OSDF (worked: 1404371). Upload <file> with upload_job_input after submit.
# OSDF never overwrites: <osdf_name> must be new.
# To change one file inside a tarball already on OSDF: add the old osdf:// URL to transfer_input_files
# and repack in arguments, printing per-file sha256 (compare with local).
executable = /bin/bash
transfer_executable = false
arguments = "-c 'set -e; sha256sum <file>'"
transfer_input_files = <file>
should_transfer_files = YES
when_to_transfer_output = ON_EXIT
transfer_output_files = <file>
transfer_output_remaps = "<file> = <osdf_prefix><osdf_name>"
output = stage.out
error = stage.err
log = <logs_dir><name>_stage.log
request_cpus = 1
request_memory = 1GB
request_disk = 1GB
batch_name = <name>_stage
queue
```

## fetch-from-osdf.sub

```
# Pull OSDF files to this machine (worked: fetch5.sub, 1399716). One proc per file.
# Then per proc: create_output_download_url + curl into <dir>/p<ProcId>/, log "p<N> ok=1 <file>".
universe = container
container_image = docker://ubuntu:24.04
executable = /bin/ls
transfer_executable = false
arguments = -l
transfer_input_files = <osdf_prefix><prefix>$(tag).tar.gz
should_transfer_files = YES
when_to_transfer_output = ON_EXIT
transfer_output_files = <prefix>$(tag).tar.gz
output = fetch_$(ProcId).out
error = fetch_$(ProcId).err
log = <logs_dir><name>_fetch.log
request_cpus = 1
request_memory = 1024
request_disk = 500000
+JobDurationCategory = "Medium"
JobBatchName = "<name>_fetch"
queue tag from (
<tag1>
<tag2>
)
```

## dag-build-tasks.dag

```
# BUILD -> SMOKE -> one node per task (descriptions from dag7b, 1404372, which queued the sweep as one
# multi-proc node). Submit with submit_dag, dag_name <name>.dag,
# append = dag-append.txt, dry_run first. Inputs from OSDF; tools the image lacks come in as URLs.
SUBMIT-DESCRIPTION build {
  executable = /bin/bash
  transfer_executable = false
  arguments = "-c 'tar -xzf <inputs>.tar.gz && ./<build_script>.sh'"
  transfer_input_files = <osdf_prefix><inputs_dir>/<inputs>.tar.gz, <tool_url>
  container_image = docker://<build_image>
  request_cpus = <n>
  request_memory = <mem>
  request_disk = <disk>
  should_transfer_files = YES
  when_to_transfer_output = ON_EXIT
  transfer_output_files = <runtime>.tar.gz, build_summary.txt
  transfer_output_remaps = "<runtime>.tar.gz = <osdf_prefix><runtime_versioned>.tar.gz"
  output = build.out
  error = build.err
  log = <logs_dir><name>.log
  queue
}
SUBMIT-DESCRIPTION task {
  executable = /bin/bash
  transfer_executable = false
  arguments = "-c 'tar -xzf <inputs>.tar.gz && ./<run_script>.sh $(mode) $(seed)'"
  transfer_input_files = <osdf_prefix><runtime_versioned>.tar.gz, <osdf_prefix><inputs_dir>/<inputs>.tar.gz
  container_image = docker://<run_image>
  request_cpus = 1
  request_memory = <mem>
  request_disk = <disk>
  # GPU nodes: request_gpus = 1 and gpus_minimum_runtime = 12.9
  should_transfer_files = YES
  when_to_transfer_output = ON_EXIT
  transfer_output_files = result.tar.gz, job_summary.txt
  transfer_output_remaps = "result.tar.gz = <osdf_prefix><name>_$(mode)_s$(seed).tar.gz; job_summary.txt = summary_$(mode)_s$(seed).txt"
  output = $(mode)_s$(seed).out
  error = $(mode)_s$(seed).err
  log = <logs_dir><name>.log
  queue
}
JOB BUILD build
JOB SMOKE task
VARS SMOKE mode="<mode>" seed="<seed0>"
JOB T1 task
VARS T1 mode="<mode>" seed="<seed0+1>"
JOB T2 task
VARS T2 mode="<mode>" seed="<seed0+2>"
# ... one JOB and VARS line per task; never queue N inside a node
RETRY T1 2
RETRY T2 2
PARENT BUILD CHILD SMOKE
PARENT SMOKE CHILD T1 T2
```

## dag-append.txt

```
log = <logs_dir><name>_dagman.log
environment = "PATH=/usr/bin:/bin:/usr/local/bin _CONDOR_DAGMAN_LOG=<dag_name_without_.dag>.dagman.out _CONDOR_MAX_DAGMAN_LOG=0 _CONDOR_DAGMAN_DEFAULT_NODE_LOG=<logs_dir><name>_nodes.log"
```
