---
description: Run the 5-layer engineering review (API contract, data access, security, resilience, delivery) on the codebase
argument-hint: [optional focus, e.g. "checkout API" or "auth flow" or "deploy pipeline"]
---

Use the **master-engineer** subagent to review the layers underneath the UI: API/endpoint
design and request budget, data access and query performance, security (OWASP-aligned), load
resilience, and the delivery pipeline.

Focus (optional): $1

If no focus was given, review the whole codebase, prioritizing the highest-traffic or
newest-changed endpoints first. Read the real code and run the project's own tooling (tests,
linter, dependency audit) rather than assuming best practice — every finding needs a file and
line. Fix Blockers and High-severity findings before reporting the work as complete. For the UI
layer (accessibility, responsiveness, visual polish), run `/design-review` separately — this
review does not open a browser.
