# Wumpus

A grid-based variant of [Hunt the Wumpus](https://en.wikipedia.org/wiki/Hunt_the_Wumpus): explore a dark maze, read the clues, and get out alive.

You move through a grid of chambers you cannot see into. A stench means a Wumpus is in a chamber next to you, and a breeze means a pit is. Work out where they are, shoot the Wumpuses or collect the treasure, and make it back to the chamber you started in.

## Status

The game is being designed and cannot be played yet. It will be written in Java, and each component is being planned before any code is written. Instructions for running the game will go here once there is something to run.

## Documentation

- The [game manual](docs/manual.md) explains how to play. It is a draft, and a few rules are [still to be confirmed](docs/decisions.md#open).
- The [design document](docs/design.md) describes the proposed architecture, for developers. Each component has its own file in the [design folder](docs/design/).
- The [decision log](docs/decisions.md) records what has been decided and what is still open.

The `.claude` folder holds instructions for Claude, the AI assistant used on this project. Developers can skip it.

## License

[MIT](LICENSE)
