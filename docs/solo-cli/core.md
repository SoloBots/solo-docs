---
icon: lucide/hammer
---

# Building and deploying solo-core

`solo core build` cross compiles solo-core for the robot, and `solo core deploy`
builds it and copies the result to a robot over SSH.

```sh
solo core build                        # build the robot program and the behavior
solo core deploy --dry-run             # build and list what would be copied
solo core deploy -H 192.168.10.102     # build and copy, asks for the password of `booster`
solo core deploy -H 192.168.10.102 --no-build   # copy the last build again
solo core deploy -H 192.168.10.102 --player 3   # and give the robot player number 3
```

!!! warning "Set up the robot first"

    `deploy` copies the program and the behavior, not the one-time robot setup.
    Run [`solo robot init`](robot.md) once per robot before the first deploy.

Deploying never starts or restarts the program on the robot. Afterwards `solo`
tells you whether the old build is still running there, and how to start it:

```sh
ssh booster@192.168.10.102
cd ~/solo && ./solo
```

What the program then does on the robot, and how to make it stand and look around,
is in [Running solo-core on the robot](../solo-core/robot.md).

## How the robot build works

The Booster K1 runs Ubuntu 22.04 on an aarch64 Jetson. solo-core builds a static
`aarch64-unknown-linux-musl` binary, linked with the `rust-lld` that comes with
every Rust toolchain (set in solo-core's `.cargo/config.toml`). So the build needs
no C cross compiler, Docker or zig, works the same in WSL, Linux, macOS and
Windows, and doesn't depend on the glibc version of Booster OS.

The only setup is the Rust target, which `solo core build` installs with rustup
the first time if it is missing:

```sh
rustup target add aarch64-unknown-linux-musl
```

## What gets built and copied

Like the robot setup files, this is not decided by `solo` but by solo-core, in
[`robot/deploy.toml`](https://github.com/SoloBots/solo-core/blob/main/robot/deploy.toml).
It always matches the solo-core branch you have checked out.

```toml title="robot/deploy.toml"
version = 1

[build]
target = "aarch64-unknown-linux-musl" # (1)!
binaries = ["solo"]                   # (2)!
commands = [
  "cargo run --quiet --bin yabslc",   # (3)!
]

[[files]]
source = "target/aarch64-unknown-linux-musl/release/solo" # (4)!
target = "/home/booster/solo/solo"
mode = "755"

[[files]]
source = "config/behavior.ybc"
target = "/home/booster/solo/config/behavior.ybc"

[[files]]
source = "config/general"                   # (5)!
target = "/home/booster/solo/config/general"

[[files]]
source = "config/fields"
target = "/home/booster/solo/config/fields"

[player]
target = "/home/booster/solo/config/private/player.toml" # (6)!
```

1.  The robot's Rust target. Its linker is set in `.cargo/config.toml`.
2.  Built with `cargo build --release --target <target> --bin <name>`.
3.  Run on your machine from the root of solo-core after `cargo build`, here to
    compile `behavior/` into `config/behavior.ybc`. They run without a shell, so they behave the
    same on every system.
4.  `[[files]]` work exactly like in the [init manifest](robot.md#what-gets-copied),
    and may point at build results in `target/`. Unlike the init manifest, there
    are no `after` commands.
5.  The general [config](../solo-core/robot.md#player-numbers).
    `config/private/` only exists on the robot.
6.  Where `--player` (and `--team`) write the robot's
    [player number](../solo-core/robot.md#player-numbers).

## How it works

1. `solo` reads `robot/deploy.toml` from your solo-core checkout and shows the
   branch it uses.
2. It adds the Rust target with rustup if needed, runs `cargo build` and then
   the extra build commands.
3. It logs in to the robot and copies the files the same way as
   [`solo robot init`](robot.md#how-it-works): to a temporary folder first,
   then into place with `install`.
4. It checks with `pgrep` whether the program is already running.

Ctrl+C in the [interactive session](interactive.md) stops the build or the
upload and returns to the prompt.

## Options

`solo core deploy` takes the same connection flags as `solo robot init`:

| Flag             | Effect                                                      |
| ---------------- | ----------------------------------------------------------- |
| `-H, --host`     | Robot IP or hostname (asked for if omitted)                 |
| `-u, --user`     | SSH user, `booster` by default                              |
| `-p, --port`     | SSH port, 22 by default                                     |
| `-i, --identity` | Log in with a private key instead of a password             |
| `--no-build`     | Copy the last build instead of building first               |
| `--dry-run`      | Build and list the files without connecting to the robot    |
| `--player`       | Player number of this robot (1 to 20), written to its config |
| `--team`         | Team number, written together with `--player`               |

`SOLO_ROBOT_PASSWORD` skips the password prompt, as for `solo robot`.
