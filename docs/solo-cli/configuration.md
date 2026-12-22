---
icon: lucide/settings
---

# Configuration

`solo` keeps a small TOML file with your workspace and the location of every
repository. [`solo init`](init.md) writes it; other commands read it to find
the repositories.

```toml title="config.toml"
workspace = "/home/robot/solobots"

[repos]
GameController = "/home/robot/solobots/GameController"
solo-core = "/home/robot/code/solo-core"
solo-docs = "/home/robot/solobots/solo-docs"
```

## HPC cluster

[`solo ml`](ml.md) reads the cluster login from the `[hpc]` table.
`solo ml setup` writes it for you.

```toml title="config.toml"
[hpc]
host = "slurm-login.hpc-service.hu-berlin.de"
user = "<user>"
root = "/lustre/informatik/<user>/solo-ml"
uv_cache_dir = "/lustre/informatik/<user>/uv_cache"

[hpc.env]
MLFLOW_TRACKING_URI = "https://mlflow.example.org"
```

| Key             | Meaning                                                                      |
| --------------- | ---------------------------------------------------------------------------- |
| `host`, `user`  | SSH login node and your user name on it                                      |
| `port`          | SSH port, 22 by default                                                      |
| `identity`      | Private key. Without it the SSH agent and `~/.ssh/id_*` are tried             |
| `root`          | Folder on the cluster for runs, caches and datasets                          |
| `uv_cache_dir`  | uv's package cache, `<root>/uv_cache` by default                             |
| `sync_on_login` | Run `uv sync` on the login node before submitting (compute nodes offline)    |
| `[hpc.env]`     | Environment variables for every job. Keep secrets in `~/.config/solo-ml/env` on the cluster instead |

## Local environment variables

`[local.env]` holds environment variables for the `solo ml` commands that work
on your own machine: [`solo ml promote`](ml.md#promoting-a-policy) and
[`solo ml run --local`](ml.md#running-a-task-on-your-own-machine).

```toml title="config.toml"
[local.env]
MLFLOW_TRACKING_URI = "https://mlflow.example.org"
MLFLOW_TRACKING_USERNAME = "<user>"
MLFLOW_TRACKING_PASSWORD = "<password>"
```

A variable that is set in your shell wins over the one here. These values never
go to the cluster. They are stored as plain text, so keep the file to yourself
(`chmod 600 ~/.config/solo/config.toml`).

## Location

The first of these that applies wins:

1. `$SOLO_CONFIG_DIR/config.toml` if `SOLO_CONFIG_DIR` is set
2. `$XDG_CONFIG_HOME/solo/config.toml` if `XDG_CONFIG_HOME` is set
3. `~/.config/solo/config.toml` (`%APPDATA%\solo\config.toml` on Windows)

Print the path in use with:

```sh
solo config path
```

## Viewing and changing it

```sh
solo config        # workspace, repositories and which env vars are set
```

It lists the variables of `[hpc.env]` and `[local.env]` by name and never shows
their values. It warns if `MLFLOW_TRACKING_URI`, `MLFLOW_TRACKING_USERNAME` or
`MLFLOW_TRACKING_PASSWORD` is not in `[hpc.env]`. The last two are fine to leave
out if they are in `~/.config/solo-ml/env` on the cluster, which `solo` can't
see from your machine.

!!! warning "Keep the password out of `[hpc.env]`"

    Everything in `[hpc.env]` is written into the job script, and the job script
    is saved to MLflow with the run. `solo config` warns if the password is there.

You can edit the file by hand, but `solo init --repo NAME=PATH` is safer: it
checks that the folder exists and is a git repository, and warns if its
`origin` doesn't look like the repository you named.

!!! tip "Testing without touching your real config"

    Point `SOLO_CONFIG_DIR` at a scratch folder:

    === "Linux / macOS"

        ```sh
        SOLO_CONFIG_DIR=/tmp/solo-test solo init --no-clone
        ```

    === "Windows (PowerShell)"

        ```powershell
        $env:SOLO_CONFIG_DIR = "$env:TEMP\solo-test"
        solo init --no-clone
        Remove-Item Env:SOLO_CONFIG_DIR
        ```
