---
icon: lucide/brain-circuit
---

# Training on the HPC cluster

`solo ml` runs the training tasks of
[solo-ml](https://github.com/SoloBots/solo-ml) on the university's Slurm
cluster. It replaces the old CI pipeline that copied the repository to lustre
and submitted an `sbatch` script by hand.

```sh
solo ml setup                       # once: cluster login and folders
solo ml check                       # test the connection
solo ml list                        # tasks in your solo-ml checkout
solo ml run rl-k1-walk              # upload a snapshot and submit the job
solo ml logs rl-k1-walk -f          # follow the job's log
solo ml status                      # every run, its job, and if the partition is free
solo ml pull rl-k1-walk             # download the run's outputs
solo ml promote rl-k1-walk          # pin the run's policy.onnx in solo-core
solo ml clean                       # delete old finished runs
```

!!! warning "Set up solo-ml first"

    `solo ml` reads the tasks from your solo-ml checkout, so register it with
    [`solo init`](init.md) (or `solo init --repo solo-ml=<path>`) first.

## Setting up the cluster

`solo ml setup` asks for the login node, your user name, the folder for runs on
lustre, uv's package cache and the MLflow server, and saves them in the
`[hpc]` table of [config.toml](configuration.md#hpc-cluster):

```toml title="config.toml"
[hpc]
host = "slurm-login.hpc-service.hu-berlin.de"
user = "<user>"
root = "/lustre/informatik/<user>/solo-ml" # (1)!
uv_cache_dir = "/lustre/informatik/<user>/uv_cache" # (2)!

[hpc.env] # (3)!
MLFLOW_TRACKING_URI = "https://mlflow.example.org"
```

1.  Runs, Python installs, caches and datasets all go below this folder.
2.  The home folder on the cluster is tiny, so uv's cache lives on lustre too.
3.  Exported in every job. Not for secrets, see below.

`solo` logs in with your SSH agent, or `~/.ssh/id_ed25519`, `id_ecdsa` or
`id_rsa`, or the key in `identity = "..."`. The cluster's host key is checked
against `~/.ssh/known_hosts` and remembered the first time, like `ssh` does.
Jump hosts from `~/.ssh/config` are not supported.

!!! tip "MLflow credentials"

    If your MLflow server needs a login, put it in `~/.config/solo-ml/env`
    **on the cluster**. Every job sources that file, so the password never ends
    up in config.toml, the repository or the job script:

    ```sh title="~/.config/solo-ml/env (on the cluster)"
    MLFLOW_TRACKING_USERNAME=me
    MLFLOW_TRACKING_PASSWORD=...
    ```

    Run `chmod 600 ~/.config/solo-ml/env` after creating it.

`solo ml check` logs in and reports whether `sbatch`, `squeue` and `uv` are
there, whether the root folder is writable and whether the secrets file
exists. If uv is missing, install it on the cluster with
`curl -LsSf https://astral.sh/uv/install.sh | sh`.

## Tasks

A task is a folder in `solo-ml/tasks/` with a `task.toml`. Each task is its own
uv project (`pyproject.toml` and `uv.lock`), so vision and RL tasks can use
different dependencies. An example with every table:

```toml title="tasks/<name>/task.toml"
description = "What the task does, shown by solo ml list"
command = "python train.py --iterations 1000" # (1)!

[slurm] # (2)!
time = "00:30:00"
gpus = 1
cpus = 4
mem = "8G"

[env] # (3)!
MUJOCO_GL = "egl"

[files]
exclude = ["checkpoints"] # (4)!
include = ["dataset"] # (5)!
results = ["segmentations"] # (6)!
```

1.  Run with `uv run` inside the task folder.
2.  Any of `partition`, `time`, `gpus`, `cpus`, `mem`, `requeue` and `extra`
    (a list of additional `#SBATCH` options, e.g. `["--constraint=a100"]`).
3.  Environment variables for the job.
4.  Files that are never uploaded, on top of what `.gitignore` hides. A
    pattern without `/` matches anywhere (`*.pt`), one with `/` matches from
    the repository root.
5.  Folders or files inside the task folder that are uploaded even though
    `.gitignore` hides them, e.g. a local image dataset that must not end up
    in git. `exclude` still applies to them.
6.  What the job writes inside its task folder. `solo ml pull` then downloads
    just these into your local task folder (see below).

`solo-ml.toml` at the root of solo-ml holds the defaults for every task in the
same format, such as `partition = "robocup"` and the shared sbatch template
`slurm/job.sbatch`. A task can bring its own template with
`template = "job.sbatch"`.

To add a task:

1. Copy the task folder that is closest to yours, for example `dinov3-embed` for
   working on images or `rl-k1-getup-front` for RL, without what git ignores in it
   (`.venv`, datasets, outputs).
2. Change `name` in `pyproject.toml`, the code, and the dependencies with
   `uv add ...` inside the folder. This also updates `uv.lock`, which the job needs.
3. Change `task.toml`.
4. Check it with `solo ml run <task> --dry-run`.

## Checking if the partition is free

```sh
solo ml status                      # the robocup partition
solo ml status --partition <name>   # another one
```

Below the [list of runs](#watching-and-managing-runs), `solo ml status` prints
each `sinfo` and `squeue` command it runs on the cluster, with what the command
found right below it, and then the answer (commands shortened here):

```text
  sam3-segment/20261210-210000-abc12345    123456    3d ago  ✅ COMPLETED after 00:12:31

$ sinfo -p robocup ...
  node gpu1 (mixed): 1 of 2 GPUs in use

$ squeue -p robocup ...
  no jobs in robocup

✅ robocup is free: 1 of 2 GPUs available now
   No robocup job is running. The rest is used by jobs from outside robocup on the same nodes.
```

A **node** is one computer of the cluster. A **partition** is a queue that hands
out jobs to a set of nodes, and a node can belong to several partitions. So a
GPU in a robocup node can be in use although no robocup job is running. `solo`
only looks at those other jobs when no GPU is left. It then also runs
`squeue -w <nodes>` to find out when they end.

"Free" means that a GPU is unused on a node that still has a CPU and memory
left. A task that asks for more CPUs or memory than that still has to wait. For
a partition without GPUs, `solo` counts CPUs instead, and the output says so.

The estimate comes from the time limits of the running jobs and from the start
times Slurm has planned for the waiting ones. Jobs often finish before their
time limit, so a GPU can be free earlier. A new job with a higher priority can
also push it back. Times are the cluster's local time.

## Running a task

```sh
solo ml run rl-k1-kick
solo ml run rl-k1-kick -- --iterations 100       # extra arguments for the command
solo ml run sam3-segment --time 04:00:00         # another time limit than in task.toml
solo ml run sam3-segment --dry-run               # show the script and files only
```

What happens:

1. `solo` packs your solo-ml checkout: every file git knows about, including
   uncommitted changes, minus what `.gitignore` and `[files] exclude` hide,
   plus the ignored files below `[files] include`.
2. It uploads the snapshot to a new folder
   `<root>/runs/<task>/<date>-<commit>/` (with `-dirty` when you had
   uncommitted changes), so every run keeps the exact code it ran with.
3. It renders the sbatch template into `job.sbatch` in that folder and
   submits it. The job installs the task's environment with
   `uv sync --frozen` into the run folder (fast, uv hard-links from its cache)
   and runs the command. Its output goes to `train.log`.
4. It writes `.solo-run.toml` with the Slurm job id, which `status`, `logs`,
   `cancel`, `pull` and `clean` use.

!!! note "Compute nodes without internet"

    The job downloads Python packages, so compute nodes need internet access.
    If they don't have it, pass `--sync` (or set `sync_on_login = true` in
    `[hpc]`) to run `uv sync` on the login node before submitting.

## Running a task on your own machine

Some tasks are small enough to run on a laptop, for example `dinov3-embed`,
which embeds a folder of images before they go to labeling. `--local` runs the
task's command with `uv run` in your checkout's task folder instead of
submitting it:

```sh
solo ml run --local dinov3-embed
solo ml run --local dinov3-embed -- --device cuda    # extra arguments work the same
solo ml run --local dinov3-embed --dry-run           # show the command only
```

Nothing is uploaded and the outputs stay in the task folder, so there is
nothing to `pull`. The command gets the task's `[env]` plus `SOLO_TASK`,
`SOLO_GIT_SHA` and `SOLO_RUN_ID=local`, your own environment (for example
`HF_TOKEN`) and the variables in
[`[local.env]`](configuration.md#local-environment-variables). Without
`MLFLOW_TRACKING_URI` in either, MLflow logs to `mlruns/` in the task folder. The Slurm options (`--time`,
`--gpus`, `--partition`, `--sync`, `--follow`) don't apply.

## Watching and managing runs

Commands that take a run accept `<task>/<run id>` (a unique prefix of the run
id is enough), a task name for its newest run, or a Slurm job id. Without one
they use the newest run.

```sh
solo ml status                    # newest 15 runs (--all for every run), then the partition
solo ml status rl-k1-kick         # runs of one task
solo ml logs -n 50                # last 50 lines of the newest run
solo ml logs 123456 -f            # follow the log of job 123456
solo ml cancel rl-k1-kick         # scancel the newest run of a task
solo ml pull rl-k1-kick/20261210-21 --path tasks/rl-k1-kick/logs
```

`solo ml pull` downloads to `solo-ml/pulled/<task>/<run id>/` (git ignores it)
unless you pass `--to`. It leaves out the run's `.venv`.

For a task with `[files] results`, a plain `solo ml pull` downloads only those
paths and puts them into your local task folder, e.g.
`tasks/sam3-segment/segmentations/` next to `tasks/sam3-segment/dataset/`.
Each result path is replaced as a whole, so nothing from an earlier pull is
left mixed in, and anything you saved inside it yourself is gone too: keep
your own files elsewhere. A result the run did not write is left as it was.
`--all`, `--path` or `--to` switch this off and download as described above
(`--to DIR` alone gets the whole run, not just the results).

## Promoting a policy

The simulator and the robot never fetch a policy from MLflow. They run the
`policy.onnx` that is checked in to solo-core. `solo ml promote` puts it there:

```sh
solo ml promote f411b017b522408997a9f3777bcb4fc9   # MLflow run id
solo ml promote rl-k1-walk/20261217-12             # solo's run id, a unique start is enough
solo ml promote rl-k1-walk                         # the task's newest cluster run
solo ml promote rl-k1-walk --name k1-walk          # another folder under models/
```

The policy is `policy/policy.onnx` of the run in MLflow. `solo` downloads it
from the MLflow server and does not connect to the cluster, so it also works
after `solo ml clean` removed the run. A Slurm job id works as well.

Access comes from the environment variables that MLflow itself uses. Put them in
[`[local.env]`](configuration.md#local-environment-variables) in config.toml, or
export them in your shell, which wins:

| Variable | |
| --- | --- |
| `MLFLOW_TRACKING_URI` | The server, required |
| `MLFLOW_TRACKING_USERNAME`, `MLFLOW_TRACKING_PASSWORD` | If the server needs a login |
| `MLFLOW_TRACKING_TOKEN` | Or a token instead |

The `[hpc.env]` table and `~/.config/solo-ml/env` on the cluster are only for the
jobs. If a variable is missing, `solo` says which one.

It writes `solo-core/models/<name>/policy.onnx` (by default `<name>` is the run's
task) and a `provenance.toml` with the run id, MLflow run id, Slurm job, solo-ml
commit, training command and the file's sha256. The command is missing for runs
that did not [save their run folder to MLflow](https://github.com/SoloBots/solo-ml#deleting-run-folders).

Some tasks, like rl-k1-walk, also have a `policy_runtime.py`: the code that builds the
policy's inputs and uses its outputs outside of training. It is copied to the same folder,
from the solo-ml commit that trained the policy, so the two always match and solo-core
doesn't need solo-ml. Edit it only in solo-ml. `solo` reads it from your solo-ml checkout
and fetches the commit if it is missing there. If the run trained with uncommitted changes,
`solo` warns you, because the copy can't include them.

Commit all these files in solo-core. Whoever runs that solo-core commit gets exactly
that policy, and the provenance file tells you which run to look up in MLflow.

`--file` promotes a policy that is not in MLflow. Then only the file's name and
sha256 are recorded, plus the `--run-id` you give. Its last part is the solo-ml commit, which
decides the `policy_runtime.py` that is copied. Without `--run-id` none is copied:

```sh
solo ml promote --file ~/Downloads/policy.onnx --name rl-k1-walk --run-id 20261215-092853-fc2a44d0
```

The policy says in its metadata which `policy_interface` it needs (see the
rl-k1-walk README). The runtime refuses a policy it can't run, so promoting
a policy from a newer training setup fails loudly in the simulator instead
of walking badly.

## Cleaning up

Every run keeps its own copy of the code and its Python environment, so the
runs folder grows. `solo ml clean` deletes runs that

* have no pending or running job in Slurm (active jobs are never touched),
* started longer ago than `--older-than` (default `7d`), and
* are not among the `--keep` newest runs of their task (default `1`).

```sh
solo ml clean --dry-run                    # show what would be deleted
solo ml clean                              # asks before deleting
solo ml clean --older-than 1d --keep 3 -y  # no prompt
solo ml clean --venv-only                  # only drop the .venv, keep logs and outputs
solo ml clean rl-k1-kick                   # one task only
```

Runs whose upload or submission failed count as finished and are cleaned up
too. Right before deleting, `solo` asks Slurm once more whether each job is
still active, so a job that was requeued in the meantime is skipped.

## Logging to MLflow

The job exports `MLFLOW_TRACKING_URI` (from `[hpc.env]`),
`MLFLOW_EXPERIMENT_NAME` (the task name) and some solo variables:

| Variable        | Value                                              |
| --------------- | -------------------------------------------------- |
| `SOLO_TASK`     | Task name                                          |
| `SOLO_RUN_ID`   | Run id, used as the MLflow run name                |
| `SOLO_RUN_DIR`  | Run folder on lustre                               |
| `SOLO_GIT_SHA`  | Commit of the snapshot                             |
| `SOLO_DATA_DIR` | `<root>/data`, shared by all runs for datasets     |

The `solo-ml-common` package in solo-ml turns these into an MLflow run with
`solo.*` tags (task, run id, commit, Slurm job id). Ultralytics logs into that
run by itself; the RL tasks send RSL-RL's metrics to MLflow through
`solo_ml_common.rsl_rl_mlflow.MlflowLogWriter`. Without `MLFLOW_TRACKING_URI`
the tasks log to `mlruns/` in the task folder, which is handy for trying a task
on your own machine.
