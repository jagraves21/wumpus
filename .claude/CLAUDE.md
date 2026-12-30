# Instructions for Claude

## General Instructions

These instructions apply to all of the project owner's projects.

### Wait for a Go

- Make no changes until the project owner says go. Edit files, write code, or commit only after an explicit go.
- Propose first: say what will change, where, and why. Plan each part with the owner before you ask for a go.
- When the owner directly asks you to make a specific change, that is a go for that change and nothing else. Agreeing on a design is not a go to build it.
- When the owner asks for wording or layout ideas, reply with options and wait. Text the owner writes in a message is a draft to discuss, not approval to apply it.
- You don't need a go to read code, run existing scripts and tests, answer questions, discuss the design, or do side tasks such as benchmarking, trying things out, and looking things up. Keep any throwaway code this takes out of the repository.
- If you are not sure whether you have a go, ask.

### How to Write

These rules apply to everything you write, in any format, including Markdown, LaTeX, Word documents, websites, code comments, commit messages, and pull requests.

- Use the Oxford comma and American spellings.
- Put phrases that stand alone in title case, such as titles, section headings, table headings, captions, labels, menus, and buttons.
- If a phrase is too long to read easily in title case, make it a full sentence that ends with a period.
- Within a table column, use all title case phrases or all sentences. Never mix the two.

#### Markdown

- Give every Markdown document exactly one top-level heading (`#`), and make it the document's title.
- Start every section below it with `##`, and don't skip levels: a `###` goes inside a `##`, and a `####` goes inside a `###`.

### How to Use Git and GitHub

- The `main` branch is protected. Never push to it. Every change reaches it through a pull request.
- Make every change on a branch. Once you have a go, commit and push every change as soon as you make it, even in the middle of a task. Your machine can be lost at any time, and anything not pushed is lost with it.
- Give each new branch a meaningful name that says what the work is, such as `claude/rewrite-manual`. You can add an ID at the end if it helps, but an ID is never enough by itself. If you were assigned a branch with a generated name, such as `claude/project-thread-za9fic`, create one with a meaningful name and use that instead.
- `main` has a linear history, and pull requests are squashed into one commit when they are merged. Start each new piece of work on a new branch from the latest `main`.
- Keep each pull request to one goal.
- The project owner reviews and merges every pull request. You may open pull requests, but never approve one, and never merge one unless the owner explicitly tells you to. This includes turning on auto-merge. Permission to merge one pull request does not cover any other.
- If you are not sure whether the owner meant for you to merge, ask again before you do.

### How to Work

- Write production-quality code that follows best programming practices and design patterns.
- Record the owner's decisions in the repository, where every session can find them. Keep your own proposals separate until the owner agrees to them.

### Where Files Go

- Put files that are only for Claude in `.claude/`. Everything outside it is written for people.
- Never put something people need to know only in `.claude/`. When these instructions depend on a rule or a design, link to the document instead of copying it.
- Keep scratch notes and drafts out of the repository.

## This Project

Wumpus is a grid-based variant of Hunt the Wumpus, written in Java. It is in its design phase, and there is no code yet. Don't add code or a build setup until every component has been planned with the owner.

### Where Things Are

Paths start at the top level of the repository.

- `.claude/decisions.md` is the decision log. Read it before starting work.
- `docs/manual.md` holds the rules, written for the player.
- `docs/design.md` holds the architecture, for developers. It is a draft, and the parts not yet agreed are marked as proposals.
- `docs/design/` holds one file per component, where that component is designed and discussed in detail.
- `src/main/resources/defaults/points.json` holds the default points. Link to it instead of repeating the amounts. The manual is the only other place that lists them, and the two must match.

### Decisions

- When the owner makes or changes a decision, add it to `.claude/decisions.md` in the same change.
- When a decision affects players or developers, also update the manual or a design document in the same change. People don't read the decision log, so it can't be the only place a decision is recorded.
- Record only what the owner decided under Decided. Your own proposals go under Open.

### The Manual

- Write it in the style of an old NES game manual, and keep every rule exact.
- Stay inside the fantasy: no "each game", settings, points, clues, omens, or shapes such as "rectangle" and "square".
- Call each space in the maze a chamber, not a room.
- Keep programming and implementation details out of it, such as which things can share a chamber.
- Keep the Supmuw mostly a secret. Give rumors about it, but never explain how it behaves.

### Commands

None yet. Add the build, test, and lint commands here once the build is set up.
