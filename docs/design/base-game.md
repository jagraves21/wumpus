# Base Game

> **Draft.** This is written for discussion. Anything marked **Proposal** still needs to be agreed. The rules as the player reads them are in the [game manual](../manual.md).

The base game holds the maze, applies each player action, and keeps the score. It is the only component that knows the rules.

## What It Holds

| Part | What It Includes |
| --- | --- |
| Maze | Its Width and Height, the Starting Chamber, and What Is in Each Chamber |
| Player | Their Chamber, the Way They Face, Their Arrows, and the Treasures They Carry |
| Hunt | The Quest, the Glory Amounts, the Score, and Whether the Hunt Is Over |

A chamber's position is its column and row, both counted from 0.

The chamber in the southwest corner is column 0, row 0, wherever the player starts. Columns count up to the east, and rows count up to the north. In a maze 5 chambers wide and 4 high, the northeast corner is column 4, row 3.

The implementation does not have to store the maze in any particular way. A 2D array is a good fit, and a 1D array mapped to columns and rows would also work. The choice stays hidden inside the maze, and everything else asks for a chamber by its column and row.

The [initializer](initializers.md) sets the starting chamber and the way the player faces at the start. The base game accepts any starting chamber and any direction, and never assumes a particular one.

### What Can Be in a Chamber

- A chamber holds at most one of each kind of thing: one pit, one treasure, one Wumpus, and one Supmuw.
- A pit and a treasure never share a chamber.
- Any other combination is allowed.
- A blocked chamber holds nothing.

These are implementation details, so the manual does not mention them.

## Actions

Every action has a cost, and the player pays it every time. The outcome does not matter.

| Action | What Happens |
| --- | --- |
| Turn Left | The player turns a quarter of the way around to the left. |
| Turn Right | The player turns a quarter of the way around to the right. |
| Move | The player enters the chamber ahead, or bumps if something solid is there. |
| Shoot | An arrow flies straight ahead, if the player has one left. |
| Grab | The player picks up the treasure in their chamber, if there is one. |
| Leave | The hunt ends, if the player is in the starting chamber. |

The player is told when an action does nothing, such as grabbing where there is no treasure. A bump never says whether the player hit the outer wall or a blocked chamber.

### Entering a Chamber

A pit or a living Wumpus always kills the player, and the hunt ends. This is true even if there is treasure in the chamber.

If a chamber holds both a pit and a living Wumpus, the Wumpus kills the player, and only that death is scored.

### Shooting an Arrow

The arrow starts in the chamber ahead of the player and flies until something stops it:

1. If there is a living Wumpus or Supmuw in the chamber, the arrow kills it and stops. The creature disappears, and so do its stench and its moo. If both are in the chamber, the arrow kills only the Wumpus.
2. If the way ahead is blocked or is the outer wall, the arrow stops.
3. Otherwise, it flies on. Pits and treasure do not stop it.

The player hears a scream when a Wumpus dies, or when a Supmuw that is acting like one dies. The player hears a whimper when a friendly Supmuw dies. Both are heard wherever the player is. If the arrow misses, the player hears nothing.

## Broadcasting What Happened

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

An action fails when the player bumps, shoots with no arrows left, grabs where there is no treasure, or tries to leave from any chamber but the starting one.

**Proposal:** the player's update also says why an action failed, that the player found food, and how the hunt ended. The senses alone do not show these. It does not say where the food came from, and it reports a death caused by a turned Supmuw as a death caused by a Wumpus, which keeps the Supmuw's secret.

How each update is worded and sent to the player is decided in the [messages](messages.md) design.

## The Supmuw

The manual keeps most of this section a secret from the player.

The Supmuw is a creature that gives the player food. The food is worth glory, just like treasure, but less.

If a Supmuw smells a Wumpus, it acts like a Wumpus for as long as it smells one. While that lasts, treat the Supmuw as if a Wumpus had replaced it: it has a stench, and it kills a player who walks in. When the stench is gone, it is a Supmuw again.

A turned Supmuw has a stench, so it can turn another Supmuw next to it. One Wumpus can turn a whole chain of Supmuws this way.

A chain lasts only while it leads back to a real Wumpus. Killing that Wumpus frees the whole chain, and they are all Supmuws again. If the chain also reaches another living Wumpus, that one keeps it turned.

There is one penalty for killing a Supmuw, and it is the same whether or not the Supmuw is acting like a Wumpus. The player never earns the glory for killing a Wumpus this way.

A Supmuw always moos, even while it is acting like a Wumpus. The moo is heard in its own chamber and directly north, south, east, and west of it.

This is how the player can tell the two apart: if the player has been next to a chamber and heard no moo, there is no Supmuw in it.

A Supmuw can share a chamber with a Wumpus. It is turned while the Wumpus lives. An arrow kills the Wumpus first, which frees the Supmuw unless another Wumpus keeps it turned.

A Supmuw can also share a chamber with treasure or with a pit.

A player who walks into a chamber with a pit and a friendly Supmuw falls in and dies before they get the food. If the Supmuw is turned, it causes the death, just as a Wumpus would.

The "Slay the Beasts!" quest counts only real Wumpuses.

The player gets the food automatically when they move into the chamber of a friendly Supmuw. Each Supmuw gives food only once. The Supmuw stays in its chamber afterward and still moos.

## What the Player Senses

After each player action, the base game produces the player's senses. There are seven, always in the order below, and each is either true or false.

| Sense | It Is True When |
| --- | --- |
| Glitter | There is treasure in the player's own chamber. |
| Breeze | There is a pit in the player's own chamber, or directly north, south, east, or west. |
| Stench | There is a living Wumpus, or a Supmuw acting like one, in the player's own chamber, or directly north, south, east, or west. |
| Moo | There is a Supmuw in the player's own chamber, or directly north, south, east, or west. |
| Scream | The player's last action was a shot that killed a Wumpus, or a Supmuw acting like one. |
| Whimper | The player's last action was a shot that killed a friendly Supmuw. |
| Bump | The player's last action was a move into something solid. |

Two of the same danger feel the same as one. Senses are never diagonal.

A pit's own chamber has a breeze, and a living Wumpus's own chamber has a stench. A player who walks into either one dies, so they sense it only as they die. It also shows when the true maze is drawn.

The glitter, breeze, stench, and moo describe where the player is, so they stay true while the player stays there and nothing changes. The scream, whimper, and bump describe what just happened, so they are true for only one action.

Each sense also has a name, so nothing has to rely on its position alone. For example, `breeze: false, stench: true` is hard to mix up.

All seven senses are given after every action, including turns, and once when the hunt begins.

Senses are worked out from the maze each time and never stored, so a stench cannot outlast its Wumpus.

## Score

The score is the total of every action and everything that happens to the player. Each game can set its own amounts. The defaults are in the [game manual](../manual.md#glory).

- Turn left, turn right, move, shoot, grab, and leave each have one cost, whatever the outcome.
- Grabbing a treasure, getting food from a Supmuw, killing a Wumpus, killing a Supmuw, being killed by a Wumpus, and falling into a pit each have an amount.
- Being killed by a turned Supmuw counts as being killed by a Wumpus.

Scoring as much as possible is not a quest. It is mostly a goal for AI players, and it needs no special rules because every hunt has a score.

Anything that happens as a result counts on top of the cost. With the default amounts, moving into a pit scores −1 for the move and −1000 for the fall. Killing a Wumpus scores −10 for the shot and +500 for the kill.

The base game broadcasts the score so far along with the senses, and the server sends both to the client. The client decides whether to show the score.

## How the Hunt Ends

A hunt ends only when the player dies or leaves. Running out of arrows, killing the last Wumpus, or grabbing the last treasure does not end it.

| Quest | The Player Wins If |
| --- | --- |
| Slay the Beasts! | They leave after every real Wumpus is dead. |
| Claim the Treasure! | They leave with every treasure. |

The player must leave alive to win. Once a hunt is over, the base game refuses every action, and nothing changes.

## What It Leaves to Others

The base game knows nothing about these:

- How the Maze Was Made and Where the Player Starts, Which Belongs to the [Initializers](initializers.md)
- Connections and Saved Games, Which Belong to the [Server](server.md)
- Difficulty Levels, Maps, and Marks, Which Belong to the [Clients](clients.md)
- Drawing, Which Belongs to the [GUI](gui.md)

There is no chance in the base game. The same maze and the same actions always give the same results.
