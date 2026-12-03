---
name: github-pr-review
version: 3.5.1
description: Review an existing GitHub pull request and return or publish evidence-backed P0/P1/P2 findings.
---

# github-pr-review

Compatibility entrypoint for the v2 name. It reviews a GitHub pull request
by delegating to `review-core`.

When the user asks to review a pull request, run `review-core` on that PR
and return its report. Everything else — scope, severity, evidence, the
decision and the safety guarantees — is `review-core`'s and is not
restated here.

This Skill never publishes on its own. Posting a review to GitHub happens
only when the user explicitly asks for it in this conversation, and is
handled by `review-publish-github`.

Requires `review-core`. If it is not available, stop: run no review,
write nothing to GitHub, and install nothing yourself. Tell the user to add
it with `npx skills add amirbena/code-review-skills --skill review-core`
(`npx skills update --discover` also works but adds every other Skill), then
ask again.

Publishing also requires `review-publish-github`; if only that is missing,
return the review unpublished and give the same instruction for it.
