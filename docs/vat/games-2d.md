---
icon: lucide/square
---

# 2D games

The 2D simulator is `sim2d` from solo-core (`tools/sim2d`, called `yabsl-sim` before
December 2026; see
[YABSL tools](../yabsl/tools.md#simulator)). Two teams of three robots, team 4 and
team 99, play on a 2D field. Each robot runs its YABSL behavior; walking, kicking and
seeing are simulated simply.

## Pick the two teams

- **Team 4** plays the commit you select in the list. Its simulator has to be
  [built](builds.md).
- **Team 99** plays the same commit, or another one: next to the list, set **Team 99** to
  *another commit* and pick a repository (also a fork), a branch and a commit. That commit
  needs no build. Your choice stays when you select another commit for team 4.

Both teams run in the simulator built from team 4's commit, so only the behaviors differ.

## Play a game

Pick the **game length** (1, 5 or 10 minutes of game time on the referee's clock), a
**seed** and how many games.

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

## Watch a game live

The Visual Analytics Tool only shows replays. To watch a game while it plays, pause it or move
the ball and robots, run the [2D simulator](../yabsl/tools.md#simulator) on your own computer.

Runs with *live game* in their name are from before January 2027, when this was possible in the
browser here. Their replays still open, and the run page lists what was changed by hand.
