---
"aileron": minor
---

Sync with pstack at ab87fbc. Adds `/reframe`, which teaches the expert words for what you are building and rewrites your description with them, and `/no-prose`, which turns enforceable rules in agent-facing docs into checks and prunes the rest by blinded ablation. The Eval playbook now scales to the change and adds preregistration, control arms, ablation, repeat trials, deterministic grading before the judge, and swapped-order pairwise judging. `/statechart` also compiles a Lean 4 proof into a lemma flowchart and proof tree, and runs on native Windows. The `sonnet` panel seat in arena, interrogate, and the arena judge pool now runs at `xhigh`. Rerun `/setup-aileron` to move an older models file to `# defaults: 2`.
