---
description: In chat, link an ADR by its absolute file path, and say what a tracker item is the first time a message names its id.
applies: communication
---

# Make every reference openable and self-explaining

## The pattern

- **ADRs:** link them as an absolute file link, e.g.
  `[ADR 0012](/Users/james/repos/wall/docs/adr/0012-a-feed-is-a-base-plus-one-tile-topic.md)`, never a bare "ADR 0012".
- **Tracker items (beads, issues):** the first time a message names an id, say what
  it is: "wall-pm9cy (ADR 0025 still says proposed)", not "wall-pm9cy". Later
  mentions in the same message can use the id alone.

## Why

- James reads status messages away from the code, often on his phone or between
  other tasks. A bare number makes him go and look it up, and an absolute link
  opens with one click from any working directory, including worktrees.
- A message is read on its own. An id explained three messages ago is not
  explained in this one.

## When this came up

wall dispatcher session, 2026-12-16. My status messages cited "ADR 0025" and
bead ids without links or descriptions. James: "Always use an absolute file link
when mentioning ADRs in chat. Also always mention what a bead is the first time
you mention it in a message."

## When NOT to apply

- Commit messages, bead or issue text, and files pushed to GitHub: absolute local
  paths are meaningless there. Use the repo-relative path.
- An id the message is entirely about, already described in its first line.
