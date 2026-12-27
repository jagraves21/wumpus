# Hunt the Wumpus: Game and Architecture Design

> **Draft.** The architecture, quality bar and milestones are proposals and have not been agreed. The platform and language have not been chosen. Agreed decisions are in the [decision log](decisions.md).

## Direction

The game is a variant on Hunt the Wumpus, played on a 2D grid and built on a pure, deterministic rules engine. The 1973 rules, adapted to the grid, are the starting point for the first ruleset, and the variant changes them from there.

The current phase is about the rules only, which are written up separately as a manual for the player. The architecture, quality bar and milestones further down are early drafts to return to once the rules are agreed. Platform and language are chosen after that.

## Rules

The rules live in the [game manual](manual.md), written for the player.

## Rules Still to Settle

The manual is written as if these proposals were agreed. They are not decisions yet.

| Question | Proposal |
| --- | --- |
| What stops an arrow besides a Wumpus and the outer walls? | Blocked rooms stop it. It passes over pits and treasure. |
| What do you hear when an arrow hits? | You hear a scream, wherever you are in the maze. |
| What can score points? | Grabbing treasure, killing a Wumpus, each action, each arrow shot and dying can all score points. |
| Does every action have separate values for working and failing, as shooting does? | Yes, so moving and bumping, for example, can be worth different amounts. |
| Is leaving its own action? | Yes, so walking back through the starting room does not end the game by accident. |

The rules started from the 1973 game, described on [Wikipedia](https://en.wikipedia.org/wiki/Hunt_the_Wumpus) and in [a documented port](https://gist.github.com/greggirwin/65e7ae806d70d81021f948c405606b36).

## Architecture

The rules live in a core with no input, output, clock or global randomness. Given the same state and command, it always returns the same result, which makes the game testable, replayable and portable.

There are three layers. Every dependency points down, to a core that knows no screens.

| Layer | Part | What It Does |
| --- | --- | --- |
| Adapters | Graphical UI | Shows the rooms and map, and takes input. Reads `PlayerView`. |
| | Terminal UI | Shows the same game as text. Reads `PlayerView`. |
| | Storage | Keeps saves and settings. Implements a port. |
| | Audio | Plays one sound per event. Listens to events. |
| Application | `GameSession` | Runs commands, keeps the log and publishes events to listeners. |
| | `PlayerView` | Holds only what the player knows. Hides Wumpuses and hazards. |
| | Ports: `SaveStore`, `SeedSource` | Define the interfaces that adapters implement. |
| Domain | Engine | Takes a state and a command. Returns a new state and events. |
| | Ruleset and Objective | Say what things do and sense, and set the winning condition of each game. |
| | Grid | Holds the rooms by column and row, joined north, south, east and west. |

### Core Contract

The engine is reached through two functions: one creates a game from its setup, the other plays a turn. Two smaller rules sit behind them: one judges the objective when the player leaves, the other adds up the score. Illegal commands come back as typed errors, not exceptions, so the UI must handle them.

```text
Direction is one of North, South, East, West
Position is a column and a row, counted from the bottom left
GameSetup is a width, a height, a start Position, an objective, a points table, a number of arrows, a MapKind and a SetupStrategy

MapKind is one of None, Found, WorkedOut

Amount is one of
  Fixed(count)
  Chance(percent per room)

SetupStrategy gives an Amount for each of Wumpus, Pit, Treasure, BlockedRoom

Objective is one of
  KillEveryWumpus
  FindTreasures
  MaximizeScore

Verdict is one of Met, NotMet, ScoreOnly
Outcome is one of
  Died(cause: Pit or Wumpus, score: Points)
  Left(verdict: Verdict, score: Points)

Command is one of
  Move(direction: Direction)
  Shoot(direction: Direction)
  Grab
  Leave

GameEvent is one of
  PlayerMoved(to: Position)
  PlayerBumped(direction: Direction)
  WumpusKilled
  TreasureGrabbed
  NothingToGrab
  ArrowFlew(direction: Direction)
  RoomSensed(senses: set of Breeze, Stench, Glitter)
  GameEnded(outcome: Outcome)

Turn is one of
  Accepted(state: GameState, events: list of GameEvent)
  Rejected(error: CommandError)

newGame(rules: Ruleset, setup: GameSetup, seed: Seed) -> GameState or SetupError
applyCommand(rules: Ruleset, state: GameState, command: Command) -> Turn
judge(objective: Objective, state: GameState) -> Verdict
score(points: PointsTable, events: list of GameEvent) -> Points
```

`GameState` is immutable. Randomness is used only when the world is created, so every turn after that is fully predictable to the engine. A bump is an accepted turn, not an error, because the player learns something from it. Its event never says whether it was the edge or a blocked room.

Breezes, stenches and glitter are not stored in the state. The engine works them out from what is in and around a room, so a stench can never outlast the Wumpus that caused it.

### Setup Strategies in the Engine

Every strategy does the same job: given a grid and a seed, it returns a filled maze. The rest of the engine never knows which one was used.

The percent, fixed and mixed strategies need only one implementation. Each kind of thing has its own amount, either a fixed count or a chance, and a mix is simply different choices for different kinds. A strategy that works in another way, such as loading a hand-made maze, can be added beside it. Tests use exactly that to set up precise situations.

- **Fixed Order:** blocked rooms are placed first, then pits, treasure and Wumpuses, so the same settings and seed always give the same maze.
- **Shared Checks:** the rules on sharing rooms are enforced in one place after any strategy runs, so no strategy can produce an illegal maze.
- **Clear Errors:** settings that cannot fit, such as 50 pits in 36 rooms, are refused with a reason.

The starting position is a setting like any other. Nothing in the engine assumes it is the bottom left, so moving it later changes one value.

To guarantee a winnable maze, a solver that can see everything plays each new maze before the player does. If it cannot win, the maze is thrown away and another is generated from the same seed's next numbers. After a set number of failures, setup stops with a clear error. Throwing mazes away shifts the odds slightly, so a stated 10% chance is the chance before unwinnable mazes are removed.

`PlayerView` shows the player every setting except the seed. The seed would let anyone rebuild the maze, so it stays hidden until the game ends.

### Objectives in the Engine

An objective is a small rule of its own. When the player leaves, it reads the final state and says whether it was met. The engine never mentions a specific objective, so adding one means writing that rule and its tests, with no change to movement, shooting or grabbing.

- **Chosen at Setup:** the objective and the points table are part of the game setup, so they are saved and replayed with everything else.
- **Separate from Ending:** death and leaving are rules of the world and work the same whatever the objective.
- **Separate from Scoring:** the score is added up from the game's events, so it works in every game, and changing a point value never touches the rules.
- **Checked Before Play:** setup refuses a game whose objective cannot be met, such as killing three Wumpuses with two arrows.

### The Player's Map in the Architecture

The kind of map is a setting of the game, but the engine ignores it. The map sits in the application layer and is built in up to three steps:

1. **Record:** a notebook is filled only from the events the player has seen. It has no access to the real maze, so it cannot give anything away.
2. **Work Out:** a separate deduction step takes the notebook and the known settings, and marks rooms that must be safe or must be deadly. It runs only for the third kind of map.
3. **Show:** `PlayerView` includes the notebook, the notebook with deductions, or neither, depending on the setting.

Killing a Wumpus removes its stench, so the notebook records when each clue was seen. The deduction step then does not mistake an old stench for a living Wumpus.

The deduction step is also useful before any map uses it. The scripted hunter in the balance simulation can play with it, and it can measure how often a maze forces a guess.

### Patterns, and the Problem Each One Solves

| Pattern | Where | Problem It Solves |
| --- | --- | --- |
| Ports and Adapters | Whole System | The rules can be tested and reused without a screen or a disk. |
| Command | Player Actions | Actions can be logged, replayed and sent by a UI, a test or a bot. |
| State Machine | Game Phase | A finished game cannot accept another move. |
| Strategy | Objectives, Maze Setup, Hazards and Rulesets | Each game picks its winning condition and how its maze is filled, and new ones are added without editing the engine. |
| Observer | GameSession Events | Sound, animation and statistics react without the engine knowing they exist. |
| Factory | New Game Setup | One place runs the chosen strategy and refuses an illegal maze. |
| Projection | PlayerView | A UI cannot leak hidden information, because it never receives it. |

Patterns left out on purpose: singletons and a global event bus hide dependencies, a deep class hierarchy for hazards is harder to combine than data plus functions, and an entity-component system solves a scale problem this game does not have.

### Saves and Replays

A save holds the game setup, the seed, the ruleset id and version, and the command log. Loading replays the log through the engine. This gives saves, shareable replays and exact bug reports from one format. Old ruleset versions stay available so an update does not break existing saves.

The daily hunt runs entirely on the player's device, so its results can be faked. A trusted leaderboard would need a server that replays each submitted log.

### Modules

```text
domain          engine, grid, rulesets, random generator (no dependencies)
application     GameSession, PlayerView, ports
ui              one module per user interface
infrastructure  storage, audio, seed source
```

An automated check fails the build if `domain` depends on any other module.

## Quality Bar

A change ships only when formatting, linting, static checks, tests and the production build all pass in continuous integration.

| Test Type | What It Proves |
| --- | --- |
| Rule Examples | Each step of turn resolution is correct, including edge cases such as shooting with the last arrow. |
| Property Tests | For any seed: a fixed-objective maze is winnable. For any command sequence: positions stay valid, arrows never increase, finished games stay finished. |
| Replay Tests | A recorded game gives the same events after every change. |
| Balance Simulation | A scripted hunter plays thousands of seeded games, so difficulty is measured, not guessed. |
| End-to-End | A player can start, win, lose, save and resume on each supported platform. |

The finished game also has to be:

- **Accessible:** fully playable without a pointer, and with a screen reader where the platform has one. Every warning appears as text, never by sound or colour alone, and reduced-motion settings are respected.
- **Resilient:** a damaged or outdated save shows a clear message and offers a new game.
- **Offline:** once installed or loaded, a hunt needs no network.
- **Private:** no accounts or tracking in version 1.

## Milestones

Each milestone ends in something playable or checkable.

1. **Design Agreed:** variant rules and architecture settled, then platform and language chosen to fit them.
2. **Engine:** the starting rules complete, with rule, property and replay tests passing.
3. **Variant Playable:** the new rules on the simplest interface the platform allows, tuned with the balance simulation.
4. **Full Game:** finished interface with the map of what was found, the option of no map, saves, sound and accessibility.
5. **More to Hunt:** the map that works things out, daily hunt and difficulty levels, added without changing the engine's contract.
