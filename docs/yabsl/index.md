---
icon: lucide/workflow
---

# YABSL

YABSL (Yet Another Behavior Specification Language) is the language the SoloBots robots
use for their behavior: what a robot decides to do in a game, from "stand while the
game controller says SET" to "walk to the ball and kick it at the goal". It lives in
[solo-core](https://github.com/SoloBots/solo-core) under `behavior/`.

YABSL is a close relative of [XABSL](https://www.sim.informatik.tu-darmstadt.de/xabsl/),
the Extensible Agent Behavior Specification Language from TU Darmstadt, which the
GermanTeam, the Darmstadt Dribblers and Berlin United (NaoTH) have used for many years.
If you know XABSL, you can read YABSL right away. What is different is described on
[Differences to XABSL](differences.md).

```c
// Goes to the ball and kicks it towards the opponent goal.
option striker {
  initial state go_to_ball {
    decision {
      if (action_done)
        goto kick;
      stay;
    }
    action {
      go_to_ball(@max_speed = 0.5);
    }
  }

  state kick {
    decision {
      if (hypot(ball_model.x, ball_model.y) > 0.6)
        goto go_to_ball;
      stay;
    }
    action {
      kick_to(@x = opponent_goal_x, @y = 0);
    }
  }
}
```

## The idea in short

- A behavior is a hierarchy of **options**. Each option is a state machine.
- Each **state** has a **decision** (which state is next) and an **action** (which
  options run below it and which **output symbols** it sets).
- Decisions read **input symbols**, such as `ball_model.x` or
  `game_control_data.state`.
- An **agent** names the option at the top of the hierarchy. A robot runs one agent.
- In every Cognition frame (30 per second) the engine walks down from the agent's root
  option. Every active option makes its decision, then runs its action. The options
  that are active form a tree, the *activation tree* in XABSL's words.

In YABSL the input and output symbols are the fields of two protobuf messages,
`BehaviorInput` and `BehaviorOutput`. `BehaviorInput` contains whole representations,
the same proto messages the modules write, so every value a module writes into one of
them can be used in the behavior. Nothing has to be registered in code. This is the
biggest difference to how NaoTH uses XABSL and has its own page:
[Symbols and protos](symbols-and-protos.md).

## Why a language and not code

The behavior changes more often than any other part of the robot software, usually
during a competition, between two games. YABSL is built for that:

- **Hot reload.** The behavior is compiled into one file, `behavior.ybc`. You upload it
  to the robot and send `behavior:reload`, and the robot runs the new behavior without
  a restart. If the file is broken, the old behavior keeps running. This is what
  NaoTH does with XABSL, and the main reason why B-Human's CABSL (plain C++ macros)
  was not an option: it has to be compiled into the robot program.
- **Easy to debug.** Every frame the robot logs which options and states were active,
  every condition that was checked with its result, every input that was read and
  every output that was written. A log can be replayed decision by decision.
- **Easy to learn.** A state machine is easier to follow for new team members than
  the same logic spread over C++ or Rust modules.

## Where to go next

<div class="grid cards two-columns" markdown>

-   :lucide-book-open:{ .lg .middle } __Language guide__

    ---

    Options, states, decisions, actions, parameters, constants, agents and
    expressions.

    [:octicons-arrow-right-24: Language](language.md)

-   :lucide-database:{ .lg .middle } __Symbols and protos__

    ---

    How inputs and outputs come from `proto/behavior.proto`, and how NaoTH does the
    same with C++ registration and symbol files.

    [:octicons-arrow-right-24: Symbols and protos](symbols-and-protos.md)

-   :lucide-git-compare:{ .lg .middle } __Differences to XABSL__

    ---

    What YABSL took from XABSL, what it left out and what it does differently.

    [:octicons-arrow-right-24: Differences](differences.md)

-   :lucide-wrench:{ .lg .middle } __Tools and workflow__

    ---

    Compiling, reloading on the robot, the editor, the simulator and reading the
    behavior from logs.

    [:octicons-arrow-right-24: Tools](tools.md)

</div>

## XABSL references

YABSL borrows its concepts and most of its words from XABSL. The original material is
the best place to learn where they come from:

- [XABSL website](https://www.sim.informatik.tu-darmstadt.de/xabsl/), with the
  [language reference](https://www.sim.informatik.tu-darmstadt.de/xabsl/language.html),
  the [XabslEngine](https://www.sim.informatik.tu-darmstadt.de/xabsl/xabslengine.html)
  and the [tools](https://www.sim.informatik.tu-darmstadt.de/xabsl/tools.html).
- Examples: the
  [ASCII Soccer behavior](https://www.sim.informatik.tu-darmstadt.de/xabsl/examples/ascii-soccer/index.html)
  and the
  [GermanTeam 2008 behavior](https://www.sim.informatik.tu-darmstadt.de/xabsl/examples/gt2008/index.html).
- M. Lötzsch, J. Bach, H.-D. Burkhard, M. Jüngel:
  [Designing Agent Behavior with the Extensible Agent Behavior Specification Language XABSL](https://doi.org/10.1007/978-3-540-25940-4_10),
  RoboCup 2003 Symposium.
- M. Lötzsch: XABSL, A Behavior Engineering System for Autonomous Agents,
  diploma thesis, Humboldt-Universität zu Berlin, 2004.
- M. Lötzsch, M. Risler, M. Jüngel:
  [XABSL, A Pragmatic Approach to Behavior Engineering](https://www.sim.informatik.tu-darmstadt.de/publ/download/2006-IROSLoetzschRislerJuengel.pdf),
  IROS 2006.
- M. Risler, O. von Stryk:
  [Formal Behavior Specification of Multi-Robot Systems Using Hierarchical State Machines in XABSL](https://www.sim.informatik.tu-darmstadt.de/publ/download/2008_RislerVonStryk.pdf),
  AAMAS 2008 workshop.
- M. Risler: [Behavior Control for Single and Multiple Autonomous Agents Based on Hierarchical Finite State Machines](https://tuprints.ulb.tu-darmstadt.de/2046),
  PhD thesis, TU Darmstadt, 2009.

Berlin United's use of XABSL is in the
[NaoTH repository](https://github.com/BerlinUnited/NaoTH), mostly in
`NaoTHSoccer/Source/Cognition/Modules/Behavior/XABSLBehaviorControl`, and their editor
is [xabsleditor](https://github.com/BerlinUnited/xabsleditor).
