---
icon: lucide/code
---

# Development

Working on `solo` itself. The source is at
[SoloBots/solo-cli](https://github.com/SoloBots/solo-cli).

## Building and testing

```sh
cargo run -- init --help   # run the CLI from source
cargo test                 # unit tests
cargo fmt                  # format
cargo clippy --all-targets -- -D warnings
```

CI runs `cargo fmt --check`, the clippy command above and `cargo test` on every
pull request and every push to `main`. Install the
[pre-commit](https://pre-commit.com) hooks to catch problems before you push:

```sh
pre-commit install
```

!!! warning

    Set `SOLO_CONFIG_DIR` to a scratch folder while testing so you don't
    overwrite your real config.

## Project layout

```text
build.rs                   the version for `solo --version`, from `git describe`
src/
├── main.rs                entry point and error reporting
├── shell.rs               interactive `solo>` session and its history
├── interrupt.rs           Ctrl+C in the interactive session stops a command, not `solo`
├── config.rs              loading and saving the config file
├── repos.rs               the list of team repositories and git helpers
├── commands/              one module per subcommand: arguments and output
│   ├── init.rs            `solo init`
│   ├── install.rs         `solo install`
│   ├── config.rs          `solo config`
│   ├── core.rs            `solo core status`, `build` and `deploy`
│   ├── robot.rs           `solo robot init` and `check`
│   ├── ml/                `solo ml`, one file per subcommand
│   │   └── cluster.rs     logging in to the cluster and running commands there
│   └── gc.rs              GameController packet parser and listener
├── ml/                    solo-ml tasks and runs, used by `commands/ml/`
│   ├── task.rs            `task.toml` files and rendering their sbatch scripts
│   ├── snapshot.rs        packing a solo-ml checkout for a run
│   ├── runs.rs            run folders on the cluster and what `clean` removes
│   ├── queue.rs           how busy a Slurm partition is, for `solo ml status`
│   ├── mlflow.rs          runs and their files from the MLflow REST API
│   └── promote.rs         pinning a policy in `solo-core/models/`
├── robot/                 talking to a robot (and the cluster)
│   ├── files.rs           the `[[files]]` entries both solo-core manifests use
│   ├── init_manifest.rs   `config/init/init_manifest.toml`, for `solo robot`
│   ├── deploy_manifest.rs `robot/deploy.toml`, for `solo core build` and `deploy`
│   └── ssh.rs             SSH client for commands and file copies
└── ui/                    prompts and the folder picker
```

## Finding repositories

Other commands should read repository locations through the config instead
of guessing paths:

```rust
let config = Config::load()?;
let core = config.require_repo("solo-core")?; // (1)!
```

1.  Fails with a helpful error that points to `solo init` if solo-core isn't
    set up yet.

## Releasing

Push a tag that is `v` followed by a version number (for example `v0.2.0`).
The version shown by `solo --version` only uses tags that match `v[0-9]*`:

```sh
git tag v0.2.0
git push origin v0.2.0
```

The release workflow builds the binaries for Linux, macOS (Intel and Apple
Silicon) and Windows and attaches them to a GitHub release.

### Version numbers

`solo --version` takes its version from git, not from `Cargo.toml`. At build
time `build.rs` runs `git describe --tags` against the newest tag that matches
`v[0-9]*`. Examples, with `v0.0.6` as the latest tag:

| Build                                         | `solo --version`                                           |
| --------------------------------------------- | ---------------------------------------------------------- |
| On the tag `v0.0.6` (release binaries)        | `solo v0.0.6`                                              |
| 3 commits after `v0.0.6`                      | `solo v0.0.6-dev (3 commits after v0.0.6, abc1234)`        |
| Same, with uncommitted changes                | `solo v0.0.6-dev (3 commits after v0.0.6, abc1234, dirty)` |
| A git checkout without tags                   | `solo 0.1.0 (abc1234)` (`Cargo.toml` version and commit)   |
| No git, e.g. a source archive                 | `solo 0.1.0` (the `Cargo.toml` version)                    |

Releases up to `v0.0.5` were built before this and print the `Cargo.toml`
version (`solo 0.1.0`).

So you don't need to bump `Cargo.toml` before tagging. A clone only knows
the tags it has fetched; run `git fetch --tags` if your build reports an old
tag. The release workflow checks out the full history (`fetch-depth: 0`) for
the same reason.
