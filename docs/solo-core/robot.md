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
striker (`behavior/play_by_number.yabsl`); roles will replace this.

**Walking is switched off** in `config/general/motion.toml`
(`walking_enabled = false`): when the behavior asks to walk, the robot stands and only
the head moves. Switch it on once the walk is tested.

## Starting it safely

solo-core **never changes the robot's mode**. It only sends commands while the robot
is in its WALK mode, and nothing in DAMP or PREP. So you decide when the robot moves:

1. Make sure the robot is **not in WALK** (switch to PREP or DAMP with the remote
   first), then start the program on the robot:

    ```sh
    ssh booster@192.168.10.102     # the robot's wired address, see below
    cd ~/solo && ./solo
    ```

    It prints `Robot: boo41, team 4, player 1` and `[Booster] Robot mode ...`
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

The config is layered like NaoTH's `Config/` folder. A later folder replaces single
keys of an earlier one:

```text
config/
  robots.cfg              which robot is which: "<serial or nickname>=<number>"
  general/player.toml     team_number = 4, player_number = 2
  general/motion.toml     walking_enabled = false
  robots/boo41/player.toml  player_number = 1
  robots/boo42/player.toml  player_number = 2
  private/*.toml          only on the robot, never in git: overrides for one game
```

Each file is a group named after the file, as in NaoTH: `player_number` in
`player.toml`. Unknown keys are an error at start-up, so typos don't go unnoticed.

The robot finds its name itself: it looks up its serial number or nickname from
`/opt/booster/robot_info.txt` in `config/robots.cfg`. The number there names the
robot (`41` is `boo41`) and is also the last part of its WLAN address, which the
brainwasher stick sets (`10.0.4.41`). The wired address (`192.168.10.102` above) is
Booster's default and does not follow the robot number. A robot that is not listed uses `config/general/`.

To give a robot another number, edit `config/robots/<name>/player.toml` and deploy.
For a single game, write `config/private/player.toml` on the robot instead. The command
line wins over every file:

```sh
./solo --player 3 --team 4      # this run only
./solo --robot boo42            # use another robot's config
./solo --platform dummy         # on a PC: no Booster SDK, commands nothing
```

The behavior reads the numbers as `player_info.player_number` and
`player_info.team_number`.

!!! note "`--platform dummy` on a PC"
    The default platform `k1` also works on a PC, and then talks to any robot in the
    same network over DDS. Use `--platform dummy` when you only want to run the
    behavior and the GameController link on your machine.

## Not tested on the robot yet

- Whether the robot answers `RotateHead` in WALK mode, and the head's real limits
  (solo-core clamps pan to ±1.5 rad and tilt to −0.3…0.8 rad).
- Whether DDS discovery works out of the box with Booster OS 1.8's FastDDS settings.
- The sign of the head angles (pan positive to the left, tilt positive down).
