# Hunt the Wumpus: High-Level Design

> **Draft.** The components, apart from the messages, and the difficulty levels come from the project owner. Everything marked **Proposal** still needs to be agreed.

This document is for developers. The rules of the game are in the [game manual](manual.md).

The game is written in Java 16, so it cannot use features from later versions. Clients can be written in other languages. Each component below is planned in detail, in its own file in the [design folder](design/), before any code is written.

## Components

| Component | What It Does |
| --- | --- |
| [Base Game](design/base-game.md) | It holds the maze, applies each player action, and keeps the score. |
| [Initializers](design/initializers.md) | They set up a new game from percent chances, from counts, or from a level designed by hand. |
| [Server](design/server.md) | It accepts connections, gives each player a game of the type they ask for, runs that game, and records it. |
| [Clients](design/clients.md) | They are what the player sees as the game, in easy, medium, hard, and nightmare versions. There are also AI clients. |
| [GUI](design/gui.md) | It holds the drawing components that the server, the Java clients, and the level editor share. |
| [Level Editor](design/level-editor.md) | It lets a designer build, check, and save a level. |
| [Messages](design/messages.md) (**Proposal**) | They define what the clients and the server say to each other. |

### Base Game

The base game is the only place that knows the rules. It accepts the actions in the manual: turn left, turn right, move, shoot, grab, and leave.

It knows nothing about networks, screens, or difficulty levels, so it can be tested on its own. It [broadcasts what happens](design/base-game.md#broadcasts) to its observers: the server, the GUI, and the recorder.

### Initializers

Each initializer does the same job in a different way: it produces a maze that is ready to play, and the [game info](design/initializers.md#game-info) that tells the player how it was set up. There are two initializers. The random one is given a chance or a count for each kind of thing, and a seed. The hand-designed one reads a level file that a person wrote.

The same settings always give the same maze. A random maze must be winnable, but a hand-designed one does not have to be.

### Server

The server holds the true maze. A player connects, specifies the type of game, and gets one. The server can show the true state of the maze as the player goes through it.

The server passes each of the base game's broadcasts on to the client: the start, the senses, the result of each action with the score, and the end of the game.

The server does not accept "move north". The player must be turned to face north first, and then move.

**Proposal:** the server never sends a client the true maze during a hunt. A client then cannot leak what it was never told.

**Proposal:** there are no accounts in the first version. A player gives a name, and the server returns a random token that lets them reconnect to their game. Accounts can be added if there is ever a public server or a leaderboard.

#### Saved Games and Replays

The recorder is part of the server. It observes a game and saves a record of it. The record does not hold the maze, only what is needed to make it again:

| Saved | For a Random Maze | For a Hand-Designed Level |
| --- | --- | --- |
| How to Make the Maze | The Settings, Including the Seed | The Text of the Level File |
| Every Action, in Order | Yes | Yes |
| [Hash of the Starting Maze](design/initializers.md#the-maze-as-text) | Yes | Not Needed, Because the File Holds the Maze |
| Final Score | Yes | Yes |
| Version of the Rules | Yes | Yes |

The text of a level file is saved in the record itself, so editing the file later does not break old replays.

A replay is a real game. The same initializer makes the same maze again, and the replay player takes the place of the client and makes the recorded actions. The base game has no randomness, so everything else, such as the senses and the score, comes out the same as before. The GUI draws a replay like any other game.

Two changes can make an old record impossible to replay:

- **The Random Initializer Changes:** the same seed can then give a different maze, and the hash no longer matches.
- **The Rules Change:** the same actions can then play out differently, and the version of the rules or the final score no longer matches.

In either case, the person is told that the game can no longer be replayed.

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

The level editor is a program for making [hand-designed levels](design/initializers.md#the-hand-designed-initializer) on screen. It draws the maze with the same GUI package that the server uses.

It saves the same level file that a person can write in a text editor, so a level can be made either way. It uses the initializer's own checks, so the designer sees a warning, such as that the level cannot be won, while still working on it.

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
