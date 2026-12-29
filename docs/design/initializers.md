# Initializers

> **Draft.** This is written for discussion. Anything marked **Proposal** still needs to be agreed.

## Overview

An initializer sets up a new game. It takes settings and produces two things, which it hands to the [base game](base-game.md):

- The Maze, Ready to Play
- The [Game Info](#game-info), Which Tells the Player How the Maze Was Made

There are two initializers:

| Initializer | How It Makes the Maze |
| --- | --- |
| Random | It fills the maze at random, from a chance or a count for each kind of thing. |
| Hand-Designed | It reads a level file, in which a person has decided what is in every cell. |

Both always produce the same maze from the same settings. [Replays](../design.md#saved-games-and-replays) depend on this, because a saved game holds the settings and not the maze.

This document uses the same [programming terms](base-game.md#overview) as the base game document, such as cell for chamber.

## Rules for Every Maze

These apply to both initializers. A maze that breaks one is never handed to the base game.

- The maze is at least 4 by 4 cells and at most 20 by 20. The width and height can be different.
- There is exactly one starting cell, and it is empty.
- A cell holds at most one of each kind of thing: one Wumpus, one pit, one treasure, and one Supmuw.
- A pit and a treasure never share a cell.
- A blocked cell holds nothing.

## The Random Initializer

### Settings

| Setting | What It Can Be | Required |
| --- | --- | --- |
| Width and Height | From 4 to 20 Each | Yes |
| Game Mode | Slay the Beasts! or Claim the Treasure! | Yes |
| Arrows | A Count | Yes |
| Seed | A Whole Number That Fits in a Java `long` | Yes |
| Blocked Cells, Pits, Treasures, Wumpuses, and Supmuws | A Chance or a Count for Each | Yes |
| Points | An Amount for Each Action and Event | No, the Defaults Are Used |

Each kind of thing has one amount, which is either a chance or a count, and never both. Different kinds can use different ones. For example, a maze can have a 0.2 chance of a pit in each cell and exactly 5 Wumpuses.

A chance is a `double` from 0 to 1. A chance of 0 never happens, and a chance of 1 always happens.

The player starts in the southwest corner, facing north.

### Settings That Are Refused

Settings that can never work are refused right away, with a reason. Examples are:

- More of Something Than the Maze Has Room For
- No Wumpuses in Slay the Beasts!, or No Treasures in Claim the Treasure!
- A Count of Wumpuses Higher Than the Number of Arrows in Slay the Beasts!

### Making the Maze

1. Create one random number generator from the seed.
2. Start with an empty maze, and fill it in this order: blocked cells, pits, treasures, Wumpuses, and Supmuws.
3. Check that the maze is [winnable](#what-makes-a-maze-winnable).
4. If it is not, or if there was no room for everything, throw it away and go back to step 2 with the same generator.
5. After 1,000 failed mazes, stop with an error that says the settings do not work.

A cell is allowed to hold a thing if that would not break a [rule](#rules-for-every-maze). When a kind of thing has a chance, each allowed cell gets its own roll, and the thing is placed if `random.nextDouble() < chance`. When it has a count, that many allowed cells are picked at random.

**Proposal:** cells are visited one row at a time, from south to north, and from west to east within a row.

### The Same Seed Gives the Same Maze

The same settings and seed must give the same maze on any computer and in any version of Java.

- Every random choice comes from the one generator, including the choices for mazes that are thrown away.
- The generator is `java.util.Random`, because its documentation specifies the exact algorithm.
- A chance is saved with every digit it needs and is never rounded, so it is exactly the same number when it is read back. `Double.toString` and `Double.parseDouble` do this. A client can round a chance to show it to a person, such as 0.2 as 20%.
- The order in which cells are visited is always the same. It never depends on something with no fixed order, such as a `HashSet`.

Any change to how a maze is filled or checked can change which maze a seed gives, and old replays of random mazes then stop working.

The player is never told the seed, because anyone with the seed and the settings could rebuild the maze.

### What Makes a Maze Winnable

A random maze must be winnable without killing a Supmuw. The player may have to kill Wumpuses in either game mode, and may have to take risks, because the senses do not always show which cell is safe.

| Game Mode | What Must Be Possible |
| --- | --- |
| Slay the Beasts! | There is at least one Wumpus, and the player can kill every one. |
| Claim the Treasure! | There is at least one treasure, and the player can reach every one. |

The check plays as a player who can see the whole maze:

1. Find every cell the player can walk to from the starting cell. They cannot enter a blocked cell, or a cell with a pit, a living Wumpus, or a turned Supmuw.
2. Find every Wumpus the player can shoot from those cells. An arrow kills the first creature it reaches, so a Supmuw in the way protects the Wumpuses behind it. If a Wumpus and a Supmuw share a cell, the Wumpus is hit first.
3. If the player has an arrow left, kill one of those Wumpuses. This can open its cell, turn Supmuws friendly again, and clear the way to other Wumpuses, so repeat from step 1.

Killing a Wumpus never makes anything harder to reach or to shoot, so the order does not matter when there are enough arrows for every Wumpus. In Claim the Treasure!, there may be fewer arrows than Wumpuses. It then matters which ones are killed, and the check must try the other choices before it decides that a maze is not winnable.

The player can always walk back to the starting cell the way they came, so the check does not have to look for a way out.

## The Hand-Designed Initializer

The level file holds the whole game: the game mode, the arrows, the points, and the maze. The initializer needs no other settings.

### The Level File

A level is a JSON file. A person can write it in any text editor, or make it in the [level editor](level-editor.md). The maze is a picture with one line of text for each row, and north is at the top.

```json
{
  "name": "The First Cave",
  "mode": "Claim the Treasure!",
  "arrows": 2,
  "facing": "north",
  "points": { "shoot": -20 },
  "maze": [
    ".   .   T   .   .",
    ".   #   .   WT  .",
    ".   .   S   .   P",
    ".   P   .   .   .",
    "@   .   .   .   ."
  ]
}
```

| Setting | What It Holds | Required | If It Is Left Out |
| --- | --- | --- | --- |
| `mode` | The Game Mode | Yes | The level is refused. |
| `arrows` | The Number of Arrows | Yes | The level is refused. |
| `maze` | The Rows of the Maze | Yes | The level is refused. |
| `name` | The Name of the Level | No | The level has no name. |
| `facing` | The Starting Direction | No | The player faces north. |
| `points` | The Points That Differ from the Defaults | No | The default points are used. |

**Proposal:** `points` uses these names: `grab`, `shoot`, `turnLeft`, `turnRight`, `move`, and `leave` for the actions, and `treasure`, `food`, `killWumpus`, `killSupmuw`, `killedByWumpus`, and `fallIntoPit` for the events. Any that are left out use the defaults.

| Symbol | What Is in the Cell |
| --- | --- |
| `.` | Nothing |
| `@` | The Starting Cell |
| `#` | A Blocked Cell |
| `W` | A Wumpus |
| `S` | A Supmuw |
| `P` | A Pit |
| `T` | A Treasure |

Cells are separated by one or more spaces. Letters are combined when things share a cell, so `WT` is a Wumpus guarding a treasure. The width and height come from the picture, and every row must have the same number of cells. The starting cell can be anywhere.

A file with a mistake is refused, with a message that says what is wrong and where.

### Levels That Cannot Be Won

A hand-designed level follows the [rules for every maze](#rules-for-every-maze), but it does not have to be winnable. A designer may want to see what a player does when there is no way to win, or when they must kill a Supmuw. There also does not have to be a Wumpus or a treasure, and the player might then win just by leaving.

The initializer still runs the check, and it warns the designer if:

- The Level Cannot Be Won Without Killing a Supmuw, or Cannot Be Won at All
- There Is No Wumpus in Slay the Beasts!, or No Treasure in Claim the Treasure!

A warning never stops the game, and the player is not told about it.

## Game Info

The game info is what the player is told about the setup. The initializer creates it, because a finished maze cannot say what the chances were. The base game sends it to the player when the game starts.

| Game Info | Example |
| --- | --- |
| Game Mode | Claim the Treasure! |
| Maze Size | 8 Wide, 6 High |
| Starting Cell and Direction | Column 0, Row 0, Facing North |
| Arrows | 3 |
| Pits | 0.2 Chance in Each Cell |
| Treasures | Exactly 5 |
| Wumpuses | Exactly 2 |
| Blocked Cells | 0.1 Chance in Each Cell |
| Points | Every Action and Event, with Its Amount |

Each amount is marked as either a chance or a count, whichever the initializer was given. For a hand-designed level, every amount is a count. This is mostly for AI players, which can use it in their calculations, but human players may want to see it too.

The game info never holds the seed, or a chance or a count for Supmuws. The points still include the ones for food and for killing a Supmuw, as the manual does.

**Proposal:** the player is told that a chance is the chance before unwinnable mazes are thrown away, because throwing mazes away shifts the real odds slightly.

## The Maze as Text

A maze can be written out as text, in the same format as the rows of `maze` in a level file. A saved game holds a SHA-256 hash of this text for a random maze, to check that a replay has built the same one.

The same maze must always give the same text, so there is exactly one space between cells, letters that share a cell are always in the order `W`, `S`, `P`, and `T`, and every row ends with a single newline character. The text is encoded as UTF-8.

## Still to Settle

- What are the settings for an ordinary game, when the player does not choose their own?
