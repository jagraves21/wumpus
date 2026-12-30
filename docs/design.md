# Hunt the Wumpus: High-Level Design

> **Draft.** The components, apart from the messages, and the difficulty levels come from the project owner. Everything marked **Proposal** still needs to be agreed.

This document is for developers. The rules of the game are in the [game manual](manual.md).

The game is written in Java 16, so it cannot use features from later versions. Clients can be written in other languages. Each component below is planned in detail, in its own file in the [design folder](design/), before any code is written.

## Components

| Component | What It Does |
| --- | --- |
| [Base Game](design/01-base-game.md) | It holds the maze, applies each player action, and keeps the score. |
| [Initializers](design/03-initializers.md) | They set up a new game from percent chances, from counts, or from a level designed by hand. |
| [Server](design/05-server.md) | It accepts connections, gives each player a game of the type they ask for, runs that game, and records it. |
| [Clients](design/06-clients.md) | They are what the player sees as the game, in easy, medium, hard, and nightmare versions. There are also AI clients. |
| [GUI](design/07-gui.md) | It holds the drawing components that the server, the Java clients, and the level editor share. |
| [Level Editor](design/08-level-editor.md) | It lets a designer build, check, and save a level. |
| [Messages](design/04-messages.md) (**Proposal**) | They define what the clients and the server say to each other. |

The [game file](design/02-game-files.md) format is used by several components, so it has its own document. It describes how designed, random, and saved games are stored.

### Base Game

The base game is the only place that knows the rules. It accepts the actions in the manual: turn left, turn right, move, shoot, grab, and leave.

It knows nothing about networks, screens, or difficulty levels, so it can be tested on its own. It [broadcasts what happens](design/01-base-game.md#broadcasts) to its observers: the server, the GUI, and the recorder.

### Initializers

Each initializer does the same job in a different way: it produces a maze that is ready to play, and the [game info](design/03-initializers.md#game-info) that tells the player how it was set up. There are two initializers. The random one is given a chance or a count for each kind of thing, and a seed. The hand-designed one reads a maze that a person drew. Both get their settings from a [game file](design/02-game-files.md).

The same settings always give the same maze. A random maze must be winnable, but a hand-designed one does not have to be.

### Server

The server holds the true maze. A player connects, specifies the type of game, and gets one. The server can show the true state of the maze as the player goes through it.

The server passes each of the base game's broadcasts on to the client: the start, the senses, the result of each action with the score, and the end of the game.

The server does not accept "move north". The player must be turned to face north first, and then move.

**Proposal:** the server never sends a client the true maze during a hunt. A client then cannot leak what it was never told.

**Proposal:** there are no accounts in the first version. A player gives a name, and the server returns a random token that lets them reconnect to their game. Accounts can be added if there is ever a public server or a leaderboard.

#### Saved Games and Replays

The recorder is part of the server. It observes a game and writes a [saved game](design/02-game-files.md#saved-games), which is the game file it was made from, plus every action the player took and the final score. For a random maze, it does not hold the maze itself, only the settings and the seed that make it again.

A replay is a real game. The same initializer makes the same maze again, and the replay player takes the place of the client and makes the recorded actions. The base game has no randomness, so everything else, such as the senses and the score, comes out the same as before. The GUI draws a replay like any other game.

A saved game also holds a [hash](design/02-game-files.md#the-hash) of the starting maze. If the random initializer changes and the same seed gives a different maze, the hash no longer matches, and the person is told that the game can no longer be replayed. At the end of a replay, the score is compared with the saved final score as a sanity check.

**Proposal:** only a finished game can be replayed, because a replay shows the true maze.

**Proposal:** a replay can step backward by starting over and running quickly to the action before.

### Clients

| Level | The Maze on Screen | Breezes and Stenches | Player Can Mark Suspected Dangers |
| --- | --- | --- | --- |
| Easy | Whole Maze Under a Light Fog | Filled In as They Are Found | Yes |
| Medium | Player's Location Shown | Not Marked or Remembered | Yes |
| Hard | Everything Black | Not Marked or Remembered | Yes |
| Nightmare | Nothing, Only Text Messages | Text Messages Only | No |

Each client decides whether to show the score during the hunt.

An easy client lets the player simply say which way to go, and sends the turns for them. A harder client makes the player turn.

**Proposal:** the levels are one client with different settings, not four separate programs. Turning, fog, remembered senses, and marking are each a setting, and a level is a named set of them.

**Proposal:** the level is the client's business, and the server does not enforce it. Somebody could play a hard game with an easy client. That is harmless unless scores are compared between players.

#### AI Clients

An AI can play the game through a client of its own. Scoring as much as possible is mostly a goal for AI players, and it is not a quest. **Proposal:** it connects like any other client, and gets the same information a person would. It needs no GUI.

### GUI

The server uses the GUI to show the true maze, and the Java clients use it to show what the player knows. A client in another language needs its own.

The GUI is its own package. It draws mazes and reports clicks, and it does nothing else.

**Proposal:** a GUI component draws whatever picture of the maze it is handed and never fetches one itself. The same component can then serve both sides without the client ever touching the true maze.

### Level Editor

The level editor is a program for making [hand-designed levels](design/03-initializers.md#the-hand-designed-initializer) on screen. It draws the maze with the same GUI package that the server uses.

It saves the same [game file](design/02-game-files.md) that a person can write in a text editor, so a level can be made either way. It fills in the hash itself, which a person writing by hand needs a small tool for. It uses the initializer's own checks, so the designer sees a warning, such as that the level cannot be won, while still working on it.

### Messages

Clients can be written in other languages, so they cannot rely on any of the project's Java code.

**Proposal:** the messages are defined in a written specification, in a text format that every common language can read, such as JSON. A small Java library implements it for the server and the Java clients. A client in another language needs only the specification.

The senses and whether an action succeeded are sent as true or false values, so an AI can read them easily. Each result also has a finished sentence for a person to read.

**Proposal:** the specification has a version number, which a client sends when it connects. An outdated client then gets a clear error.

## How the Components Depend on Each Other

**Proposal:** dependencies run only in the directions shown.

| Component | Depends On |
| --- | --- |
| Base Game | Nothing |
| Messages | Nothing |
| GUI | Nothing |
| Initializers | Base Game |
| Server | Base Game, Initializers, Messages, and GUI |
| Java Clients | Messages and GUI |
| Level Editor | Initializers and GUI |
| Clients in Other Languages | The Message Specification Only |

**Proposal:** each component is a separate build module containing its own Java package. Packages alone would not stop a client from using the base game by mistake. Separate modules make that a build error.

## How a Hunt Runs

1. A client connects and asks for a type of game.
2. The server has an initializer build the maze and the game info, and starts the game.
3. The game broadcasts the start. The server sends it to the client, the GUI draws the maze, and the recorder starts the record.
4. The game broadcasts the senses, and the server sends them to the client.
5. The client sends one action, and the game applies it.
6. The game broadcasts the result. The server sends it to the client, the GUI redraws the maze, and the recorder records the action.
7. Steps 4 to 6 repeat until the player dies or leaves. The game then broadcasts that it is over, and the recorder closes the record.

## Planning Order

**Proposal:** plan the components in this order, because each one builds on those before it.

1. Base Game
2. Initializers
3. Messages and Server
4. Nightmare Client, Which Needs No GUI and Proves the Rest Works
5. AI Clients
6. GUI, Then the Easy, Medium, and Hard Clients
7. Level Editor
8. Recorder and Replay Player
