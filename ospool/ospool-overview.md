---
name: ospool-overview
description: Read first for any work on the OSPool access point ap40.uw.osg-htc.org — what fits the OSPool, the rules that refuse or hold jobs, where data lives on OSDF, and which ospool skill covers each task.
sources:
  - user-documentation:documentation/overview/account_setup/is-it-for-you.md
  - user-documentation:documentation/htc_workloads/workload_planning/jobdurationcategory.md
  - user-documentation:documentation/htc_workloads/managing_data/osdf.md
  - user-documentation:documentation/htc_workloads/specific_resources/gpu-jobs.md
field_reports: golang-htcondor#1374
upstream_reviewed: 2026-12-14
---

# The OSPool through ap40

Jobs submitted on ap40 run on the Open Science Pool: capacity donated by
institutions across the US, reached through glideins. A job lands on a
machine at some other site, inside a container, with no shared filesystem.
It sees only what it brings along: uploaded inputs, URLs in
`transfer_input_files`, and `osdf:///` objects.

Generic HTCondor guidance is in `doc_guide` (topics `submit_files`,
`workflow`, `dag`, `monitoring`, `troubleshooting`). This library adds what is
true of the OSPool.

| Task | Skill |
| --- | --- |
| Taking a user's work from code to fetched results | `ospool-run` |
| A job is held, fails, or sits idle | `ospool-troubleshooting` |

## What fits

| | Ideal | Still fits | Ask the facilitators |
| --- | --- | --- | --- |
| CPU cores | 1 | < 8 | > 8, or MPI |
| GPUs | 0 | 1 | > 1 |
| Memory | a few GB | < 40 GB | > 40 GB |
| Input per job | < 500 MB | < 10 GB | > 10 GB |
| Output per job | < 1 GB | < 10 GB | > 10 GB |
| Runtime per job | < 10 h | < 20 h | > 20 h, unless checkpointing |

Sizes are per job: a multi-TB dataset fits if it splits into pieces. Smaller
requests match more machines and start sooner. Work in the last column goes
to the OSG facilitators (support@osg-htc.org) before it is submitted.

## Rules

1. **Nothing starts, stops or changes without the user's go.** Submit,
   remove, release, edit and resubmit all wait for a yes. Removing a DAGMan
   job removes every node in it.
2. **Set `+JobDurationCategory`.** `"Medium"` (the default) expects under
   10 hours and holds the job at 20. `"Long"` expects under 20 and holds at
   40. A job held at its maximum is not released or resubmitted unchanged:
   shorten it (split the work, or checkpoint) first.
3. **Logs, output and error stay in the home directory.** Never write them
   to an OSDF location. If a submit is refused over a log path, set
   `log = /home/<user>/<name>.log`, `<user>` being what `whoami` reports.
4. **OSDF names are new every time.** OSDF caches objects by name across the
   pool, so a changed file under an old name may reach jobs as the old
   version; and an output written to a name that already exists holds the
   job ("remote object already exists"). Put a version, the cluster or
   `$(Process)` in every name.
5. **A job uses only what its image has.** Minimal images lack curl, git and
   python3, and jobs are not root. See `doc_guide` topic `submit_files`.
6. **Test one, then about 10, then 100 or 1000**, reading the real runtime,
   memory and disk from each round before the next.
7. **Every submit gets a `held` watch and a `failed` watch.** A nonzero exit
   completes the job; it does not hold it.

`get_access_point_policy` reports the limits and submit requirements ap40
enforces now. Read it before a large submission and whenever a submit is
refused for a reason the user did not write.

## Data on OSDF

| | |
| --- | --- |
| Base URL | `osdf:///ospool/ap40/data/<user>/` |
| Read in a job | `transfer_input_files = osdf:///ospool/ap40/data/<user>/in.tar.gz` |
| Write from a job | `transfer_output_remaps = "out.tar.gz = osdf:///ospool/ap40/data/<user>/run7_out.tar.gz"` |
| Visibility | Not public; this conversation cannot read it directly |

Files reach OSDF from a staging job and come back through a fetch job; both
are in `ospool-run`.

## GPUs

GPUs in the OSPool vary by site and generation. Ask for what the code needs,
not a model:

    request_gpus = 1
    gpus_minimum_capability = 7.5
    gpus_minimum_memory = 16G
    gpus_minimum_runtime = 12.4

`gpus_minimum_runtime` is the CUDA version the container was built for. Some
sites run older drivers, and without it a job landing there fails at its
first CUDA call (`named symbol not found`). A GPU job idle for hours usually
means every matching GPU is busy: run `analyze_job_match` before changing the
request.

## Restarts

Glideins end and machines are reclaimed, so a job may be evicted and started
again elsewhere. `NumJobStarts` above 1 is normal. A job must be safe to
restart from the beginning, or checkpoint.

## Related skills

`ospool-run`, `ospool-troubleshooting`
