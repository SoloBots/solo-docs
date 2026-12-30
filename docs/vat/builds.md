---
icon: lucide/hammer
---

# Simulator builds

Before you can play a game, the simulator of the commit has to be built. You do this on
the **2D simulation** or **3D simulation** page.

1. In the **Code** panel, pick a repository (solo-core or your fork), a branch and a commit.
2. The panel shows the commit's **Simulator** status: *Not built yet*, *Queued*,
   *Building*, *Ready* or *Build failed*.
3. Press **Build simulator**. A build takes a few minutes. The page follows it by itself.

Where the repositories come from (shared ones, and your forks with your own GitHub token)
is set up under **Settings**.

Repositories on a GitLab server, such as the one of HU Berlin, can be added there too:
choose the server, and for a private project paste a *project access token* with the role
*Reporter* and the scope `read_api`. The project's maintainers create it in GitLab under
Settings → Access tokens. Their commits are listed, but simulators can only be built from
repositories on GitHub.

## What a build makes

One build makes everything both simulators need for that code:

| File in SeaweedFS | What it is | Used by |
| --- | --- | --- |
| `yabsl-sim.tar.gz` | the 2D simulator for game Jobs: its WebAssembly and `node/play.mjs` (older commits: the native program and its web view) | 2D game Jobs |
| `yabsl_sim_wasm.js`, `yabsl_sim_wasm_bg.wasm` | the 2D simulator as WebAssembly | **Watch live** in your browser |
| `scene3d.xml` | the 3D field and robots as a MuJoCo model | **Preview the field** in your browser |
| `sim3d.tar.gz` | the 3D game bundle: `solo`, `yabslc`, `sim3d-scene`, the 3D server, `config/`, `models/`, `proto/`, and solo-ml's `policy_runtime.py` | 3D game Jobs |
| `manifest.json` | what the build contains, written last | the backend |

The stored names stay the old ones (`yabsl-sim`) also for commits after the rename to
`tools/sim2d`, so builds made before it stay valid.

Older commits make fewer files: without `tools/sim3d` there is no 3D part, without
`tools/sim3d/server` there are no 3D games.

## The build key

A build is stored under its **build key**, the hash shown next to *Build key* in the
panel. It is **not a git commit**. It is a hash of the git tree ids of the folders the
simulator is built from:

- `src/`, `proto/`, `build.rs`, `Cargo.toml`, `Cargo.lock`
- `tools/sim2d` (`tools/yabsl-sim` in older commits), and `tools/sim3d` when it exists
- `config/` and `models/` when the commit has the 3D game server

The behaviors (`behavior/`) are **not** part of the key, because both simulators compile the
`.yabsl` files when a game starts. So every commit that only changes behaviors (also in
forks) shares one build. You build once and then play games with many behavior commits.
The panel says *same simulator code* when a commit uses a build that was made from
another commit.

## How a build runs

```mermaid
sequenceDiagram
    actor You
    participant Page as Browser
    participant API as VAT backend
    participant GH as GitHub
    participant K8s as Kubernetes (vat2-sim)
    participant S3 as SeaweedFS

    You->>Page: Build simulator
    Page->>API: POST /api/repos/<id>/commits/<sha>/build/
    API->>GH: tree ids of the simulator folders
    API->>API: build key, already built?
    API->>S3: presigned upload URLs for this key
    API->>K8s: start a build Job (sim-builder image)
    Note over K8s: clone (init container, sees the token):<br/>git fetch of exactly this commit
    Note over K8s: build: cargo build, npm build,<br/>wasm-bindgen, sim3d-scene, git fetch of solo-ml
    K8s->>S3: upload files, manifest.json last
    loop while the page is open
        Page->>API: GET .../build/ (every 5 s)
        API->>K8s: Job state
    end
    API->>S3: read manifest.json
    API-->>Page: Ready
```

At most two builds run at once; more wait as *Queued*. A build is stopped after 30 minutes.

## Build log

**Show build log** opens the log in a large window. While the build runs it shows
*live*, fetches new lines every two seconds and keeps the end in view. Scroll up to read,
and it stops following until you scroll back down. **Copy log** copies all of it, for
example to paste into an issue.

The log is kept after the build ends, also when it succeeded, so it can still be read
once the Job is gone (finished Jobs are removed after a day).

## Rebuild

A ready build is reused, so **Build simulator** does nothing for it. **Rebuild** builds
it again under the same key and replaces its files. Use it when the builder changed but
the code did not, for example after a change to the `sim-builder` image, or when solo-ml's
`policy_runtime.py` changed (the bundle takes solo-ml's `main` at build time).

Rebuild is refused while games are queued or running with that build, because they read
its files.

## When a build fails

The panel shows the error and **Build again**. Open **Show build log**: the end of the log
names the step that failed.

| Log ends with | Meaning |
| --- | --- |
| `sim-clone: ...` and nothing after it | the commit could not be fetched (a fork without your token, or a deleted commit) |
| a `cargo` error (`error[E...]`) | the code does not compile at this commit |
| `Failed to connect to ...` | the build pod could not reach a host (see [Network](index.md#network)) |
