# Structure, debt, and repair or replacement

Read this when the user is judging a debt or maintainability score, or choosing between refactoring and replacing a
system. The eight moves in `SKILL.md` still apply; this file adds the detail.

- **Split the debt in two.** (Implementation debt versus architecture debt, chapter 4: *strengthens*.) Long methods and
  empty catch blocks can go to agents in passing. Tangled dependencies and duplicated responsibilities need people to decide
  first.
- **Ask who and what produced the score.** (Compare MMI scores only with care, chapter 4: *holds*; Good components can hide
  bad packages, chapter 9: *holds*.) Another tool or reviewer gives another number, and a good average can hide the
  one part that hurts.
- **Ask what the index cannot see.** (Measuring alone misses architecture debt, chapter 4: *holds*; What static code analysis
  cannot show, chapter 7: *holds*.) No count tells you whether the structure is the one you meant to build, or how the
  system behaves under load.
- **Price both ways out on one slice.** (Two ways out: refactor or replace, chapter 4: *holds*; The Modularity Maturity Index,
  chapter 4: *bends*.) Pick a slice that changes often, and measure money, review hours, days and faults found
  afterwards. Reported agent-led rewrites that went well stood on a very strong test suite, so without one the first
  spending is on tests that record today's behaviour, with a person who knows the business confirming that each result
  is the intended one.
- **Look for circles before you divide a system among owners, teams or agents.** (Zero cycles between namespaces or
  packages, chapter 9: *holds*.) Two parts that need each other cannot be understood or changed one at a time. Give both
  to one owner, or break the circle first.
- **Start where complex code changes often.** (Hotspots: complex files that change often, chapter 9: *holds*; Change frequency
  and churn show instability, chapter 9: *bends*.) Compare a file's churn with its neighbours, because agents raise it
  everywhere.
- **Stop it getting worse first, then tighten as fast as people can review.** (Legacy code: stop the bleeding first, chapter 9:
  *bends*; Alternate expansion with architecture improvement, chapter 4: *strengthens*.) If building goes faster, the turn
  to repair the structure comes round sooner.
- **Say which numbers should move before you move the architecture.** (Change architecture through metric-backed experiments,
  chapter 6: *holds*.) Write them down with a date, and compare with a part that did not change.
