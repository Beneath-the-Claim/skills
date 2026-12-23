# Numbers, limits and scorecards

Read this when the user is choosing metrics, building a scorecard, or setting targets or limits. The eight moves in
`SKILL.md` still apply; this file adds the detail.

- **Draw the tree.** (The GQM tree, chapter 10: *holds*; State a four-part goal, then revise, chapter 10: *holds*.) The goal
  at the top says what is studied, why, which quality matters and for whom. Questions hang under it, measures under the
  questions, data sources under the measures. A number that hangs on no question goes.
- **Let the people who will be judged build it.** (The GQM workshop, chapter 10: *holds*; Let teams own the metrics, chapter
  1: *holds*.) An agent can draft the tree and find the data; only the people who own the result can agree to it.
- **Start with what nobody understands.** (Measure what you do not yet understand, chapter 10: *strengthens*.) The less of the
  code people wrote themselves, the less their gut feeling about it is worth.
- **Define the four delivery numbers once.** (One consistent scope for all four, chapter 1: *holds*; Lead time for changes,
  chapter 1: *holds*; Define failure from the user's side, chapter 1: *holds*.) Start the lead-time clock at the commit, so
  the wait for review shows. A failure is a user who cannot finish the job. A change that counts towards speed counts
  its outage too. Report a monthly average, never the latest reading (Never headline the latest reading, chapter 1:
  *holds*). Recoveries are few, so look back about four months for them and show the longest beside the average.
- **Count failures and rework per change and in total.** (Change failure rate, chapter 1: *bends*; Evitable Integration
  Issues per Iteration, chapter 5: *bends*.) A larger pile of changes hides the trend in either number alone.
- **Hand an agent the reason with the number.** (A metric cannot say what to do, chapter 10: *strengthens*.) Give it the goal
  and what must stay true, or it may repair only the number.
- **Turn a quality into figures before an agent builds it.** (Measuring makes quality requirements specific, chapter 7:
  *strengthens*.) "Fast" becomes a response time for a share of requests at a stated load.
- **After an incident, ask what would have warned you earlier, and add that.** (Use GQM in an incident postmortem, chapter 10:
  *strengthens*.) Write the response beside the alert, because whoever answers it may not know the code (Alerts and a
  runbook per metric, chapter 10: *strengthens*).
