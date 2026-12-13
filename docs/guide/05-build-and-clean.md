# Build the change and clean the diff

The build playbooks share one discipline. Say what you observed, and let the playbook demand the evidence. This page shows what to put in the prompt for each common build task, then the cleanup habit that keeps diffs reviewable.

## Prompt each build playbook with what you know

A bug prompt states the symptom and asks for a reproduction first:

```text
/aileron this command emits two records after a retry. repro first, then fix and verify.
```

A feature prompt states the behavior and what must not change:

```text
/aileron add a --json flag. text output stays byte-identical. verify both forms.
```

A refactoring prompt pins behavior before structure moves:

```text
/aileron move parsing into one module, zero behavior change. record the current output first and prove it's unchanged after.
```

A perf prompt states the measurement, not an impression:

```text
/aileron startup takes 1.8s on this fixture. trace it, fix the measured cause, show me before and after.
```

Each of these routes to its playbook ([Bug fix](../../skills/aileron/playbooks/bug-fix.md), [Feature](../../skills/aileron/playbooks/feature.md), [Refactoring](../../skills/aileron/playbooks/refactoring.md), [Perf issue](../../skills/aileron/playbooks/perf-issue.md)), and the playbook supplies the steps you didn't type: reproduce before fixing, name the data shape before implementing, pin behavior before restructuring, profile before optimizing.

For sustained improvement of one number, there's the [Hillclimb playbook](../../skills/aileron/playbooks/hillclimb.md). Give it the metric, a target, and a floor on attempts, and it loops one hypothesis at a time with a frozen measurement harness. It keeps wins and reverts everything else.

Both perf playbooks run [`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md) on their numbers. Perf issue vets its baseline and every number after it, and Hillclimb vets its harness before freezing it. [Verify and ship](./06-verify-and-ship.md#vet-a-measured-number-with-benchmark-checklist) shows when to type it yourself.

Sometimes you want the cause before any fix. For a live symptom, such as a leak, an idle CPU spin, or a visual glitch, the [Runtime forensics playbook](../../skills/aileron/playbooks/runtime-forensics.md) instruments the running process. For a profile you already captured, the [Trace forensics playbook](../../skills/aileron/playbooks/trace-forensics.md) reads the artifact and maps the hot frame to source. Both return a diagnosis, not a fix:

```text
/aileron here's a cpuprofile from the slow startup. tell me where the time goes and which source lines own it. no fix yet.
```

## Scope, build, and review a change to existing code

In existing code, an oversized diff usually comes from scope that nobody wrote down. This flow settles the scope first. You make the calls at five checkpoints, and the agent does the rest.

1. Run [`/scope`](../../skills/scope/SKILL.md) in the repo and describe the change in a sentence or two:

   ```text
   /scope add retry with backoff to the webhook sender.
   ```

   Before it asks anything, the agent finds the precedent, the files the change touches, and the test command.
2. **Checkpoint 1.** Answer the rounds of questions. Reply `yes` to accept every recommendation, or name the numbers you'd change. Put each edge case you don't need in Non-goals.
3. **Checkpoint 2.** Confirm the diff outline and the budget. Cut scope here, where a cut costs one sentence. The agent then writes `tasks/<slug>.md`. Read its Precedent, Non-goals, and Tests sections, and edit the file if one is wrong.
4. Start a new session and build from the file. The new session keeps the ideas you rejected in the interview out of the build.

   ```text
   /aileron implement tasks/webhook-retry.md
   ```

   `/aileron` treats the file as the contract. It still picks the playbook the task needs, so a bug gets a reproduction first. It follows the precedent instead of running `/architect` or `/arena`. It builds only the diff outline and writes only the tests the file lists.
5. **Checkpoint 3.** Answer a stop if one comes. The build stops and asks when it needs a file outside the outline, a new dependency, or a public API change. It also stops when an acceptance criterion can't be met as written. Answer it, or edit the scope file and run the build again.
6. Review the diff before you read the code:
   - Compare the diff with the scope file. Check `git diff --stat` against the budget, and check the touched files against the outline.
   - Run Claude Code's built-in `simplify` command to catch missed reuse and extra layers.
   - For a risky change, or one you won't read line by line, run `/interrogate review this pr`. [Break it with `/interrogate`](./04-design.md#break-it-with-interrogate) explains what it proves. For a small diff, Claude Code's built-in `code-review` command is enough.
7. **Checkpoint 4.** Read the result in this order: the evidence for each acceptance criterion, the diff size against the budget, the review findings, and then the code. Merge, or reply with what to change.
8. **Checkpoint 5.** When you correct the same mistake in two tasks, run [`/correct`](../../skills/correct/SKILL.md) to turn the correction into a check.

Skip `/scope` for a typo or a one-line config change. For a large change, scope one slice at a time, with one scope file and one PR per slice. The `tasks/` folder stays untracked, and `/aileron` keeps it out of its commits. Add the folder to `.gitignore`, or commit the scope files if you want a record of what you agreed.

## Write the failing test first with `/tdd`

When a bug has a cheap local test path, the whole prompt can be two words:

```text
/tdd implement
```

In context, that's enough. [`/tdd`](../../skills/tdd/SKILL.md) writes the smallest test that fails for the intended reason, then the fix, then reruns the test. If a test would need broad harness setup or brittle mocks, the skill says so and uses the closest executable check instead. Don't force a test where a real command is stronger evidence.

## Let the TypeScript rules load themselves

[`typescript-best-practices`](../../skills/typescript-best-practices/SKILL.md) has no slash command in your workflow. It loads whenever the agent touches a `.ts` or `.tsx` file and turns the type-system principles into concrete rules: discriminated unions, `unknown` at boundaries, exhaustive variants, schema-derived types.

## Clean before you commit

The [Opening a PR playbook](../../skills/aileron/playbooks/opening-a-pr.md) runs [`/unslop`](../../skills/unslop/SKILL.md) on the diff's prose and [`/no-comments`](../../skills/no-comments/SKILL.md) on its comments before each commit, and `/aileron` applies `/unslop` to the PR description and commit bodies. If the diff still feels padded, ask for the rest in plain words: remove unsupported guards, dead compatibility paths, and unrelated edits.

For prose, `/unslop` takes a target and any extra rules you have:

```text
/unslop the readme changes, no emdashes
```

You'll develop your own shorthand. The skill reads intent fine from terse prompts like `unslop that, tighten it`.

## Strip the comments with `/no-comments`

Comments need their own pass, and not from the agent that wrote them. An author defends its comments the way you'd defend yours. So before review, hand them to fresh eyes:

```text
/no-comments the diff
```

[`/no-comments`](../../skills/no-comments/SKILL.md) spawns [Comment Sicko](../../agents/comment-sicko.md), a read-only reviewer with a short keep list: license headers, doc comments on a public API, links that explain what code can't, behavior forced by an external dependency you can't reshape. Everything else goes. A surprise in your own code gets no such pass. The comment comes back as a refactor flag, and `/no-comments` fixes the flags it accepts at the root cause. When a comment claims a constraint, "do not remove", the skill offers to encode the claim as a type, test, or lint. Either way, the comment comes out.

The division of labor is worth keeping straight. `/unslop` cleans slop out of prose, in the diff and around it, and `/no-comments` hands the comments to a reviewer who didn't write them.

**Pitfall:** cleanup is not optional polish. A diff with narrating comments and defensive dead weight reads as unfinished to reviewers, and the extra code is where the next bug hides. If the diff feels padded, say `unslop it, then no-comments` before you commit, not after review calls it out.

Next: [Verify and ship](./06-verify-and-ship.md).
