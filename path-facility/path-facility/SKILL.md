---
name: path-facility
description: >-
  PATh Facility HTCondor access point ap1.facility.path-cc.io, reached through
  the golang-htcondor MCP server: hard rules, what the access point does to
  jobs, OSDF storage, GPUs, and submit templates. Use before submitting,
  editing, releasing or removing anything there, when a job is held or a
  submit is refused, and when moving data in or out through OSDF. The
  step-by-step path from code to results is the path-facility-run skill.
field_reports: golang-htcondor#1374 (Preshanth Jagannathan)
metadata:
  version: "1.0"
  system: ap1
  facility: path
  scheduler: htcondor
  checked: "2026-12-13"
---

# PATh Facility access point ap1

Jobs go in through the MCP tools; there is no ssh login. Each job runs on a
remote glidein (UNL, WISC, SYRA, Expanse, FIU, ...) inside a container.
Nothing on the user's machine is visible to a job unless it is uploaded or
on OSDF.

Values specific to this access point are in `path-facility-site-profile`,
named here by key (`logs_dir`, `osdf_prefix`, ...). `<user>` is the name
`whoami` reports.

Related skill: `path-facility-run` (stage, submit, follow up, fetch). Generic
HTCondor guidance: `doc_guide` topics `submit_files`, `workflow`, `dag`,
`monitoring`, `troubleshooting`.

## Hard rules

Each one cost at least one failed or refused job; the cluster id is the
evidence. The safe way is next to each rule: use it instead of rewording the
submit until a check passes.

1. **Nothing starts, stops or changes without the user's go.** Submit,
   remove, release, edit and resubmit all wait for a yes. Removing a DAGMan
   job removes every node in it.
2. **Logs go under `logs_dir`.** Every `log =` and the DAGMan nodes log,
   or the submit is refused (1396375, 1396376). For DAGs, pass the `append`
   from `dag-append.txt` in `path-facility-templates`.
3. **A job script uses only tools its image has.** Minimal images have no
   curl, wget, git or python3, and jobs are not root. Check every command
   with `podman run --rm <image> sh -c 'command -v <tools>'`; bring missing
   tools in as URL inputs (1403790: `curl: command not found`, exit 127,
   unnoticed for 28 h). A job that builds or installs anything gets a full
   local run in the image first, as non-root: build systems call tools the
   script never names (Pythia8 `make install` called rsync, 1404373).
4. **OSDF never overwrites.** Writing an existing object holds the job
   (1404370, "remote object already exists"). A changed file gets a new
   name, with a version in it.
5. **Every submit gets a held watch and a failed watch**, `ttl_seconds =
   604800`, and one queue check about 10 minutes after submit. A nonzero
   exit fails a node without holding it.
6. **GPU jobs set `gpu_runtime_floor`.** Older drivers at some sites fail
   at the first CUDA call (1399748).
7. **No `$(...)` shell in submit files.** It is macro expansion. Shell goes
   in a script or in `arguments = "-c '...'"`.
8. **Every non-DAGMan job sets `job_duration_attr`**, or the submit is
   refused.

## Before every submit

1. Read the user's run notes and the previous run directory; copy the
   closest submit file that worked.
2. Image check (rule 3) and a local run of the script's setup in that image.
3. Inputs: under 100 KB, `upload_job_input`; larger, OSDF (see Storage).
   Record each sha256 locally.
4. `submit_dag` with `dry_run: true` for DAGs; read the submit file back for
   jobs.
5. Show the user what runs: nodes, procs, CPU, memory, GPU, disk, image,
   outputs, and what is untested. Submit on their go.
6. Watches (rule 5); write the cluster ids and watch ids where the user
   keeps run state.

If a submit is refused, fix the cause the message names.

## What the access point does to jobs

`path-facility-policies`, from `get_access_point_policy`. Run that tool
again before a large submission: the policy can change.

## Storage: OSDF

- Prefix: `osdf_prefix`. Jobs read it in `transfer_input_files` and write it
  with `transfer_output_remaps`.
- The user's machine cannot read it (`osdf_readable_locally`). Pull files
  back with a fetch job: `fetch-from-osdf.sub` in `path-facility-templates`.
- No overwrite (rule 4). Names carry a version: `dag7b_inputs.tar.gz`.
- Big files: 100 MB parts plus a sha256 list, joined and checked in the job
  (126 parts, 1397562).

## GPUs

- `gpu_types` in the profile. CUDA builds target the arch listed there.
- `request_gpus = 1`, `gpus_minimum_runtime` from `gpu_runtime_floor`,
  `gpus_minimum_memory` if needed.
- Idle for hours usually means every GPU is claimed (1397567). Run
  `analyze_job_match` before changing anything.
- `sites_to_avoid` lists sites with known failures and the `requirements`
  line that skips them.

## Templates

`path-facility-templates`, each copied from a submit that worked.

- `stage-to-osdf.sub`: put a small input or a repacked tarball on OSDF (1404371).
- `fetch-from-osdf.sub`: one job per OSDF file, output back as sandbox (1399716).
- `dag-build-tasks.dag`: BUILD, then SMOKE, then one node per task (1404372).
- `dag-append.txt`: the `append` for `submit_dag` (rule 2).

## Help

- `get_access_point_policy` when a job is refused or held by a rule nobody wrote.
- `doc_guide(topic)`: workflow, submit_files, monitoring, troubleshooting, dag, containers.
- OSPool documentation: https://portal.osg-htc.org/documentation/

## Reference skills

- `path-facility-site-profile`: every site-specific value.
- `path-facility-policies`: what the access point does to jobs.
- `path-facility-templates`: the templates.
- `path-facility-run-gotchas`: symptom, cause, fix.
