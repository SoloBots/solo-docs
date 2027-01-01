---
icon: lucide/folder-tree
---

# Log folders

Logs of real robots are stored on the server, in `/mnt/repl`. There is one folder per event,
with one folder per half in it. After a game, the logs are copied there with `scp`.

Please keep to the names on this page. Programs read the event, the game, the half and the
robot from them, so a log in a folder with another name may not be found.

!!! warning "Everything in this folder is public"
    The logs of SoloBots and Berlin United are public on purpose, to support research. Everybody
    can open them at <https://logs.berlin-united.com>. Don't put anything there that has to stay
    in the team, such as files of [simulated games](runs.md).

## Overview

```text
/mnt/repl/
  2026-03-10-GO26/                                      an event
    comments.txt
    matches.csv
    2026-03-10_18-30-00_BerlinUnited_vs_Invisibles_half1-test/
    2026-03-11_11-50-00_Bit-Bots_vs_Berlin United_half1/      a half
      comments.txt
      game_logs/                                        from the robots
        1_33_Nao0022_260311-1125/                       one robot
          config.zip
          game.log
          sensor.log
          nao.info
          comments.txt
        3_35_Nao0022_260311-1125/
      extracted/                                        made from the logs later
        1_33_Nao0022_260311-1125/
        3_35_Nao0022_260311-1125/
      gc_logs/                                          from the GameController
        2026-03-11_11-50-00_Bit-Bots_vs_Berlin United_half1.yaml
      videos/
        2026-03-11_11-50-00_Bit-Bots_vs_Berlin United_half1_Field-C_PiCam.mp4
        comments.txt
    2026-03-11_11-50-00_Bit-Bots_vs_Berlin United_half2/
    2026-03-11_11-50-00_Bit-Bots_vs_Berlin United_half2-to/   after a timeout
    videos/                                             games of other teams
      2026-03-11_11-00-00_WF Wolves_vs_ZJU Dancer_half2_Field-C_PiCam.mp4
```

## Names

| What | Name | Example |
| --- | --- | --- |
| Event | `<first setup day>-<event>` | `2026-03-10-GO26` |
| Half | `<date>_<time>_<team 1>_vs_<team 2>_half<1 or 2>` | `2026-03-11_11-50-00_Bit-Bots_vs_Berlin United_half1` |
| Penalty shot | `<date>_<time>_<team 1>_vs_<team 2>_penalty<number>` | `2026-03-14_13-10-00_Berlin United_vs_R-ZWEI KICKERS_penalty1` |
| Robot | `<player number>_<robot number>_<robot>_<yymmdd-hhmm>` | `1_33_Nao0022_260311-1125` |
| Video | `<name of the half>_<field>_<camera>.mp4` | `..._half1_Field-C_PiCam.mp4` |

Dates are always `yyyy-mm-dd`. Times are always `hh-mm-ss`, with two digits each: `09-15-00`,
not `9-15-00` or `09-15`. Both halves of a game have the same date and time.

### Endings of a half

| Ending | Meaning |
| --- | --- |
| `-test` | A test game that was recorded like a real one |
| `-to` | The part of the half from when the game went on after a timeout. It is treated like another half |
| `-to2` | The part after a second timeout in the same half |

### Penalty shootout

Every shot has its own folder, like a half, because the GameController goes through Ready, Set,
Playing and Finished for each of them. The folders are numbered in the order of the shots of both
teams: `_penalty1`, `_penalty2` and so on. Date and time are those of the game.

## Files

| File or folder | Where | Content |
| --- | --- | --- |
| `matches.csv` | event | Schedule and scores of all games, written by hand |
| `comments.txt` | event, half, robot, `gc_logs/`, `videos/` | Notes, written by hand. Optional |
| `game_logs/` | half | One folder per robot, with the files as they come from the robot |
| `extracted/` | half | The same robot folders, with files that were made from the logs later |
| `gc_logs/` | half | Log of the GameController. Its format depends on the GameController's version |
| `videos/` | half | Videos of this half |
| `videos/` | event | Videos of games we didn't play in |

The GameController of 2026 writes all halves into one file. Copy that file into the folder of
every half.

### matches.csv

One line per game, with this header:

```csv
date,time,team1,team2,score,referees,field,division
2026-03-11,10:30,Berlin United,HULKs,0:0,[REF R-ZWEI KICKERS & Ruhrbot Devils],Field-B,M
```
