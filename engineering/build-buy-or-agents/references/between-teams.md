# Sharing, translating, duplicating and splitting

Read this when teams share, translate or duplicate, or when the user thinks of splitting a system. The rules in
`SKILL.md` still apply; this file adds the detail. For finding the terms and drawing the boundaries themselves, use a
domain-driven design skill; for how strongly parts depend on each other, Khononov's own `modularity` plugin.

## Pick how two teams connect

Start from how well they work together, not from the technology (Integration patterns by team collaboration, chapter
4: *bends*):

| The teams... | Do this |
|---|---|
| talk often and agree easily | share a small model, or change both sides together |
| have a supplier and a customer | publish a stable contract, versioned apart from the supplier's internals |
| depend on a messy or foreign model | translate it at your own edge |
| cannot agree, and the work is not core | keep a copy each, on record |

- **Share as little as possible.** (Shared kernel: a small overlapping model, chapter 4: *strengthens*.) An agent
  working for one team can change shared code without knowing what the others rely on. Run every team's integration
  tests on each change to it.
- **Translate a foreign model before agents see much of it.** (Anticorruption layer, chapter 4: *strengthens*.) They
  imitate the names they find. Start with a module; a separate service is one more thing to run (Anticorruption layer
  as standalone service, chapter 14: *bends*).
- **Publish an interface smaller than the internals.** (Open-host service, chapter 4: *strengthens*.) Agents change
  internals often, and each break needs review and release on the other side.

## Record a duplicate

For each copy write: what it does, which team owns it, why the teams did not share, the date, and what would end the
arrangement. (Separate ways: duplicate instead of collaborate, chapter 4: *bends*.)

- **Tell the agents where the other copy is**, so that a fix in one raises the question for the other. Clones tend to
  stay once they are in.
- **End it when the part becomes core.** (When separate ways is acceptable, chapter 11: *bends*.) Then one team owns
  it and the other becomes its customer.
- **Keep copies whose meanings differ.** (Several simple models, each for one task, chapter 3: *strengthens*.) The
  same word for two needs is two models, not a duplicate.

## Before any split

- **A plan for the live data and the contracts, or no split.** (Start with wide bounded context boundaries, chapter
  10: *holds*.) The plan names who moves the data, in what order code and data change, how to go back, and which teams
  must change their side. Check the order by hand: an agent can fill new columns before the code that writes them
  changes, which loses data silently.
- **Expect the code to be the short part.** (Reasons to extract a finer-grained context, chapter 3: *bends*.) A new
  team is a weaker reason than it was, since a small group with agents covers more. Separate scaling and separate
  release rhythms still count.
- **Changes that keep crossing a boundary mean the boundary is wrong.** (Changes that cut across bounded contexts,
  chapter 10: *bends*.) Merge or move it before adding services.
