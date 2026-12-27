# Base Game

> **Draft.** This is written for discussion. Anything marked **Proposal** still needs to be agreed. The rules as the player reads them are in the [game manual](../manual.md).

## Overview

The base game holds the state of one game: the maze, the player, and the score. It accepts one action at a time, applies the rules, and broadcasts what happened. It is the only component that knows the rules.

The base game knows nothing about these:

- How the Maze Was Made and Where the Player Starts, Which Belongs to the [Initializers](initializers.md)
- Connections and Saved Games, Which Belong to the [Server](server.md)
- Difficulty Levels, Maps, and Marks, Which Belong to the [Clients](clients.md)
- Drawing, Which Belongs to the [GUI](gui.md)

There is no randomness in the base game. The same maze and the same actions always give the same results.

This document uses programming terms where the manual uses words from the story:

| Manual | This Document |
| --- | --- |
| Chamber | Cell |
| Glory | Points |
| Hunt | Game |
| Quest | Game Mode |

## The Maze

The maze is a rectangular grid of cells. Its width and height are set when the game is created, and they can be different.

- **Coordinates:** a cell is identified by its column and row, both counted from 0. Column 0, row 0 is the southwest corner, wherever the player starts. Columns count up to the east, and rows count up to the north. In a maze 5 cells wide and 4 high, the northeast corner is column 4, row 3.
- **Neighbors:** a cell's neighbors are the cells directly north, south, east, and west of it. Diagonal cells are never neighbors.
- **Edges:** the edges of the grid are solid. The maze does not wrap around.
- **Starting Cell:** the [initializer](initializers.md) chooses the starting cell, which is always empty. The base game accepts any starting cell and never assumes a particular one.

The maze hides how it stores the cells, and everything else asks for a cell by its column and row. A 2D array is a good fit, and a 1D array mapped to columns and rows would also work.

## What Can Be in a Cell

### Wumpus

- **Behavior:** it never moves. It stays until the player kills it.
- **Effect on Senses:** it causes a stench in its own cell and in the neighboring cells.
- **When the Player Enters:** the player dies.
- **When an Arrow Enters:** the Wumpus dies, and the arrow stops. The Wumpus is removed from the maze, its stench goes with it, and there is a scream.

### Pit

- **Behavior:** it never changes.
- **Effect on Senses:** it causes a breeze in its own cell and in the neighboring cells.
- **When the Player Enters:** the player dies.
- **When an Arrow Enters:** the arrow flies over it.

### Treasure

- **Behavior:** it stays in its cell until the player grabs it.
- **Effect on Senses:** it causes a glitter in its own cell only.
- **When the Player Enters:** nothing happens. The player must use the grab action to collect it.
- **When an Arrow Enters:** the arrow flies over it.

### Blocked Cell

- **Behavior:** the whole cell is solid, and nothing can enter it from any side. It never changes.
- **Effect on Senses:** it causes nothing until the player walks into it, which causes a bump.
- **When the Player Tries to Enter:** the player stays where they are. The bump is the same as for the edge of the grid, and the player is never told which one it was.
- **When an Arrow Reaches It:** the arrow stops in the cell before it.

### Supmuw

The [manual](../manual.md#the-supmuw) gives only rumors about the Supmuw, so most of this section is a secret from the player.

A Supmuw is always in one of two states:

| State | When the Player Enters | When an Arrow Enters | Effect on Senses |
| --- | --- | --- | --- |
| Friendly | The player gets its food, if it has not given it yet. | It dies with a whimper, and the arrow stops. | It causes a moo. |
| Turned | The player dies, as if a Wumpus had killed them. | It dies with a scream, and the arrow stops. | It causes a moo and a stench. |

The moo and the stench are in its own cell and in the neighboring cells. A Supmuw that dies is removed from the maze, and its moo and any stench go with it.

**When It Turns:** a Supmuw is turned while it can smell a Wumpus, which means that there is a living Wumpus in its own cell or in a neighboring cell. A turned Supmuw has a stench too, so it also turns any Supmuw in a neighboring cell. One Wumpus can turn a whole chain of Supmuws this way.

**When It Turns Back:** a chain lasts only while it leads back to a living Wumpus. Turned Supmuws cannot keep each other turned. When the Wumpus is killed, the whole chain is friendly again, unless it also leads to another living Wumpus. The state is worked out again whenever a creature dies, because killing a Supmuw can also break a chain.

**Food:** each Supmuw gives food only once, and the player gets it automatically. The Supmuw stays in its cell afterward and still moos.

**How the Player Can Tell:** a Supmuw moos in both states, and a Wumpus never does. If the player has been in a cell's neighbor and heard no moo, there is no Supmuw in that cell.

### Sharing a Cell

- A cell holds at most one of each kind of thing: one Wumpus, one pit, one treasure, and one Supmuw.
- A pit and a treasure never share a cell.
- A blocked cell holds nothing.
- Any other combination is allowed.

### Summary

| In the Cell | Sense in the Same Cell | Sense in Neighboring Cells | If the Player Enters | If an Arrow Enters |
| --- | --- | --- | --- | --- |
| Wumpus | Stench | Stench | Player Dies | Wumpus Dies, and Arrow Stops |
| Pit | Breeze | Breeze | Player Dies | Arrow Flies On |
| Treasure | Glitter | None | Nothing | Arrow Flies On |
| Blocked Cell | None | None | Bump | Arrow Stops Before It |
| Friendly Supmuw | Moo | Moo | Player Gets Food Once | Supmuw Dies, and Arrow Stops |
| Turned Supmuw | Moo and Stench | Moo and Stench | Player Dies | Supmuw Dies, and Arrow Stops |

## The Player

| State | What It Is |
| --- | --- |
| Position | The Player's Current Cell |
| Direction | North, South, East, or West |
| Arrows | The Number of Arrows Left |
| Treasures | The Number of Treasures Collected |

The initializer sets the starting direction and the number of arrows. The base game accepts any direction and never assumes a particular one.

## Senses

The senses are seven true or false values. They are always in this order, and each one also has a name, so nothing has to rely on its place in the order. For example, `breeze: false, stench: true` is hard to mix up.

| Sense | When It Is True |
| --- | --- |
| Glitter | There is treasure in the player's cell. |
| Breeze | There is a pit in the player's cell or a neighboring cell. |
| Stench | There is a living Wumpus or a turned Supmuw in the player's cell or a neighboring cell. |
| Moo | There is a Supmuw in the player's cell or a neighboring cell. |
| Scream | The last action was a shot that killed a Wumpus or a turned Supmuw. |
| Whimper | The last action was a shot that killed a friendly Supmuw. |
| Bump | The last action was a move into a blocked cell or the edge of the grid. |

- **When They Are Given:** all seven are given once when the game begins, and then after every action, including turns.
- **No Counting:** two pits nearby feel the same as one, and the same goes for every other sense.
- **How Long They Last:** the glitter, breeze, stench, and moo describe where the player is, so they stay true while the player stays there and nothing changes. The scream, whimper, and bump describe the last action, so they are true for only that action.
- **Distance:** the player hears a scream or a whimper anywhere in the maze.
- **No Stored Senses:** senses are worked out from the maze each time and never stored, so a stench cannot outlast its Wumpus.

A player who enters a cell with a pit, a Wumpus, or a turned Supmuw dies, so they sense the breeze or stench of that cell only as they die. Those senses also show when the true maze is drawn.

## Actions

The base game accepts six actions. Each has one cost, which the player pays every time, whether or not the action works. The costs are under [Scoring](#scoring).

| Action | What It Does | When It Fails |
| --- | --- | --- |
| Grab | The player collects the treasure in their cell. | There is no treasure in the cell. |
| Turn Left | The player turns 90 degrees to the left. | It never fails. |
| Turn Right | The player turns 90 degrees to the right. | It never fails. |
| Move | The player enters the next cell in the direction they face. | A blocked cell or the edge of the grid is in the way. |
| Shoot | An arrow flies in the direction the player faces. | The player has no arrows left. |
| Leave | The game ends. | The player is not in the starting cell. |

An action that fails changes nothing except the score. The player is told that it failed.

### How a Grab Is Resolved

If there is treasure in the cell, it is removed from the maze, added to the player's treasures, and scored. The glitter is gone.

### How a Move Is Resolved

These are checked in order:

1. If the next cell is blocked or outside the grid, the player stays where they are and feels a bump. Nothing else is checked.
2. The player enters the cell.
3. If there is a living Wumpus or a turned Supmuw in the cell, it kills the player, and the game ends.
4. If there is a pit in the cell, the player falls in and dies, and the game ends.
5. If there is a friendly Supmuw in the cell that has not given its food yet, the player gets the food.

Only one death is ever scored. In a cell with both a pit and a Wumpus, or a pit and a turned Supmuw, the creature causes the death. In a cell with a pit and a friendly Supmuw, the player dies before they get the food.

### How a Shot Is Resolved

If the player has an arrow, it is used up, whatever it hits. The arrow then starts in the next cell in the direction the player faces, and these are checked in order for each cell it reaches:

1. If the cell is blocked or outside the grid, the arrow stops.
2. If there is a living Wumpus in the cell, the arrow kills it and stops.
3. If there is a Supmuw in the cell, the arrow kills it and stops.
4. Otherwise, the arrow flies on to the next cell.

An arrow kills only one creature. If a Wumpus and a Supmuw share a cell, the Wumpus dies, and the Supmuw is friendly again unless another Wumpus keeps it turned.

Whether a dying Supmuw screams or whimpers depends on its state when the arrow hits it. If the arrow kills nothing, the player hears nothing.

### How Leaving Is Resolved

If the player is in the starting cell, the game ends, and the [game mode](#game-modes) decides whether they won. Entering the starting cell does not end the game by itself.

## Broadcasting Updates

The base game uses the Observer pattern. It keeps a list of observers and tells each one what happened, without knowing who they are or what they do with it. An action goes through these steps:

1. The base game receives the action that the player wants to take.
2. It applies the rules and changes whatever needs to change.
3. It broadcasts what happened to its observers.

The whole action is finished before anything is broadcast, so no observer ever sees a half-finished turn.

There are two kinds of updates, and each observer gets only the kind it is allowed to have:

| Update | What It Includes | Who Gets It |
| --- | --- | --- |
| Player | The Senses, the Score, and Whether the Action Failed | The Messaging System, Which Passes It to the Player |
| True Maze | Everything That Happened and Everything in the Maze | The Server's GUI, and the Saved Game |

The two are kept apart so that a player never learns something they should not know, such as that a Supmuw has turned back. New observers can be added without changing the base game.

**Proposal:** the player's update also says why an action failed, that the player found food, and how the game ended. The senses alone do not show these. It does not say where the food came from, and it reports a death caused by a turned Supmuw as a death caused by a Wumpus, which keeps the Supmuw's secret.

How each update is worded and sent to the player is decided in the [messages](messages.md) design.

## Scoring

The score is the total of the points for every action and every event. Each game can set its own amounts. These are the defaults, and they match the [manual](../manual.md#glory).

| Action | Points |
| --- | --- |
| Grab | 0 |
| Shoot | −10 |
| Turn Left | 0 |
| Turn Right | 0 |
| Move | −1 |
| Leave | 0 |

| Event | Points |
| --- | --- |
| Player Grabs a Treasure | +1000 |
| Player Gets Food from a Supmuw | +100 |
| Player Kills a Wumpus | +500 |
| Player Kills a Supmuw | −500 |
| Player Is Killed by a Wumpus or a Turned Supmuw | −1000 |
| Player Falls into a Pit | −1000 |

- **Actions and Events Add Up:** an event counts on top of the cost of the action that caused it. By default, moving into a pit scores −1 for the move and −1000 for the fall. Killing a Wumpus scores −10 for the shot and +500 for the kill.
- **One Cost for Each Action:** the cost of an action does not depend on what happens. Shooting a wall costs the same as shooting a Wumpus.
- **Killing a Supmuw:** the penalty is the same in both states. The player never earns the points for killing a Wumpus this way.
- **Showing the Score:** the base game broadcasts the score so far with the senses, and the server sends both to the client. The client decides whether to show the score.

Scoring as much as possible is not a game mode. It is mostly a goal for AI players, and it needs no special rules because every game has a score.

## Game Modes

A game has one of two modes, which decides only whether the player won. The rules are the same in both.

| Game Mode | The Player Wins If |
| --- | --- |
| Slay the Beasts! | They leave after every Wumpus is dead. |
| Claim the Treasure! | They leave with every treasure. |

Slay the Beasts! counts only real Wumpuses, not turned Supmuws.

In both modes, the game ends only when the player dies or leaves. Running out of arrows, killing the last Wumpus, or grabbing the last treasure does not end it. A player who dies, or who leaves before the goal is met, loses.

Once the game is over, the base game refuses every action, and nothing changes.
