---
icon: lucide/bot
---

# Setting up a robot

`solo robot init` copies the files a robot needs (sounds, configs, the USB
"brainwasher" script and its systemd/udev setup) from your solo-core checkout
to a robot over SSH. `solo robot check` tells you which of them are missing
or differ from your checkout.
`solo robot export-engine` turns a YOLO model into a TensorRT engine on a robot.

```sh
solo robot init --dry-run           # list what would be copied
solo robot init -H 192.168.10.41    # asks for the password of `booster`
solo robot check -H 192.168.10.41   # compare the files with your checkout
```

!!! warning "Set up solo-core first"

    The list of files is read from your solo-core checkout, so solo-core has
    to be registered with [`solo init`](init.md) before you can use these
    commands.

## What gets copied

The list of files lives in solo-core, in
[`config/init/init_manifest.toml`](https://github.com/SoloBots/solo-core/blob/main/config/init/init_manifest.toml),
not in `solo`. That way the files always match the solo-core branch you have
checked out, and adding a file to the robot needs no new release of `solo`.

```toml title="config/init/init_manifest.toml (excerpt)"
version = 1

after = [ # (1)!
  "systemctl daemon-reload",
  "udevadm control --reload-rules",
]

[[files]]
source = "media" # (2)!
target = "/home/booster/solo/media"

[[files]]
source = "config/init/brainwash"
target = "/usr/bin/brainwash"
mode = "755" # (3)!
root = true  # (4)!
```

1.  Shell commands that run on the robot as root once every file is in place.
2.  Path relative to the root of solo-core. A folder copies everything in it.
3.  Optional octal permissions. Defaults to `644`.
4.  Set for anything outside the user's home folder. The file is moved into
    place with `sudo`.

To add a file to the robot, add a `[[files]]` entry to `config/init/init_manifest.toml`
in solo-core and run `solo robot init` again.

The init manifest is only for the one-time setup of a robot. Building and copying
the robot program is a separate step with its own manifest, `robot/deploy.toml`:
see [`solo core`](core.md).

## How it works

1. `solo` reads `config/init/init_manifest.toml` from your solo-core checkout and shows the
   branch it uses.
2. It logs in to the robot over SSH. The password is asked for once and also
   used for `sudo`.
3. Files are uploaded to a temporary folder and then moved into place with
   `install`, setting the requested permissions.
4. Entries marked `root = true` and the `after` commands run through `sudo`.

`solo robot check` changes nothing on the robot. It compares the SHA-256 checksum of every
file with the one in your solo-core checkout, uncommitted changes included, and shows:

| | Meaning |
| --- | --- |
| ✅ | same content as in your checkout |
| 🔄 | different content: outdated, changed on the robot, or from another branch |
| ❌ | missing on the robot |
| ❓ | could not be read by the user you log in with |

Unless every file is ✅, it exits with an error; run `solo robot init` to copy the files
again. Permissions are not compared.

## YOLO models to TensorRT engines

Vision models trained with [ultralytics](https://docs.ultralytics.com) are `.pt`
files in solo-core's `models/vision` folder. On the robot they run as TensorRT
engines, and an engine only works on the GPU and TensorRT version it was built
with, so it is built on the robot itself:

```sh
solo robot export-engine -H 192.168.10.41            # the only model, or pick one
solo robot export-engine yolo26n -H 192.168.10.41    # models/vision/yolo26n.pt
solo robot export-engine yolo26n --imgsz 480 --fp32  # other build options
```

1. The `.pt` is uploaded to a temporary folder on the robot.
2. The robot's system `python3`, which has ultralytics, runs the equivalent of
   `YOLO("yolo26n.pt").export(format="engine", device=0, half=True)`. Its output
   is shown as it runs; the build takes a few minutes.
3. The engine is copied back to `models/vision/yolo26n.engine`, next to the
   `.pt`, and the temporary folder is removed.

A `yolo26n.engine.toml` next to the engine records where it came from: the `.pt`
and both sha256 sums, the robot, the build options and the robot's GPU, L4T
(JetPack), TensorRT, torch and ultralytics versions. After a JetPack or TensorRT
update on the robots, build the engine again.

!!! tip "Out of GPU memory?"

    Building an engine needs a lot of GPU memory. If it fails, stop the robot
    program and try again.

## Options

`init`, `check` and `export-engine` accept:

| Flag             | Effect                                          |
| ---------------- | ----------------------------------------------- |
| `-H, --host`     | Robot IP or hostname (asked for if omitted)     |
| `-u, --user`     | SSH user, `booster` by default                  |
| `-p, --port`     | SSH port, 22 by default                         |
| `-i, --identity` | Log in with a private key instead of a password |

`solo robot init` also takes `--dry-run` to list the files without
connecting to the robot.

!!! tip "Scripting"

    Set `SOLO_ROBOT_PASSWORD` to skip the password prompt:

    ```sh
    SOLO_ROBOT_PASSWORD=secret solo robot init -H 192.168.10.41
    ```
