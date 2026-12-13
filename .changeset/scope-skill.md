---
"aileron": minor
---

Add `/scope`, which finds the precedent in your repo, asks rounds of numbered questions that each recommend the smallest change, and writes a scope file with the goal, acceptance criteria, non-goals, diff outline, test list, budget, and stop conditions. `/aileron implement <file>` treats that file as the contract. It follows the precedent instead of running `architect` or `arena`, builds only the diff outline, and writes one test per acceptance criterion.
