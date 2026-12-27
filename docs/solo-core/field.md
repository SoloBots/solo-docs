# The field

Every field we play on is one file in solo-core's `config/fields/`, and
`config/general/field.toml` says which one is used:

```toml
# config/general/field.toml
name = "hsl-2026-middle"
```

The robot, the 2D simulator and the 3D simulator all read these files, so they always
play on the same field. The robot prints the field's name at start-up
(`Field: HSL 2026 middle`). `solo core deploy` copies `config/fields/` to the robot.

## A new field for a competition

1. Copy a file in `config/fields/`, for example to `config/fields/robocup-2027.toml`.
2. Change the numbers.
3. Put its name in `config/general/field.toml` (or, for one platform only, in
   `config/platform/<platform>/field.toml`).

A file that doesn't make sense is an error at start-up: an unknown key, a negative size,
a penalty area wider than the field, corner arcs bigger than the field, and so on.

## Another ball size

The ball belongs to the field file. To play with another FIFA size on the same field, set
`ball_size` in `config/general/field.toml` (or, for one platform only, in
`config/platform/<platform>/field.toml`):

```toml
name = "hsl-2026-middle"
ball_size = 5
```

| Size | Radius | Mass | FIFA's limits |
|---|---|---|---|
| 3 | 0.097 m | 0.295 kg | 60 - 62 cm, 280 - 310 g |
| 4 | 0.103 m | 0.37 kg | 63.5 - 66 cm, 350 - 390 g |
| 5 | 0.110 m | 0.43 kg | 68 - 70 cm, 410 - 450 g |

It replaces the ball of every field file, also of one that a 3D scene names. The robot
prints the ball at start-up. The 2D simulator has the config built in, so build it again
after a change.

Train the kick with the same ball: `solo ml run rl-k1-kick -- --ball-size 5`.

## What a field file holds

Lengths in metres. x points towards the goal on the right, y to the left.

| Table | Keys |
|---|---|
| `[field]` | `length` (goal line to goal line), `width` (touchline to touchline), `line_width`, `border` (grass outside the lines), `stripes` (only for looks) |
| `[goal]` | `depth`, `width` (between the posts), `height` (below the crossbar), `post_radius` |
| `[goal_area]`, `[penalty_area]` | `length` (from the goal line), `width` |
| `[marks]` | `penalty_mark_distance`, `penalty_mark` (`"cross"` or `"dot"`), `center_circle_radius`, `mark_size` (length of a cross or diameter of a dot), `corner_arc_radius` (0 means no corner arcs) |
| `[ball]` | `size` (FIFA size 3, 4 or 5), or `radius` and `mass` for another ball |

There are three files so far:

- `hsl-2026-middle.toml`: HSL 2026, middle division, where the K1 plays. This is the
  default. It has the 9 x 6 m field, which the rule book allows for this division, and a
  FIFA size 4 ball (0.103 m radius, 0.37 kg).
- `hsl-2026-small.toml`: HSL 2026, small division, from rcssservermj. Not yet checked
  line by line against the rule book.
- `hsl-kidsize-2024.toml`: the sizes the 2D simulator had built in before field files
  (2.6 m goals, 5 m penalty area). Older 2D replays and runs are drawn with it.

The behavior has its own copy of the goal positions and the goal width in
`behavior/field.yabsl`. Change them too when you play on another field.

## In the simulators

- **2D:** the field is built into the simulator when it is compiled (like the rest of
  the robot config). Replays and stored runs remember their field, so the browser view
  and the Visual Analytics Tool draw each game on the field it was played on.
- **3D:** `sim3d-scene` builds the MuJoCo world from the field file, with dots and corner
  arcs if the file has them. A scene (`tools/sim3d/scenes/*.toml`) can name another
  field with `field = "hsl-kidsize-2024"`.
