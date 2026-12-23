# Sizing teams, deciding what they own, drawing boundaries, reorganising

Detail for rules 1, 2, 3, 5 and 6 of `SKILL.md`. Apply the six rules there first.

## A load check to repeat every quarter

Ask each person in the team, privately, the same questions each time, and compare with last quarter:

- Could we repair every system we own if the agent were unavailable?
- Do I understand the changes I approved last month?
- How much of my week went on directing and reviewing agents?
- What would we hand over first?

One bad quarter with a known cause is acceptable; two falling quarters mean the team gives something up. A survey score
is a reason to talk, not a measurement: no scale yet says when a team is overloaded. (Assessing team cognitive load
drivers, the Foreword: *strengthens*; Restrict team cognitive load, chapter 1: *strengthens*.)

## What a team owns

- **Every part of the system has exactly one owning team.** Agents can change any part of anything, so shared
  ownership now decays faster. Call it stewardship: a duty of care, not a territory. (Single-team ownership as
  stewardship, chapter 3: *strengthens*.)
- **Keep the team together and bring the work to it.** What lets a team judge an agent's output is knowledge built over
  months, and the agent keeps none of it. (Long-lived teams; flow the work, chapter 3: *strengthens*.)
- **Judge a domain by how hard it is to answer for**, not by how long it takes to code. (Heuristics for assigning
  domains, chapter 3: *bends*; Judge load by relative domain complexity, chapter 3: *bends*.)
- **The team that builds it runs it.** No separate team to receive what agents wrote. (No hand-off teams: build and run,
  chapter 5: *strengthens*.)

## Where to draw a boundary

- **Look for the natural seams first:** business area, regulation, rate of change, risk, and who uses it. (Fracture
  planes, chapter 6: *holds*; Business-domain bounded context fracture plane, chapter 6: *strengthens*.)
- **Risk and regulation count for more now,** because they decide how much freedom agents may have on each side of the
  line. (Risk fracture plane, chapter 6: *strengthens*; Regulatory compliance fracture plane, chapter 6:
  *strengthens*.)
- **Shape the teams for the system you want, then let agents help move the code.** Decide the target
  boundary, then the teams, then move the code; a chart drawn to match the code you already have is a description, not a
  design. (Reverse Conway maneuver, chapter 2: *strengthens*.)
- **Do not split teams by component.** It turns every change into a queue between teams, and into a handoff between their
  agents. (Naive Conway breeds component teams, chapter 2: *strengthens*.)

## Before a reorganisation

- Ask which change in the software it is meant to bring about. If nobody can say, do not start. (Reorganizations that
  ignore Conway's law, chapter 2: *holds*.)
- Prefer one boundary moved because of a repeated signal over a new chart for everyone. The design keeps changing; there is
  no final chart. (Continuous evolution, no fixed target model, the Foreword: *strengthens*.)
- Publish the few rules by which teams are formed, sized and changed, so that the next change needs no reorganisation.
  (Design the design rules, chapter 8: *strengthens*.)
- Say in writing why the new shape exists. Agents work from written intent, and so do new people. (Clearly articulated
  intent and purpose, the Afterword: *strengthens*.)
