---
description: Reviews a diff/change or the full repository for Clean Code and SOLID quality only. Returns a 0-10 score and ranked HIGH/MEDIUM/LOW/TRIVIAL findings, or approves at 10/10. Does not review bugs or behavior. Use after an implementation round, on a full repo, or in the clean-solid review loop.
mode: subagent
model: openrouter/google/gemini-4-neon
variant: medium
permission:
  read: allow
  glob: allow
  grep: allow
  bash: allow
  edit: deny
  task: deny
---
