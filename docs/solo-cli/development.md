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

CI runs formatting, clippy and the tests on every pull request. Install the
[pre-commit](https://pre-commit.com) hooks to catch problems before you push:

```sh
pre-commit install
```

!!! warning

    Set `SOLO_CONFIG_DIR` to a scratch folder while testing so you don't
    overwrite your real config.

## Project layout

```text
src/
├── main.rs            entry point and error reporting
├── shell.rs           interactive `solo>` session
├── config.rs          loading and saving the config file
├── repos.rs           the list of team repositories and git helpers
├── commands/          one module per subcommand
│   ├── init.rs
│   ├── config.rs
│   ├── core.rs        `solo core build` and `deploy`
│   ├── robot.rs       `solo robot init` and `check`
│   └── gc.rs          GameController packet parser and listener
├── robot/             solo-core file manifest and the SSH client
└── ui/                prompts and the folder picker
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

Push a tag that starts with `v` (for example `v0.2.0`):

```sh
git tag v0.2.0
git push origin v0.2.0
```

The release workflow builds the binaries for Linux, macOS (Intel and Apple
Silicon) and Windows and attaches them to a GitHub release.
