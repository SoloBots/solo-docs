---
icon: lucide/bot
---

# Running solo-core on the robot

solo-core talks to the Booster K1 through the
[Rust Booster SDK of team whIRLwind](https://github.com/IntelligentRoboticsLab/booster_sdk)
(crate `booster_sdk`). It is pure Rust and speaks DDS like Booster's own C++ SDK, so
the robot build stays a static musl binary (see
[Building and deploying](../solo-cli/core.md#how-the-robot-build-works)).

For now the robot uses **its own walking controller**: solo-core only sends the
loco API's `Move` (speed 0 means stand) and `RotateHead`. There is no low-level joint
control yet.

## What the robot does

| GameController                 | Body                | Head                          |
| ------------------------------ | ------------------- | ----------------------------- |
| nothing received, or INITIAL   | stands              | straight ahead                |
| READY                          | stands              | looks around (left to right)  |
| SET                            | stands              | looks at the ball / searches  |
| PLAYING                        | by player number    | looks at the ball / searches  |
| FINISHED                       | stands              | straight ahead                |

In READY the robot will later localize while it looks around and then walk to its
kick-off position. In PLAYING player 1 keeps the goal and every other player is a
striker (`behavior/options/roles/play_by_number.yabsl`); roles will replace this.

**Walking is switched off** in `config/general/motion.toml`
(`walking_enabled = false`): when the behavior asks to walk, the robot stands and only
the head moves. Switch it on once the walk is tested.

## Starting it safely

solo-core **never changes the robot's mode**. It only sends commands while the robot
is in its WALK mode, and nothing in DAMP or PREP. So you decide when the robot moves:

1. Make sure the robot is **not in WALK** (switch to PREP or DAMP with the remote
   first), then start the program on the robot:

    ```sh
    ssh booster@192.168.10.102
    cd ~/solo && ./solo
    ```

    It prints `Team 4, player 1` and `[Booster] Robot mode ...`
    whenever the mode changes. As an extra safeguard, the program sends nothing
    until it has seen the robot in a mode other than WALK. If the robot was
    already in WALK when it started, switch to PREP and back to WALK.

2. With the remote control, put the robot into **PREP** (LT + START) and place it
   stably on its feet.
3. Switch to **WALK** (RT + A). Now the robot follows solo-core: it stands and turns
   its head as the behavior asks.
4. To stop, switch back to PREP or DAMP (LT + Back). Stopping the program leaves
   the robot in WALK mode standing still.

!!! warning
    Never lift the robot in WALK mode. In PREP the robot does not balance and falls if
    nobody holds it.

To try the game states, run the GameController for team 4 in the robot's network.
`solo gc` ([GameController](../solo-cli/gamecontroller.md)) shows what it sends and
which robots answer.

## Player numbers

As with NaoTH's deploy tool, a robot gets its player number when you deploy to it:

```sh
solo core deploy -H 192.168.10.102 --player 1            # this robot keeps the goal
solo core deploy -H 192.168.10.102 --player 3 --team 4
```

This writes `config/private/player.toml` on the robot (the `[player]` table of
`robot/deploy.toml` says where). Without `--player`, the number on the robot stays as
it is. `config/init/robots.cfg` is not involved: it only maps each robot's hardware id to its
IP address for `solo robot init`.

The config is layered like NaoTH's `Config/` folder. A later folder replaces single
keys of an earlier one:

```text
config/
  general/player.toml          team_number = 4, player_number = 2   (in git)
  general/motion.toml          walking_enabled = false              (in git)
  general/modules.toml         which modules run on the robot       (in git)
  general/field.toml           which field file is used             (in git)
  general/log_writer.toml      what is written to the log           (in git)
  fields/*.toml                one file per field, see The field    (in git)
  platform/sim2d/modules.toml  what differs in the 2D simulator     (in git)
  platform/sim3d/*.toml        what differs in the 3D simulator     (in git)
  private/player.toml          only on the robot, written by deploy --player
```

`platform/<platform>/` is read between `general/` and `private/`, for the platform
given with `--platform` (`k1`, `dummy`, `sim2d`, `sim3d`). `modules.toml` switches modules by
name, like NaoTH's `modules.cfg`: in the 2D simulator `CameraProvider` and
`BallDetector` are off, and `SimBallPerceptProvider` and `GroundTruthLocator` give the
ball percept and the robot pose from the simulator. The program does not start if
`modules.toml` names a module that does not exist, or if a representation such as
`RobotPose` has no provider or two.

Each file is a group named after the file, as in NaoTH: `player_number` in
`player.toml`. Unknown keys are an error at start-up, so typos don't go unnoticed.
The command line wins over every file:

```sh
./solo --player 3 --team 4      # this run only
./solo --platform dummy         # on a PC: no Booster SDK, commands nothing
```

The behavior reads the numbers as `player_info.player_number` and
`player_info.team_number`.

## What the robot logs

The robot writes one log file per start, `logs/cognition_<time>.log`.
`config/general/log_writer.toml` has a switch for each representation that can be
logged. All are on by default. To change some on one robot only, list just those in
`config/private/log_writer.toml` on the robot:

```toml title="config/private/log_writer.toml"
ball_percept = false
```

`frame_info` is always logged, and `behavior_trace` also switches the behavior program,
which is needed to read the trace.

!!! warning "Keep the behavior's inputs on"
    With everything the behavior reads in the log, it can be run again on a recorded game
    (see [Reading the behavior from logs](../yabsl/tools.md#reading-the-behavior-from-logs)).
    If one input is off, that no longer works for this log, and it cannot be added
    afterwards. The program prints a warning at the start then.

## In the 3D simulator

In the 3D simulator (`tools/sim3d/server` in solo-core) every K1 is its own `solo`
process, like a SimSpark agent:

```sh
./solo --platform sim3d --robot blue-2 --sim 127.0.0.1:5600 --team 4 --player 2 --debug-port 5402
```

`--robot` is the robot's name in the simulator's scene. The process connects over TCP,
then runs Perception, Cognition and Motion once for each frame the simulator sends and
answers with the `MotionCommand`. The simulator waits for every robot before it moves
on, so a game is the same however fast the computer is. `platform/sim3d/` switches on
the simulator's providers, as in the 2D simulator, and turns walking and kicking on.
Kicks are scripted in the simulator, like in 2D: a standing robot with the ball in
front of it stands for 0.8 s while the ball rolls off. The
simulator's referee sends the GameController packets and the whistle with every step
(or forwards a real GameController's), so the process needs no other network. Logs go to `logs/<robot>/`. The simulator's `--start-robots` starts one
process for every robot of the scene.

Both teams play this solo-core with its behavior, unless you give a team something else:

| Option | What it changes for the red team (`--blue-...` for blue) |
| --- | --- |
| `--red-behavior FILE` | another compiled behavior, made with `yabslc <folder> -o FILE` |
| `--red-program FILE` | another program, e.g. an older `solo` or another team's robot code |
| `--red-folder FOLDER` | the folder that program runs in, with its `config/` |

See `tools/sim3d/server/README.md` in solo-core for examples.

!!! note "`--platform dummy` on a PC"
    The default platform `k1` also works on a PC, and then talks to any robot in the
    same network over DDS. Use `--platform dummy` when you only want to run the
    behavior and the GameController link on your machine.

## Not tested on the robot yet

- Whether the robot answers `RotateHead` in WALK mode, and the head's real limits
  (solo-core clamps pan to ±1.5 rad and tilt to −0.3…0.8 rad).
- Whether DDS discovery works out of the box with Booster OS 1.8's FastDDS settings.
- The sign of the head angles (pan positive to the left, tilt positive down).
