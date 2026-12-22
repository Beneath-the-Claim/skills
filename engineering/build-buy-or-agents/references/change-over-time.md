# When a part changes kind, or its design stops fitting

Read this when a design strains, a part may have changed kind, or an old system is to be modernised. The rules in
`SKILL.md` still apply; this file adds the detail.

## Read the signals

- **New rules piling up in a dull part: ask whether they earn money.** (Growing complexity: core or accidental,
  chapter 11: *strengthens*.) If they do, the part is becoming core: bring it in-house and give it a richer design. If
  they do not, remove them; agents add options at almost no cost, and people maintain every one.
- **A ready-made product appears for something you built: price moving to it.** (Subdomain types change over time,
  chapter 11: *strengthens*.) Core work turns generic sooner when rivals and vendors use agents too.
- **Read the measures together, as a trend for one project.** (Design pain signals a changed subdomain, chapter 11:
  *bends*.) More duplicated blocks, fewer moved lines (less tidying) and more new warnings; add review time and
  repeated defects. One bad month is noise. A trend is a question for the business experts, not a verdict on the
  agents.
- **Do not wait for the agents to struggle.** (Design pain signals a changed subdomain, chapter 11: *bends*.) The
  strongest models show the least strain in poor code.
- **The ugliest component is no longer a reliable sign of the core.** (Spotting core subdomains in existing systems,
  chapter 13: *bends*.) Careless use of agents makes ugly code anywhere. Ask what would hurt the business most.

## Change the design

- **Change the kind first, then sourcing, staffing and pattern, in that order, and date the new entry.** (Sourcing and
  staffing follow type changes, chapter 11: *bends*.)
- **Fix the worst mismatch between value and design first.** (Fix the most painful mismatches first, chapter 13:
  *holds*.) That is usually core work written as plain procedures.
- **Clean up widely, redesign selectively.** (Choose where to invest in modernization, chapter 13: *bends*.) Agents
  can do routine clean-up behind good tests; redesign still draws on the few people who know the business.
- **Think big, start small.** (Think big, start small, chapter 13: *bends*.) Rewriting a small, well-tested part whole
  is now reasonable. For a large system the risk was never the typing: it is unrecorded behaviour and one big
  switch-over.
- **Replace an old system function by function, and stop adding features to it.** (Strangler pattern, chapter 13:
  *holds*.) Each switch-over needs a person who checks it and answers for it.
- **Write down why, not only what.** (Domain knowledge can be lost, chapter 11: *strengthens*.) An agent can describe
  old code; the reason behind a rule has to come from people, and code written by agents may never have had anyone who
  knew it.
