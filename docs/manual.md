# Hunt the Wumpus: Game Manual

> **Draft.** A few of these rules are proposals that have not been confirmed yet. They are listed under [Open](decisions.md#open) in the decision log.

You are a hunter in a dark maze. Somewhere in it are Wumpuses, bottomless pits and treasure. You cannot see any of them from a distance, but the rooms around you give clues. Work out what the clues mean, do what you came to do, and get back out alive.

## Your goal

Each game gives you one objective. For example:

- **Kill every Wumpus.**
- **Find every treasure.**
- **Get the highest score you can.**

Whatever the objective, you have to make it back to the room you started in and leave the maze.

## The maze

The maze is a rectangle of square rooms with solid walls around the outside. You start in the bottom left room, which is always empty.

Some rooms are blocked and cannot be entered from any side. You cannot see a blocked room. You find it by bumping into it.

## What you know before you start

You are told all of the game's settings:

- the size of the maze and where you start
- your objective
- what everything is worth in points
- how many arrows you have
- what is in the maze: either the exact number of each thing, or the chance of finding it in any one room

You are not told where anything is.

## What you may find

| In the room | Its clue | If you walk in |
| --- | --- | --- |
| Wumpus | A stench in the rooms directly north, south, east and west | It kills you |
| Pit | A breeze in the rooms directly north, south, east and west | You fall in and die |
| Treasure | A glitter, only in the same room | You are safe and can grab it |
| Blocked room | None | You bump into it and stay where you are |

A maze can have more than one of each, but a room never has two of the same thing. A treasure is never in a room with a pit. A Wumpus can be in a room with either one.

## Reading the clues

- **Clues reach one room.** A breeze or a stench means the danger is right next to you, to the north, south, east or west. It never reaches diagonally.
- **Clues do not say where.** You know something is next to you, but not in which direction.
- **Clues do not add up.** Two pits next to you feel the same as one.
- **You can sense both at once.** A room can have a breeze and a stench.
- **No clue is good news.** If a room has no breeze and no stench, every room next to it is free of pits and Wumpuses.
- **Wumpuses never move.** A stench stays where it is until the Wumpus dies.

An example maze, showing what it is hiding and the clues it gives. You never see this view while playing.

```text
+------------+------------+------------+------------+------------+
|            |   Stench   |            |            |  Treasure  |
|            |            |            |            |  Glitter   |
+------------+------------+------------+------------+------------+
|   Stench   |   WUMPUS   |  BLOCKED   |            |            |
|            |            |            |            |            |
+------------+------------+------------+------------+------------+
|            |   Stench   |    PIT     |   Breeze   |            |
|            |   Breeze   |            |            |            |
+------------+------------+------------+------------+------------+
|   START    |            |   Breeze   |            |            |
|            |            |            |            |            |
+------------+------------+------------+------------+------------+
```

North is up. The blocked room and the rooms holding the Wumpus and the pit are hidden from you until you find them out.

## What you can do

### Move

Go north, south, east or west into the next room. If something solid is in the way, you feel a bump and stay where you are. The outer wall and a blocked room feel exactly the same.

### Shoot

Fire an arrow north, south, east or west. It flies in a straight line until it hits a Wumpus, a blocked room or the outer wall. It flies over pits and treasure.

If the arrow hits a Wumpus, you hear a scream, wherever you are. The Wumpus is gone, and so is its stench. Each arrow kills only one Wumpus. If you hear nothing, you missed.

### Grab

Pick up the treasure in your room. Walking into the room is not enough.

### Leave

Leave the maze and end the game. You can do this only in the room you started in. Walking back into that room does not end the game until you choose to leave.

### When an action fails

You are told when an action fails, and trying can still affect your score. An action fails if you:

- walk into something solid
- shoot with no arrows left
- grab where there is no treasure
- try to leave from any other room

## An example hunt

This hunt takes place in the maze pictured above. The settings say there is one Wumpus and one pit.

1. You start in the bottom left room and sense nothing. The rooms to the north and east are safe.
2. You go north and sense nothing. You go north again and smell a stench. The Wumpus is either north or east of you.
3. You go back south, then east. Here there is a stench and a breeze. You already know that the room to the south is safe, because you sensed nothing at the start.
4. Only one room you have not been in is next to both of the places where you smelled the stench: the one to your north. The Wumpus is there.
5. The pit must be to your east. If it were to your north, you would have felt a breeze when you first smelled the Wumpus.
6. You shoot north and hear a scream. The stench is gone, but the breeze is still there.

Now you can look for the treasure, as long as you stay out of the room to the east.

## How the game ends

The game ends only when you die or leave the maze. Running out of arrows does not end it, and neither does finishing your objective.

| Your objective | You win if | You lose if |
| --- | --- | --- |
| Kill every Wumpus | You leave after every Wumpus is dead | You die, or leave while one is alive |
| Find every treasure | You leave with every treasure | You die, or leave without them all |

In a game for the highest score there is no winning or losing. Your score is your result.

If your objective is to kill the Wumpuses or find the treasures, there is always a way to do it. There is not always a safe way. Sometimes the clues cannot tell you which room is deadly, and you have to take a chance or turn back.

## Scoring

Point values change from game to game, and you see them before you start. These can add to your score or take away from it:

- grabbing a treasure
- killing a Wumpus
- each action you take
- each action that fails, which can have a different value from one that works
- leaving the maze alive
- dying

## Your map

How much help you get depends on the version of the game you are playing:

- **No map.** You keep track of everything yourself.
- **A map of what you have found.** It shows the rooms you have visited, the clues in them, and where you bumped into something.
- **A map that works things out.** It also shows what the clues prove, such as which rooms must be safe.
