---
icon: lucide/download
---

# Installation

## Prebuilt binaries

Every tagged release publishes binaries on the
[releases page](https://github.com/SoloBots/solo-cli/releases):

| System                | File                     |
| --------------------- | ------------------------ |
| Linux (x86_64)        | `solo-linux-amd64`       |
| macOS (Apple Silicon) | `solo-macos-arm64`       |
| macOS (Intel)         | `solo-macos-intel`       |
| Windows (x86_64)      | `solo-windows-amd64.exe` |

Download the one for your system, rename it to `solo` (`solo.exe` on
Windows), make it executable and put it somewhere on your `PATH`:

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

If macOS refuses to open the binary because it is from an unidentified
developer, allow it once with `xattr -d com.apple.quarantine ~/.local/bin/solo`.

=== "Windows"

    Rename `solo-windows-amd64.exe` to `solo.exe` and move it to a folder
    that is on your `PATH`, for example `%USERPROFILE%\bin`.

!!! note "Is `~/.local/bin` on your `PATH`?"

    Most Linux distributions add it automatically once the folder exists.
    Otherwise add this line to your shell profile (`~/.bashrc`, `~/.zshrc`):

    ```sh
    export PATH="$HOME/.local/bin:$PATH"
    ```

!!! warning "Release older than these docs?"

    Releases are only published when a version is tagged, so the latest
    binary can lag behind `main`. If a command from these docs is missing or
    there is no binary for your system, [install from source](#from-source).

Check that it works:

```sh
solo --version
```

Releases after `v0.0.5` print their tag, such as `solo v0.0.6`; older ones
print `solo 0.1.0`. A build from a clone after a tag prints something like
`solo v0.0.6-dev (…)`. `cargo install --git` builds from a checkout without
tags, so it prints the `Cargo.toml` version and commit, such as
`solo 0.1.0 (abc1234)`. See [version numbers](development.md#version-numbers).

## From source

You need a recent stable [Rust toolchain](https://rustup.rs) (edition 2024).

=== "From GitHub"

    ```sh
    cargo install --git https://github.com/SoloBots/solo-cli
    ```

=== "From a clone"

    ```sh
    git clone git@github.com:SoloBots/solo-cli.git
    cd solo-cli
    cargo install --path .
    ```

### Alias to your clone

If you work on `solo` itself, you can run the release build in your clone
instead of installing a copy. `solo install` adds this line to `~/.bashrc`:

```sh
alias solo='/home/robot/solobots/solo-cli/target/release/solo'
```

```sh
cd solo-cli
cargo build --release
./target/release/solo install
source ~/.bashrc
```

After that every `cargo build --release` updates the `solo` you run. Running
`solo install` again is safe: it replaces an existing `alias solo=` line
instead of adding another one. Started from a debug build (`cargo run -- install`),
it points the alias at `target/release/solo` next to it. Use `--rc ~/.zshrc`
to write to another shell's startup file. Not available on Windows.

## Next steps

Run [`solo init`](init.md) to set up the team repositories.
