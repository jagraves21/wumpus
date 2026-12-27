# Hunt the Wumpus: High-Level Design

> **Draft.** The five components and the difficulty levels come from the project owner. Everything marked **Proposal** still needs to be agreed.

This document is for developers. The rules of the game are in the [game manual](manual.md).

The game is written in Java, but clients can be written in other languages. Each component below is planned in detail, in its own file in the [design folder](design/), before any code is written.

## Components

| Component | What It Does |
| --- | --- |
| [Base Game](design/base-game.md) | It holds the maze, applies each player action, and keeps the score. |
| [Initializers](design/initializers.md) | They set up a new game from percent chances, from counts, or from a level designed by hand. |
| [Server](design/server.md) | It accepts connections, gives each player a game of the type they ask for, runs that game, and saves it. |
| [Clients](design/clients.md) | They are what the player sees as the game, in easy, medium, hard, and nightmare versions. There are also AI clients and a replay client. |
| [GUI](design/gui.md) | It holds the drawing components that the server and the Java clients share. |
| [Messages](design/messages.md) (**Proposal**) | They define what the clients and the server say to each other. |

### Base Game

The base game is the only place that knows the rules. It accepts the actions in the manual: turn left, turn right, move, shoot, grab, and leave.

It knows nothing about networks, screens, or difficulty levels, so it can be tested on its own. After each action, it [broadcasts what happened](design/base-game.md#broadcasting-what-happened) to its observers, such as the server's GUI and the messaging system. The messaging system gets only what the player is allowed to know.

### Initializers

Each initializer does the same job in a different way: it produces a maze that is ready to play. A game can use percent chances, counts, or a level that a person designed by hand.

**Proposal:** the rules for a legal and winnable maze are checked in one place, whichever initializer made it. Hand-designed levels are stored as files.

### Server

The server holds the true maze. A player connects, specifies the type of game, and gets one. The server can show the true state of the maze as the player goes through it.

After each action, the server sends the client the player's senses and score, and whether the action failed.

The server does not accept "move north". The player must be turned to face north first, and then move.

**Proposal:** the server never sends a client the true maze during a hunt. A client then cannot leak what it was never told.

**Proposal:** there are no accounts in the first version. A player gives a name, and the server returns a random token that lets them reconnect to their game. Accounts can be added if there is ever a public server or a leaderboard.

#### Saved Games

The server saves games so that a special client can replay them.

**Proposal:** a saved game holds the settings, the starting maze, and every action with what happened as a result. The replay client then only has to show what is recorded. It does not need the rules, so it can be written in any language, and old games still replay correctly if the rules change later.

**Proposal:** only a finished game can be replayed, because a replay shows the true maze.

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

#### Replay Client

The replay client plays back a saved game. **Proposal:** it can step forward and backward, and can show either the true maze or only what the player knew at the time.

### GUI

The server uses the GUI to show the true maze, and the Java clients use it to show what the player knows. A client in another language needs its own.

**Proposal:** a GUI component draws whatever picture of the maze it is handed and never fetches one itself. The same component can then serve both sides without the client ever touching the true maze.

### Messages

Clients can be written in other languages, so they cannot rely on any of the project's Java code.

**Proposal:** the messages are defined in a written specification, in a text format that every common language can read, such as JSON. A small Java library implements it for the server and the Java clients. A client in another language needs only the specification.

**Proposal:** each message reports facts, such as "bump" or "stench", and not finished sentences. An AI can then read it easily, and each client can word it in its own way.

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
| Clients in Other Languages | The Message Specification Only |

**Proposal:** each component is a separate build module containing its own Java package. Packages alone would not stop a client from using the base game by mistake. Separate modules make that a build error.

## How a Hunt Runs

1. A client connects and asks for a type of game.
2. The server has an initializer build the maze, and tells the client what the player is allowed to know before the hunt.
3. The client sends one action.
4. The base game applies it and broadcasts what happened. The server's GUI redraws the true maze, and the messaging system sends the player their senses, the score so far, and whether the action failed.
5. Steps 3 and 4 repeat until the player dies or leaves, and then the server sends the result and the score, and saves the game.

## Planning Order

**Proposal:** plan the components in this order, because each one builds on those before it.

1. Base Game
2. Initializers
3. Messages and Server
4. Nightmare Client, Which Needs No GUI and Proves the Rest Works
5. AI Clients
6. GUI, Then the Easy, Medium, and Hard Clients
7. Replay Client
