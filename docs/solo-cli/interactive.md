---
icon: lucide/square-terminal
---

# Interactive session

Start `solo` without arguments to get a prompt with history and arrow key
support. Type commands without the `solo` prefix:

```text
$ solo
solo> config
solo> core
solo (core)> status
solo (core)> back
solo> exit
```

## Modes

Typing a command group on its own (like `core`) enters that group, so the
following commands don't need the prefix. `solo core` on the command line
opens the session directly in core mode.

| Input                          | Effect                          |
| ------------------------------ | ------------------------------- |
| `core`                         | Enter core mode                 |
| `back`                         | Return to the main prompt       |
| `exit`, `quit` or ++ctrl+d++   | Leave the session               |
| ++ctrl+c++                     | Stop the running command, or clear the line at the prompt |
| `help`                         | List the available commands     |

## Stopping a command

++ctrl+c++ stops the command that is running, such as `ml logs -f` or `gc`,
and brings you back to the `solo>` prompt instead of closing the session.
Following a log stops only the following: the Slurm job keeps running. At
the prompt, ++ctrl+c++ clears what you typed; use `exit` or ++ctrl+d++ to
leave.

## History

Use ++arrow-up++ and ++arrow-down++ to go through earlier commands, also those
from previous sessions. The history is saved after every command to
`history` next to the [config file](configuration.md#location) (for example
`~/.config/solo/history`) and keeps the last 1000 commands. `exit` and `quit`
are not saved, and sessions running at the same time all add to the same
history.
