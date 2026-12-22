# Architecture rules as checks

Read this when the user is turning architecture rules into automated checks, or keeping an agent from weakening them.
The eight moves in `SKILL.md` still apply; this file adds the detail.

- **Choose which rules may stop the build.** (Do not use KPIs as targets, chapter 6: *strengthens*; Automate architecture
  governance in the build, chapter 8: *strengthens*.) A rule with one right answer stops the build: no cycles between
  packages, only the allowed dependencies, no secret in the code. A score that stands for something else only warns,
  because an agent will work on the score.
- **Allow no cycles between packages, and cap the older knots inside them.** (Zero cycles between namespaces or packages,
  chapter 9: *holds*; Prevent large cycles, break small ones early, chapter 4: *holds*; Cap the biggest cycle group at
  five, chapter 9: *holds*.) A small cycle has a natural place to cut; a large one may not. On an old system record
  today's cycles and stop them growing first.
- **Write the allowed dependencies down as a list a tool can read.** (Enforce the allowed dependencies, chapter 8:
  *strengthens*; Compare target with actual architecture, chapter 4: *bends*.) Compare every change with the list. When code
  and plan differ, judge both: sometimes the plan is the one to change (The code may beat the plan, chapter 4: *holds*).
- **Build the check yourself when no tool has it.** (Hand-rolled fitness functions, chapter 8: *strengthens*.) Comparing call
  logs with the allowed calls is a small script. Leave the full dependency model to an existing tool (Do not write your
  own metrics tool, chapter 9: *bends*).
- **Compare new answers with old ones when an implementation is replaced.** (Fidelity fitness function, chapter 8:
  *strengthens*.) Run both on the same real requests and have a person explain each difference before the switch.
- **Put a few checks of the whole system above the narrow ones.** (Broad base, few on top, context decides, chapter 2:
  *bends*; Atomic checks do not vouch for the whole, chapter 2: *strengthens*.) Walk the main user journeys on the real
  assembly, also while a new version goes live.
- **Run the check while the agent still has the work in hand.** (Validate where problems are introduced, chapter 5:
  *strengthens*; The private build, chapter 5: *strengthens*.) Each agent builds and tests in its own copy before it
  pushes, and the merged result is built again. Watch the time from push to answer (Time to Feedback, chapter 5:
  *strengthens*).
- **Retire a check that has caught nothing and that nobody would miss.** (Keep the set small, and prune, chapter 2:
  *bends*.) Plant its violation first: a check that no longer fires is broken, which is another problem.
