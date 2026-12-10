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

## Next steps

Run [`solo init`](init.md) to set up the team repositories.
