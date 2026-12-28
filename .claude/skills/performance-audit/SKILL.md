---
name: performance-audit
description: Measured performance audit of existing code, queries or a service. Finds what is slow, costly or will break as data and load grow, and reports it ordered by gain against effort. Use when the user asks for a performance, optimization or scalability review, or why something is slow. Reports only. To clean up the efficiency of a diff, use /simplify instead.
---

# Performance Audit

Report first. Change the project's code only when the user asks for it after reading the report.

## Measure

- State the load you assume (rows, users, requests, device) and where it comes from: the docs,
  the limits in the code, the user. Measure at that load and at a smaller and a larger one, so
  growth shows.
- Work on a scratch copy outside the repository, with generated data. Run the project's own
  queries and code, not a rewritten version of them.
- Try every fix on the scratch copy: measure again and check that the result is unchanged. A fix
  that looks obvious can change nothing, such as an index the query planner does not use.
- What you could not measure is "likely", with the measurement that would settle it.

## Look Beyond Slow Code

- **Limits**: what does the user see when a page size, cap or timeout is reached? Missing rows or
  a total over the first page only is a wrong result, and it comes before anything slow.
- **Work nobody asked for**: timers, polling, logs and retries. Count them over a year.
- **Known trade-offs**: read the project's decision and known-issue notes first. A documented
  choice is a finding only when the measurement contradicts its reason.

## Report

Answer in the reply; write a file only when the user asks for one.

- Order findings by gain against effort. Each one has the place (`file:line`), the measured value
  at the stated load, the fix with its value after, and what the fix costs or risks.
- Give no number you did not measure. If a fix trades away correctness, durability or
  readability, say so.
- Name in one line what you measured and found fast enough, so that nobody optimizes it.
- If nothing is worth changing, say that. Do not fill the list.
