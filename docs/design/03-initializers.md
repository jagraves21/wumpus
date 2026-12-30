# Initializers

> **Draft.** This is written for discussion. Anything marked **Proposal** still needs to be agreed.

## Overview

An initializer sets up a new game. It takes a [game file](02-game-files.md) and produces two things, which it hands to the [base game](01-base-game.md):

- The Maze, Ready to Play
- The [Game Info](#game-info), Which Tells the Player How the Maze Was Made

There are two initializers:

| Initializer | How It Makes the Maze |
| --- | --- |
| Random | It fills the maze at random, from a chance or a count for each kind of thing. |
| Hand-Designed | It reads the rows of a maze in which a person has decided what is in every cell. |

Both always produce the same maze from the same file. [Replays](../design.md#saved-games-and-replays) depend on this, because a saved random game holds the settings and the seed, but not the maze.

This document uses the same [programming terms](01-base-game.md#overview) as the base game document, such as cell for chamber.

## Rules for Every Maze

These apply to both initializers. A maze that breaks one is never handed to the base game.

- The maze is at least 4 by 4 cells and at most 20 by 20. The width and height can be different.
- There is exactly one starting cell, and it is empty. It can be any cell in the maze.
- A cell holds at most one of each kind of thing: one Wumpus, one pit, one treasure, and one Supmuw.
- A pit and a treasure never share a cell.
- A blocked cell holds nothing.

## The Random Initializer

### Settings

The settings are in the [game file](02-game-files.md#random-mazes). They are the game mode, the arrows, the starting cell and direction, the points, the width and height, the seed, and an amount for each kind of thing: blocked cells, pits, treasures, Wumpuses, and Supmuws.

Each amount is either a chance or a count, and never both. Different kinds can use different ones. For example, a maze can have a 0.2 chance of a pit in each cell and exactly 5 Wumpuses.

### Settings That Are Refused

Settings that can never work are refused right away, with a reason. Examples are:

- More of Something Than the Maze Has Room For
- No Wumpuses in Slay the Beasts! or Become the Legendary Hunter!
- No Treasures in Claim the Treasure! or Become the Legendary Hunter!
- A Count of Wumpuses Higher Than the Number of Arrows in Slay the Beasts! or Become the Legendary Hunter!

### Making the Maze

1. Create one random number generator from the seed.
2. Start with an empty maze, and fill it in this order: blocked cells, pits, treasures, Wumpuses, and Supmuws.
3. Check that the maze is [winnable](#what-makes-a-maze-winnable).
4. If it is not, or if there was no room for everything, throw it away and go back to step 2 with the same generator.
5. After 1,000 failed mazes, stop with an error that says the settings do not work.

A cell is allowed to hold a thing if that would not break a [rule](#rules-for-every-maze). When a kind of thing has a chance, each allowed cell gets its own roll, and the thing is placed if `random.nextDouble() < chance`. When it has a count, that many allowed cells are picked at random. An amount of 0 is skipped without using any random numbers.

**Proposal:** cells are visited one row at a time, from south to north, and from west to east within a row.

### The Same Seed Gives the Same Maze

The same settings and seed must give the same maze on any computer and in any version of Java.

- Every random choice comes from the one generator, including the choices for mazes that are thrown away.
- The generator is `java.util.Random`, because its documentation specifies the exact algorithm.
- A chance is [never rounded](02-game-files.md#amounts) when it is saved. A client can round it to show it to a person, such as 0.2 as 20%.
- The order in which cells are visited is always the same. It never depends on something with no fixed order, such as a `HashSet`.

Any change to how a maze is filled or checked can change which maze a seed gives, and old replays of random mazes then stop working.

The player is never told the seed, because anyone with the seed and the settings could rebuild the maze.

### What Makes a Maze Winnable

A random maze must be winnable without killing a Supmuw. The player may have to kill Wumpuses in any game mode, and may have to take risks, because the senses do not always show which cell is safe.

| Game Mode | What Must Be Possible |
| --- | --- |
| Slay the Beasts! | There is at least one Wumpus, and the player can kill every one. |
| Claim the Treasure! | There is at least one treasure, and the player can reach every one. |
| Become the Legendary Hunter! | There is at least one Wumpus and one treasure, and the player can kill every Wumpus and reach every treasure. |

The check plays as a player who can see the whole maze:

1. Find every cell the player can walk to from the starting cell. They cannot enter a blocked cell, or a cell with a pit, a living Wumpus, or a turned Supmuw.
2. Find every Wumpus the player can shoot from those cells. An arrow kills the first creature it reaches, so a Supmuw in the way protects the Wumpuses behind it. If a Wumpus and a Supmuw share a cell, the Wumpus is hit first.
3. If the player has an arrow left, kill one of those Wumpuses. This can open its cell, turn Supmuws friendly again, and clear the way to other Wumpuses, so repeat from step 1.

Killing a Wumpus never makes anything harder to reach or to shoot, so the order does not matter when there are enough arrows for every Wumpus. In Claim the Treasure!, there may be fewer arrows than Wumpuses. It then matters which ones are killed, and the check must try the other choices before it decides that a maze is not winnable.

The player can always walk back to the starting cell the way they came, so the check does not have to look for a way out.

## The Hand-Designed Initializer

The maze is drawn in the [game file](02-game-files.md#designed-mazes), which a person can make in the [level editor](08-level-editor.md), or write in a text editor and finish with the [hash tool](02-game-files.md#the-hash). The file also holds the rest of the game: the game mode, the arrows, the starting cell and direction, and the points.

The initializer reads the rows, checks them, and counts what is in the maze for the [game info](#game-info).

### Levels That Cannot Be Won

A hand-designed level follows the [rules for every maze](#rules-for-every-maze), but it does not have to be winnable. A designer may want to see what a player does when there is no way to win, or when they must kill a Supmuw. There also does not have to be a Wumpus or a treasure, and the player might then win just by leaving.

The initializer still runs the check, and it warns the designer if:

- The Level Cannot Be Won Without Killing a Supmuw, or Cannot Be Won at All
- There Is No Wumpus in Slay the Beasts! or Become the Legendary Hunter!
- There Is No Treasure in Claim the Treasure! or Become the Legendary Hunter!

A warning never stops the game, and the player is not told about it.

## Game Info

The game info is what the player is told about the setup. The initializer creates it, because a finished maze cannot say what the chances were. The base game sends it to the player when the game starts.

| Game Info | Example |
| --- | --- |
| Game Mode | Claim the Treasure! |
| Maze Size | 8 Wide, 6 High |
| Starting Cell and Direction | Row 5, Column 0, Facing North |
| Arrows | 3 |
| Pits | `0.2`, Which Is a Chance for Each Cell |
| Treasures | `5`, Which Is a Count |
| Wumpuses | `2`, Which Is a Count |
| Supmuws | `"?"`, Because the Game File Hides It |
| Blocked Cells | `0.1`, Which Is a Chance for Each Cell |
| Points | Every Action and Event, with Its Amount |

Each amount is a single number, which is a chance or a count by the [same rule](02-game-files.md#amounts) as in a game file. For a hand-designed level, the initializer counts what is in the maze, so every amount is a count. This is mostly for AI players, which can use it in their calculations, but human players may want to see it too.

A game file can [hide](02-game-files.md#hidden) any of these amounts. The player is then told `"?"` instead.

Most games will probably hide the Supmuws, to keep them a secret. The points still include the ones for food and for killing a Supmuw, as the manual does.

The game info never holds the seed.

## Still to Settle

- What are the settings for an ordinary game, when the player does not choose their own?
