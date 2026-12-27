---
icon: lucide/list
---

# Runs, logs and cleanup

Every game you start from the website is a **run** on the 2D or 3D simulation page. A batch
of 2D games is one run with many games. Scripts can also record runs through the API
(`POST /api/simulations/`); those have results but no game to replay.

## What is stored where

```mermaid
flowchart LR
    subgraph pg["Postgres"]
        run["run<br/>name, status, results"]
        game["game<br/>seed, length, score,<br/>Job name, kept log"]
        build["simulator build<br/>key, status, manifest,<br/>kept log"]
        run --> game --> build
    end
    subgraph s3["SeaweedFS, bucket vat-simulator"]
        gfiles["games/&lt;game id&gt;/<br/>teams, replay frames or<br/>recording, robot logs, summary"]
        bfiles["yabsl-sim/&lt;build key&gt;/<br/>simulators, 3D bundle,<br/>manifest"]
    end
    game -.-> gfiles
    build -.-> bfiles
```

## Logs

Builds and games are Kubernetes Jobs, and each Job has a log: what the build or the game
printed. On the build panel and on every run page, **Show build log** / **Show log** /
**Game log** opens it in a large window:

- While the Job runs, the window shows **live**. It fetches new lines every two seconds and
  keeps the end in view; scroll up to read and it stops following.
- **Copy log** copies the whole log.
- When the Job ends (finished or failed), its log is kept with the build or game, so it can
  still be read after Kubernetes removes the Job.

The game log is not the robots' logs. For a 3D game those are in **Robot logs** on the run
page.

## The run list

The 2D and 3D pages list your team's runs, newest first. Filter them by status (running,
queued, finished, failed) and by age (older than 1, 7 or 30 days). Click a run to open it.

## Deleting runs

To clean up, tick runs in the list (the box in the header selects all shown runs) and
press **Delete n selected**. A good way to clear out old runs is to filter by age, tick the
header box, then delete. On a run's own page, **Delete run** deletes that one.

Deleting a run:

1. stops its games that are still running (their Jobs are deleted),
2. deletes its games' files in SeaweedFS (`games/<game id>/`: replays, recordings, logs),
3. deletes the run and its games from the database,
4. lets waiting games start in the freed slots.

The website asks before it deletes. A deleted run cannot be brought back.

Deleting runs does **not** delete simulator builds. Builds are shared by every commit with
the same simulator code, and new runs reuse them.

How much space builds and runs take is on **Storage and cleanup** (the button above the run
list). All teams share the builds, so only admins can delete builds and leftover files there.
