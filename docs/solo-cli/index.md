---
icon: lucide/terminal
---

# solo-cli

`solo` is the command line hub for the SoloBots robot software. It sets up a
development machine, keeps track of where the team's repositories live, sets
up robots, builds and deploys solo-core to them and trains the solo-ml tasks
on the HPC cluster.

```text
$ solo init --workspace ~/solobots
✨ Solo setup

🔍 Checking required programs
  ✅ git  /usr/bin/git
  ✅ uv   /home/robot/.local/bin/uv
  ✅ npm  /usr/bin/npm

📂 Workspace: /home/robot/solobots
  📥 Cloning solo-cli
  ...

📦 Repositories
  solo-cli         ✅ /home/robot/solobots/solo-cli
  solo-core        ✅ /home/robot/solobots/solo-core
  ...

💾 Saved to /home/robot/.config/solo/config.toml
```

<div class="grid cards" markdown>

-   :lucide-download: __[Installation](installation.md)__

    Prebuilt binaries for Linux, macOS and Windows, or build from source.

-   :lucide-laptop: __[Setting up a machine](init.md)__

    `solo init`: check dependencies, clone and register repositories.

-   :lucide-bot: __[Setting up a robot](robot.md)__

    `solo robot init` and `solo robot check` over SSH.

-   :lucide-hammer: __[Building and deploying solo-core](core.md)__

    `solo core build` and `solo core deploy` to a robot.

-   :lucide-brain-circuit: __[Training on the HPC cluster](ml.md)__

    `solo ml`: submit solo-ml tasks to Slurm, follow them, promote policies
    and clean up.

-   :lucide-square-terminal: __[Interactive session](interactive.md)__

    Run `solo` without arguments for a prompt with history.

-   :lucide-radio: __[GameController](gamecontroller.md)__

    Watch the game state broadcast on the network.

-   :lucide-settings: __[Configuration](configuration.md)__

    Where the config lives and what is in it.

-   :lucide-book-open: __[Command reference](commands.md)__

    Every command and flag.

-   :lucide-code: __[Development](development.md)__

    Working on `solo` itself, project layout and releases.

</div>
