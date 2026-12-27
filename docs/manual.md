# Hunt the Wumpus: Game Manual

You are a hunter in a dark maze. Somewhere in it are Wumpuses, bottomless pits and treasure. You cannot see any of them from a distance, but the rooms around you give clues. Work out what the clues mean, do what you came to do, and get back out alive.

## Your Goal

Each game gives you one objective. For example:

- **Kill every Wumpus.**
- **Find every treasure.**
- **Get the highest score you can.**

Whatever the objective, you have to make it back to the room you started in and leave the maze.

## The Maze

The maze is a rectangle of square rooms with solid walls around the outside. You start in the bottom left room, which is always empty.

Some rooms are blocked and cannot be entered from any side. You cannot see a blocked room. You find it by bumping into it.

## What You Know Before You Start

You are told all of the game’s settings:

- The Size of the Maze and Where You Start
- Your Objective
- What Everything Is Worth in Points
- How Many Arrows You Have
- What Is in the Maze

For what is in the maze, you are told either the exact number of each thing, or the chance of finding it in any one room.

You are not told where anything is.

## What You May Find

| In the Room | Its Clue | If You Walk In |
| --- | --- | --- |
| Wumpus | A Stench in the Rooms Directly North, South, East and West | It Kills You |
| Pit | A Breeze in the Rooms Directly North, South, East and West | You Fall In and Die |
| Treasure | A Glitter, Only in the Same Room | You Are Safe and Can Grab It |
| Blocked Room | None | You Bump into It and Stay Where You Are |

A maze can have more than one of each, but a room never has two of the same thing. A treasure is never in a room with a pit. A Wumpus can be in a room with either one.

## Reading the Clues

- **Clues reach one room.** A breeze or a stench means the danger is right next to you, to the north, south, east or west. It never reaches diagonally.
- **Clues do not say where.** You know something is next to you, but not in which direction.
- **Clues do not add up.** Two pits next to you feel the same as one.
- **You can sense both at once.** A room can have a breeze and a stench.
- **No clue is good news.** If a room has no breeze and no stench, every room next to it is free of pits and Wumpuses.
- **Wumpuses never move.** A stench stays where it is until the Wumpus dies.

![An example maze with one Wumpus, one pit, one treasure and one blocked room](images/example-maze.svg)

*An Example Maze. You never see this view while playing.*

North is up. The blocked room and the rooms holding the Wumpus and the pit are hidden from you until you find them out.

## What You Can Do

### Move

Go north, south, east or west into the next room. If something solid is in the way, you feel a bump and stay where you are. The outer wall and a blocked room feel exactly the same.

### Shoot

Fire an arrow north, south, east or west. It flies in a straight line until it hits a Wumpus, a blocked room or the outer wall. It flies over pits and treasure.

If the arrow hits a Wumpus, you hear a scream, wherever you are. The Wumpus is gone, and so is its stench. Each arrow kills only one Wumpus. If you hear nothing, you missed.

### Grab

Pick up the treasure in your room. Walking into the room is not enough.

### Leave

Leave the maze and end the game. You can do this only in the room you started in. Walking back into that room does not end the game until you choose to leave.

### When an Action Fails

You are told when an action fails, and trying can still affect your score. An action fails if you:

- Walk into Something Solid
- Shoot with No Arrows Left
- Grab Where There Is No Treasure
- Try to Leave from Any Other Room

## An Example Hunt

This hunt takes place in the maze pictured above. The settings say there is one Wumpus and one pit.

1. You start in the bottom left room and sense nothing. The rooms to the north and east are safe.
2. You go north and sense nothing. You go north again and smell a stench. The Wumpus is either north or east of you.
3. You go back south, then east. Here there is a stench and a breeze. You already know that the room to the south is safe, because you sensed nothing at the start.
4. Only one room you have not been in is next to both of the places where you smelled the stench: the one to your north. The Wumpus is there.
5. The pit must be to your east. If it were to your north, you would have felt a breeze when you first smelled the Wumpus.
6. You shoot north and hear a scream. The stench is gone, but the breeze is still there.

Now you can look for the treasure, as long as you stay out of the room to the east.

## How the Game Ends

The game ends only when you die or leave the maze. Running out of arrows does not end it, and neither does finishing your objective.

| Your Objective | You Win If | You Lose If |
| --- | --- | --- |
| Kill Every Wumpus | You Leave After Every Wumpus Is Dead | You Die, or Leave While One Is Alive |
| Find Every Treasure | You Leave with Every Treasure | You Die, or Leave Without Them All |

In a game for the highest score there is no winning or losing. Your score is your result.

If your objective is to kill the Wumpuses or find the treasures, there is always a way to do it. There is not always a safe way. Sometimes the clues cannot tell you which room is deadly, and you have to take a chance or turn back.

## Scoring

Point values change from game to game, and you see them before you start. These can add to your score or take away from it:

- Grabbing a Treasure
- Killing a Wumpus
- Each Action You Take
- Each Action That Fails
- Leaving the Maze Alive
- Dying

An action that fails can have a different value from one that works.

## Your Map

How much help you get depends on the version of the game you are playing:

- **No Map.** You keep track of everything yourself.
- **A Map of What You Have Found.** It shows the rooms you have visited, the clues in them, and where you bumped into something.
- **A Map That Works Things Out.** It also shows what the clues prove, such as which rooms must be safe.
