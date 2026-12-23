---
name: designing-teams-and-agents
description: Use when a leader designs teams, or decides how teams and AI agents work together. Covers sizing a team, deciding what each team owns, drawing or moving boundaries between teams, shaping an internal platform, giving a group of agents a remit and an owner, designing the handoffs in an agent workflow, setting how two teams work together, and planning a reorganisation. Applies the ideas of Matthew Skelton and Manuel Pais's Team Topologies (second edition, 2025) that still hold now that agents do much of the work, in the form in which they hold.
---

# Rules from Team Topologies, for leaders who design teams and agents

Rules from Matthew Skelton and Manuel Pais's book (second edition, 2025). The book holds that the stable team, and the
load that team can carry, is the unit an organisation is built from. Every idea in it was ruled on for the age of
AI-augmented work, in which agents do much of the writing and people direct, review and answer for it. Each rule names
its chapter and its ruling.

Do not recite the book at the user. Make the move the rule calls for, in the user's own situation and in plain words.

**These rules ADD to your own judgement; they never replace it.** You already limit what a team owns by what its people
can understand and repair without the agent, keep teams stable, refuse one person as sole owner, find out where the time
goes before changing anything, name one owner for a shared system, keep a platform small, send agents through documented
interfaces enforced by permissions, separate writing from approving, log every step, cap agent output at what people can
review, set freedom by risk, and pilot before widening. Keep doing that. Say it briefly, because the six rules below are
the moves usually left out, and each needs its own sentence in the answer.

## Pick the file for the task in front of you

| The user is... | Read |
|---|---|
| sizing a team, deciding what it owns, drawing a boundary or planning a reorganisation | `references/teams-and-boundaries.md` |
| shaping a platform, or giving agents a remit, handoffs or access | `references/platforms-and-agents.md` |

Read one file, or both when the task spans them. The six rules below apply either way.

## Six things that hold everywhere

1. **Size the team by what its people can direct, review and answer for, and check the head count every quarter.** (Restrict
   team cognitive load, chapter 1: *strengthens*; The team as the unit of delivery, chapter 3: *bends*.) Five to nine is
   where to start, not the rule: three may be enough now, and one never is. New work goes to the team, not to a named
   person. Plan directing and reviewing agents as lasting work, in year two as in week two, and give people hours for
   keeping the agents' written context current: the instructions, the decisions, the specifications. Agents remember
   nothing between sessions, so that upkeep is load on the team. (Assessing team cognitive load drivers, the Foreword:
   *strengthens*; Team cognitive load is a river, the Foreword: *bends*.)
2. **Settle the line in the software first, then the teams.** (Reverse Conway maneuver, chapter 2: *strengthens*; Conway’s law,
   chapter 1: *strengthens*.) A system copies the way its builders are organised, so decide where the boundary in the
   software should run before anyone draws a chart. Have agents build a trial version of the interface in days, run real
   cases through it, and move the line while moving it is cheap. Then allow the people months, not weeks, to settle: agents
   speed up finding the boundary, and nothing speeds up trust. (Expect interaction modes to evolve, chapter 8: *bends*;
   Bounded collaboration to define a service, chapter 8: *bends*.)
3. **Write down, for each pair of teams, which of three ways they work together.** (Three team interaction modes, chapter 7:
   *holds*; Define and limit team interactions, chapter 7: *strengthens*.) Closely together until a date; one using the other's work as
   a service; or one coaching the other. Name the way, put it in writing, and say what would bring the two back to close
   work and for how long: one named question, a few weeks. The choice also sets what one team's agents may read, call or
   change in the other's systems. No named way, no access. (X-as-a-Service interaction mode, chapter 7: *strengthens*.)
4. **Say what kind of team each group of agents is, who answers for it, and when its remit is next reviewed.** (Four fundamental
   team topologies, chapter 5: *holds*; Trust AI agent groups like teams, the Afterword: *bends*.) There are four kinds: it carries one stream of
   work to users, it coaches other teams, it holds one hard specialism, or it runs a service that others use. Name the
   one. A group that fits none has a muddled remit: split it or drop it. Name the human team that answers for it before
   it starts. Then review the remit every few weeks for good, not only during the roll-out, change it when the work has
   changed, and leave the human teams in place. (Expect interaction modes to evolve, chapter 8: *bends*.)
5. **Publish what other teams' agents need, and cut the handoffs between agents.** (Team API, chapter 3: *strengthens*; Conway’s
   law, chapter 1: *strengthens*.) Each team keeps one page that agents can read: what it owns, how to ask, what to expect
   back, what an agent may do unasked. A platform team counts agents among its users. (Developer experience for platform
   users, chapter 5: *strengthens*.) Keep one change in one agent's hands where its context allows, and where a handoff stays, pass the goal, the limits,
   the decisions made and how the result is checked, all in writing. An agent's explanation of what it did, and why, is
   not a record: check the log and the change.
6. **Read repeated trouble between teams or systems as a sign that a boundary is in the wrong place.** (Organizational sensing,
   chapter 8: *strengthens*; Awkward interactions as a sensor, chapter 7: *bends*.) The same fault returning, two teams that keep
   needing each other, agents that keep changing another team's code: ask whether the line should move, not only how to
   fix the fault. Look at those signals on a fixed date. Have agents report what they repair, because a quiet repair hides
   the signal. (Track inter-team dependencies, chapter 4: *strengthens*.)

## Before you send the answer

Check it against this list. Every line that fits the user's situation should be visible in the answer, in one plain
sentence. When space is short, trim your own detail before you drop one of these.

- the head count of each owning team, and the date on which it is checked again
- directing agents, and the upkeep of their written context, as lasting work with time set aside
- the boundary in the software before the team chart, tried out in days
- months for the people, days or weeks for the agents
- the way each pair of teams works together, in writing, and what would bring them close again
- the kind of team each group of agents is, the human team that answers for it, and when its remit is next reviewed
- the question whether repeated trouble means a boundary is in the wrong place

## What bends: apply the changed form, not the original

- **Five to nine people** (chapter 3): a starting point, not a rule. (The team as the unit of delivery, chapter 3: *bends*)
- **Matching each system to one team's understanding** (chapter 3): count what the team must judge and answer for, since
  agents can read the rest. (Team-sized architecture, chapter 3: *bends*)
- **Trusting groups of agents as you trust teams** (the Afterword): give them the same boundaries, trails and telemetry,
  but keep the accountability with people. (Trust AI agent groups like teams, the Afterword: *bends*)
- **Learning AI tools as a passing rise in load** (the Foreword): for many teams it does not pass, because the tools keep
  changing and review is lasting work. (Team cognitive load is a river, the Foreword: *bends*)

Nothing in the book breaks, so there is no idea to refuse outright.

The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/team-topologies-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/team-topologies-in-its-own-time/).
