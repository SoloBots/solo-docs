---
icon: lucide/book-open
---

# Command reference

| Command                   | Description                                                   |
| ------------------------- | ------------------------------------------------------------- |
| `solo`                    | Start an [interactive session](interactive.md)                |
| `solo init`               | [Set up the machine and the repositories](init.md)            |
| `solo config`             | Show the workspace and every registered repository            |
| `solo config path`        | Print the location of the [config file](configuration.md)     |
| `solo core`               | Open an interactive session in core mode                      |
| `solo core status`        | Show where solo-core is checked out and its git state         |
| `solo core compile-local` | Build solo-core for this machine *(not implemented yet)*      |
| `solo core compile-robot` | Cross compile solo-core for the robot *(not implemented yet)* |
| `solo robot init`         | [Copy the robot files](robot.md) from solo-core over SSH      |
| `solo robot check`        | Check which of those files are present on a robot             |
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

## `solo gc`

| Flag     | Effect                                   |
| -------- | ---------------------------------------- |
| `--port` | UDP port to listen on, `3838` by default |

## Environment variables

| Variable              | Effect                                                    |
| --------------------- | --------------------------------------------------------- |
| `SOLO_CONFIG_DIR`     | Folder for `config.toml`, overrides the default location  |
| `SOLO_ROBOT_PASSWORD` | Robot password for `solo robot`, skips the prompt         |
