---
icon: lucide/laptop
---

# Setting up a machine

Run the setup once on every new machine:

```sh
solo init
```

`init` checks that the required programs are installed and then asks how you
want to set up the repositories.

## Required programs

| Program | Needed for                            |
| ------- | ------------------------------------- |
| `git`   | Cloning and updating the repositories |
| `uv`    | The Python tooling                    |
| `npm`   | Building the web tools                |

A missing program is reported but doesn't stop the setup. Pass
`--skip-deps` to skip the check.

## Choosing how to set up the repositories

=== "Clone them into a folder"

    A folder picker opens. Every repository that isn't set up yet is cloned
    into the chosen folder, and that folder is saved as your *workspace*.

    - Repositories that are already cloned there are reused.
    - A repository that is already registered somewhere else keeps its
      registration. Use `solo init --repo solo-core=/new/path/solo-core` to
      move it.

=== "Use repositories I already cloned"

    For each repository you choose what to do:

    - **Keep it**: only shown when the repository is already set up.
    - **Choose its folder**: opens the folder picker. Open the clone and press
      ++space++.
    - **Type its path**: enter the folder as text.
    - **Clone it into a folder**: only shown when the repository is not set up.
      Pick a folder in the folder picker and the repository is cloned into
      `<folder>/<name>`.
    - **Skip**: only shown when the repository is not set up.

Either way, the location of every repository is saved to the
[config](configuration.md), so other commands (for example `solo core status`)
can find them.

!!! tip

    You can run `solo init` again at any time to clone missing repositories or
    update paths.

## Repositories

| Name              | What it is                                      |
| ----------------- | ----------------------------------------------- |
| `solo-cli`        | This tool                                       |
| `solo-docs`       | Team documentation                              |
| `solo-core`       | Monolithic robot control software               |
| `solo-ml`         | Training tasks that run on the HPC cluster      |
| `GameController`  | Official RoboCup Humanoid League GameController |

The SoloBots repositories are cloned over SSH, so you need an
[SSH key registered with GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).
Pass `--https` to clone over HTTPS instead. The GameController is always
cloned over HTTPS.

## Non-interactive setup

Every question has a flag, which is handy for scripts and CI:

```sh
# Clone everything into ~/solobots without asking
solo init --yes --workspace ~/solobots

# Tell solo about a repository you cloned yourself
solo init --repo solo-core=~/code/solo-core

# Use your own solo-core and clone everything else
solo init --workspace ~/solobots --repo solo-core=~/code/solo-core

# Only register folders, never clone
solo init --no-clone --repo solo-core=~/code/solo-core --repo solo-docs=~/code/solo-docs
```

| Flag               | Effect                                                                  |
| ------------------ | ----------------------------------------------------------------------- |
| `-w, --workspace`  | Folder to clone into, instead of the folder picker                      |
| `--repo NAME=PATH` | Register an existing clone instead of cloning it (repeatable)           |
| `--no-clone`       | Never clone, only register                                              |
| `--https`          | Clone over HTTPS instead of SSH                                         |
| `--skip-deps`      | Skip the check for required programs                                    |
| `-y, --yes`        | Don't ask anything. Uses the saved workspace if `--workspace` is absent |

!!! info "How the flags combine"

    - `--repo` without `--workspace` only registers the given folders and
      clones nothing.
    - `--repo` together with `--workspace` registers those folders and clones
      every other repository into the workspace.
    - `--yes` without `--workspace` clones into the saved workspace, or skips
      cloning if there is none yet.

`--repo` checks that the folder exists and is a git repository before saving
it.
