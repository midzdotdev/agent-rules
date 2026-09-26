---
description: Use an API client's own retry/rate-limit settings; never wrap it in custom retry or pacing code
applies: error-handling
---

# Configure the client's retries; don't write your own

## The pattern

When an SDK client already retries (AWS SDK, Stripe, Anthropic, Google), fix throttling and transient faults
through its settings, not app code:

```ts
new TextractClient({ maxAttempts: 5, retryMode: "adaptive" });
```

Not: a custom middleware, pacer, queue or retry loop around `client.send`.

## Why

- The vendor's retry already classifies throttling vs transient vs fatal errors, backs off, and (AWS adaptive
  mode) rate-limits the client after the first throttle. A bespoke layer duplicates that and drifts from it.
- Config is a few lines to review; custom pacing grew to ~30 lines plus a 90-line test that reached into SDK
  internals.
- Check the vendor's own guidance first: AWS recommends 5 attempts for Textract throttling.

## When this came up

receipt-tracker, 2026-09-26: Textract (1 TPS quota) throttled a 3-lane Import. An agent built a process-wide
pacing middleware plus an env setting. James: "I don't want to add custom retry logic when we're already
using aws' client." Replaced with `maxAttempts: 5, retryMode: "adaptive"`; measured on real Textract with
no lost records.

## When NOT to apply

- The client has no retry, or its retry can't express a hard contract (e.g. a legal/billing cap that must
  never be exceeded, even briefly) — then limit at the app level, and say why.
- Work that isn't one client call: a multi-step job's idempotent resume is app logic, not client retry.
