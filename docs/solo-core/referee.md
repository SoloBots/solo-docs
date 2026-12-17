# Referee and GameController in simulated games

Both simulators, 2D (`tools/sim2d`) and 3D (`tools/sim3d`), use **one referee**: the Rust
crate `tools/referee` in solo-core. The 3D server loads it as a Python module.

It is a simplified GameController plus a referee that watches the game. It does not copy
the real GameController, but every robot gets the **real GameController packet**
(`RoboCupGameControlData`) with the game state, the set play, the score and each robot's
penalty. So the robot code handles a simulated game exactly as it handles a real one, and a
situation can be tested without playing a full game with real robots.

## What a game looks like

| State | Robots | Referee |
|---|---|---|
| INITIAL | stand on the touchline, facing the field (positions from the rules file) | waits |
| READY | walk to their kick-off positions themselves | puts the ball on the center spot; after `ready_seconds` goes to SET |
| SET | must not move | checks the positions; a robot that moves is penalized |
| PLAYING | play | whistle (shown in the 2D view and in the event list), ball out, goals, penalties |

Ball out over a line starts a **set play** (throw-in, goal kick, corner kick) for the other
team, or a drop ball, as the rules file says. Penalized robots stand outside the field for
the penalty time and come back on the touchline. In the 2D view a penalized robot is
drawn faded and its panel names the penalty.

## Rules files

The rules are in `tools/referee/rules/*.toml`. `hsl-2026.toml` is the default and
explains every key. The main parts:

| Table | What it sets |
|---|---|
| `[game]` | half length, `ready_seconds`, `set_seconds` |
| `[[initial]]` | where each player waits in INITIAL (by player number). Without `y` the robot stands on the touchline |
| `[ready]` | `placement = "walk"` (robots walk in) or `"teleport"` (the referee puts them at their kick-off positions); `illegal_position` at SET: `"manual_placement"`, `"penalize"` or `"ignore"` |
| `[kick_off]` | kick-off positions for the kicking and the defending team |
| `[set]` | `motion = "penalize"` or `"ignore"`, `tolerance` in metres |
| `[out]` | what happens for `touch_line`, `goal_line_by_attacker`, `goal_line_by_defender`: `throw_in`, `goal_kick`, `corner_kick`, `drop_ball` or `center` |
| `[set_play]` | how long the awarded team has |
| `[penalties]` | penalty length, leaving the field, incapable robot |
| `[stuck]` | when a stuck ball is dropped at the center |

!!! tip "Behavior without a READY part"
    With `placement = "walk"` a behavior that does not walk in during READY leaves its
    robots on the touchline until PLAYING. Use `placement = "teleport"` until the
    behavior has a READY part.

For a competition with other rules, copy `hsl-2026.toml`, change it and add it to
`BUILT_IN` in `tools/referee/src/rules.rs`. The 3D server also takes a path:
`--rules my-rules.toml`.

To change **what happens in a situation** beyond the rules file, the code is in
`tools/referee/src/lib.rs`. Ball out starts at `Referee::ball_out`.

## Testing a situation

A situation can be started directly, without playing up to it:

```rust
referee.award(SetPlay::CornerKick, team, (x, y));
referee.penalize_robot(index, Penalty::IncapableRobot);
```

In Python (3D server): `referee.award("corner_kick", team, x, y)`.

```sh
cargo test -p referee
```
