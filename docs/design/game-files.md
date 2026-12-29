# Game Files

> **Draft.** This is written for discussion. Anything marked **Proposal** still needs to be agreed.

## Overview

A game file holds everything needed to set up one game. There are three kinds, and they share one JSON format:

| Kind | What Makes It Different | Who Writes It |
| --- | --- | --- |
| Designed Game | It holds the rows of the maze. | A Person in a Text Editor, or the [Level Editor](level-editor.md) |
| Random Game | It holds a seed and an amount for each kind of thing. | A Person or a Program |
| Saved Game | It is either of the other two, plus the player's actions. | The [Recorder](../design.md#saved-games-and-replays) |

The [initializers](initializers.md) read a game file and make the maze from it. A replay reads a saved game, makes the same maze, and repeats the actions.

A game file gives away the whole maze, so it stays on the server's side and is never sent to the player.

This document uses the same [programming terms](base-game.md#overview) as the base game document, such as cell for chamber.

## Fields

| Field | What It Holds | Required |
| --- | --- | --- |
| `name` | The Name of the Game | Yes |
| `mode` | `"Slay the Beasts!"` or `"Claim the Treasure!"` | Yes |
| `arrows` | The Number of Arrows the Player Starts With | Yes |
| `start` | The Starting Cell and Direction | Yes |
| `hidden` | The Amounts the Player Is Not Told | Yes |
| `points` | The Points for Each Action and Event | Yes |
| `maze` | How to Make the Maze | Yes |
| `actions` | Every Action the Player Took | Only in a Saved Game |

Nothing is ever assumed for a missing field. If a required field is missing, the file is refused.

### Start

```json
"start": { "column": 0, "row": 0, "facing": "north" }
```

All three parts are required. The starting cell can be any cell in the maze. Column 0, row 0 is the southwest corner, as in the [base game](base-game.md#the-maze). `facing` is `"north"`, `"south"`, `"east"`, or `"west"`.

### Hidden

```json
"hidden": ["pits", "supmuws"]
```

The start broadcast normally tells the player the chance or count of each kind of thing. For anything listed here, it sends `"?"` instead, which makes for a harder game. The player knows that there may be some, but not how many or how likely they are.

The list can hold `"blocked"`, `"pits"`, `"treasures"`, `"wumpuses"`, and `"supmuws"`. If nothing is hidden, it is an empty list, `[]`.

Most games will probably hide the Supmuws, because the [manual](../manual.md#the-supmuw) keeps them mostly a secret. The player then sees a `"?"` for them.

### Points

| Name | Action or Event | Amount in the Manual |
| --- | --- | --- |
| `grab` | Grab | 0 |
| `shoot` | Shoot | −10 |
| `turnLeft` | Turn Left | 0 |
| `turnRight` | Turn Right | 0 |
| `move` | Move | −1 |
| `leave` | Leave | 0 |
| `treasure` | Player Grabs a Treasure | +1000 |
| `food` | Player Gets Food from a Supmuw | +100 |
| `killWumpus` | Player Kills a Wumpus | +500 |
| `killSupmuw` | Player Kills a Supmuw | −500 |
| `killedByWumpus` | Player Is Killed by a Wumpus or a Turned Supmuw | −1000 |
| `fallIntoPit` | Player Falls into a Pit | −1000 |

All twelve are required, and each amount is a whole number. This way, a file always gives the same score, even if the amounts in the manual change.

## The Maze

Every maze has these fields:

| Field | What It Holds | Required |
| --- | --- | --- |
| `type` | `"designed"` or `"random"` | Yes |
| `width` | The Number of Columns, from 4 to 20 | Yes |
| `height` | The Number of Rows, from 4 to 20 | Yes |
| `hash` | The [Hash](#the-hash) of the Maze, or `""` If It Is Not Known | Yes |

The type decides which initializer makes the maze, and which other fields there are.

### Designed Mazes

A designed maze also has `rows`, which is a picture of the maze. It has one line of text for each row, with north at the top, so the last line is row 0.

```json
"rows": [
  ".   .   T   .",
  ".   #   .   WT",
  ".   P   S   .",
  ".   .   .   ."
]
```

| Symbol | What Is in the Cell |
| --- | --- |
| `.` | Nothing |
| `#` | A Blocked Cell |
| `W` | A Wumpus |
| `S` | A Supmuw |
| `P` | A Pit |
| `T` | A Treasure |

Cells are separated by one or more spaces. Letters are combined when things share a cell, so `WT` is a Wumpus guarding a treasure. The starting cell is a plain `.`, because `start` says where it is.

The number of rows must match `height`, and the number of cells in each row must match `width`.

### Random Mazes

A random maze also has these fields, and all of them are required:

| Field | What It Holds |
| --- | --- |
| `seed` | The Seed for the Random Numbers |
| `blocked` | The Amount of Blocked Cells |
| `pits` | The Amount of Pits |
| `treasures` | The Amount of Treasures |
| `wumpuses` | The Amount of Wumpuses |
| `supmuws` | The Amount of Supmuws |

**Proposal:** the seed is a whole number from 0 to 281,474,976,710,655. Java's `Random` uses only 48 bits of its seed, so larger numbers would add no new mazes, and some JSON readers in other languages cannot hold them exactly.

### Amounts

An amount is a single number, and its value says what it means:

| Value | Meaning |
| --- | --- |
| 0 | None |
| More Than 0 and Less Than 1 | The Chance for Each Cell |
| A Whole Number, 1 or Larger | The Exact Count |
| Anything Else | An Error |

An amount of 1 is always a count of one, even if it is written as `1.0`, because some languages write both the same way.

The start broadcast uses the same rule, and also `"?"` for a hidden amount.

A chance is written with every digit it needs and is never rounded, so it is exactly the same `double` when it is read back. `Double.toString` and `Double.parseDouble` do this.

## The Hash

The hash is a check that a file still gives the same maze. The level editor and the recorder always fill it in. A person who writes a file by hand cannot work it out, so they can write `""` instead, and the maze is then not checked.

It is the SHA-256 hash of the finished maze written as text, as 64 lowercase hexadecimal digits. The text has the same symbols as `rows`, and the same maze must always give the same text:

- North is at the top.
- There is exactly one space between cells, and none at the start or end of a row.
- Letters that share a cell are always in the order `W`, `S`, `P`, and `T`.
- Every row, including the last, ends with a single newline character (`\n`).
- The text is encoded as UTF-8.

If the hash is not `""` and it does not match, the file is refused with a message that says why:

- **Random:** the initializer has changed since the file was written, and the seed now gives a different maze. A saved game can then no longer be replayed.
- **Designed:** somebody has changed the rows. They can change the hash to `""` to accept the change.

The hash does not notice a change to the rules of the game. If a rule changes and the maze does not, an old replay can play out differently without a warning.

## Saved Games

A saved game is a complete game file with one more field, `actions`. It holds every action the player took, in order, including the ones that failed.

```json
"actions": ["move", "turnRight", "move"]
```

The actions are `"grab"`, `"shoot"`, `"turnLeft"`, `"turnRight"`, `"move"`, and `"leave"`. The senses, the messages, and the score are not saved, because a replay produces them again.

Without `actions`, a saved game is an ordinary game file, so anyone can play the same maze themselves.

## Errors

A file with a mistake is refused, with a message that says what is wrong and where. These are mistakes:

- The File Is Not Valid JSON
- A Required Field Is Missing
- A Field Has a Value That Is Not Allowed
- The Rows Do Not Match the Width and Height
- The Starting Cell Is Outside the Maze or Is Not Empty
- The Maze Breaks One of the [Rules for Every Maze](initializers.md#rules-for-every-maze)
- The Hash Does Not Match

**Proposal:** a field with an unknown name is also a mistake, so that a typing error such as `"hiden"` is caught.

## Full Examples

### A Designed Game

```json
{
  "name": "The First Cave",
  "mode": "Claim the Treasure!",
  "arrows": 2,
  "start": { "column": 0, "row": 0, "facing": "north" },
  "hidden": ["pits", "supmuws"],
  "points": {
    "grab": 0,
    "shoot": -20,
    "turnLeft": 0,
    "turnRight": 0,
    "move": -1,
    "leave": 0,
    "treasure": 1000,
    "food": 100,
    "killWumpus": 500,
    "killSupmuw": -500,
    "killedByWumpus": -1000,
    "fallIntoPit": -1000
  },
  "maze": {
    "type": "designed",
    "width": 4,
    "height": 4,
    "rows": [
      ".   .   T   .",
      ".   #   .   WT",
      ".   P   S   .",
      ".   .   .   ."
    ],
    "hash": "134d72c3cb5f27cf55403cf696b2a9e92c92c21387b34633f1a03aba99442d55"
  }
}
```

### A Random Game

This file was written by hand, so its hash is empty.

```json
{
  "name": "The Dark Cave",
  "mode": "Slay the Beasts!",
  "arrows": 3,
  "start": { "column": 0, "row": 0, "facing": "north" },
  "hidden": ["pits", "supmuws"],
  "points": {
    "grab": 0,
    "shoot": -10,
    "turnLeft": 0,
    "turnRight": 0,
    "move": -1,
    "leave": 0,
    "treasure": 1000,
    "food": 100,
    "killWumpus": 500,
    "killSupmuw": -500,
    "killedByWumpus": -1000,
    "fallIntoPit": -1000
  },
  "maze": {
    "type": "random",
    "width": 8,
    "height": 6,
    "seed": 48151623,
    "blocked": 0.1,
    "pits": 0.2,
    "treasures": 5,
    "wumpuses": 2,
    "supmuws": 1,
    "hash": ""
  }
}
```

### A Saved Game

This is a game played from the random file above. The hash is made up for the example.

```json
{
  "name": "The Dark Cave",
  "mode": "Slay the Beasts!",
  "arrows": 3,
  "start": { "column": 0, "row": 0, "facing": "north" },
  "hidden": ["pits", "supmuws"],
  "points": {
    "grab": 0,
    "shoot": -10,
    "turnLeft": 0,
    "turnRight": 0,
    "move": -1,
    "leave": 0,
    "treasure": 1000,
    "food": 100,
    "killWumpus": 500,
    "killSupmuw": -500,
    "killedByWumpus": -1000,
    "fallIntoPit": -1000
  },
  "maze": {
    "type": "random",
    "width": 8,
    "height": 6,
    "seed": 48151623,
    "blocked": 0.1,
    "pits": 0.2,
    "treasures": 5,
    "wumpuses": 2,
    "supmuws": 1,
    "hash": "9f2c5e0b7a41d3868c1f94e27b60ad5538e9017fc2d64ba19035f7e8cd12ab46"
  },
  "actions": ["move", "turnRight", "move"]
}
```
