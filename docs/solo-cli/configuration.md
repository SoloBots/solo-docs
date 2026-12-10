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
solo config        # workspace and every registered repository
```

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
