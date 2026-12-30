# Game Files

> **Draft.** This is written for discussion. Anything marked **Proposal** still needs to be agreed.

## Overview

A game file holds everything needed to set up one game. There are three kinds, and they share one JSON format:

| Kind | What Makes It Different | Who Writes It |
| --- | --- | --- |
| Designed Game | It holds the rows of the maze. | The [Level Editor](08-level-editor.md), or a Person in a Text Editor with the Hash Tool |
| Random Game | It holds a seed and an amount for each kind of thing. | Only a Program |
| Saved Game | It is either of the other two, plus the player's actions and final score. | The [Recorder](../design.md#saved-games-and-replays) |

The [initializers](03-initializers.md) read a game file and make the maze from it. A replay reads a saved game, makes the same maze, and repeats the actions.

A game file gives away the whole maze, so it stays on the server's side and is never sent to the player.

This document uses the same [programming terms](01-base-game.md#overview) as the base game document, such as cell for chamber.

## Fields

| Field | What It Holds | Required |
| --- | --- | --- |
| `name` | The Name of the Game | Yes |
| `mode` | `"Slay the Beasts!"`, `"Claim the Treasure!"`, or `"Become the Legendary Hunter!"` | Yes |
| `arrows` | The Number of Arrows the Player Starts With | Yes |
| `start` | The Starting Cell and Direction | Yes |
| `hidden` | The Amounts the Player Is Not Told | Yes |
| `points` | The Points for Each Action and Event | Yes |
| `maze` | How to Make the Maze | Yes |
| `playthrough` | What Happened When the Game Was Played | No, It Makes the File a Saved Game |

Nothing is ever assumed for a missing field. If a required field is missing, the file is refused.

### Start

```json
"start": { "column": 0, "row": 0, "facing": "north" }
```

All three parts are required. The starting cell can be any cell in the maze. Column 0, row 0 is the southwest corner, as in the [base game](01-base-game.md#the-maze). `facing` is `"north"`, `"south"`, `"east"`, or `"west"`.

### Hidden

```json
"hidden": ["pits", "supmuws"]
```

The start broadcast normally tells the player the chance or count of each kind of thing. For anything listed here, it sends `"?"` instead, which makes for a harder game. The player knows that there may be some, but not how many or how likely they are.

The list can hold `"blocked"`, `"pits"`, `"treasures"`, `"wumpuses"`, and `"supmuws"`. If nothing is hidden, it is an empty list, `[]`.

Most games will probably hide the Supmuws, because the [manual](../manual.md#the-supmuw) keeps them mostly a secret. The player then sees a `"?"` for them.

### Points

| Name | Action or Event |
| --- | --- |
| `grab` | Grab |
| `shoot` | Shoot |
| `turnLeft` | Turn Left |
| `turnRight` | Turn Right |
| `move` | Move |
| `leave` | Leave |
| `treasure` | Player Grabs a Treasure |
| `food` | Player Gets Food from a Supmuw |
| `killWumpus` | Player Kills a Wumpus |
| `killSupmuw` | Player Kills a Supmuw |
| `killedByWumpus` | Player Is Killed by a Wumpus or a Turned Supmuw |
| `fallIntoPit` | Player Falls into a Pit |

All twelve are required, and each amount is a whole number. This way, a file always gives the same score, even if the default points change.

The default points are in [`points.json`](../../src/main/resources/defaults/points.json), which is the only place they are set. It looks just like the `points` part of a game file. A program that creates a new game file, such as the level editor, copies them into it. Nothing uses them to fill in points that are missing from a game file. The [manual](../manual.md#glory) shows the same amounts to the player, so it must be updated whenever they change.

## The Maze

Every maze has these fields:

| Field | What It Holds | Required |
| --- | --- | --- |
| `width` | The Number of Columns, from 4 to 20 | Yes |
| `height` | The Number of Rows, from 4 to 20 | Yes |
| `hash` | The [Hash](#the-hash) of the Maze | Yes |
| `designed` | The Rows of a Designed Maze | Exactly One of These Two |
| `random` | The Seed and Amounts of a Random Maze | Exactly One of These Two |

A maze has either `designed` or `random`, which decides which initializer makes it. Having both or neither is an error. Every field inside them is required.

### Designed Mazes

`designed` has one field, `rows`, which is a picture of the maze. It is a list with one string for each row, with north at the top, so the last line is row 0.

```json
"designed": {
  "rows": [
    "..t.",
    ".#.T",
    ".ps.",
    "...."
  ]
}
```

JSON allows the whole list to be on one line, but a program that writes a game file must put each row on its own line, so that a person can see the maze.

Each cell is a single character, with nothing between them:

| Symbol | What Is in the Cell |
| --- | --- |
| `.` | Nothing |
| `#` | A Blocked Cell |
| `W` | A Wumpus |
| `s` | A Supmuw |
| `p` | A Pit |
| `t` | A Treasure |
| `S` | A Wumpus and a Supmuw |
| `P` | A Wumpus and a Pit |
| `T` | A Wumpus and a Treasure |
| `h` | A Supmuw and a Pit |
| `g` | A Supmuw and a Treasure |
| `H` | A Wumpus, a Supmuw, and a Pit |
| `G` | A Wumpus, a Supmuw, and a Treasure |

An uppercase letter means that there is a Wumpus in the cell, and a lowercase letter means that there is not. These are all the combinations that the [rules for sharing a cell](01-base-game.md#sharing-a-cell) allow, and any other character is an error.

The starting cell is a plain `.`, because `start` says where it is.

The number of rows must match `height`, and the number of characters in each row must match `width`.

### Random Mazes

`random` holds the seed and an amount for each kind of thing:

```json
"random": {
  "seed": 48151623,
  "blocked": 0.1,
  "pits": 0.2,
  "treasures": 5,
  "wumpuses": 2,
  "supmuws": 1
}
```

| Field | What It Holds |
| --- | --- |
| `seed` | The Seed for the Random Numbers |
| `blocked` | The Amount of Blocked Cells |
| `pits` | The Amount of Pits |
| `treasures` | The Amount of Treasures |
| `wumpuses` | The Amount of Wumpuses |
| `supmuws` | The Amount of Supmuws |

The seed is any whole number that fits in a Java `long`, which is the type that `java.util.Random` takes.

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

The hash is a check that a file still gives the same maze. Every game file must have one, and it can never be empty.

- **Designed Games:** the level editor fills in the hash. A person who writes the file in a text editor uses the hash tool, which is a small program that reads the rows and writes their hash into the file.
- **Random Games:** only a program writes these files, because the maze must be made from the seed before it can be hashed, and a person cannot easily do that.
- **Saved Games:** the recorder fills in the hash.

It is the SHA-256 hash of the finished maze written as text, as 64 lowercase hexadecimal digits. The text is the same as `rows`, with these rules:

- North is at the top.
- Every row, including the last, ends with a single newline character (`\n`).
- The text is encoded as UTF-8.

If the hash is missing or does not match, the file is refused with a message that says why:

- **Random:** somebody has changed the settings, or the initializer has changed since the file was written, so the file now gives a different maze. If the initializer has changed, a saved game can no longer be replayed.
- **Designed:** somebody has changed the rows. They can use the level editor or the hash tool to accept the change.

## Saved Games

A saved game is a complete game file with one more field, `playthrough`:

```json
"playthrough": {
  "actions": ["move", "turnRight", "move"],
  "finalScore": -1002
}
```

| Field | What It Holds | Required |
| --- | --- | --- |
| `actions` | Every Action the Player Took, in Order, Including the Ones That Failed | Yes |
| `finalScore` | The Score After the Last Action | Yes |

The actions are `"grab"`, `"shoot"`, `"turnLeft"`, `"turnRight"`, `"move"`, and `"leave"`. The senses and the messages are not saved, because a replay produces them again.

The final score is a sanity check at the end of a replay. If the replay ends with a different score, the person is told that the game did not play out as it did the first time.

Without `playthrough`, a saved game is an ordinary game file, so anyone can play the same maze themselves.

## Errors

A file with a mistake is refused, with a message that says what is wrong and where. These are mistakes:

- The File Is Not Valid JSON
- A Required Field Is Missing
- A Field Has a Value That Is Not Allowed
- The Maze Has Both `designed` and `random`, or Neither
- The Rows Do Not Match the Width and Height
- The Starting Cell Is Outside the Maze or Is Not Empty
- The Maze Breaks One of the [Rules for Every Maze](03-initializers.md#rules-for-every-maze)
- The Hash Is Missing or Does Not Match

A field with an unknown name is also a mistake, so that a typing error such as `"hiden"` is caught.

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
    "width": 4,
    "height": 4,
    "hash": "53707bf005edd324514f2f6b139a91fe6c0574ff4a68fe6e45935f14e0f6a4d7",
    "designed": {
      "rows": [
        "..t.",
        ".#.T",
        ".ps.",
        "...."
      ]
    }
  }
}
```

### A Random Game

The hash is made up for this example, because it depends on the initializer's code.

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
    "width": 8,
    "height": 6,
    "hash": "9f2c5e0b7a41d3868c1f94e27b60ad5538e9017fc2d64ba19035f7e8cd12ab46",
    "random": {
      "seed": 48151623,
      "blocked": 0.1,
      "pits": 0.2,
      "treasures": 5,
      "wumpuses": 2,
      "supmuws": 1
    }
  }
}
```

### A Saved Game

This is a game played from the random file above, so it has the same made-up hash.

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
    "width": 8,
    "height": 6,
    "hash": "9f2c5e0b7a41d3868c1f94e27b60ad5538e9017fc2d64ba19035f7e8cd12ab46",
    "random": {
      "seed": 48151623,
      "blocked": 0.1,
      "pits": 0.2,
      "treasures": 5,
      "wumpuses": 2,
      "supmuws": 1
    }
  },
  "playthrough": {
    "actions": ["move", "turnRight", "move"],
    "finalScore": -1002
  }
}
```
