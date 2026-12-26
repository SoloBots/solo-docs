---
icon: lucide/book-open
---

# Command reference

| Command                   | Description                                                   |
| ------------------------- | ------------------------------------------------------------- |
| `solo`                    | Start an [interactive session](interactive.md)                |
| `solo init`               | [Set up the machine and the repositories](init.md)            |
| `solo install`            | [Alias `solo` to the release build](installation.md#alias-to-your-clone) in `~/.bashrc` |
| `solo config [show]`      | Show the workspace, repositories and which env vars are set   |
| `solo config path`        | Print the location of the [config file](configuration.md)     |
| `solo core status`        | Show where solo-core is checked out and its git state         |
| `solo core build`         | [Cross compile solo-core](core.md) for the robot              |
| `solo core deploy`        | Build solo-core and copy it to a robot over SSH               |
| `solo robot init`         | [Copy the robot files](robot.md) from solo-core over SSH      |
| `solo robot check`        | Check that those files on a robot match your checkout         |
| `solo robot export-engine` | [Build a TensorRT engine](robot.md#yolo-models-to-tensorrt-engines) from a YOLO `.pt` on a robot |
| `solo ml setup`           | Save the [HPC cluster](ml.md) login and folders               |
| `solo ml check`           | Test the cluster connection, Slurm and uv                     |
| `solo ml list`            | List the training tasks in solo-ml                            |
| `solo ml run`             | [Submit a task](ml.md#running-a-task) as a Slurm job          |
| `solo ml status`          | Show runs and the state of their jobs, and [if the robocup partition is free](ml.md#checking-if-the-partition-is-free) or when it will be |
| `solo ml logs`            | Print or follow a run's log                                   |
| `solo ml cancel`          | Cancel a run's job                                            |
| `solo ml pull`            | Download a run's files                                        |
| `solo ml promote`         | [Pin a run's policy.onnx](ml.md#promoting-a-policy) in solo-core |
| `solo ml clean`           | [Delete old finished runs](ml.md#cleaning-up)                 |
| `solo gc`                 | [Print the game state](gamecontroller.md) from a GameController (alias `solo gamecontroller`) |
| `exit`, `quit`            | Leave the [interactive session](interactive.md)               |

Run `solo help <command>` (or `solo <command> --help`) for all options of a
command.

## `solo init`

| Flag               | Effect                                                                  |
| ------------------ | ----------------------------------------------------------------------- |
| `-w, --workspace`  | Folder to clone into, instead of the folder picker                      |
| `--repo NAME=PATH` | Register an existing clone instead of cloning it (repeatable)           |
| `--no-clone`       | Never clone, only register                                              |
| `--https`          | Clone over HTTPS instead of SSH                                         |
| `--skip-deps`      | Skip the check for required programs                                    |
| `-y, --yes`        | Don't ask anything. Uses the saved workspace if `--workspace` is absent |

## `solo install`

| Flag         | Effect                                                 |
| ------------ | ------------------------------------------------------ |
| `--rc FILE`  | Shell startup file for the alias, `~/.bashrc` by default |

## `solo robot init` / `solo robot check`

| Flag             | Effect                                          |
| ---------------- | ----------------------------------------------- |
| `-H, --host`     | Robot IP or hostname (asked for if omitted)     |
| `-u, --user`     | SSH user, `booster` by default                  |
| `-p, --port`     | SSH port, 22 by default                         |
| `-i, --identity` | Log in with a private key instead of a password |
| `--dry-run`      | Only list the files (`init` only)               |

## `solo robot export-engine [MODEL]`

`MODEL` is a model in solo-core's `models/vision` (`yolo26n` or `yolo26n.pt`) or a
path to a `.pt` file; without it, the only model there is used, or you pick one.
Takes the connection flags of `solo robot init` and:

| Flag            | Effect                                                    |
| --------------- | --------------------------------------------------------- |
| `--fp32`        | Build an FP32 engine instead of FP16                      |
| `--imgsz N`     | Input image size of the engine (default: the training size) |

## `solo core deploy`

Takes the connection flags of `solo robot init` and:

| Flag         | Effect                                                   |
| ------------ | -------------------------------------------------------- |
| `--no-build` | Copy the last build instead of building first            |
| `--dry-run`  | Build and list the files without connecting to the robot |
| `--player N` | [Player number](../solo-core/robot.md#player-numbers) of this robot (1 to 20), written to its config |
| `--team N`   | Team number, written together with `--player`            |

## `solo ml`

`run` takes a task name and starts a new run. `logs`, `cancel`, `pull` and
`promote` pick an existing run: `<task>/<run id>` (a unique prefix is enough), a
task name for its newest run, or a Slurm job id. Without one, `logs`, `cancel`
and `pull` use the newest run. `promote` needs a run (or `--file`) and also takes
an MLflow run id.

| Command and flag                 | Effect                                                           |
| -------------------------------- | ---------------------------------------------------------------- |
| `setup --host/--user/--root`     | Set values without prompting                                     |
| `setup --uv-cache-dir`           | uv's cache on the cluster                                        |
| `setup --identity FILE`          | SSH key for the cluster                                          |
| `setup --mlflow-uri URL`         | Exported to every job as `MLFLOW_TRACKING_URI`                   |
| `run TASK -- ARGS`               | Append `ARGS` to the task's command                              |
| `run --local`                    | [Run on this machine](ml.md#running-a-task-on-your-own-machine) instead of on the cluster |
| `run --dry-run`                  | Print the job script and the file list, don't connect (with `--local`: the command) |
| `run --time/--partition/--gpus`  | Override the task's Slurm settings                               |
| `run --sync`                     | Run `uv sync` on the login node before submitting                |
| `run -f, --follow`               | Follow the log after submitting                                  |
| `status [TASK] [-a, --all]`      | Only one task / every run instead of the newest 15               |
| `status --partition NAME`        | Check another partition than `robocup`                           |
| `logs -f, --follow`              | Keep printing new lines                                          |
| `logs -n, --lines N`             | Number of lines, 100 by default                                  |
| `pull -p, --path PATH`           | Only download this path of the run folder (repeatable)           |
| `pull --to DIR`                  | Download here instead of `solo-ml/pulled/<task>/<run id>`        |
| `pull --all`                     | The whole run folder, even if the task lists `[files] results`   |
| `promote --name NAME`            | Folder under `solo-core/models/`, the run's task by default      |
| `promote --file FILE`            | Promote a local policy.onnx instead of one from MLflow           |
| `promote --run-id ID`            | With `--file`: the run it comes from, kept in `provenance.toml`  |
| `clean [TASK]`                   | Only clean one task                                              |
| `clean --older-than AGE`         | Only runs older than this (`12h`, `7d`, `2w`), `7d` by default   |
| `clean --keep N`                 | Keep the N newest runs of each task, 1 by default                |
| `clean --venv-only`              | Only delete the runs' `.venv`                                    |
| `clean --dry-run`, `-y, --yes`   | Only show / don't ask                                            |

## `solo gc`

| Flag     | Effect                                   |
| -------- | ---------------------------------------- |
| `--port` | UDP port to listen on, `3838` by default |

## Environment variables

| Variable              | Effect                                                    |
| --------------------- | --------------------------------------------------------- |
| `SOLO_CONFIG_DIR`     | Folder for `config.toml`, overrides the default location  |
| `SOLO_ROBOT_PASSWORD` | Robot password for `solo robot` and `solo core deploy`, skips the prompt |
| `MLFLOW_TRACKING_*`   | MLflow access for `solo ml promote` and `solo ml run --local`, see [local environment variables](configuration.md#local-environment-variables) |
