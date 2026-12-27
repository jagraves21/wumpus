# Wumpus

A grid-based variant of Hunt the Wumpus. The project is in its design phase, and there is no code yet. The language is Java. Every component is planned with the project owner before anything is written, so don't add code or a build setup until that is done.

## Where Things Are

- `docs/decisions.md` is the decision log. Read it before starting work.
- `docs/manual.md` holds the rules, written for the player in the style of an old NES game manual. Stay inside the fantasy (no "each game", settings, points, clues, omens, or shapes such as "rectangle" and "square"), and keep every rule exact. Call each space in the maze a chamber, not a room. Keep programming and implementation details out of it, such as which things can share a chamber. Keep the Supmuw mostly a secret: give rumors about it, but never explain how it behaves.
- `docs/design.md` holds the architecture, for developers. It is a draft, and the parts not yet agreed are marked as proposals.
- `docs/design/` holds one file per component, where that component is designed and discussed in detail.

## Conventions

- When the project owner makes or changes a decision, add it to `docs/decisions.md` in the same change, and update the manual or design document to match.
- Record only what the owner decided under Decided. Your own proposals go under Open.
- The game should be production quality and follow best programming practices and design patterns.
- Everything outside `CLAUDE.md` and `.claude/` is written for people. Don't put anything they need to know only in those files.
- Use the Oxford comma and American spellings in everything you write, including docs, code, comments, commit messages, and pull requests.
- In Markdown files, put phrases that stand alone in title case: section titles, table headings, labels, and list items or table cells that are not full sentences. If a phrase is too long to read easily that way, make it a full sentence, in sentence case and ending with a period. Within a table column, use all title case phrases or all sentences, never a mix.
- Keep scratch notes and drafts out of the repository.

## Commands

None yet. Add the build, test, and lint commands here once the build is set up.
