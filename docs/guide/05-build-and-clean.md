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

Settle the scope before the build. You decide at five checkpoints and run the review commands in step 6.

1. Run [`/scope`](../../skills/scope/SKILL.md) in the repo and describe the change in a sentence or two:

   ```text
   /scope add retry with backoff to the webhook sender.
   ```

   The agent sends a subagent to find the precedent, the files the change likely touches, and the test command. Questions that depend on what the subagent finds wait for its report.
2. **Checkpoint 1.** Answer the rounds of questions. Reply `yes` to accept every recommendation, or name the numbers you'd change. For each edge case you don't need, accept the Non-goals option.
3. **Checkpoint 2.** Confirm the diff outline and the Budget. If you want less scope, say so before you confirm. The agent then writes the scope file to the path you named, or to `tasks/<slug>.md`, and prints the command to run next. Read the file's Precedent, Non-goals, and Tests sections. If one is wrong, edit the file.
4. Start a new session, so the build sees the scope file and not the interview. Run the command the agent printed, for example:

   ```text
   /aileron implement tasks/webhook-retry.md
   ```

   `/aileron` treats the file as the contract and still picks the playbook the task needs, so a bug gets a reproduction first. The Precedent replaces `/architect` and `/arena`. The build covers only the diff outline and the tests the file lists. At the end, `/aileron` opens a PR.
5. **Checkpoint 3.** If the agent stops to ask, answer it. You can also edit the scope file and run the command again in a new session. The agent stops on each condition in the file's "Stop and ask if" section, and before it goes over the Budget. By default, the conditions are a file outside the diff outline, a new dependency, a public API change, and an acceptance criterion that can't be met as written.
6. Check the PR against the scope file and run the review commands before you read the code line by line:
   - Run `gh pr diff <pr> --stat`. Compare the files with the diff outline, and the line count with the Budget.
   - On the PR's branch, run Claude Code's `simplify` command. It applies its fixes, so commit and push them, then check the diff size again.
   - For a risky change, or one you won't read line by line, run `/interrogate review this pr`. [Break it with `/interrogate`](./04-design.md#break-it-with-interrogate) explains what it proves. For a small diff, run Claude Code's `code-review` command with the PR number.
7. **Checkpoint 4.** Read the PR in this order: its Verification section against each acceptance criterion, the diff size against the Budget, the review findings, and then the code. If a criterion has no evidence, ask for it. Merge the PR, or reply with what to change.
8. **Checkpoint 5.** When you correct the same mistake twice, run [`/correct`](../../skills/correct/SKILL.md) and name the mistake. It fixes the mistake at the highest level that works: the architecture, then a type or a lint, then a test, with docs last.

Skip `/scope` for a typo or a one-line config change. For a large change, scope one slice at a time, with one scope file and one PR per slice. `/scope` doesn't commit the scope file. If you want a record of what you agreed, commit the file. Otherwise, add `tasks/` to `.gitignore`.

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
