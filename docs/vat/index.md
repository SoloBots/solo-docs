---
icon: lucide/chart-network
---

# Visual Analytics Tool

The Visual Analytics Tool (VAT) is the team's website at
<https://vat2.berlin-united.com>. It is for looking at robot logs and game videos, and for
running **our soccer code in the 2D and 3D simulators**. You start a simulation from the
website, it runs in the cluster, and you watch the result in the browser.

These pages explain where the robots' logs are stored, what you can do on the simulation
pages and what happens behind each button.

| Page | What it is for |
| --- | --- |
| [Log folders](log-folders.md) | How the folders with logs of real games are named |
| [Simulator builds](builds.md) | Pick a commit, build its simulator, read the build log, rebuild |
| [2D games](games-2d.md) | Play 2D games and batches, watch replays, try behaviors live in the browser |
| [3D games](games-3d.md) | Play a 3D game with the walking policy and one robot program per player, then watch the replay |
| [Runs, logs and cleanup](runs.md) | Live logs, the run list, deleting old runs |

The code of the website is in [SoloBots/Visual-Analytics-Tool-2](https://github.com/SoloBots/Visual-Analytics-Tool-2).
Its README lists the API and the server settings.

## The systems that come together

A simulation touches several repositories and services (the container images are
in [Images](#images) below). Your browser only talks to the
website. The website reads the code from GitHub, starts **Kubernetes Jobs** that build and
play, and keeps their results in **SeaweedFS**, an S3-compatible file store in the cluster.

```mermaid
flowchart TB
    subgraph you["Your computer"]
        browser["Browser<br/>React app, three.js,<br/>WebAssembly simulators"]
    end

    subgraph github["GitHub"]
        core["solo-core<br/>robot code, simulators,<br/>behaviors, models"]
        ml["solo-ml<br/>policy runtime"]
    end

    subgraph cluster["Kubernetes cluster"]
        subgraph web["VAT"]
            frontend["frontend<br/>nginx + React build"]
            backend["backend<br/>Django API"]
            db[("Postgres<br/>runs, builds, users")]
        end
        subgraph sim["namespace vat2-sim"]
            buildjob["build Job<br/>sim-clone + sim-build"]
            gamejob["game Jobs<br/>sim-game / sim-game3d"]
        end
        s3[("SeaweedFS<br/>bucket vat-simulator")]
    end

    browser -- "HTTPS /api" --> frontend --> backend
    backend --> db
    backend -- "branches, commits,<br/>trees, behaviors" --> core
    backend -- "starts, watches,<br/>reads logs" --> buildjob
    backend -- "starts, watches,<br/>reads logs" --> gamejob
    backend -- "reads files,<br/>signs upload URLs" --> s3
    buildjob -- "git clone" --> core
    buildjob -- "git fetch" --> ml
    buildjob -- "uploads build" --> s3
    gamejob -- "downloads build,<br/>uploads results" --> s3
```

## Where everything runs

| Part | Runs where | What it does |
| --- | --- | --- |
| React app | your browser | All pages. It also plays replays and runs the live 2D game and the 3D field preview as WebAssembly, so these cost the cluster nothing |
| `frontend` | cluster, a pod | nginx serves the React build and forwards `/api/` to the backend |
| `backend` | cluster, a pod | Django. Lists commits from GitHub and GitLab, starts Jobs, follows them, serves results and logs |
| simulation worker | cluster, a pod | Django too. Collects the results of finished Jobs and starts waiting builds and games |
| Postgres | cluster | Users, code repositories, simulator builds, runs and games (not the files) |
| build Job | cluster, namespace `vat2-sim`, one pod per build | Clones one commit and builds the simulators. Up to `VAT_SIM_MAX_PARALLEL_BUILDS` (2) at once |
| game Job | cluster, namespace `vat2-sim`, one pod per game | Plays one game headless and uploads the result. Up to `VAT_SIM_MAX_PARALLEL_GAMES` (4) at once |
| SeaweedFS | cluster | Holds builds (`yabsl-sim/<build key>/`) and game results (`games/<game id>/`) |
| GitHub | github.com | The code (solo-core, your forks, solo-ml) and the container images (ghcr.io) |

Builds and games go on **while nobody has the page open**. Every 5 seconds, the simulation
worker records finished Jobs and starts waiting builds and games as soon as a slot is free.
So you can start a large batch, close the page and look at the results later. An open page
also asks for the state itself, so it is up to date right away.

### Who can do what

The Jobs never get the cluster's storage keys. The backend gives each Job **presigned
URLs** that allow exactly the uploads it needs. A build may write only its own files.
A game may write only below its own `games/<id>/` folder. Only the clone step of a build
sees a GitHub token, and only as a file, never in the Job's environment.

### Network

The pods in `vat2-sim` cannot reach every host on the internet. git over `github.com`
works, but `api.github.com` and PyPI do not. That is why:

- the build fetches solo-ml with git, not through GitHub's API, and
- the 3D game's Python packages (MuJoCo, onnxruntime, ...) are built into the
  `sim-builder` image instead of being installed when a game starts (see
  [3D games](games-3d.md#python-packages)).

## Images

GitHub Actions in the VAT repository builds three images and pushes them to ghcr.io when
their folder changes on `main`:

| Image | Folder | Used by |
| --- | --- | --- |
| `visual-analytics-tool-2-frontend` | `frontend/` | the website |
| `visual-analytics-tool-2-backend` | `backend/` | the website |
| `visual-analytics-tool-2-sim-builder` | `sim-builder/` | every build and game Job (Rust, Node, uv, Python 3.12, the 3D server's packages) |

Build and game Jobs always pull `sim-builder:latest`, so a merged change to `sim-builder/`
takes effect with the next build or game. To use it on a commit that was already built,
press **Rebuild**.
