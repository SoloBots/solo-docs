---
icon: lucide/database
---

# Symbols and protos

A behavior language is only useful if it can read what the robot knows and tell the
robot what to do. In XABSL these connections are called **symbols**: *input symbols*
for reading, *output symbols* for writing. This page explains where YABSL's symbols
come from, how values flow through a frame, how the compiled behavior and the logs are
stored as protobuf, and how all of this compares to Berlin United's XABSL setup in
[NaoTH](https://github.com/BerlinUnited/NaoTH).

!!! abstract "In one sentence"
    In YABSL the symbols **are** the fields of two protobuf messages,
    `BehaviorInput` and `BehaviorOutput` in `proto/behavior.proto`. NaoTH declares every
    symbol twice, once in a `.xabsl` symbol file and once in C++, and binds the two by
    name when the engine starts.

## Protobuf in solo-core

Every representation in solo-core (ball model, robot pose, motion request, ...) is
defined once in `proto/*.proto`. `build.rs` runs `prost-build` (with a bundled
`protoc`) and generates the Rust structs from them, and Python tools generate their
classes from the same files to read logs. `build.rs` also writes a *descriptor set*
(`descriptors.bin`): a machine-readable description of every message, field and enum,
which is compiled into the program.

YABSL uses that descriptor set twice:

- The **compiler** (and the editor) read it through
  [prost-reflect](https://docs.rs/prost-reflect) to find each symbol by name and check
  its type.
- **`build.rs`** reads it to generate `yabsl_access.rs`: a struct of references to the
  representations in `BehaviorInput` (`BehaviorInputRef`), one for the outputs
  (`BehaviorOutputMut`), a number for every symbol, and one `match` arm per symbol that
  reads or writes the field in the Rust struct, for example
  `Value::Number(input.ball_model.x as f64)`. The engine uses this code at run time.

## The two messages

```protobuf title="proto/behavior.proto"
// Everything a YABSL behavior can read.
message BehaviorInput {
  FrameInfo frame_info = 1;
  RoboCupGameControlData game_control_data = 2;
  FallDownState fall_down_state = 3;
  BallModel ball_model = 4;
  RobotPose robot_pose = 5;
  MotionInfo motion_info = 6;
  Whistle whistle = 7;
  PlayerInfo player_info = 8;
}

// Everything a YABSL behavior can set.
message BehaviorOutput {
  MotionRequest motion_request = 1;
}
```

## Every representation value is a symbol

`BehaviorInput` does not list single values. Each of its fields is a **whole
representation**, the same message type that the modules write to the blackboard.
That is why every value of these representations can be used in the behavior, without
any extra work:

1. **Modules write representations.** Every module in Cognition writes its
   representations to the blackboard: `GameController` writes
   `RoboCupGameControlData`, `WorldModel` writes `RobotPose` and `BallModel`. Values
   from the other threads (`FallDownState` and `MotionInfo` from Motion, `Whistle`
   from Audio) are copied to the blackboard at the start of the frame.
2. **Representations are protos.** The structure of each representation is defined
   once, in `proto/*.proto`. The Rust struct a module fills is generated from it.
3. **`behavior.proto` includes those protos.** `BehaviorInput` imports
   `ball_model.proto`, `robot_pose.proto` and so on and has one field per
   representation. Right before behavior control runs, Cognition hands the behavior a
   `BehaviorInputRef` with a reference to each of these representations on the
   blackboard, the same way it gives other modules their inputs. Nothing is copied.
4. **The compiler and build.rs read the protos.** They walk through `BehaviorInput`
   and every message inside it, so every number, `bool` and enum field of every
   included representation becomes an input symbol, named by its path, with generated
   code that reads it in place.

```text
WorldModel ──writes──▶ BallModel (proto/ball_model.proto)
                           │  float x, float y, optional uint64 time_last_seen_ms
                           ▼
BehaviorInputRef.ball_model (&BallModel on the blackboard)
                           ▼
symbols: ball_model.x, ball_model.y, ball_model.time_last_seen_ms
```

So when a module starts writing a new value, the behavior can use it as soon as the
field is in the representation's `.proto` file. There is no list of symbols to keep in
sync with the code.

The one choice that is made by hand is **which representations** are in
`BehaviorInput`. Today these are `FrameInfo`, `RoboCupGameControlData`,
`FallDownState`, `BallModel`, `RobotPose`, `MotionInfo`, `Whistle` and `PlayerInfo`
(the robot's team and player number from the [config](../solo-core/robot.md#player-numbers)). Raw perception
results such as `BallPercept` are left out on purpose: the behavior should decide on the
models, not on single camera frames. Adding a representation is one line in
`BehaviorInput` and one line in `cognition.rs` (see [Adding a symbol](#adding-a-symbol)).

### Input symbols

Every number, `bool` or enum field inside `BehaviorInput`, at any depth, is an input
symbol. Its name is its path of field names:

```protobuf title="proto/ball_model.proto"
message BallModel {
  // Position relative to the robot in meters, x forward and y to the left.
  float x = 1;
  float y = 2;
  // When the ball was seen last. Not set if it was never seen.
  optional uint64 time_last_seen_ms = 3;
}
```

gives the input symbols `ball_model.x`, `ball_model.y` and
`ball_model.time_last_seen_ms`.

| Proto field type | YABSL type |
|------------------|------------|
| `float`, `double`, all integer types | number (`float`) |
| `bool` | `bool` |
| an enum, e.g. `GameState` | that enum, values written with their proto names (`GAME_STATE_PLAYING`) |
| `optional` scalar | as above; `has(path)` tells whether it is set |
| message | not a symbol itself, name one of its fields |
| `string`, `bytes`, `repeated` | not supported (yet) |

An unset field reads as its default (0, `false`, or the enum's first value). For fields
where "not set" means something, such as "the ball was never seen", the proto uses
`optional`, and the behavior asks with `has(ball_model.time_last_seen_ms)`.

### Output symbols

Every number, `bool` or enum field inside `BehaviorOutput` is an output symbol, named
the same way: `motion_request.motion`, `motion_request.speed_x`,
`motion_request.kick_direction`, ...

The rules for writing them:

- **Every frame starts from the defaults.** Whatever no active state sets stays at the
  proto default, so a behavior can never forget to switch something off. The defaults
  are chosen to be safe: `MOTION_TYPE_STAND` is 0.
- **The later write wins.** Actions run from the top of the activation tree down, so a
  child option's write usually overrides its parent's. A parent can set safe defaults
  and a child sets only what it needs.
- **Outputs cannot be read.** A decision depends only on inputs, parameters and times,
  not on what another option happened to write earlier in the same frame.

Every write is recorded in the trace with the option that made it, and whether a later
write overrode it, so "who set the speed to 0?" can be answered from a log.

### Units

Symbols have the units of the representations: meters, radians, milliseconds, m/s and
rad/s. The proto comments say which. YABSL has no unit annotations; there is only one
source of truth, the `.proto` file.

## Adding a symbol

**A new value in a representation that is already in `BehaviorInput`**, for example
the ball's velocity in `BallModel`: add the field to `ball_model.proto` and let the
module (`WorldModel`) write it. That is all on the robot side; the behavior can read
`ball_model.velocity_x` after the next build.

**A new representation**, for example the robot's battery charge:

1. Add it to `BehaviorInput`:

    ```protobuf
    message BehaviorInput {
      ...
      Whistle whistle = 7;
      BatteryState battery_state = 8;   // new
    }
    ```

2. Add a reference to it in `src/threads/cognition.rs`, where `BehaviorInputRef` is
   built from the blackboard each frame. The Rust compiler points there if it is
   missing.

In both cases:

1. Build the robot program and deploy it to the robot. The robot can only supply the
   new field once it runs the new code, and it refuses behaviors compiled for the new
   protos until then.
2. Recompile the behavior with `yabslc` and reload it.

The editor offers the new symbol for completion and the compiler checks its type.
Nothing has to be registered, declared in a symbol file or kept in sync by hand.
New outputs work the same way: add a field to `BehaviorOutput` (or to
`MotionRequest`) and use it where Cognition hands the output to the other modules.

## Protos all the way down

The same idea is used for everything around the behavior, so all of it can be logged,
read from Python and looked at in tools:

| Message | File | What it is |
|---------|------|------------|
| `BehaviorInput`, `BehaviorOutput` | `proto/behavior.proto` | the symbols |
| `YabslProgram` | `proto/yabsl.proto` | the compiled behavior (`behavior.ybc`): options, states, decisions and expressions as a tree, plus every source file |
| `BehaviorTrace` | `proto/behavior.proto` | what the behavior did in one frame |
| `CognitionLogFrame` | `proto/log_frame.proto` | one log frame; holds the trace every frame and the program when it was (re)loaded |

### The compiled program

`behavior.ybc` is a serialized `YabslProgram`. Expressions in it are already resolved:
an input is stored as its path (`"ball_model.x"`), a parameter as an index, an enum
value with its name and number, and every `if` gets an id with its line and the source
text of its condition. The program contains the source of every `.yabsl` file, so a log
always has the exact code that produced its decisions.

### The representations hash

A behavior compiled against other protos would read the wrong fields. To prevent that,
`yabslc` stores a fingerprint of the descriptor set (FNV-1a over all `proto/*.proto`
definitions, without comments) in `YabslProgram.representations_hash`. The robot
compares it with its own and refuses a program that does not match:
`behavior:reload` answers with the error and the old behavior keeps running.

In practice: compile the behavior with the same solo-core version that runs on the
robot. The editor and the simulator use the compiler of the checkout they were built
from.

### The trace

`BehaviorTrace` is written every frame:

```protobuf
message BehaviorTrace {
  string agent = 1;
  uint64 program_hash = 2;                     // which YabslProgram this belongs to
  repeated BehaviorTraceOption options = 3;    // active options, in the order they ran
  repeated BehaviorTraceSymbol inputs = 4;     // every input that was read, with its value
  repeated BehaviorTraceWrite outputs = 5;     // every output write, in order
  repeated string errors = 6;
}
```

Each `BehaviorTraceOption` has its parent (so the activation tree can be rebuilt), the
active state and the state before it if it changed, option and state time, the
parameter values, and every `if` that was evaluated with its result. Each
`BehaviorTraceWrite` has the value, the option that wrote it and whether it was
overridden. `tools/print_behavior.py` prints it; the simulator shows the same data.

## How NaoTH does it

Berlin United's NaoTH code runs the original XABSL engine (C++, in
`Framework/Commons/Source/XabslEngine`) inside the module
`XABSLBehaviorControl` (`NaoTHSoccer/Source/Cognition/Modules/Behavior/XABSLBehaviorControl`).

### Symbols are declared twice

**1. In XABSL symbol files** (`Symbols/*.xabsl`), so the XABSL compiler knows names and
types:

```c title="Symbols/ball_symbols.xabsl"
namespace ball_symbols("Ball Symbols") {
  /** Position of the ball in x direction relative to the field in mm */
  float input ball.x [mm];
  /** Distance of the ball in mm */
  float input ball.distance "mm";
  ...
}
```

```c title="Symbols/motion_symbols.xabsl"
enum head.motion_type { hold, search, stabilize, look_straight_ahead, ... };
enum head.motion_type output head.motion_type;
float output head.point_in_world.x [mm];
```

**2. In C++ symbol modules** (`Symbols/*.cpp`), so the engine knows where the values
are. Each of the 14 modules (`BallSymbols`, `GameSymbols`, `MotionSymbols`,
`TeamSymbols`, `StrategySymbols`, `PathSymbols`, ...) is a NaoTH module that requires the
representations it needs and registers its symbols with the engine:

```cpp title="Symbols/BallSymbols.cpp"
void BallSymbols::registerSymbols(xabsl::Engine& engine)
{
  engine.registerDecimalInputSymbol("ball.x", &getBallModel().position.x);
  engine.registerDecimalInputSymbol("ball.distance", &getBallDistance);  // a function
  engine.registerBooleanInputSymbol("ball.percept.was_seen", &ballPerceptSeen);
  ...
}
```

```cpp title="Symbols/MotionSymbols.cpp"
engine.registerEnumeratedOutputSymbol("head.motion_type", "head.motion_type",
                                      &setHeadMotionRequest, &getHeadMotionRequestId);
engine.registerDecimalOutputSymbol("head.point_in_world.x",
                                   &getHeadMotionRequest().targetPointInTheWorld.x);
```

An input symbol is bound either to a variable (a pointer into a representation) or to
a getter function, which can compute something (`ball.distance`) or take parameters
(`atan2`, `min` in `MathSymbols`). Output symbols are bound to a variable or to a
setter and a getter. Enum values are registered element by element with
`registerEnumElement`. The names in the `.xabsl` file and in C++ must match exactly;
a mismatch shows up only when the engine loads the behavior.

There are also **internal symbols** (`Symbols/internal_symbols.xabsl`), variables that
live only in the behavior and remember something between frames or options, for
example `game.current_mode`.

### A frame in NaoTH

1. Every symbol module's `execute()` updates the values its symbols point to
   (`updateXABSLSymbols`).
2. The engine runs the agent's option graph.
3. The output symbols have written straight into representations such as
   `MotionRequest` and `HeadMotionRequest`. `MotionSymbols::updateOutputSymbols()`
   then post-processes them in C++, for example turning the walk style into a walk
   "character" value or filling the step control request.

Options such as `basic_play` set a long list of outputs to defaults at the start of
each frame ("IMPORTANT: reset some stuff(!)"); NaoTH's motion request is reset each
frame as well, and the later write wins.

### Compiling and reloading in NaoTH

`NaoTHSoccer/Make/compileBehavior.sh` runs the Ruby XABSL compiler on
`agents.xabsl`, which includes all symbol and option files, and writes the intermediate
code to `Config/behavior-ic.dat`. On the robot, the debug command `behavior:reload`
makes `XABSLBehaviorControl` delete the engine, create a new one, register all symbols
again and build the option graph from the file. The agent comes from
`Config/general/agent.cfg` and can be changed with `behavior:set_agent`.
`behavior:get_registered_symbols` and `behavior:get_symbol` read symbols at run time.

### Logging in NaoTH

NaoTH logs two representations, defined in `Framework/Commons/Messages/Messages.proto`:

- `BehaviorStateComplete`, written when the behavior is loaded: agents, options with
  their states and parameters, enumerations, and the lists of input and output symbols
  with their ids.
- `BehaviorStateSparse`, written every frame: the active options as a tree
  (`XABSLActionSparse` with active state, state time, parameters and sub-actions,
  including symbol assignments), and the input and output symbols **whose value
  changed** since the last frame, by id.

RobotControl's BehaviorViewer and the Python package `naoth.log` (`_xabsl.py`) combine
both to show the behavior. The decisions themselves, which condition led to a state
change, are not logged.

## Side by side

| | NaoTH (XABSL) | solo-core (YABSL) |
|---|---|---|
| Where symbols are defined | `.xabsl` symbol files **and** C++ `registerSymbols()` | the fields of `BehaviorInput` / `BehaviorOutput` |
| Adding an input | declare in `.xabsl`, write or extend a C++ symbol module, register it | add the field to the representation's proto; the module that writes it is all that is needed |
| How values are read | registered pointers or getters into the representations | references to the representations, access code generated by `build.rs`; nothing copied in either |
| Name mismatch found | when the engine loads the behavior | when the behavior is compiled (or while typing in the editor) |
| Computed inputs | C++ getter functions, also with parameters | computed in a module and stored in a representation, or written as an expression; built-in math functions |
| Enums | declared in `.xabsl`, elements registered in C++ | proto enums, used directly |
| Units | annotations like `[mm]` (documentation only); mm and degrees | from the proto comments; m, rad, ms |
| Internal symbols | yes | not yet |
| Outputs | pointers into representations, or setters; C++ post-processing | proto fields; reset to defaults every frame, later write wins |
| Basic behaviors | supported by XABSL, not used by NaoTH | not supported |
| Compiled form | intermediate code text file (`behavior-ic.dat`) | `YabslProgram` protobuf (`behavior.ybc`), with sources |
| Version check | none; a mismatch fails while loading | representations hash, refused on reload |
| Reload | `behavior:reload` rebuilds the engine | `behavior:reload` loads into a new engine, swaps only on success |
| Per-frame log | `BehaviorStateSparse`: active options, changed symbols | `BehaviorTrace`: active options, every evaluated condition, inputs read, every output write with its writer |
| Load log | `BehaviorStateComplete` | the whole `YabslProgram`, including sources |
| Viewer | RobotControl BehaviorViewer, `naoth.log` | `tools/print_behavior.py`, simulator, YABSL editor graphs |

The main trade-off: NaoTH's C++ symbol modules can expose anything, including
functions with parameters, without touching a representation. YABSL gives that up for
a single source of truth. A value the behavior needs has to be in a representation,
which also means it is in the log and can be replayed.
