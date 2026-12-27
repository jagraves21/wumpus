# Hunt the Wumpus: Game Manual

Deep beneath the earth lies a dark, twisting maze. Somewhere within its shadowy
passages waits a priceless treasure, guarded by a fearsome creature known as the
**Wumpus**. But the Wumpus isn't your only worry. Bottomless pits and other
deadly dangers lurk around every corner.

You can't see what lies ahead in the darkness, but the rooms around you offer
clues. Strange smells, distant sounds, and subtle warnings may be all that stand
between you and certain doom.

Trust your instincts. Follow the clues. Find the treasure. And whatever you do,
**make sure you find your way back out alive!**

## Your Goal

Each game gives you one objective. For example:

- **Kill every Wumpus.**
- **Find every treasure.**
- **Get the highest score you can.**

Whatever the objective, you have to make it back to the room you started in and
leave the maze.

## The Maze

The maze is a rectangle of square rooms with solid walls around the outside. You
start in the bottom left room, which is always empty.

Some rooms are blocked and cannot be entered from any side. You cannot see a
blocked room. You find it by bumping into it.

## What You Know Before You Start

You are told all of the game's settings:

- The Size of the Maze and Where You Start
- Your Objective
- What Everything Is Worth in Points
- How Many Arrows You Have
- What Is in the Maze

For what is in the maze, you are told either the exact number of each thing, or
the chance of finding it in any one room.

You are not told where anything is.

## What You May Find

| In the Room  | Its Clue                                                    | If You Walk In                          |
| ------------ | ----------------------------------------------------------- | --------------------------------------- |
| Wumpus       | A Stench in the Rooms Directly North, South, East, and West | It Kills You                            |
| Pit          | A Breeze in the Rooms Directly North, South, East, and West | You Fall In and Die                     |
| Treasure     | A Glitter, Only in the Same Room                            | You Are Safe and Can Grab It            |
| Blocked Room | None                                                        | You Bump into It and Stay Where You Are |

A maze can have more than one of each, but a room never has two of the same
thing. A treasure is never in a room with a pit. A Wumpus can be in a room with
either one.

## Reading the Clues

- **Clues reach one room.** A breeze or a stench means the danger is right next
  to you, to the north, south, east, or west. It never reaches diagonally.
- **Clues do not say where.** You know something is next to you, but not in
  which direction.
- **Clues do not add up.** Two pits next to you feel the same as one.
- **You can sense both at once.** A room can have a breeze and a stench.
- **No clue is good news.** If a room has no breeze and no stench, every room
  next to it is free of pits and Wumpus.
- **Wumpus never move.** A stench stays where it is until the Wumpus dies.

![An example maze with one Wumpus, one pit, one treasure, and one blocked room](images/example-maze.svg)

_An Example Maze_

North is up. The blocked room and the rooms holding the Wumpus and the pit are
hidden from you until you find them out.

## What You Can Do

### Move

Go north, south, east, or west into the next room. If something solid is in the
way, you feel a bump and stay where you are. The outer wall and a blocked room
feel exactly the same.

### Shoot

Fire an arrow north, south, east, or west. It flies in a straight line until it
hits a Wumpus, a blocked room, or the outer wall. It flies over pits and
treasure.

If the arrow hits a Wumpus, you hear a scream, wherever you are. The Wumpus is
gone, and so is its stench. Each arrow kills only one Wumpus. If you hear
nothing, you missed.

### Grab

Pick up the treasure in your room. Walking into the room is not enough.

### Leave

Leave the maze and end the game. You can do this only in the room you started
in. Walking back into that room does not end the game until you choose to leave.

### When an Action Fails

You are told when an action fails. Each game sets the points for a failed
action, and they can be 0. An action fails if you:

- Walk into Something Solid
- Shoot with No Arrows Left
- Grab Where There Is No Treasure
- Try to Leave from Any Other Room

## How the Game Ends

The game ends only when you die or leave the maze. Running out of arrows does
not end it, and neither does finishing your objective.

| Your Objective      | You Win If                           | You Lose If                          |
| ------------------- | ------------------------------------ | ------------------------------------ |
| Kill Every Wumpus   | You Leave After Every Wumpus Is Dead | You Die, or Leave While One Is Alive |
| Find Every Treasure | You Leave with Every Treasure        | You Die, or Leave Without Them All   |

In a game for the highest score there is no winning or losing. Your score is
your result.

If your objective is to kill the Wumpus or find the treasures, there is always a
way to do it. There is not always a safe way. Sometimes the clues cannot tell
you which room is deadly, and you have to take a chance or turn back.

## Scoring

Actions and things have points. Your score is the total of every action you take
and everything that happens to you. Each game sets its own points, and you see
them before you start. These are examples.

### Actions

| Action | Points If It Works | Points If It Fails |
| ------ | ------------------ | ------------------ |
| Move   | −1                 | 0                  |
| Shoot  | −10                | 0                  |
| Grab   | 0                  | 0                  |
| Leave  | 0                  | 0                  |

### Things

| Thing    | What Happens | Points |
| -------- | ------------ | ------ |
| Treasure | You Grab It  | +1000  |
| Wumpus   | You Kill It  | +500   |
| Wumpus   | It Kills You | −1000  |
| Pit      | You Fall In  | −1000  |
