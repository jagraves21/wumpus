# Initializers

> **Draft.** This is written for discussion. Anything marked **Proposal** still needs to be agreed.

An initializer sets up a new game. It takes the settings for one hunt and produces a maze that is ready to play and the [game info](#game-info) that describes it. It hands both to the [base game](base-game.md).

## Kinds of Initializers

| Kind | How It Fills the Maze |
| --- | --- |
| Percent | Every chamber has a percent chance of holding each kind of thing. |
| Count | An exact number of each kind of thing is placed at random. |
| Mixed | Some kinds of things use a percent chance, and others use a count. |
| Hand-Designed | A person decides what is in every chamber. |

**Proposal:** percent, count, and mixed are one initializer. Each kind of thing has its own amount, which is either a percent or a count, so mixing them needs nothing extra. The hand-designed initializer is separate.

## Settings

| Setting | What It Can Be |
| --- | --- |
| Width and Height | Whole Numbers, Which Can Be Different |
| Quest | Slay the Beasts!, or Claim the Treasure! |
| Starting Chamber | Any Chamber, Though Every Current Initializer Uses the Southwest Corner |
| Starting Direction | North, South, East, or West |
| Arrows | A Count |
| Glory Amounts | The Defaults, or Any Whole Numbers |
| Blocked Chambers, Pits, Treasures, Wumpuses, and Supmuws | A Percent or a Count for Each |

The player knows all of these before the hunt begins, except for anything about Supmuws.

The initializer sets the starting chamber and the way the player faces. It can be any chamber in the maze. Starting in the southwest corner is an implementation detail of the current initializers, so the manual does not mention it.

**Proposal:** the player faces north at the start.

**Proposal:** the smallest maze is 4 by 4, and the largest is 20 by 20.

**Proposal:** for a hand-designed level, the player is told how many of each thing there are.

## Game Info

The game info is what the player is told about the setup. The initializer creates it, because a finished maze cannot say what the chances were. The base game sends it to the player when the game starts.

| Game Info | Example |
| --- | --- |
| Quest | Claim the Treasure! |
| Maze Size | 8 Wide, 6 High |
| Starting Chamber and Direction | Column 0, Row 0, Facing North |
| Arrows | 3 |
| Pits | 20% Chance in Each Chamber |
| Treasures | Exactly 5 |
| Wumpuses | Exactly 2 |
| Blocked Chambers | 10% Chance in Each Chamber |
| Glory Amounts | Every Action and Event, with Its Amount |

Each amount is marked as either a chance or a count, whichever the initializer used. This is mostly for AI players, which can use it in their calculations, but human players may want to see it too.

The game info never holds a chance or a count for Supmuws. The glory amounts still include the ones for food and for killing a Supmuw, as the manual does.

## What Makes a Maze Legal

- The starting chamber is empty, wherever it is.
- A chamber holds at most one of each kind of thing.
- A pit and a treasure never share a chamber. Any other combination is allowed.
- A blocked chamber holds nothing.

## What Makes a Maze Winnable

The player must be able to complete the quest, but might have to take a risk to do it.

| Quest | What Must Be Possible |
| --- | --- |
| Slay the Beasts! | The player can shoot every Wumpus. |
| Claim the Treasure! | The player can reach every treasure. |

**Proposal:** the check plays as a hunter who can see the whole maze:

1. Find every chamber the hunter can walk to without entering a pit, a blocked chamber, or a chamber with a living Wumpus.
2. Find every Wumpus the hunter can shoot from those chambers, if an arrow is left. Only the first Wumpus in line can be hit.
3. Killing a Wumpus can open the way to more chambers, so repeat from the first step.

When there are fewer arrows than Wumpuses, it matters which ones the hunter shoots. The check must try the other choices before it decides that a maze cannot be won.

**Proposal:** a quest needs something to do. There must be at least one Wumpus to slay, or at least one treasure to claim.

**Proposal:** one shared check covers both legal and winnable, and every maze goes through it, including hand-designed ones.

## Filling a Random Maze

**Proposal:** things are placed in this order: blocked chambers, pits, treasures, and then Wumpuses. A percent chance is rolled for each chamber that is allowed to hold the thing. A count picks that many allowed chambers at random.

**Proposal:** if the maze is not winnable, it is thrown away and another is made. After 1,000 tries, setup stops and says that the settings do not work.

Throwing mazes away shifts the odds slightly, so a 20% chance of a pit is the chance before unwinnable mazes are removed. **Proposal:** the player is told this.

**Proposal:** settings that can never work are refused right away with a reason. Examples are more pits than chambers, or fewer arrows than Wumpuses when the quest is to slay them all.

**Proposal:** every random maze is made from a seed, which is a number that decides every roll. The same settings and seed always make the same maze, which helps with testing and with comparing AI players. The seed stays hidden until the hunt is over, because it would give the maze away.

## Hand-Designed Levels

**Proposal:** a level is a plain text file that a person can write in any editor. The settings come first, then a blank line, and then a picture of the maze with north at the top.

```text
Name: The First Cave
Quest: Claim the Treasure!
Arrows: 2

. . T . .
. # . W .
. . . . P
. P . . .
S . . . .
```

| Symbol | What Is in the Chamber |
| --- | --- |
| `S` | The Starting Chamber |
| `.` | Nothing |
| `#` | A Blocked Chamber |
| `P` | A Pit |
| `T` | A Treasure |
| `W` | A Wumpus |
| `G` | A Wumpus Guarding a Treasure |
| `X` | A Wumpus and a Pit |

The width and height come from the picture. Glory amounts can be added to the settings, and any that are left out use the defaults.

**Proposal:** a level with a mistake is refused with a message that says what is wrong and where.

## Still to Settle

- What are the settings for an ordinary game, when the player does not choose their own?
- Is a text file enough for designing levels, or should there also be a level editor in the GUI?
