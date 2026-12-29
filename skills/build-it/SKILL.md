---
name: build-it
description: Turn a broad idea (new project, feature, or change) into a clear plan through rounds of multiple-choice questions, then build it unattended in reviewed slices.
disable-model-invocation: true
---

# Build It

The user brings an idea. Ask until it is unambiguous, then build all of it while the user is **away**: from the first slice to the final report, decide everything yourself.

## 1. Ask

Explore the codebase first, if there is one, so you only ask what it cannot answer.

Ask in rounds, using the harness's multiple-choice question tool (`AskUserQuestion` in Claude Code, or its equivalent). Each question offers concrete options, your recommendation first, and room for the user's own answer. Without such a tool, write numbered questions with lettered options and wait for the reply.

- Each round holds only the few questions that can be answered now. Build the next round from the answers; the number of rounds and questions follows from what is still open.
- Cover scope and what is out of it, behaviour, edge cases, data, look and feel, tech choices, and how to tell it works, wherever they apply.
- Settle anything that would stop you later: credentials, paid services, destructive changes, permissions.

When no open question would change what gets built, summarise the decisions and ask one last question: build it, or change something? Move on once the user picks build.

## 2. Slice

Write a plan file in a temporary directory outside the repo: the goal, every decision numbered, the check commands (tests, typecheck, lint), and the build slices.

A **build slice** is a piece that can be built and checked on its own. For each one, record the decisions it delivers, the files it owns, and the slices it depends on. Every decision belongs to a slice.

Group the slices into **waves**. Slices share a wave when none depends on another and their files do not overlap. Prefer parallel. Put shared groundwork (scaffolding, dependencies, shared types, config) in an earlier wave.

Show the user the waves briefly and start building without waiting.

## 3. Build

Run the waves in order. Start one subagent per slice, all slices of a wave at once, and wait for every report. Keep the prompt short:

```
Read <plan path>. Build only slice <n>: <name>. Edit only the files it owns.
1. Implement it and run the checks that cover it.
2. Start one subagent to review it, and wait for its report: "Read <plan path>. Review slice <n> in <files> for bugs and mismatches with the plan. Report findings only, change nothing."
3. Apply the findings that hold up and rerun the checks.
Nobody is available to answer questions: decide yourself. Leave all changes uncommitted.
Report: what changed, check results, findings you did not apply, anything later slices must know.
```

If subagents cannot start their own subagents, start the reviewer yourself and pass its findings back to the slice's subagent.

After a wave with more than one slice, start one new subagent to check that the slices fit together:

```
Read <plan path>. Slices <n, m, ...> were built in parallel. Check that they are consistent with each other: interfaces, data shapes, naming, duplicated code, behaviour. Fix what is inconsistent, then run all the checks.
Nobody is available to answer questions: decide yourself. Leave all changes uncommitted.
Report: what you fixed, check results, anything left.
```

Add what later slices must know to the plan file before the next wave.

If a slice or consistency check fails, retry once with a new subagent, giving it the failure report. If it fails again, skip the slices that depend on it and finish the rest.

## 4. Finish

Run all the checks yourself and compare the result with the plan, decision by decision. Fix gaps with one more slice, once.

Then report briefly: what was built, check results, decisions you made while the user was away, and anything failed or missing.

Leave the work uncommitted on the current branch. Commit, branch, merge, push and release belong to the user.
