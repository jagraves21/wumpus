# Base Game

> **Draft.** This is written for discussion. Anything marked **Proposal** still needs to be agreed. Agreed decisions are in the [decision log](../decisions.md), and the rules as the player reads them are in the [game manual](../manual.md).

The base game holds the maze, applies each player action, and keeps the score. It is the only component that knows the rules.

## What It Holds

| Part | What It Includes |
| --- | --- |
| Maze | Its Width and Height, the Starting Chamber, and What Is in Each Chamber |
| Player | Their Chamber, the Way They Face, Their Arrows, and the Treasures They Carry |
| Hunt | The Quest, the Glory Amounts, the Score, and Whether the Hunt Is Over |

A chamber's position is its column and row, both counted from 0.

**Proposal:** the chamber in the southwest corner is column 0, row 0. Columns count up to the east, and rows count up to the north. In a maze 5 chambers wide and 4 high, the northeast corner is column 4, row 3.

The implementation does not have to store the maze in any particular way. A 2D array is a good fit, and a 1D array mapped to columns and rows would also work. **Proposal:** the choice stays hidden inside the maze, and everything else asks for a chamber by its column and row.

The [initializer](initializers.md) sets the starting chamber and the way the player faces at the start. The base game accepts any starting chamber and any direction, and never assumes a particular one.

## Actions

| Action | It Works When | What Happens |
| --- | --- | --- |
| Turn Left | It always works. | The player turns a quarter of the way around to the left. |
| Turn Right | It always works. | The player turns a quarter of the way around to the right. |
| Move | The chamber ahead is not blocked and is inside the maze. | The player enters the chamber ahead. |
| Shoot | The player has an arrow. | The player has one less arrow, and it flies straight ahead. |
| Grab | There is treasure in the player's chamber. | The player picks up the treasure, and its glitter is gone. |
| Leave | The player is in the starting chamber. | The hunt ends. |

An action that fails changes nothing except the score, and the player is told that it failed. A failed move is a bump. The report never says whether the player hit the outer wall or a blocked chamber.

### Entering a Chamber

A pit or a living Wumpus always kills the player, and the hunt ends. This is true even if there is treasure in the chamber.

If a chamber holds both a pit and a living Wumpus, the Wumpus kills the player, and only that death is scored.

### Shooting an Arrow

The arrow starts in the chamber ahead of the player and flies until something stops it:

1. If there is a living Wumpus in the chamber, the arrow kills it and stops. The Wumpus disappears, and so does its stench.
2. If the way ahead is blocked or is the outer wall, the arrow stops.
3. Otherwise, it flies on. Pits and treasure do not stop it.

The player hears a scream when a Wumpus dies, wherever they are. If the arrow misses, the player hears nothing.

Shooting straight into a wall still works as an action. It uses the arrow and scores as a shot.

## What the Player Senses

After each player action, the base game produces the player's senses. There are five, always in the order below, and each is either true or false.

| Sense | It Is True When |
| --- | --- |
| Glitter | There is treasure in the player's own chamber. |
| Breeze | There is a pit directly north, south, east, or west. |
| Stench | There is a living Wumpus directly north, south, east, or west. |
| Scream | The player's last action was a shot that killed a Wumpus. |
| Bump | The player's last action was a move into something solid. |

Two of the same danger feel the same as one. Senses are never diagonal.

The glitter, breeze, and stench describe where the player is, so they stay true while the player stays there and nothing changes. The scream and the bump describe what just happened, so they are true for only one action.

**Proposal:** each sense also has a name, so nothing has to rely on its position alone. For example, `breeze: false, stench: true` is hard to mix up.

**Proposal:** all five senses are given after every action, including turns, and once when the hunt begins. Along with them, the base game says whether the action worked, because the player does not sense a failed grab, shot, or attempt to leave.

**Proposal:** senses are worked out from the maze each time and never stored, so a stench cannot outlast its Wumpus.

## Score

The score is the total of every action and everything that happens to the player. Each game can set its own amounts. The defaults are in the [game manual](../manual.md#glory).

- Turning left and turning right each have their own amount.
- Move, shoot, grab, and leave each have one amount for when they work and one for when they fail.
- Grabbing a treasure, killing a Wumpus, being killed by a Wumpus, and falling into a pit each have an amount.

Scoring as much as possible is not a quest. It is mostly a goal for AI players, and it needs no special rules because every hunt has a score.

An action and its result both count. With the default amounts, moving into a pit scores −1 for the move and −1000 for the fall. Killing a Wumpus scores −10 for the shot and +500 for the kill.

## How the Hunt Ends

A hunt ends only when the player dies or leaves. Running out of arrows, killing the last Wumpus, or grabbing the last treasure does not end it.

| Quest | The Player Wins If |
| --- | --- |
| Slay the Beasts | They leave after every Wumpus is dead. |
| Claim the Treasure | They leave with every treasure. |

**Proposal:** once a hunt is over, the base game refuses every action, and nothing changes.

## What It Leaves to Others

**Proposal:** the base game knows nothing about these:

- How the Maze Was Made and Where the Player Starts, Which Belongs to the [Initializers](initializers.md)
- Connections and Saved Games, Which Belong to the [Server](server.md)
- Difficulty Levels, Maps, and Marks, Which Belong to the [Clients](clients.md)
- Drawing, Which Belongs to the [GUI](gui.md)

**Proposal:** there is no chance in the base game. The same maze and the same actions always give the same results.

## Still to Settle

- What does the Supmuw, a new creature, do? Nothing about it is settled except that it is in the game.
- Does the player see their score during the hunt, or only at the end?
