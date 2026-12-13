---
name: scope
description: "Interview the user about a coding task in an existing codebase, then write a scope file that /aileron builds from. Use for /scope."
disable-model-invocation: true
---

Interview me about this task until its scope is settled, then write a scope file. Don't implement anything.

**Find the facts yourself.** Before the first round, send an `Explore` subagent for three things. It finds 1 or 2 places in this repo that already do something like this task, which become the precedent. It lists the files the change likely touches. It names the existing tests and the command that runs them. Ask me only what the code can't answer: behavior, scope, and tradeoffs. A question that depends on what the subagent finds waits for its report. Ask the rest now.

**Ask in rounds.** Each round, ask every open question whose answer doesn't depend on another open question. Number them, and give your recommended answer to each:

```
**Q1. <title>.** <the question and its options>
Recommended: <answer>
```

End the round with "Reply yes to accept every recommendation, or name the numbers you'd change." Wait for my answers. Then ask the next round with the questions they unblocked.

**Recommend the smallest change.** Reuse the precedent's shape. Recommend a new type, layer, or abstraction only when an acceptance criterion can't be met without it. For every edge case or extension you raise, offer "not doing, goes in Non-goals" as an option. Recommend it unless leaving the case out breaks the goal. Recommend one automated test per acceptance criterion. If the repo has no tests, recommend a test file that uses the language's built-in test runner. Recommend a manual check only for a criterion no test can reach.

**Stop when the contract is settled.** That means the goal, acceptance criteria with how to verify each, non-goals, and a diff outline. Don't ask about details the precedent already answers. Show me the diff outline and the budget, and wait for my confirmation.

Once I confirm, fill in [template.md](template.md) and write it to the path I named, or to `tasks/<slug>.md`. Keep only the decisions that change code. Then give me the next command: `/aileron implement <path>`.
