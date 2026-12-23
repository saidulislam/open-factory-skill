# Open Factory

A single file skill for turning a verified engineering task into a repeatable workflow. It helps a coding agent keep the check that caught a realistic failure and record how the next run should use it.

## Install and use

1. Find the public `saidulislam/open-factory-skill` repository. Open `open-factory/SKILL.md` and save its raw contents as `SKILL.md`.
2. In your project root, put the file at `.claude/skills/open-factory/SKILL.md` for Claude Code or `.agents/skills/open-factory/SKILL.md` for Codex.
3. Open a new session from the project root. In Claude Code, invoke `/open-factory`. In Codex CLI, type `$` and select `open-factory` from the skill picker. Then give the agent a concrete task:

   > Review the grip in this fight. Replay the same inputs and camera on both builds. Show where the check catches a loose looking grip even when the geometry audit passes. Capture the verified procedure if we will repeat it.

A successful run returns the task outcome, the checks you ran and evidence from the passing case and the failure it catches, and the blueprint location if the work will recur. If the agent could only inspect part of the path, it should say which part.

## Configure it for your repository

Record the trigger, inputs, steps, owners, checks, evidence, and failure handling in your existing workflow file or release checklist. Replace the example with your real command, a fixture that represents the expected result, and the evidence the next person needs. Use your repository's task tracker, existing test runner, and release review.

Keep passwords, tokens, customer data, and spending, publishing, or release authority out of the skill and the blueprint. Use your project's credential store and approval path.

[Claude Code skill documentation](https://code.claude.com/docs/en/skills) · [Codex skill documentation](https://developers.openai.com/codex/skills)
