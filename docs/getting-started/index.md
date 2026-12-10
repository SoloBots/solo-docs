---
icon: lucide/rocket
---

# Getting started

All you need to start is the `solo` command line tool. It checks your
machine, clones the team repositories and remembers where they live, so every
other command can find them.

## 1. Install `solo`

Download the binary for your system from the
[releases page](https://github.com/SoloBots/solo-cli/releases) and put it on
your `PATH`.

=== "Linux"

    ```sh
    mkdir -p ~/.local/bin
    chmod +x solo-linux-amd64
    mv solo-linux-amd64 ~/.local/bin/solo
    ```

=== "macOS (Apple Silicon)"

    ```sh
    mkdir -p ~/.local/bin
    chmod +x solo-macos-arm64
    mv solo-macos-arm64 ~/.local/bin/solo
    ```

=== "macOS (Intel)"

    ```sh
    mkdir -p ~/.local/bin
    chmod +x solo-macos-intel
    mv solo-macos-intel ~/.local/bin/solo
    ```

=== "Windows"

    Rename `solo-windows-amd64.exe` to `solo.exe` and move it to a folder
    that is on your `PATH`.

!!! warning "Release older than these docs?"

    If a command from this guide is missing or a binary for your system isn't
    on the releases page, install from source instead (see
    [Installation](../solo-cli/installation.md#from-source)).

See [Installation](../solo-cli/installation.md) for building from source and
other details.

## 2. Register an SSH key with GitHub

The SoloBots repositories are cloned over SSH. If you haven't already,
[add an SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

!!! tip "No SSH key?"

    Run `solo init --https` to clone over HTTPS instead.

## 3. Set up the repositories

```sh
solo init
```

This checks that `git`, `uv` and `npm` are installed, then clones the team
repositories into a folder you pick (or registers clones you already have).
See [Setting up a machine](../solo-cli/init.md) for every option.

## 4. Check the result

```sh
solo config
```

prints the workspace and the location of every repository. You are ready to
go. Next, you might want to [set up a robot](../solo-cli/robot.md).
