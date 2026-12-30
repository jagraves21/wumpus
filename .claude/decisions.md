# Decision Log

What has been decided about the game and the project, and what is still open. Read it before starting work. Only agreed decisions go under Decided; proposals and unanswered questions go under Open or Later. When a decision changes, mark the old one superseded instead of deleting it.

## Decided

| Date | Decision |
|---|---|
| 2026-12-26 | The game should be production quality and follow best programming practices and design patterns. |
| 2026-12-26 | Superseded in part (the language is now Java): design comes first. Platform and language are deliberately not chosen yet. |
| 2026-12-26 | Decisions and shared project material are kept where all threads can access them. |
| 2026-12-26 | The game is a variant on Hunt the Wumpus. |
| 2026-12-26 | Superseded in part (the player now turns to face a direction): the world is a 2D grid. The player can only move N/S/E/W, "with no turns or tunnels". |
| 2026-12-26 | The grid's edges are solid walls. |
| 2026-12-26 | Grid size varies and is chosen as part of game setup. |
| 2026-12-26 | Arrows fly in a straight line until they hit something. |
| 2026-12-26 | There are no bats. |
| 2026-12-26 | The world has pits and treasure. |
| 2026-12-26 | There can be more than one Wumpus. |
| 2026-12-27 | Blocked rooms are in the game: a whole grid square that is solid and cannot be entered from any side. |
| 2026-12-27 | There are no thin walls (walls between two rooms that block only that side). |
| 2026-12-27 | Superseded (recorded by mistake): the player can see blocked rooms before walking into them. |
| 2026-12-27 | Breezes and stenches do not stack: there is no double breeze or double stench. |
| 2026-12-27 | The player cannot see blocked rooms and finds them only by bumping into them. |
| 2026-12-27 | Superseded in part (they also appear in the pit's or Wumpus's own chamber): breezes and stenches appear in the four rooms N/S/E/W of a pit or Wumpus, never diagonally. |
| 2026-12-27 | A Wumpus never moves. It only goes away if the player shoots it. |
| 2026-12-27 | When a Wumpus dies it disappears from the maze, and so does its stench. |
| 2026-12-27 | An arrow can kill only one Wumpus. |
| 2026-12-27 | Walking into the grid's edge or a blocked room gives the same bump. The player can't tell the difference. |
| 2026-12-27 | Arrows make no sound unless they hit a Wumpus. |
| 2026-12-27 | Treasure glitters only in the room it is in. |
| 2026-12-27 | The player must use a grab action to collect treasure. |
| 2026-12-27 | Walking into a pit or a living Wumpus always kills the player. |
| 2026-12-27 | A room cannot have two pits, two Wumpuses, or two treasures. |
| 2026-12-27 | A pit and a treasure cannot share a room. Other combinations are allowed: Wumpus with treasure, and Wumpus with pit. |
| 2026-12-27 | Superseded in part (maximizing the score is not a quest): the winning condition is not hardcoded; it can differ from game to game. Examples: kill every Wumpus, get the treasure, or maximize the score. |
| 2026-12-27 | Point values are configurable per game. |
| 2026-12-27 | A game ends only when the player dies or leaves the maze from the room they started in. Nothing else ends it, including running out of arrows or killing the last Wumpus. |
| 2026-12-27 | There are different world initialization strategies. Some generate the world randomly with a percent chance for each thing, some use fixed numbers, and some combine the two. |
| 2026-12-27 | Superseded in part (any game can start in any chamber): the starting room is always empty and always in the bottom left of the maze. |
| 2026-12-27 | Superseded in part (a hand-designed level does not have to be winnable): when a game has a fixed objective, such as killing the Wumpuses or finding the treasures, the maze must be winnable. Treasure cannot be walled off where it can't be reached. |
| 2026-12-27 | Winnable does not mean solvable without risk: it may be impossible to work out safely where the treasure is. |
| 2026-12-27 | Superseded in part (a game file can hide any chance or count from the player): the player knows all the game's settings, including the size of the maze and any percent chances, such as the chance of a pit. |
| 2026-12-27 | The player always knows their starting position and where it is in the maze. This holds even if a later decision allows starts other than the bottom left. |
| 2026-12-27 | The maze can be any rectangle. It does not have to be square. |
| 2026-12-27 | Different versions of the game will handle the map differently, and all will be supported eventually: a map of only what the player has found, a map that also works things out (such as marking safe rooms), and no map. |
| 2026-12-27 | This phase is only about getting the rules of the game down, like the instruction manual a player is given. Implementation details come later. |
| 2026-12-27 | When the goal is treasure, the player must get all of it. They can leave without all the treasures, but then they lose. |
| 2026-12-27 | Agrees with the later one-cost rule, which replaced the separate amounts for failed actions: an action that can't work, such as shooting with no arrows or grabbing where there is no treasure, still costs the score for doing that action, and the player gets feedback that it failed. |
| 2026-12-27 | Superseded (each action now has one cost): shooting an arrow and failing to shoot one have two separate point values. A game can set them the same or different. (Refines the failed action rule above.) |
| 2026-12-27 | There is a game manual: something given to the player that explains the game, with no programming in it. |
| 2026-12-27 | The code repository is https://github.com/jagraves21/wumpus. |
| 2026-12-27 | Superseded in part (CLAUDE.md and the decision log are now inside .claude/): repository layout: README.md, CLAUDE.md, and .claude/ (for Claude) at the root; docs/ holds manual.md, design.md, and decisions.md; src/ and tests/ come once a language is chosen. The decision log is docs/decisions.md, so there is one copy. |
| 2026-12-27 | Superseded in part (it now applies to all writing, not only Markdown): in Markdown files, phrases that stand alone are in title case, such as section titles and table headings. Rule of thumb: if it's not a full sentence ended with a period, it probably should be in title case. |
| 2026-12-27 | Refines the title case rule: a phrase that is too long for title case is better written as a full sentence. Within one table column, be consistent: all title case phrases or all sentences. |
| 2026-12-27 | The game manual does not include an example hunt. |
| 2026-12-27 | The game manual does not include a section on the player's map. The three map versions are still planned. |
| 2026-12-27 | Different games will show the player different things, so the manual must not say the player never sees a view of the whole maze. |
| 2026-12-27 | Superseded in part (each action now has one cost, whatever the outcome): actions and things have points, and the score is their total. Each action (move, shoot, grab, leave) has one value for when it works and one for when it fails. Things that score: grabbing a treasure, killing a Wumpus, being killed by a Wumpus, falling into a pit. |
| 2026-12-27 | Superseded in part (failed actions now cost the same as any other): example points for the manual: move −1, shoot −10, grab 0, leave 0, every failed action 0; treasure +1000, Wumpus killed +500, killed by a Wumpus −1000, pit −1000. Each game still sets its own. This replaces the earlier rule that a failed action always costs the same as the action. |
| 2026-12-27 | The game manual is written like an old NES game manual that excites you to play. It stays inside the fantasy, so it does not talk about "each game", its settings, or shapes such as "rectangle" and "square". |
| 2026-12-27 | The game manual calls each space in the maze a chamber, not a room. |
| 2026-12-27 | Everything written for the project uses the Oxford comma and American spellings. |
| 2026-12-27 | The game manual leaves out how the maze is put together, such as which things can share a chamber. Those rules still apply, but they are implementation details. |
| 2026-12-27 | The game manual does not use the words "points", "clues", and "omens", because they break the immersion. "Actions" was on this list but is allowed again. It talks about what your senses tell you instead of clues. |
| 2026-12-27 | The player always faces north, south, east, or west. Turning left or right is an action, and moving goes one chamber in the direction the player faces. |
| 2026-12-27 | Turning left and turning right each have their own cost. The costs can be different or the same. |
| 2026-12-27 | In easy versions of the game, turning costs 0 and the player can simply say to move north, south, east, or west. |
| 2026-12-27 | Arrows fly in the direction the player is facing. |
| 2026-12-27 | The manual's section on what the player can do is called "A Hunter's Choices". It explains facing, turning, moving, and shooting, and says nothing about points or glory. |
| 2026-12-27 | The game manual has a section on the senses that explains the stench, the breeze, the glitter, and the scream one by one. |
| 2026-12-27 | The game manual does not include the "Become a Legend" quest, which was to win as much glory as you can. |
| 2026-12-27 | In the manual's example amounts, turning left and turning right are both 0. |
| 2026-12-27 | The amounts in the manual's Glory tables are the game's defaults, not just examples. They can be changed to make the game more challenging. The score is the total at the end of the game. |
| 2026-12-27 | The game is written in Java. |
| 2026-12-27 | Each component is planned out before anything is written. |
| 2026-12-27 | Superseded in part (the level editor was added): the project has five main parts: the base game (the maze, and how the player moves and interacts with it), the game initializers, a server, the clients, and a GUI. |
| 2026-12-27 | There are different initializers for different setups, such as percent chances or counts of pits, treasures, and Wumpuses. A person can also design a level by hand. |
| 2026-12-27 | A player connects to a server and gets a game. What appears to the player to be the game is a client. |
| 2026-12-27 | The server does not accept "move north". The player must turn to face north and then move. An easy client can make the turns for the player, and a harder client makes the player do it. |
| 2026-12-27 | The server can show the true state of the maze as the player goes through it. The clients can reuse the server's GUI components. |
| 2026-12-27 | The easy client shows the whole maze under a light fog, and fills in breezes and stenches as the player finds them. |
| 2026-12-27 | The medium client shows the player's location in the maze, but does not mark or remember what the player senses. |
| 2026-12-27 | The hard client shows everything as black, so it is hard for the player to know even where they are. |
| 2026-12-27 | The nightmare client shows no maze and gives only text messages. |
| 2026-12-27 | In the easy, medium, and hard clients, the player can mark where they think there are pits, Wumpuses, and other things. |
| 2026-12-27 | Clients can be written in languages other than Java. |
| 2026-12-27 | There will be AI clients, so that an AI can play the game. |
| 2026-12-27 | Superseded in part (a replay is a real game played by a replay player): the server can save games, and a special client replays them. |
| 2026-12-27 | Each part of the project has its own Markdown file where it is designed and discussed. |
| 2026-12-27 | The goal of the design phase is a repository with all the instructions needed to build the project. It will then be given to a new Claude project, which will try to build the whole game in one attempt. |
| 2026-12-27 | Scoring as much as possible is not a quest. It is mostly for AI players, not human ones. |
| 2026-12-27 | Chamber positions are counted from 0. The implementation does not have to use a 2D array, but it seems like a good idea. A 1D array mapped to 2D is also possible. |
| 2026-12-27 | The initializers set the starting chamber and the way the player faces, and they enforce where the hunt starts. The base game does not assume either one. The initializers are written generally enough that the start could be changed later. |
| 2026-12-27 | Superseded in part (there are no senses after the action that ends the game): after each player action, the base game produces the player's senses. Each sense is true or false. |
| 2026-12-27 | Superseded (the moo and the whimper were added): the senses are always in this order: glitter, breeze, stench, scream, and bump. |
| 2026-12-27 | An action and its result both count toward the score. Moving into a pit scores both the move and the fall. |
| 2026-12-27 | In a chamber with both a pit and a living Wumpus, the Wumpus causes the player's death. |
| 2026-12-27 | A blocked chamber or the outer wall stops an arrow. An arrow flies over pits and treasure. |
| 2026-12-27 | Shooting straight into a wall uses up the arrow and costs the same as any other shot. |
| 2026-12-27 | Every action has one cost, and the outcome does not matter. A shot costs the same whether it hits a Wumpus or a wall, a grab costs the same with or without treasure, and a move costs the same even if the player bumps. |
| 2026-12-27 | There is a new creature in the game, called the Supmuw. |
| 2026-12-27 | A pit's own chamber has a breeze, and a Wumpus's own chamber has a stench, as well as the four chambers around it. |
| 2026-12-27 | The Supmuw gives the player food. The other details are still being worked out. |
| 2026-12-27 | The manual and the point amounts are updated only after everything else is settled. |
| 2026-12-27 | The Supmuw's food gives glory, just like treasure. |
| 2026-12-27 | A Supmuw that smells a Wumpus acts like a Wumpus for as long as it smells one, as if a Wumpus had replaced it. |
| 2026-12-27 | A Supmuw that is acting like a Wumpus can turn another Supmuw into a Wumpus. |
| 2026-12-27 | Killing a Wumpus frees the chain of Supmuws it turned, and they are all Supmuws again. |
| 2026-12-27 | The player is penalized for killing a Supmuw, whether or not it is acting like a Wumpus. The player needs some way to work out which one it is. |
| 2026-12-27 | There is one penalty for killing a Supmuw, regardless of its form. |
| 2026-12-27 | The Supmuw's food is a one-time reward. The player gets it automatically when they move into a friendly Supmuw's chamber. |
| 2026-12-27 | The Supmuw always moos, even while it is acting like a Wumpus. |
| 2026-12-27 | An arrow that kills a Wumpus, or a Supmuw acting like one, causes a scream. An arrow that kills a friendly Supmuw causes a whimper. Silence means the arrow missed. |
| 2026-12-27 | The senses are always in this order: glitter, breeze, stench, moo, scream, whimper, and bump. |
| 2026-12-27 | A Supmuw can share a chamber with a Wumpus. An arrow shot into that chamber kills the Wumpus first. |
| 2026-12-27 | A Supmuw can share a chamber with treasure or with a pit. |
| 2026-12-27 | A chamber holds at most one of each kind of thing. A pit and a treasure still never share a chamber. The player is not told, because these are implementation details. |
| 2026-12-27 | If a chamber holds a pit and a friendly Supmuw, the player dies before they get the food. |
| 2026-12-27 | The "Slay the Beasts" quest counts only real Wumpuses, not Supmuws that are acting like one. |
| 2026-12-27 | Superseded in part (the score now goes with the result of each action): the server sends the score along with the senses. The client decides whether to show it. |
| 2026-12-27 | The manual keeps the Supmuw mostly a secret. It gives only rumors about the creature and the moo, and does not say that the Supmuw can act like a Wumpus. |
| 2026-12-27 | The manual lists the glory for food and for killing a Supmuw. It does not say where the food comes from, and the penalty is only a hint that killing a Supmuw is bad. |
| 2026-12-27 | By default, food is worth +100, and killing a Supmuw costs 500. |
| 2026-12-27 | Starting in the southwest corner is an implementation detail, and the manual does not mention it. The documentation and the code are general enough that the hunt could start in any chamber. |
| 2026-12-27 | Superseded in part (there is now a third quest, "Become the Legendary Hunter!"): the quests are named "Slay the Beasts!" and "Claim the Treasure!". The exclamation points are part of the names. |
| 2026-12-27 | The manual describes each thing in the maze in its own subsection and ends that section with a summary table. |
| 2026-12-27 | The manual lists the senses in the order the game gives them, and lists grab first among the player's choices. |
| 2026-12-27 | The manual includes the bump as one of the senses and leaves out the whimper. |
| 2026-12-27 | The manual lists grab and then shoot at the top of the actions table, before turning and moving. |
| 2026-12-27 | Files for developers and files for Claude are kept apart so that nobody confuses them. Everything that is only for Claude, including CLAUDE.md, goes in the .claude/ folder. Everything else in the repository is for people. |
| 2026-12-27 | The title case rule applies to all writing, including LaTeX documents, Word documents, and websites. |
| 2026-12-27 | The main branch is protected. Every change to it goes through a pull request, its history is linear, and pull requests are merged only as squash commits. |
| 2026-12-27 | Every Markdown document has a single top-level heading. |
| 2026-12-27 | The decision log is for Claude, so it is in the .claude/ folder, at .claude/decisions.md. |
| 2026-12-27 | The moo is heard in the Supmuw's own chamber and in the four chambers around it. |
| 2026-12-27 | After a Supmuw gives its food, it stays in its chamber and still moos. |
| 2026-12-27 | Being killed by a Supmuw that is acting like a Wumpus scores the same as being killed by a Wumpus, even if there is also a pit in the chamber. |
| 2026-12-27 | A blocked chamber holds nothing. |
| 2026-12-27 | Superseded in part (there are no senses after the action that ends the game): all seven senses are given once when the hunt begins, and then after every action, including turns. |
| 2026-12-27 | Once the hunt is over, the base game refuses every action. |
| 2026-12-27 | Arrows are limited. |
| 2026-12-27 | The player must leave alive to win. |
| 2026-12-27 | Superseded (row 0, column 0 is now the northwest corner): column 0, row 0 is the southwest corner, wherever the player starts. Columns count up to the east, and rows count up to the north. |
| 2026-12-27 | Each sense has a name as well as its place in the order. Senses are worked out from the maze each time and never stored. |
| 2026-12-27 | There is no chance in the base game. The same maze and the same actions always give the same results. |
| 2026-12-27 | The base game knows nothing about networks, screens, or difficulty levels, and it hides how it stores the maze. |
| 2026-12-27 | Superseded in part (the observers are now the server, the GUI, and the recorder): the base game uses the Observer pattern. It receives an action, applies it, and then broadcasts what happened to its observers. The observers are the server's GUI, the messaging system that reports back to the player, and the saved game. |
| 2026-12-27 | Superseded in part (every observer now gets the same broadcasts, and the GUI and the recorder also get a read-only view of the maze): there are two kinds of updates. The messaging system gets only what the player is allowed to know: the senses, the score, and whether the action failed. The server's GUI and the saved game get the true maze. |
| 2026-12-27 | The base game document follows the flow of the manual but uses programming terms: the maze, what can be in it and what each thing does, the player's actions, the points, and then the two game modes at the end. |
| 2026-12-27 | In the base game document, a chamber is a cell, glory is points, a hunt is a game, and a quest is a game mode. The manual keeps its own words. |
| 2026-12-27 | Superseded (they are now set in one file, and only the manual repeats them): the default point values are listed in the base game document as well as in the manual, so the two must be kept the same. |
| 2026-12-27 | The game and the maze are separate. The game holds the maze, the player, the score, and the game info, and it has all the rules. The maze is only the grid and what is in each cell. |
| 2026-12-27 | The game broadcasts four things: the start, the senses, the result of each action, and game over. It broadcasts the senses whenever it wants an action, and game over is a separate broadcast after the last result. |
| 2026-12-27 | The result of an action holds the action, whether it succeeded (true or false), a text message, and the score so far. |
| 2026-12-27 | The observers are the server, which sends every broadcast to the player, the GUI, which draws the maze, and the recorder. The GUI and the recorder get a read-only view of the true maze, and the player's side never does. |
| 2026-12-27 | Superseded in part (a game file can hide any chance or count from the player): the initializer produces the maze and the game info. The game info tells the player the game mode, the maze size, the starting cell and direction, the number of arrows, all the point values, and the chance or count of each kind of thing, whichever was used. It is mostly for AI players. |
| 2026-12-27 | Superseded (it is sent like any other amount, and most games will probably hide it): the player is never told a chance or a count for Supmuws. |
| 2026-12-27 | A replay is a real game. The replay player makes the recorded actions in the same maze, which works because nothing is random after the maze is made. |
| 2026-12-27 | Superseded in part (the recorder saves what is needed to make the maze again, not the maze or the game info): the recorder and the replay player are separate. The recorder is in the server, and it saves the starting maze, the game info, the actions, the final score, and the version of the rules. |
| 2026-12-27 | The player is told when a friendly Supmuw gives them food and when a hostile Supmuw kills them, but not why it was friendly or hostile. They have to work that out for themselves. |
| 2026-12-27 | The player is meant to deduce from the manual that Supmuws exist, and to learn about them the more they play. The point values for food and for killing a Supmuw are still sent to the player. |
| 2026-12-27 | When the player moves into the chamber of a friendly Supmuw that has already given its food, they are told that it has nothing to give them. |
| 2026-12-27 | In a chamber with both a living Wumpus and a hostile Supmuw, the Wumpus causes the player's death. |
| 2026-12-27 | There are two initializers: a random one and one for hand-designed levels. |
| 2026-12-27 | In the random initializer, each kind of thing gets either a chance or a count, never both. Different kinds can use different ones, such as a 20% chance of a pit and exactly 5 Wumpuses. |
| 2026-12-27 | The random initializer is told the game mode and requires a seed. The same settings always give the same maze. The player is never told the seed. |
| 2026-12-27 | A random maze must have at least one Wumpus, all of which can be killed, in Slay the Beasts!, and at least one treasure, all of which can be reached, in Claim the Treasure! |
| 2026-12-27 | A random maze must be winnable without killing a Supmuw. The player may have to kill Wumpuses to win in either game mode. |
| 2026-12-27 | Superseded in part (everything is now placed first, and then anything that breaks a rule is moved): the random initializer fills the maze in this order: blocked cells, pits, treasures, Wumpuses, and Supmuws. A maze that is not winnable is thrown away and another is made from the same generator, up to 1,000 times. |
| 2026-12-27 | Settings that can never work are refused right away with a reason. |
| 2026-12-27 | Superseded (every game file says which way the player faces): by default, the player faces north at the start. |
| 2026-12-27 | The smallest maze is 4 by 4, and the largest is 20 by 20. |
| 2026-12-27 | Superseded in part (the file is now JSON, and the points and the start are required): a hand-designed level is a text file with a picture of the maze. It holds the whole game: the game mode, the arrows, the maze, and optionally the points and the starting direction. |
| 2026-12-27 | A hand-designed level does not have to be winnable, and it does not have to have a Wumpus or a treasure, so the player might win just by leaving. The designer gets a warning in these cases. Every other rule still applies, such as a pit and a treasure never sharing a cell. |
| 2026-12-27 | Superseded in part (a game file can hide any count from the player, and Supmuws are no longer an exception): for a hand-designed level, the player is told the exact number of each thing except Supmuws. |
| 2026-12-27 | Superseded in part (every kind of game file can have a hash, and a saved designed game holds the rows of the maze): a saved game does not hold the maze. For a random maze, it holds the initializer's settings, the moves, and a hash of the starting maze, which shows when the initializer has changed and the game can no longer be replayed. For a hand-designed level, it holds the text of the file and the moves. |
| 2026-12-27 | Superseded in part (only the final score is saved): a saved game also holds the final score and the version of the rules, to show when a rule has changed. |
| 2026-12-28 | The manual stays as it is. It still says that there is always a way to complete the quest, even though a hand-designed level can be impossible to win. |
| 2026-12-28 | There is a level editor with a GUI. It is its own part of the project, reuses the GUI package that the server uses, and saves the same level file that a person can write by hand. It uses the initializer's checks to warn the designer. |
| 2026-12-28 | The GUI is its own package. It draws mazes and reports clicks, and it does nothing else. |
| 2026-12-28 | The game targets Java 16, which is the version the owner uses. |
| 2026-12-28 | Superseded in part (0 means none and 1 is a count of one, so a chance is more than 0 and less than 1): a chance is a `double` from 0 to 1, including both ends, and a thing is placed if `random.nextDouble() < chance`. `Math.random()` is not used, because it cannot be given a seed. |
| 2026-12-28 | A chance is saved in full and never rounded, so that it is exactly the same number when it is read back. |
| 2026-12-28 | The file format for hand-designed levels is JSON. |
| 2026-12-28 | Designed games, random games, and saved games share one JSON format, which has its own document, `docs/design/02-game-files.md`. |
| 2026-12-28 | A game file holds the name, the mode, the arrows, the start (column, row, and facing), what is hidden, the points, and the maze. The maze always holds its width, height, and hash. It also has exactly one of two parts: `designed`, which has the rows, or `random`, which has the seed and an amount for each kind of thing. |
| 2026-12-28 | A random game can start in any chamber, not only the southwest corner. The start is not marked in the rows of a designed maze. |
| 2026-12-28 | An amount is a single number. 0 means none, more than 0 and less than 1 is a chance, and a whole number of 1 or larger is a count. Anything else is an error. |
| 2026-12-28 | A game file can list amounts that are hidden from the player, for harder games. The start broadcast then sends `?` for them. |
| 2026-12-28 | For a designed maze, the initializer counts what is in it for the start broadcast. The counts are not in the file. |
| 2026-12-28 | A saved game is a game file plus a list of the player's actions and the final score. The final score is a sanity check at the end of a replay. |
| 2026-12-28 | Every game file lists all of the points. None can be missing, and no default is ever assumed. |
| 2026-12-28 | Every game file has a hash of the maze. It can never be empty, so a person who writes a designed game by hand must use the level editor or a small tool to fill it in. The recorder fills it in for saved games. A file whose hash is missing or does not match is refused. |
| 2026-12-28 | Every field in a game file is required except `playthrough`, which only a saved game has. If nothing is hidden, `hidden` is an empty list. |
| 2026-12-28 | The chance or count of Supmuws is sent to the player like any other amount. Most games will probably put it in `hidden`, so that the player gets a `?`, which fits the Supmuw's secret nature. |
| 2026-12-28 | In a designed maze, each cell is a single character, with no spaces between them. Every allowed combination of things has its own character. An uppercase letter means that there is a Wumpus in the cell, and a lowercase letter means that there is not. |
| 2026-12-28 | Only a program writes the file for a random game, because a person cannot easily make the maze from the seed to get its hash. |
| 2026-12-28 | A field with an unknown name in a game file is an error, so that typing errors are caught. |
| 2026-12-28 | The documents do not mention changes to the rules. If there are ever variants with different rules, that is decided when it comes up. |
| 2026-12-30 | A seed is any whole number that fits in a Java `long`, which is what `java.util.Random` takes. |
| 2026-12-30 | The player is not told that throwing away unwinnable mazes shifts the chances slightly. |
| 2026-12-30 | In a saved game, the actions and the final score are together in their own part, `playthrough`. It is optional in a game file, and both fields in it are required. |
| 2026-12-30 | The rows of a designed maze are a list of strings, not one long string. A program that writes a game file puts each row on its own line. |
| 2026-12-30 | The files in `docs/design/` have a number at the start of their names, such as `01-base-game.md`, to show the order in which to read them. |
| 2026-12-30 | The default points are set in one file, `src/main/resources/defaults/points.json`, which is where Java programs keep the files they read. The design documents link to it instead of repeating the amounts. Programs copy the points into each new game file, and a game file must still list all of them. The manual keeps its own copy for the player. |
| 2026-12-30 | There is a third quest, "Become the Legendary Hunter!", which combines the other two. The player wins by leaving with every treasure after every real Wumpus is dead. The rules for both of the other quests apply to it, so a random maze must have at least one Wumpus and one treasure, and the player must be able to kill every Wumpus and reach every treasure. The manual lists it with the other quests. |
| 2026-12-30 | Row 0, column 0 is the northwest corner, wherever the player starts, and the southeast corner is row h − 1, column w − 1, where h is the height and w is the width. Rows count up to the south, and columns count up to the east. A position is given as the row and then the column. |
| 2026-12-30 | The random initializer needs the width, the height, the seed, the starting cell, the game mode, the number of arrows, and an amount for each of the five kinds of things. It does not need the direction the player faces. |
| 2026-12-30 | The random initializer places everything first, without looking at conflicts between kinds, and then moves anything that breaks a rule to a random cell where it is allowed. Nothing is deleted, so that the chances and counts stay as close as possible to what was asked for. The exact steps are in `docs/design/03-initializers.md`. |
| 2026-12-30 | The random initializer visits the cells from row 0, column 0, row by row, and column by column within each row. |
| 2026-12-30 | The initializers document does not depend on a programming language. |

## Open

The [manual](../docs/manual.md) and [design document](../docs/design.md) are written as if these proposals were agreed, but they still need confirming.

| Question | Current Proposal |
|---|---|
| How does the manual talk about more than one Wumpus? | It says "the Wumpus" or "every Wumpus", and never uses a plural. This follows the wording "free of pits and the Wumpus", still to be confirmed. |
| In easy versions, can the player shoot in any direction without turning first? | Yes, the same as moving. |
| When turning has a cost, can the player still say to move north, south, east, or west? | Yes, in a client that turns for them. The turns it makes cost the same as any others. |
| Does the medium client make the turns for the player? | Nothing is proposed yet. |
| Does the player choose the type of game when they connect? | Yes. |
| Should players have to log in? | No, not in the first version. A player gives a name and gets a random token for reconnecting. |
| Is each of the other parts its own package, as the GUI is? | Yes, and each is also a separate build module, so that a client cannot use the true maze by mistake. |
| Is there a sixth part for the messages between clients and the server? | Yes. It is a written specification in a text format such as JSON, so that a client in any language can follow it. |
| When can a game be replayed? | Only after it is finished, because a replay shows the true maze. |
| What kind of AI will play: hand-written logic, one that learns from many games, or a language model? | Nothing is proposed yet. |
| Are the difficulty levels separate programs? | No, they are one client with different settings. |
| Is the map that works things out, such as marking safe chambers, still wanted? | Nothing is proposed yet. None of the four clients has it. |
| Where do players connect from: the same computer, a home network, or the internet? | Nothing is proposed yet. |
| Can a replay step backward? | Yes. It starts over and runs quickly to the action before. |
| How does the random initializer check that a maze is winnable? | It is the check in `docs/design/03-initializers.md`, which still has no limit on how long it can take. |
| Who creates the game info, and who makes or checks the hash? | The program that reads the game file does both, because the random initializer is not given the direction or the points. |

## Later

These wait until the rules are settled.

| Question | Current Proposal |
|---|---|
| Which map version is built first? | Nothing is proposed yet. |
| What are the settings for an ordinary game? | Nothing is proposed yet. |
| What does the initializers document say about the seed and the random number generator? | The owner will come back to this at the end. The document says nothing about how many bits a seed has until then. |
| What is the architecture? | It is the one in the [design document](../docs/design.md), where each part not yet agreed is marked as a proposal. |
| How much freedom does the builder get over classes and code structure? | It is decided after the documents and the whole project are designed. |
| How is JSON read and written, and where are the library jars kept? | Use Jackson 2, because Java 16 has no JSON reader and Jackson 3 needs Java 17. The owner wants the jars kept in the repository, so that the internet is not needed. The details will be revisited later. |
| Which GUI library and build tool are used? | Nothing is proposed yet. |
| How is the repository checked before the build attempt? | A fresh Claude session reads only the repository and lists every question it would have to ask. Those gaps are filled first. |
| What does each kind of game show the player? | Nothing is proposed yet. It is decided only that this varies by game. The manual's lines on what the player can't see stay as they are for now. |
