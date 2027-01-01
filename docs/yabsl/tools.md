---
icon: lucide/wrench
---

# Tools and workflow

All YABSL tools are part of [solo-core](https://github.com/SoloBots/solo-core) and use
the same compiler, so a behavior that is fine in the editor is fine in the simulator
and on the robot.

| Tool | Where | What it does |
|------|-------|--------------|
| `yabslc` | `src/bin/yabslc.rs` | compiles `behavior/**/*.yabsl` into `config/behavior.ybc` |
| debug server | port 5401 on the robot | `behavior:reload`, `behavior:agent <name>` |
| YABSL editor | `tools/yabsl-editor` | editing with live errors, completion and graphs |
| 2D simulator (sim2d) | `tools/sim2d` | 2D games of two teams, live in the browser (hot reload, replays) or headless in Node |
| `print_behavior.py` | `tools/print_behavior.py` | prints the behavior's decisions from a robot log |

## Changing the behavior on a robot

```sh
cargo run --bin yabslc                                   # behavior/**/*.yabsl -> config/behavior.ybc
scp config/behavior.ybc booster@<robot-ip>:solo/config/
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
- **Compile behavior.ybc** (Ctrl/Cmd+B) saves all files and writes the file to upload,
  `config/behavior.ybc`.

It is a separate crate, so `cargo build` in solo-core does not need it. It needs a
recent Rust (1.100 works) and, on Linux, the X11/Wayland and Vulkan development
packages listed in `tools/yabsl-editor/README.md`.

## VS Code

`tools/vscode-yabsl` in solo-core is a small VS Code extension that highlights
`.yabsl` files: keywords, option and state names, `@parameters`, input and output
symbols, enum values and built-in functions. It also toggles `//` comments and
matches brackets. It does not check the code; use the editor or `yabslc` for errors.

```sh
cd tools/vscode-yabsl
npx @vscode/vsce package --skip-license
code --install-extension yabsl-0.1.0.vsix
```

Or run **Extensions: Install from VSIX...** in VS Code. With Remote - WSL, install it
from the WSL window.

## Simulator

The 2D simulator (`tools/sim2d`) is one Rust library compiled to **WebAssembly**. It
runs the same everywhere: in the browser for live games, in Node for headless games and
batches, and the same way in the [Visual Analytics Tool](../vat/games-2d.md) (Watch
live in the browser, game Jobs in Node). The same behaviors and seed give the same game
on your computer and in the cluster.

```sh
# once
rustup target add wasm32-unknown-unknown
cargo install --locked wasm-bindgen-cli --version <the wasm-bindgen version in Cargo.lock>
cd tools/sim2d/web && npm ci

# live game in the browser, both teams play behavior/ (http://localhost:5173)
npm run dev
SIM2D_TEAM99=../../../../other/behavior npm run dev   # team 99 plays another folder

# headless games and batches, from the repository root (build first: sh tools/sim2d/wasm/build.sh)
node tools/sim2d/node/play.mjs behavior ../other/behavior --games 20 --seconds 300
```

A 2D game of two teams of three robots on the field that the robot config chooses
(`config/general/field.toml`). Each robot runs its team's behavior with the real engine at 30 frames per second. It tests decisions, not
motions or perception: robots are circles that walk at the requested speed and see
perfectly within 6 m and ±60°.

- **Hot reload:** when a `.yabsl` file in a team's folder changes, the dev server tells
  the page, which compiles and swaps in that team's behavior, like `behavior:reload`.
- **Debugging:** click a robot to see its `BehaviorTrace` for the last frame: options
  and states, every `if` with its result, inputs read and outputs written.
- **Situations:** pause, step frame by frame, run up to 8× faster, drag the ball or a
  robot.
- **Replays:** "Save replay" saves the game so far; the tab Replays opens replay files,
  also those of `node/play.mjs` (`game.replay.gz`) and of the Visual Analytics Tool.
- **Kicking:** `MOTION_TYPE_KICK` with `kick_direction` works only in the simulator so
  far; the robot stands instead.

**Play a game** in the Visual Analytics Tool runs the same `node/play.mjs` in the cluster.
It writes `summary.json`, `frames/<n>.json.gz` and `game.replay.gz` for each game, and
prints team 4's record for a batch. A 10 minute game takes about 20 s. See
`tools/sim2d/README.md` for the options and the WebAssembly API.

## Reading the behavior from logs

The robot logs a `BehaviorTrace` in every Cognition frame and the compiled
`YabslProgram`, with the source code, in the first frame and after each reload (see
[Symbols and protos](symbols-and-protos.md#protos-all-the-way-down)).

```sh
python tools/print_behavior.py logs/cognition_<time>.log 100 120
```

```text
frame 1  t=0.014s  agent soccer
  soccer_agent() -> normal_soccer  [option 0 ms, state 0 ms]
    if (game_control_data.game_phase == GAME_PHASE_PENALTY_SHOOT_OUT) = false   behavior/agents/soccer_agent.yabsl:6
    play_soccer() -> stand  [option 0 ms, state 0 ms]
      if (fall_down_state.fallen) = false   behavior/options/game/play_soccer.yabsl:6
      if (game_control_data.state == GAME_STATE_READY) = false   behavior/options/game/play_soccer.yabsl:8
      if (game_control_data.state == GAME_STATE_SET) = false   behavior/options/game/play_soccer.yabsl:10
      if (game_control_data.state == GAME_STATE_PLAYING) = false   behavior/options/game/play_soccer.yabsl:12
  inputs: game_control_data.game_phase=GAME_PHASE_NORMAL, fall_down_state.fallen=false, game_control_data.state=GAME_STATE_INITIAL
  motion_request.motion = MOTION_TYPE_STAND  by play_soccer
  head_request.mode = HEAD_MODE_FORWARD  by play_soccer
```

Because the engine only uses `frame_info.time_ms` as its clock, running a program from
the start of a log on the logged inputs gives the same decisions as on the robot. A
changed behavior can be tested against a recorded game as long as everything it reads
is in the log. By default that is all of `BehaviorInput`; `log_writer.toml` can switch
representations off (see [What the robot logs](../solo-core/robot.md#what-the-robot-logs)).
The trace is not enough, it only holds the inputs the recorded behavior actually read.
