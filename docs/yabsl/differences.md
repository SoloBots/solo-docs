---
icon: lucide/git-compare
---

# Differences to XABSL

YABSL keeps XABSL's model (options as hierarchical state machines, decisions and
actions, agents, target states and `action_done`) and its syntax wherever it could.
This page lists every place where it differs, and why. "XABSL" means the language as
described in the
[XABSL language reference](https://www.sim.informatik.tu-darmstadt.de/xabsl/language.html)
and as used by Berlin United in [NaoTH](https://github.com/BerlinUnited/NaoTH).

## Overview

| | XABSL | YABSL |
|---|---|---|
| Symbols | declared in `.xabsl` symbol files, registered in C++ | fields of `BehaviorInput` / `BehaviorOutput` protos |
| Units | mm, degrees (NaoTH); `[mm]` annotations | m, rad, ms, from the protos |
| `state_time`, `option_time` | milliseconds (NaoTH engine) | milliseconds |
| Files | `namespace`, `include`, `agents.xabsl` | every `.yabsl` file in the folder, no includes |
| Enumerations | declared in XABSL, elements registered in C++ | proto enums with their proto names |
| Internal symbols | yes | not yet |
| Input symbols with parameters | yes (C++ functions) | no; built-in math functions instead |
| Basic behaviors | yes | no |
| Cooperative states | yes (later XABSL versions) | no |
| Option parameters | always optional, missing ones are 0 | default values, missing ones are an error |
| Decision syntax | `if/else` tree, every `if` needs an `else` | `if` with optional `else`, falls through to the next statement |
| `action_done` with several called options | true if any is in a target state | true if all are |
| Output conflicts | last write wins | last write wins, every frame starts from defaults |
| Compiler | Ruby, writes intermediate code | Rust, writes a protobuf `YabslProgram` |
| Error checking | names and syntax | also types, missing parameters, incomplete decisions, unreachable code, call cycles |
| Hot reload | NaoTH: `behavior:reload` | `behavior:reload`, refused if the protos differ |
| Debug log | NaoTH: active options and changed symbols | active options, every condition, inputs, outputs and writers |

## Symbols come from protos

This is the biggest change and has its own page: [Symbols and protos](symbols-and-protos.md).
In short, there are no symbol files and no registration code: `BehaviorInput` contains whole representations, so every value a module writes into them is a symbol. The compiler reads the
proto descriptors and knows every symbol, its type and its enum values. A misspelled
symbol is a compile error with file and line, not a failure while the robot loads the
behavior.

As a consequence:

- **Enum values** are written with their proto names, for example
  `game_control_data.state == GAME_STATE_PLAYING` instead of NaoTH's
  `game.state == playing`. Proto enum values are unique, so XABSL's rule that the
  symbol must be on the left of `==` is not needed.
- **Units** are SI units and milliseconds, as in all solo-core representations.
  `ball.x > 300` in NaoTH is `ball_model.x > 0.3` in YABSL.
- **Input symbols with parameters** (such as NaoTH's `atan2` and `min`, which are C++
  functions) do not exist. Common math is built in (`abs`, `sqrt`,
  `sin`, `cos`, `normalize_angle`, `min`, `max`, `atan2`, `hypot`, `clamp`). Anything
  else is computed by a module in Rust and put into a representation.
- **Internal symbols** are not supported yet. Where XABSL would remember something in an
  internal symbol, a YABSL option uses its own state (a state is a memory of one value)
  or a module provides it as an input.

## No basic behaviors

XABSL can call *basic behaviors*: skills written in C++ with parameters, such as
`move_to(x = 42)`. NaoTH does not use them; it only sets output symbols. YABSL follows
NaoTH and has only options and output assignments. Skills like walking or kicking are
requested through `motion_request` and executed by the Motion thread.

## Files without namespaces

XABSL files are wrapped in `namespace id("Title") { ... }` and connected with
`include` statements from `agents.xabsl`. YABSL compiles every `.yabsl` file in the
behavior folder, so files only contain options, constants and agents. The rule of one
option per file stays, and the compiler enforces it.

Constants are written `const name = value;` without a type or unit
(XABSL: `float const pi = 3.14 "rad";`). Agents are written
`agent soccer("Plays soccer", play_soccer);`, the same as in XABSL.

## Parameters

```c
// XABSL
option go_to {
  float @x [-4500..4500] "mm";
  float @y [-3000..3000] "mm";
  ...
}

// YABSL
option go_to(float @x, float @y, float @max_speed = 0.4) {
  ...
}
```

- Parameters are declared like function parameters, with a type and an optional
  default. Ranges and units are not part of the language.
- A parameter can be a `float`, a `bool` or a proto enum.
- XABSL silently sets every parameter the caller leaves out to 0. YABSL uses the
  default, and without a default the call does not compile.

## Decisions

XABSL's decision is a tree: every `if` needs an `else`, and an option with a
`common decision` needs a leading `else` before each state's decision. YABSL allows
`if` without `else`, and a decision is read top to bottom until a `goto` or `stay`:

```c
// XABSL
decision {
  else if (ball.distance < 300)
    goto at_ball;
  else
    stay;
}

// YABSL
decision {
  if (hypot(ball_model.x, ball_model.y) < 0.3)
    goto at_ball;
  stay;
}
```

`if`/`else` with `{ }` blocks works as in XABSL. The compiler checks that every path
ends in `goto` or `stay` and reports statements that can never run. The common decision
works as in XABSL: if it does not decide, the active state's decision runs.

## Outputs start from defaults

In XABSL an output symbol keeps whatever value was last written into the variable,
unless C++ code resets it. NaoTH resets its motion request each frame and sets long
lists of defaults in a top-level option (`basic_play`). In YABSL every frame starts
with all outputs at their proto default. When several active options write the same
output, the last write wins, as in XABSL. Actions run top-down, so it is usually the
child's.

Outputs cannot be read in YABSL. XABSL allows reading an output symbol, which makes the
result depend on the order in which options ran.

## Times and `action_done`

`state_time` and `option_time` are milliseconds since the state or option became
active, as in the NaoTH engine.

`action_done` differs when a state calls more than one option. In XABSL it is true if
**any** called option is in a target state. In YABSL it is true only if **all** of them
are. With a single called option, the usual case, both mean the same. When porting a
state that calls two options, check which one should end it.

The engine's only clock is `frame_info.time_ms`. Started from the same state and given
the same sequence of inputs, it makes the same decisions, which is what log replay and
the simulator rely on.

## Not (yet) in YABSL

- internal symbols
- repeated proto fields as symbols (for example a list of obstacles or teammates)
- cooperative states (`synchronized`, `capacity`) from later XABSL versions
- user-defined functions or expressions with parameters
- range and unit annotations, and generated HTML documentation from `/** */` comments

## Tools compared

| | XABSL / NaoTH | YABSL |
|---|---|---|
| Compiler | `xabsl.rb` (Ruby, run by `compileBehavior.sh`) | `yabslc` (Rust, part of solo-core) |
| Editor | [xabsleditor](https://github.com/BerlinUnited/xabsleditor) (Java) | YABSL editor (`tools/yabsl-editor`, Rust and GPUI) with live checking with the real compiler |
| Graphs | xabsleditor, XABSL documentation generator | YABSL editor: state machine and option graph |
| Run-time view | RobotControl BehaviorViewer | `tools/print_behavior.py`, YABSL simulator |
| Testing without a robot | the whole robot program in SimSpark (3D) | 2D simulator `tools/sim2d` (WebAssembly: browser, Node, game Jobs in the cluster) |

See [Tools and workflow](tools.md).
