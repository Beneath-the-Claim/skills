# Making agent work flow, stop and show

Detail for the rules in `SKILL.md`. Apply those first.

## When there is a pile, or an error that ran for days

1. Stop producing. Find everything the fault touched, sent or not, and put it right.
2. Ask what let it through, never who missed it. (Most problems are system problems: *strengthens*.)
3. Make the wrong action impossible where you can: a run that cannot start on an old table beats a line that says "check the
   table". (Poka-yoke: mistake-proofing devices: *strengthens*.)
4. Restart at the pace of the people who judge. Time some real reviews first. (Takt time paces the flow: *holds*.)
5. Shrink the waiting pile step by step; each cut shows the next weakness. (Lower the water level of inventory:
   *strengthens*; The purpose of kanban is eliminating kanban: *holds*.)

## Stop conditions worth writing down

- an input is older than its date, missing, or contradicts another
- the same step has failed twice
- the case is outside what the instructions describe
- the result differs from the last hundred in a way nobody predicted
- the next step has no room

For each: what the agent leaves behind, whom it calls, and what may continue meanwhile.

## Several agents in a row

Errors multiply along a chain. Check between the steps before you remove the buffers, and have each step check what comes in
before it builds on it. (Do not plunge into one-piece flow: *strengthens*.) A chain that waits for one weekly review is
still a batch. (Beware of fake flow: *holds*.)

## Going to look

Read one whole run from start to finish each week, and stand where the result is used. A summary is one more report.
(Genchi genbutsu: go and see: *strengthens*; The Ohno circle: *bends*.) Five plausible causes from an assistant are five
things to test at the work. (Five whys grounded at the gemba: *strengthens*.)
