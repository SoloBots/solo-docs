---
icon: lucide/square
---

# 2D games

The 2D simulator is `sim2d` from solo-core (`tools/sim2d`, called `yabsl-sim` before
December 2026; see
[YABSL tools](../yabsl/tools.md#simulator)). Two teams of three robots, team 4 and
team 99, play on a 2D field. Each robot runs its YABSL behavior; walking, kicking and
seeing are simulated simply.

Once a commit's simulator is [built](builds.md), the 2D page offers two ways to use it.

## Play a game (in the cluster)

Pick the **game length** (1, 5 or 10 minutes of game time on the referee's clock), a
**seed**, how many games, and who team 99 is:

- **this commit**: both teams play the same behavior, or
- **another commit**: team 99 plays the behavior of any commit you can see, also in a fork.
  Both teams still run in the simulator built from team 4's commit, so only the behaviors
  differ.

**Play a game** creates a run and opens it. With more than one game (up to 50), the games use
the seeds in a row, and the run shows wins, draws and losses from team 4's view.

```mermaid
sequenceDiagram
    actor You
    participant Page as Browser
    participant API as VAT backend
    participant GH as GitHub
    participant S3 as SeaweedFS
    participant Job as game Job (sim-game)

    You->>Page: Play a game
    Page->>API: POST /api/simulations/games/
    API->>GH: .yabsl files of behavior/ (team 4 and team 99)
    API->>S3: games/<id>/teams.tar.gz
    API->>Job: start, with presigned URLs
    Job->>S3: download the build and the teams
    Note over Job: sim2d (WebAssembly in Node)<br/>plays headless, faster than real time
    Job->>S3: frames/0000.json.gz ..., game.replay.gz, summary.json (last)
    Page->>API: GET /api/simulations/<run id>/ (polls)
    API-->>Page: finished
    Page->>API: frames, 300 at a time
    Note over Page: the replay plays in the browser
```

A 10-minute game takes a few seconds to play and about half a minute to prepare its
replay. At most four games run at once; more wait as *Queued*.

### The replay

The run page shows the field, the score, a timeline with goal marks, play/pause, speed and
stepping (← and →, with Shift for 30 frames, Space to pause). Click a robot to see its
**decision trace**: which options and states of the behavior were active in that frame.

## Watch live (in your browser)

**Watch live** runs the same simulator as **WebAssembly in your browser**. Nothing runs in
the cluster. You can:

- play, pause, step and change the speed,
- drag the ball or a robot, and make a robot fall,
- pick each player's agent,
- edit `.yabsl` files for one team and try them at once.

This is the quickest way to try a behavior change before committing it. It needs commits
that have `tools/sim2d/wasm` (or `tools/yabsl-sim/wasm` from before the rename); for older
ones the button is hidden.

Every live game is recorded in the browser. When it ends it is **stored as a 2D run**, so it
shows up in the list of runs and plays in the replay player like any other game; **Save as
run** stores a game before its end. The run's results say that it was played live, whether
it was stopped early and how many changes were made by hand (moved the ball or a robot, made
one fall, changed an agent or a behavior), and the run page lists them, because such a game
is no longer what the behaviors alone would have played. Edited `.yabsl` files are not
saved, but the frames keep what the edited behavior decided. The live page also offers the
game's replay file (`.replay.gz`) for download, to open in the 2D simulator's browser view (tab Replays).

```mermaid
flowchart LR
    subgraph browser["Your browser"]
        wasm["sim2d<br/>(WebAssembly)"]
        ui["field, controls,<br/>behavior editor"]
        ui <--> wasm
    end
    api["VAT backend"] -- "yabsl_sim_wasm.js / .wasm<br/>from SeaweedFS" --> wasm
    api -- "behavior/*.yabsl<br/>from GitHub" --> ui
    ui -- "recorded game<br/>(summary, frames)" --> api
```
