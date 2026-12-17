---
name: agent-rules
description: James's portable coding rules, preferences, and corrections log. Consult before any non-trivial coding task. Apply rules/always/ every session; for the task's topic check rules/scoped/ and the learnings listed below. When James redirects you on a generalisable preference, capture it per CONTRIBUTING.md.
---

# agent-rules

## Layout

- **`rules/always/`** — universal; apply every task.
- **`rules/scoped/`** — topic-specific; apply when topic matches.
- **`learnings/`** — corrections not yet promoted to rules; listed below with
  their topic. Apply when the topic matches.

## Always

- [Verify the current date programmatically](rules/always/date-verification.md)

## Scoped

- [`NODE_ENV` is not a deployment stage](rules/scoped/node-env.md)
- [Harness ↔ GitHub-agent process](rules/scoped/github-agent-process.md)

## Learnings

Not yet promoted to rules — apply when the topic matches.

- [Prefer early returns over nested conditionals](learnings/2026-06-20-early-returns.md) — *code-style*
- [Fix the code, don't comment it (pstack no-comments bar)](learnings/2026-12-17-no-comments-bar.md) — *code-style*
- [Always ship light + dark HTML artifacts, match system theme by default](learnings/2026-06-23-html-themes-match-system.md) — *html*
- [Clean up after yourself](learnings/2026-06-25-cleanup-artifacts.md) — *workflow*
- [Prove the subject exists before asserting on it](learnings/2026-07-27-assertions-that-cannot-fail.md) — *testing*
- [Configure the client's retries; don't write your own](learnings/2026-09-26-client-retry-config.md) — *error-handling*
- [Make every reference openable and self-explaining](learnings/2026-12-16-reference-ids-for-the-reader.md) — *communication*

## See also

These live at the repo root (one level above this skill), so use the repo links:

- Adding a learning or rule: [`CONTRIBUTING.md`](https://github.com/midzdotdev/agent-rules/blob/main/CONTRIBUTING.md)
- Changing how the repo itself works: [`AGENTS.md`](https://github.com/midzdotdev/agent-rules/blob/main/AGENTS.md)
