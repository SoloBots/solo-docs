---
icon: lucide/book-open
---

# Language guide

This page describes everything YABSL can do. The behavior of the robots is in
`behavior/*.yabsl` in solo-core, and it is the best set of examples. The words follow
the [XABSL language reference](https://www.sim.informatik.tu-darmstadt.de/xabsl/language.html)
wherever possible.

## Files

A behavior is a folder of `.yabsl` files. The compiler reads all of them, so there are
no `include` statements and the order of the files does not matter.

- Every **option** goes in its own file, preferably named after it
  (`go_to_ball.yabsl`). The compiler refuses a second option in the same file, as
  XABSL does.
- **Constants** and **agents** can go in any file. In solo-core they are in
  `agents.yabsl` and `field.yabsl`.
- Comments are `// line` and `/* block */`.

## Agents

```c
agent soccer("Plays soccer", play_soccer);
agent goalie("Keeps the goal", play_goalie);
agent stand("Only stands, for testing motions and the debug tools", stand_still);
```

An agent has a name, a description and its root option. The robot runs the first
agent of the behavior until another one is selected with the debug command
`behavior:agent <name>`. In the simulator player 1 runs `goalie` if the behavior has
one.

## Constants

```c
const opponent_goal_x = 4.5;
const ball_lost_after = 3000;   // milliseconds
const kick_off = GAME_STATE_PLAYING;
```

A constant is a number, `true` or `false`, an enum value, or an expression of other
constants. Constants can be used anywhere an expression is allowed.

## Options

```c
// Walks to a point on the field.
option walk_to(float @x, float @y, float @max_speed = 0.4) {
  common decision { ... }   // optional

  initial state turn { ... }
  state walk { ... }
  target state arrived { ... }
}
```

An option is a state machine. It can have **parameters**, which start with `@`. A
parameter has a type and can have a default value:

| Type | Values |
|------|--------|
| `float` | numbers. Units follow the representations: meters, radians, milliseconds. |
| `bool` | `true`, `false` |
| a proto enum, e.g. `MotionType` | the enum's values, e.g. `MOTION_TYPE_WALK` |

A caller has to give every parameter that has no default. Parameters are read like
variables: `@max_speed`.

## States

Every option has exactly one `initial` state. The option starts there whenever it
becomes active, that is, when it was not active in the previous frame.

A `target` state tells the caller that the option reached its goal: the caller's
`action_done` is true while the options it calls are all in a target state.

```c
state approach {
  decision {
    if (hypot(ball_model.x, ball_model.y) < 0.3)
      goto at_ball;
    stay;
  }
  action {
    motion_request.motion = MOTION_TYPE_WALK;
    motion_request.speed_x = clamp(ball_model.x, 0, @max_speed);
  }
}
```

### Decision

The decision chooses the state for this frame. It is a list of `if` statements and
ends in `goto <state>;` or `stay;`:

```c
decision {
  if (fall_down_state.fallen)
    goto fallen;
  if (game_control_data.state == GAME_STATE_PLAYING) {
    if (state_time > 1000)
      goto play;
  } else {
    goto wait;
  }
  stay;
}
```

The first `goto` or `stay` that is reached decides, and the rest is skipped. The
compiler checks that every path ends with `goto` or `stay`, and it reports statements
that can never run.

### Common decision

The optional `common decision` runs before the decision of the active state, in every
state. It is the place for "whatever the option is doing, if this happens, go there":

```c
common decision {
  if (!has(ball_model.time_last_seen_ms))
    goto search;
}
```

If the common decision reaches a `goto` or `stay`, that decides. If it ends without
one, the decision of the active state runs.

### Action

The action runs after the decision, in the state that was chosen. It contains two
kinds of statements, in any order:

```c
action {
  motion_request.motion = MOTION_TYPE_WALK;   // sets an output symbol
  walk_to(@x = 0, @y = 0);                    // runs another option
}
```

- **Output assignment:** sets a field of `BehaviorOutput`. See
  [Symbols and protos](symbols-and-protos.md) for which writes win.
- **Option call:** runs the option with these parameters, right there (see
  [A frame, step by step](#a-frame-step-by-step)). An option keeps its active state as
  long as it is called in consecutive frames.

## Expressions

| | |
|---|---|
| Numbers | `1`, `0.5`, `-3` |
| Booleans | `true`, `false` |
| Enum values | `MOTION_TYPE_WALK`, `GAME_STATE_PLAYING` (the proto name) |
| Input symbols | `ball_model.x`, `game_control_data.state` |
| Parameters | `@max_speed` |
| Constants | `opponent_goal_x` |
| Arithmetic | `+ - * / %`, unary `-` |
| Comparison | `== != < <= > >=` |
| Logic | `&& \|\| !` |
| Conditional | `condition ? a : b` |
| Times | `state_time`, `option_time`: milliseconds since the state or option became active |
| `action_done` | true if all options the active state calls are in a target state |
| `has(path)` | true if an `optional` input field is set, e.g. `has(ball_model.time_last_seen_ms)` |
| Functions | `abs`, `sqrt`, `sin`, `cos`, `normalize_angle`, `min`, `max`, `atan2`, `hypot`, `clamp` |

Expressions are typed. The compiler refuses `ball_model.x == MOTION_TYPE_WALK`,
an `if` on a number, and an enum compared with a value of another enum.

## A frame, step by step

Every Cognition frame the engine:

1. resets all output symbols to their defaults,
2. runs the agent's root option: first its common decision and the active state's
   decision, then the statements of the chosen state's action, in order,
3. runs an option call in an action right where it is: the called option decides and
   acts (and runs its own calls) before the next statement of the caller runs. So the
   activation tree is run depth first, from the top down,
4. marks every option that was not called this frame as inactive, so it starts in its
   initial state the next time it is called,
5. hands `BehaviorOutput` to the rest of the robot and writes the frame's
   `BehaviorTrace` to the log.

An option runs at most once per frame. If two states call the same option in one
frame, the second call is ignored and reported as an error in the trace.

The engine's only clock is `frame_info.time_ms`. Started from the same state (a fresh
load or the same previous frames) and given the same sequence of inputs, it always makes
the same decisions. That is what makes replaying logs and the simulator work.

## What the compiler checks

`yabslc`, the editor and the simulator all use the same compiler. It reports:

- unknown symbols, options, states, parameters and constants, with their file and line,
- wrong types in expressions, assignments and parameters,
- missing parameters without a default,
- decisions that can end without `goto` or `stay`, and statements that can never run,
- options without an initial state or with two,
- options that call each other in a circle,
- more than one option in a file.
