# Base Game

The rules as the player reads them are in the [game manual](../manual.md).

## Overview

The base game runs one game from start to finish. It accepts one action at a time, applies the rules, and broadcasts what happened. It is the only component that knows the rules.

It has two main parts:

| Part | What It Holds | What It Does |
| --- | --- | --- |
| Game | The Maze, the Player, the Score, and the Game Info | It receives actions, applies the rules, and broadcasts the results. |
| Maze | The Grid and What Is in Each Cell | It answers questions about cells, and adds or removes nothing unless the game tells it to. |

All of the rules are in the game. The maze does not know about actions, points, or the player. It only answers questions such as "is there a pit in this cell?" and makes changes such as "remove this Wumpus".

The base game knows nothing about these:

- How the Maze Was Made and Where the Player Starts, Which Belongs to the [Initializers](03-initializers.md)
- Connections, Saved Games, and Replays, Which Belong to the [Server](05-server.md)
- Difficulty Levels, Maps, and Marks, Which Belong to the [Clients](06-clients.md)
- Drawing, Which Belongs to the [GUI](07-gui.md)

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

- **Coordinates:** a cell is identified by its row and column, in that order, both counted from 0. Row 0, column 0 is the northwest corner, wherever the player starts. Rows count up to the south, and columns count up to the east, so the southeast corner is row `height - 1`, column `width - 1`. In a maze 5 cells wide and 4 high, that is row 3, column 4. Moving north makes the row smaller.
- **Neighbors:** a cell's neighbors are the cells directly north, south, east, and west of it. Diagonal cells are never neighbors.
- **Edges:** the edges of the grid are solid. The maze does not wrap around.
- **Starting Cell:** the [initializer](03-initializers.md) chooses the starting cell, which is always empty. The base game accepts any starting cell and never assumes a particular one.

The maze hides how it stores the cells, and everything else asks for a cell by its row and column. A 2D array is a good fit, and a 1D array mapped to rows and columns would also work.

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

The [manual](../manual.md#the-supmuw) gives only rumors about the Supmuw, so most of this section is a secret from the player. The player is meant to guess from the manual that Supmuws exist, and to learn more about them with each game. They are told when a Supmuw feeds them or kills them, but never why it was friendly or hostile.

A Supmuw is always in one of two states:

| State | When the Player Enters | When an Arrow Enters | Effect on Senses |
| --- | --- | --- | --- |
| Friendly | The player gets its food, or is told that it has nothing to give. | It dies with a whimper, and the arrow stops. | It causes a moo. |
| Turned | The player dies, and it scores the same as being killed by a Wumpus. | It dies with a scream, and the arrow stops. | It causes a moo and a stench. |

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

- **When They Are Given:** all seven are given whenever the game wants an action. That is once when the game begins, and then after every action that does not end the game, including turns.
- **No Counting:** two pits nearby feel the same as one, and the same goes for every other sense.
- **How Long They Last:** the glitter, breeze, stench, and moo describe where the player is, so they stay true while the player stays there and nothing changes. The scream, whimper, and bump describe the last action, so they are true for only that action.
- **Distance:** the player hears a scream or a whimper anywhere in the maze.
- **No Stored Senses:** senses are worked out from the maze each time and never stored, so a stench cannot outlast its Wumpus.

A player who enters a cell with a pit, a Wumpus, or a turned Supmuw dies, and no senses are given after that. The breeze or stench in such a cell therefore shows only when the true maze is drawn.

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

An action that fails changes nothing except the score. The [move result](#move-result) tells the player that it failed.

### How a Grab Is Resolved

If there is treasure in the cell, it is removed from the maze, added to the player's treasures, and scored. The glitter is gone.

### How a Move Is Resolved

These are checked in order:

1. If the next cell is blocked or outside the grid, the player stays where they are and feels a bump. Nothing else is checked.
2. The player enters the cell.
3. If there is a living Wumpus or a turned Supmuw in the cell, it kills the player, and the game ends.
4. If there is a pit in the cell, the player falls in and dies, and the game ends.
5. If there is a friendly Supmuw in the cell that has not given its food yet, the player gets the food. If it has already given its food, the player is told that it has nothing to give.

Only one death is ever scored. In a cell with both a pit and a Wumpus, or a pit and a turned Supmuw, the creature causes the death. In a cell with both a Wumpus and a turned Supmuw, the Wumpus causes the death. In a cell with a pit and a friendly Supmuw, the player dies before they get the food.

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

## Game Info

The game info describes how the game was set up. The [initializer](03-initializers.md#game-info) creates it along with the maze, because a finished maze holds only what is really there and cannot say what the chances were.

The game uses the point values to keep score and the game mode to decide whether the player won. It never uses the chances and counts. It only passes them on in the [start](#start) broadcast. A [game file](02-game-files.md#hidden) can hide any of them, and the broadcast then holds `"?"` instead.

## Broadcasts

The game uses the Observer pattern. It keeps a list of observers and tells each one what happened, without knowing who they are or what they do with it. New observers can be added without changing the game.

### The Game Loop

1. The game starts and broadcasts the **start**.
2. It broadcasts the **senses**, which means that it wants an action.
3. It receives an action and applies it.
4. It broadcasts the **move result**.
5. If the game is over, it broadcasts **game over** and stops. Otherwise, it goes back to step 2.

The game never waits for the player. It does nothing until it receives the next action. The whole action is finished before anything is broadcast, so no observer ever sees a half-finished turn.

### What Each Broadcast Holds

| Broadcast | When It Is Sent | What It Holds |
| --- | --- | --- |
| Start | Once, When the Game Starts | The Game Info |
| Senses | Whenever the Game Wants an Action | The Seven Senses |
| Move Result | After Every Action | The Action, Whether It Succeeded, a Message, and the Score So Far |
| Game Over | Once, After the Last Move Result | Whether the Player Won, the Final Score, and a Message |

#### Start

The start broadcast tells the player everything they know before the first action. An amount that the game file hides is sent as `"?"`. Most games will probably hide the Supmuws, to keep them a secret.

#### Move Result

Whether the action succeeded is true or false. It is false only when the action [fails](#actions). A shot that misses still succeeds, and so does a move into a pit, because the player did what they tried to do.

These are the messages. They are for the player, so they use the manual's words:

| What Happened | Succeeded | Message |
| --- | --- | --- |
| Player Grabbed a Treasure | True | You grab the treasure. |
| Player Found No Treasure to Grab | False | You reach for treasure, but there is nothing here. |
| Player Turned Left | True | You turn to your left. |
| Player Turned Right | True | You turn to your right. |
| Player Moved | True | You proceed into the next chamber. |
| Player Bumped | False | You try to move ahead, but something solid is in the way. |
| Player Got Food from a Friendly Supmuw | True | You proceed into the next chamber and find a friendly Supmuw. It gives you some food. |
| Player Found a Friendly Supmuw with No Food Left | True | You proceed into the next chamber and find a friendly Supmuw, but it has nothing to give you. |
| Player Was Killed by a Wumpus | True | You proceed into the next chamber, and the Wumpus devours you. |
| Player Was Killed by a Turned Supmuw | True | You proceed into the next chamber, and a hostile Supmuw kills you. |
| Player Fell into a Pit | True | You proceed into the next chamber and fall into a bottomless pit. |
| Player Shot an Arrow | True | You shoot an arrow into the darkness. |
| Player Had No Arrows | False | You try to shoot an arrow, but you are all out. |
| Player Left | True | You climb out of the maze. |
| Player Could Not Leave | False | You look for a way out, but there is none here. |

- **Shots:** a hit and a miss have the same message, because the scream or whimper in the next senses tells the player what happened.
- **The Supmuw's Secret:** the messages say that a Supmuw was friendly or hostile, but never why. The player has to work that out.

#### Game Over

| How the Game Ended | Player Won | Message |
| --- | --- | --- |
| Player Died | False | Your hunt is over. |
| Player Left After Meeting the Goal | True | You have completed your quest! |
| Player Left Before Meeting the Goal | False | You have failed your quest. |

### Observers

| Broadcast | Server | GUI | Recorder |
| --- | --- | --- | --- |
| Start | Sends It to the Player | Draws the Maze | Starts the Record |
| Senses | Sends Them to the Player | Ignores Them | Ignores Them |
| Move Result | Sends It to the Player | Redraws the Maze | Records the Action |
| Game Over | Sends It to the Player | Shows the End | Saves the Final Score and Closes the Record |

Every observer gets the same broadcasts, and the server passes them on to the player. A broadcast therefore holds only what the player is allowed to know.

The GUI and the recorder also need the true maze, so they are given a read-only view of it. The part of the server that talks to the player never gets that view, so it cannot leak anything.

How each broadcast is sent to the player is decided in the [messages](04-messages.md) design.

### Example

The maze is 6 cells high. The player starts in the southwest corner, at row 5, column 0, facing north. The only pit is at row 4, column 1. In this game, a move is −1 point, a turn is 0 points, and falling into a pit is −1000 points.

| Step | What the Game Does | What It Broadcasts |
| --- | --- | --- |
| Start | It works out the first senses. | It broadcasts the start, and then the senses, which are all false. |
| Move | It moves the player to row 4, column 0. | It broadcasts "You proceed into the next chamber." with a score of −1, and then the senses, with a breeze. |
| Turn Right | It turns the player to face east. | It broadcasts "You turn to your right." with a score of −1, and then the senses, with a breeze. |
| Move | It moves the player to row 4, column 1, where they fall into the pit. | It broadcasts "You proceed into the next chamber and fall into a bottomless pit." with a score of −1002, and then game over. |

## Scoring

The score is the total of the points for every action and every event. Each of the six [actions](#actions) has its own points, and so does each of these events:

- Player Grabs a Treasure
- Player Gets Food from a Supmuw
- Player Kills a Wumpus
- Player Kills a Supmuw
- Player Is Killed by a Wumpus or a Turned Supmuw
- Player Falls into a Pit

Every [game file](02-game-files.md#points) lists its own amounts, and the game never assumes one that is missing. The usual amounts are the [default points](../../src/main/resources/defaults/points.json).

These rules decide how the points add up:

- **Actions and Events Add Up:** an event counts on top of the cost of the action that caused it. For example, if a move is −1 point and falling into a pit is −1000 points, then moving into a pit scores −1001. If a shot is −10 points and killing a Wumpus is +500 points, then shooting a Wumpus scores +490.
- **One Cost for Each Action:** the cost of an action does not depend on what happens. Shooting a wall costs the same as shooting a Wumpus.
- **Killing a Supmuw:** the penalty is the same in both states. The player never earns the points for killing a Wumpus this way.
- **Showing the Score:** the game broadcasts the score so far with every move result, and the server sends it to the client. The client decides whether to show the score.

Scoring as much as possible is not a game mode. It is mostly a goal for AI players, and it needs no special rules because every game has a score.

## Game Modes

A game has one of three modes, which decides only whether the player won. The rules are the same in all of them.

| Game Mode | The Player Wins If |
| --- | --- |
| Slay the Beasts! | They leave after every Wumpus is dead. |
| Claim the Treasure! | They leave with every treasure. |
| Become the Legendary Hunter! | They leave with every treasure after every Wumpus is dead. |

Slay the Beasts! and Become the Legendary Hunter! count only real Wumpuses, not turned Supmuws. In Become the Legendary Hunter!, the player can kill the Wumpuses and grab the treasures in any order.

In every mode, the game ends only when the player dies or leaves. Running out of arrows, killing the last Wumpus, or grabbing the last treasure does not end it. A player who dies, or who leaves before the goal is met, loses.

Once the game is over, it refuses every action, and nothing changes.
