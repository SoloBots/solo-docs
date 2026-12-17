---
icon: lucide/wrench
---

# Tools and workflow

All YABSL tools are part of [solo-core](https://github.com/SoloBots/solo-core) and use
the same compiler, so a behavior that is fine in the editor is fine in the simulator
and on the robot.

| Tool | Where | What it does |
|------|-------|--------------|
| `yabslc` | `src/bin/yabslc.rs` | compiles `behavior/*.yabsl` into `behavior/behavior.ybc` |
| debug server | port 5401 on the robot | `behavior:reload`, `behavior:agent <name>` |
| YABSL editor | `tools/yabsl-editor` | editing with live errors, completion and graphs |
| 2D simulator (sim2d) | `tools/sim2d` | 2D games of two teams in a window or the browser, hot reload, replays, game API |
| `print_behavior.py` | `tools/print_behavior.py` | prints the behavior's decisions from a robot log |

## Changing the behavior on a robot

```sh
cargo run --bin yabslc                                   # behavior/*.yabsl -> behavior/behavior.ybc
scp behavior/behavior.ybc booster@<robot-ip>:solo/behavior/
echo "behavior:reload" | nc -q 2 <robot-ip> 5401          # answers "loaded ..." or the error
echo "behavior:agent stand" | nc -q 2 <robot-ip> 5401     # run another agent
```

- The robot loads the new file into a new engine and switches only if that works.
  If the file is broken or was compiled for other protos, the old behavior keeps
  running, and the answer and the log say why.
- Commands are handled at the start of the next Cognition frame, never in the middle
  of one.
- Without any behavior file the robot stands.

!!! warning "Same version"
    Compile with the solo-core version that runs on the robot. A program compiled for
    other `proto/*.proto` files is refused (see
    [the representations hash](symbols-and-protos.md#the-representations-hash)).

## Editor

```sh
cargo run -p yabsl-editor               # opens ./behavior
cargo run -p yabsl-editor -- <folder>
```

The editor, in the spirit of Berlin United's
[xabsleditor](https://github.com/BerlinUnited/xabsleditor), runs the real compiler on
every edit:

- errors are underlined and listed under Problems, and options that no agent uses are
  listed too,
- completion for input and output symbols from the protos (`ball_model.` lists its
  fields), options, states after `goto`, parameters, enum values, constants and
  functions,
- the right panel shows the state machine of the option under the cursor, or the
  graph of which options call which,
- **Compile behavior.ybc** (Ctrl/Cmd+B) saves all files and writes the file to upload.

It is a separate crate, so `cargo build` in solo-core does not need it. It needs a
recent Rust (1.100 works) and, on Linux, the X11/Wayland and Vulkan development
packages listed in `tools/yabsl-editor/README.md`.

## Simulator

```sh
cargo run -p sim2d                                  # both teams play ./behavior
cargo run -p sim2d -- behavior ../other/behavior    # team 4 vs. team 99
cargo run -p sim2d -- --replay game.replay.gz       # watch a recorded game
cargo run -p sim2d -- --web                         # in the browser, see below
```

A 2D game of two teams of three robots on an HSL KidSize field. Each robot runs its
team's behavior with the real engine at 30 frames per second. It tests decisions, not
motions or perception: robots are circles that walk at the requested speed and see
perfectly within 6 m and ±60°.

- **Hot reload:** when a file in a team's folder changes, that team's behavior is
  recompiled and restarted, like `behavior:reload`.
- **Debugging:** click a robot to see its `BehaviorTrace` for the last frame: options
  and states, every `if` with its result, inputs read and outputs written.
- **Situations:** pause, step frame by frame, run up to 8× faster, drag the ball or a
  robot, let a robot fall.
- **Kicking:** `MOTION_TYPE_KICK` with `kick_direction` works only in the simulator so
  far; the robot stands instead.

The same Rust code runs in three places. Only where the game runs and who draws it differ:

| | Where the game runs | Who draws it | Used for |
|---|---|---|---|
| Window (`cargo run -p sim2d`) | the `sim2d` program on your computer | the same program | working on a behavior at your desk, hot reload |
| Browser view (`--web`, `--serve`) | the `sim2d` program, locally or in a container | a React page that gets each frame over a WebSocket | the same in a browser; the game API plays headless games and batches |
| WebAssembly (`tools/sim2d/wasm`) | inside the browser page, no server | that page | **Watch live** in the [Visual Analytics Tool](../vat/games-2d.md), stored as a run |

### In the browser

`sim2d --web` plays the same live game, and serves a browser view of it (a React
app in `tools/sim2d/web`) on <http://127.0.0.1:8080>. The view does everything the
window does: controls, dragging, agents, the selected robot's trace. A second tab lists
the games of the game API and plays their replays or a replay file opened from disk.

```sh
cd tools/sim2d/web && npm ci && npm run build && cd -   # once, and after changes to web/
cargo run -p sim2d -- --web
```

The game runs in `sim2d` and sends each frame over a WebSocket, so the browser
only draws. On a computer without a desktop, build without the window:
`cargo run -p sim2d --no-default-features --features server -- --web 0.0.0.0:8080`.

### Game API

`sim2d --serve` plays games on request, headless and as fast as the CPU allows (a
10 minute game takes about 2 s). It is meant to run as a service in Kubernetes, to
compare two versions of a behavior over many games:

| Request | Does |
|---------|------|
| `POST /games` | starts a game with each team's `.yabsl` files, answers with its id |
| `GET /games`, `GET /games/<id>` | status, score and events |
| `GET /games/<id>/replay` | the replay of a finished game |
| `DELETE /games/<id>` | deletes a game |

```sh
python tools/sim2d/play_game.py --server http://localhost:8080 \
  behavior ../other/behavior --seconds 300 --replay game.replay.gz
```

The Dockerfile and Kubernetes manifests are in `tools/sim2d/`. See its README for
the request format and deployment. The image includes the browser view, so after
`kubectl port-forward service/sim2d 8080:80` the cluster's games can be watched at
<http://localhost:8080/#replays>.

## Reading the behavior from logs

The robot logs a `BehaviorTrace` in every Cognition frame and the compiled
`YabslProgram`, with the source code, in the first frame and after each reload (see
[Symbols and protos](symbols-and-protos.md#protos-all-the-way-down)).

```sh
python tools/print_behavior.py logs/cognition_<time>.log 100 120
```

```text
frame 1  t=0.014s  agent soccer
  play_soccer() -> wait  [option 0 ms, state 0 ms]
    if (fall_down_state.fallen) = false   behavior/play_soccer.yabsl:5
    if (game_control_data.state == GAME_STATE_PLAYING) = false   behavior/play_soccer.yabsl:11
  inputs: fall_down_state.fallen=false, game_control_data.state=GAME_STATE_INITIAL
  motion_request.motion = MOTION_TYPE_STAND  by play_soccer
```

Because the engine only uses `frame_info.time_ms` as its clock, running a program from
the start of a log on the logged inputs gives the same decisions as on the robot. A
changed behavior can be tested against a recorded game as long as everything it reads
is in the log: `CognitionLogFrame` holds the representations that make up
`BehaviorInput` (except `motion_info` so far), and the trace only holds the inputs the
recorded behavior actually read.
