---
icon: lucide/box
---

# 3D games

The 3D simulator is in solo-core's `tools/sim3d`. Booster K1 robots walk on a soccer field
in **MuJoCo**. Unlike the 2D simulator, every robot runs the **real robot program**: one
`solo --platform sim3d` process per player, with the same modules and behavior as on the
robot. Only the input and output modules are swapped for the simulator. Walking comes from
the **RL walking policy** that was promoted into solo-core's `models/rl-k1-walk`.

On the 3D page there are two buttons for a ready [build](builds.md). They do very
different things.

| | Run a 3D game | Preview the field |
| --- | --- | --- |
| Runs where | in the cluster, as a game Job | in your browser (MuJoCo as WebAssembly) |
| Robot code | `solo` with your behavior, one process per robot | none: the robots only stand or fall |
| Walking policy, referee | yes | no |
| You see | a **replay** once the game is over | the field live, while you look around |
| Saved | yes, as a run with recording and logs | nothing |

## Run a 3D game

Pick the **game length** (1, 2, 5 or 10 minutes of game time on the referee's clock) and
press **Run a 3D game**. The run page opens and waits. The game runs **headless**: nobody
watches it while it plays. When it is done, the page downloads the recording and plays it.
A 2-minute game takes a few minutes.

For now both teams play this commit's behavior. The scene is `tools/sim3d/scenes/demo.toml`:
two robots per team, blue is team 4 and red is team 99.

### What happens

```mermaid
sequenceDiagram
    actor You
    participant Page as Browser
    participant API as VAT backend
    participant S3 as SeaweedFS
    participant Job as game Job (sim-game3d)

    You->>Page: Run a 3D game
    Page->>API: POST /api/simulations/games/ (kind 3d)
    API->>S3: games/<id>/teams.tar.gz (behavior/ from GitHub)
    API->>Job: start, with presigned URLs
    Job->>S3: download sim3d.tar.gz and the teams
    Note over Job: yabslc compiles the behavior<br/>then the game runs (below)
    Job->>S3: game.sim3d.gz, logs.tar.gz, summary.json (last)
    Page->>API: GET /api/simulations/<run id>/ (polls)
    API-->>Page: finished
    Page->>API: GET /api/simulations/games/<id>/recording/
    Note over Page: three.js plays the recording
```

### Inside the game pod

Everything of one game runs in **one pod**. The 3D server is a Python program with
MuJoCo. It starts one `solo` process per robot and talks to them over local TCP.

```mermaid
flowchart TB
    subgraph pod["game pod (sim-builder image)"]
        direction TB
        subgraph server["sim3d server (Python, MuJoCo)"]
            direction LR
            referee["referee<br/>GameController packets,<br/>whistle"]
            policy["walking policy<br/>policy.onnx in onnxruntime<br/>(policy_runtime.py from solo-ml)"]
            physics["MuJoCo physics<br/>all K1s, ball, field"]
            recorder["recorder<br/>25 frames per second"]
            policy -- "joint targets" --> physics --> recorder
        end
        subgraph robots["one solo --platform sim3d process per robot"]
            direction LR
            b1["blue-1<br/>team 4, player 1"]
            b2["blue-2<br/>team 4, player 2"]
            r1["red-1<br/>team 99, player 1"]
            r2["red-2<br/>team 99, player 2"]
        end
        server -- "SimStep every 20 ms:<br/>what the robot sees, GC packet, whistle" --> robots
        robots -- "MotionCommand:<br/>vx, vy, turn, head" --> server
    end
    recorder --> rec[("game.sim3d.gz")]
    robots --> logs[("logs.tar.gz<br/>every robot's log")]
```

- Each step (20 ms of game time), the server sends every robot a `SimStep`: what the robot
  perceives (time, its true pose, the ball if it is in view, torso angles), the
  GameController packet and the whistle.
- Each robot runs its Perception, Cognition and Motion for that frame and answers with a
  `MotionCommand`: walking speed (vx, vy, turn) and head angles. This is the same request
  that goes to Booster's walking on the real K1.
- The server feeds each command into the walking policy, which moves the robot's joints in
  MuJoCo. Then it steps the physics.
- The server waits for every robot before it steps (**lockstep**). A slow robot process
  slows the game down but never changes it. Headless, a game runs as fast as the pod can,
  several times real time.
- The **referee** runs the game (READY, SET, PLAYING, set plays, penalties, goals,
  FINISHED), like the GameController on a real field. 2D and 3D share it, see
  [Referee and GameController](../solo-core/referee.md).

The robots write their logs as on the real robot. They are packed into `logs.tar.gz`.

### The replay

The recording holds the robot model once and then every robot's joint positions, the
ball, the score and the game state at 25 frames per second. The run page draws it with
three.js: scrub the timeline (goals are marked), change the speed, and see each robot in its
team colour.

The run page also offers:

- **Download recording**: the `.sim3d.gz` file,
- **Robot logs**: `logs.tar.gz` with every robot's log, to read with solo-core's tools,
- **Game log**: the Job's own output (see [Runs, logs and cleanup](runs.md)).

## Preview the field

**Preview the field** loads the build's `scene3d.xml` and runs MuJoCo as WebAssembly in your
browser. The robots run no code, so they only stand or fall. It is for looking at the field
and the scene: drag to turn the view, right-drag to move it, scroll to zoom, double-click the
grass to put the ball there. It costs the cluster nothing and saves nothing.

## Python packages

The 3D server needs MuJoCo, NumPy, onnxruntime, protobuf and grpcio-tools. The game pods
cannot reach PyPI, so these packages are **built into the sim-builder image** at
`/opt/sim3d-venv`. Their versions are pinned in the VAT repository in
`sim-builder/sim3d-requirements.txt`.

Before a game, `sim-game3d` checks them against the server's `pyproject.toml` from the build.
If they match, the game log says `using the image's packages`. If they don't match, it
tries `uv sync`, which needs PyPI and fails in the cluster.

!!! note "When solo-core changes the server's packages"
    The check uses the version ranges in the build's `pyproject.toml` (for example
    `numpy>=2`, `mujoco==4.0.1`), not its `uv.lock`. A newer lock alone does not break games.
    Games of a build fail only when its `pyproject.toml` adds a package or asks for versions
    the image doesn't have.

    Then update `sim-builder/sim3d-requirements.txt` in the VAT repository so the image
    satisfies the new ranges. Every game uses the same `sim-builder:latest` image, so the image
    must satisfy old and new builds alike. Pick versions inside both ranges where they overlap.
    If they can't overlap (for example a new exact `mujoco` pin), older builds stop playing
    3D games with the new image, and **Rebuild** does not help, because it uses the same
    image. Play their games from a newer commit instead.

## Not yet

- a different behavior per team (both play team 4's)
- watching a game live while it plays
- a real kick (kicks are scripted: the ball rolls off, the robot stands) and getting
  up in the 3D simulator
