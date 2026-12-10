---
icon: lucide/radio
---

# GameController

`solo gc` (or `solo gamecontroller`) listens for the packets a RoboCup
GameController broadcasts during a game and prints the game state. It is a
quick way to check that the machine you run it on receives the
GameController broadcasts, for example your laptop or desktop on the field network.

```text
$ solo gc
📡 Listening for GameController packets on port 3838 (Ctrl+C to stop)
[192.168.10.1:3838]  600s left | state 1 | team 12 0 - 0 team 34
[192.168.10.1:3838]  599s left | state 3 | team 12 0 - 0 team 34
```

Each line shows the sender, the remaining time, the game state and the score
of both teams. Packets with the wrong header or version are ignored.

| Flag     | Effect                                     |
| -------- | ------------------------------------------ |
| `--port` | UDP port to listen on, `3838` by default   |

