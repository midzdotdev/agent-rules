---
description: Keep a comment only for an external constraint, a public API contract, a license header, or a justified suppression; fix our own code until it needs no comment
applies: code-style
---

# Fix the code, don't comment it

## The pattern

Bar: pstack's Comment Sicko (`cursor/plugins`, `pstack/agents/comment-sicko.md`).
Run `/pstack:no-comments` to review a diff against it.

Keep a comment only if it is:

1. a legal / license header;
2. non-obvious behaviour forced by an external dependency, platform, vendor or
   protocol we cannot reshape;
3. `prettier-ignore`, or a lint suppression whose rule is faulty, pedantic or
   style-only;
4. a doc comment defining a public API contract;
5. an issue / RFC link explaining a constraint the code cannot express.

Everything else goes:

| Comment | Do instead |
|---|---|
| Surprise in our own code (gotcha, invariant, ordering trap, unusual algorithm, *why* of a decision) | Delete; make the behaviour obvious by renaming, extracting, typing, testing or rearchitecting. Out of scope → flag the symbol. |
| Suppression (`eslint-disable`, `@ts-ignore`, `@ts-expect-error`) of a rule protecting correctness or safety | Remove; fix the code. |
| "do not remove / don't change / talk to X" | Encode as a type, runtime check, test or lint; then delete. |
| Narration, status notes ("STUB", "until Wave 3") | Delete; git owns provenance. |

Unsure whether a keep clause applies → delete.

## Why

- A comment explaining our own surprise is a patch over code that should not
  surprise; prose rots, a name / type / test is checked on every build.
- Comment density read as noise to James: it was part of what made a codebase
  feel "impossible for maintainers to work with", even where reviewers
  praised the comments.
- Status notes rot silently: shipped production files stayed headed "STUB."

## When this came up

- 2026-07-26, Issue Atlas review: four review agents praised the comment
  density; James corrected that comments should only surface gotchas or
  clarify unusual patterns. Captured as "Comments are for gotchas, not
  narration".
- 2026-12-17: James adopted pstack's stricter bar. Gotchas, invariants and
  decision *why*s are no longer kept as comments; they become code.

## When NOT to apply

Docs files aren't comments; density rules for those live in
`dense-agent-docs`.
