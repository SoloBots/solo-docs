---
icon: lucide/book-open
---

# Command reference

| Command                   | Description                                                   |
| ------------------------- | ------------------------------------------------------------- |
| `solo`                    | Start an [interactive session](interactive.md)                |
| `solo init`               | [Set up the machine and the repositories](init.md)            |
| `solo install`            | [Alias `solo` to the release build](installation.md#alias-to-your-clone) in `~/.bashrc` |
| `solo config`             | Show the workspace, repositories and which env vars are set   |
| `solo config path`        | Print the location of the [config file](configuration.md)     |
| `solo core status`        | Show where solo-core is checked out and its git state         |
| `solo core build`         | [Cross compile solo-core](core.md) for the robot              |
| `solo core deploy`        | Build solo-core and copy it to a robot over SSH               |
| `solo robot init`         | [Copy the robot files](robot.md) from solo-core over SSH      |
| `solo robot check`        | Check which of those files are present on a robot             |
| `solo ml setup`           | Save the [HPC cluster](ml.md) login and folders               |
| `solo ml check`           | Test the cluster connection, Slurm and uv                     |
| `solo ml list`            | List the training tasks in solo-ml                            |
| `solo ml run`             | [Submit a task](ml.md#running-a-task) as a Slurm job          |
| `solo ml status`          | Show runs and the state of their jobs                         |
| `solo ml queue`           | [Check if the robocup partition is free](ml.md#checking-if-the-partition-is-free), or when it will be |
| `solo ml logs`            | Print or follow a run's log                                   |
| `solo ml cancel`          | Cancel a run's job                                            |
| `solo ml pull`            | Download a run's files                                        |
| `solo ml clean`           | [Delete old finished runs](ml.md#cleaning-up)                 |
| `solo gc`                 | [Print the game state](gamecontroller.md) from a GameController |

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

## `solo robot init` / `solo robot check`

| Flag             | Effect                                          |
| ---------------- | ----------------------------------------------- |
| `-H, --host`     | Robot IP or hostname (asked for if omitted)     |
| `-u, --user`     | SSH user, `booster` by default                  |
| `-p, --port`     | SSH port, 22 by default                         |
| `-i, --identity` | Log in with a private key instead of a password |
| `--dry-run`      | Only list the files (`init` only)               |

## `solo core deploy`

Takes the connection flags of `solo robot init` and:

| Flag         | Effect                                                   |
| ------------ | -------------------------------------------------------- |
| `--no-build` | Copy the last build instead of building first            |
| `--dry-run`  | Build and list the files without connecting to the robot |

## `solo ml`

`run` takes a task name and starts a new run. `logs`, `cancel` and `pull` pick
an existing run: `<task>/<run id>` (a unique prefix is enough), a task name for
its newest run, or a Slurm job id.

| Command and flag                 | Effect                                                           |
| -------------------------------- | ---------------------------------------------------------------- |
| `setup --host/--user/--root`     | Set values without prompting                                     |
| `setup --uv-cache-dir`           | uv's cache on the cluster                                        |
| `setup --identity FILE`          | SSH key for the cluster                                          |
| `setup --mlflow-uri URL`         | Exported to every job as `MLFLOW_TRACKING_URI`                   |
| `run TASK -- ARGS`               | Append `ARGS` to the task's command                              |
| `run --dry-run`                  | Print the job script and the file list, don't connect            |
| `run --time/--partition/--gpus`  | Override the task's Slurm settings                               |
| `run --sync`                     | Run `uv sync` on the login node before submitting                |
| `run -f, --follow`               | Follow the log after submitting                                  |
| `status [TASK] [-a, --all]`      | Only one task / every run instead of the newest 15               |
| `logs -f, --follow`              | Keep printing new lines                                          |
| `logs -n, --lines N`             | Number of lines, 100 by default                                  |
| `pull -p, --path PATH`           | Only download this path of the run folder (repeatable)           |
| `pull --to DIR`                  | Download here instead of `solo-ml/pulled/<task>/<run id>`        |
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
