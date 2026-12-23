---
name: open-factory
description: Reuse a proven workflow across projects or agents, capture a repeatable workflow after demonstrating the right result, repair a recurring missed verification step, or compare agents on the same task with Open Factory Spec. Handle one-off work directly.
---

# Reuse proven workflows

Treat the user's plain-language objective as enough to start. The agent owns drafting, testing, and maintaining the blueprint. Ask the user about the desired outcome only when an unresolved decision requires their judgment.

1. **Look for a fit.** Check the project's existing instructions, task workflow, and verification commands first. Reuse a suitable workflow at its existing entry point. If the issue is a bug or a missed check, fix it where the work already runs. Handle a one-off directly and verify its result there.
2. **Prove the result before capturing the method.** For new work, iterate on the real task until the outcome matches the user's stated criteria or their feedback. Run the relevant checks. Capture the method if it will recur, needs a reliable handoff, or will be shared across projects or compared across agents. For work that requires the user's judgment, capture the accepted result after that judgment is available.
3. **Write the smallest useful blueprint.** In the project's existing workflow location, record the trigger, input, steps and owners, observable checks, evidence to return, and what happens on failure. Preserve the checks that distinguish success from a plausible-looking output. Use a short project checklist when humans or agents can use it directly. Use the project's pinned Open Factory Spec and validate against its schemas when a compatible runner, cross-repo reuse, or benchmark needs the portable format.
4. **Verify reuse.** Walk the blueprint through a representative case via the normal entry point. Confirm the checks can catch the target failure and the next agent has enough evidence to continue. For a model or workflow comparison, keep the starting revision, task, and acceptance checks fixed. Record pass or fail separately from time, rework, and founder interventions. Report any part you could only inspect rather than run.

Use the host project's permissions, release gates, and credential boundaries. A blueprint describes work and never grants authority. Use the repository's existing task tracker, test runner, and approval path.

**Routing examples.** Reuse a proven fresh-install-to-first-saved-item check when onboarding changes. Capture a procedure after a verified release when another agent will repeat it. Fix a one-time dashboard typo using the existing checks. For a series of approved short videos, capture the repeatable preflight and render checks, then judge each new clip against its own brief.
