---
name: local-code-review
version: 3.5.2
description: Review local Git changes and return evidence-backed P0/P1/P2 code-review findings.
---

# local-code-review

Compatibility entrypoint for the v2 name. It reviews local Git changes by
delegating to `review-core`.

When the user asks to review local changes, run `review-core` on the local
change and return its report. Everything else — scope, severity, evidence,
the decision and the safety guarantees — is `review-core`'s and is not
restated here.

Requires `review-core`. If it is not available, stop: run no review,
write nothing to GitHub, and install nothing yourself. Tell the user to add
it with `npx skills add amirbena/code-review-skills --skill review-core`
(`npx skills update --discover` also works but adds every other Skill), then
ask again.
