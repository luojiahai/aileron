---
"aileron": patch
---

Fix four gaps in `/scope` found in review. A scope file no longer pulls a bug fix into the Feature playbook, so the bug is still reproduced first. The delegate's kickoff now carries the scope file's stop conditions as an override of worker.md, so a delegate stops instead of choosing. In a repo with no tests, `/scope` recommends a test file that uses the language's built-in runner instead of manual checks. Each round of questions ends with one line that accepts every recommendation.
