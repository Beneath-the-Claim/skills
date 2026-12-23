---
name: ordering-designs-from-agents
description: Use when someone who leads software work is about to order a design or a change from a coding agent, or has to judge one that an agent (or a person) has proposed. Covers connecting to another company's system, splitting a program into services, retries and queues, copies of data that can go stale, plug-ins and patterns added in advance, changes nobody can follow, and decisions whose reason was lost. Applies the ideas in Kristian Köhler's Software Architecture and Design (2025) that still hold now that agents write much of the code.
---

# Rules from Software Architecture and Design, for ordering or judging a design

Ideas from Kristian Köhler's handbook (2025). Every idea in it was ruled on for the age of AI-augmented work, in which agents write
much of the code and a person still answers for it. Each rule below carries its ruling.

Do not recite patterns at the user, and do not lecture on them. Make the move the rule calls for, in the user's own situation, in plain words.

**These rules ADD to your own judgement; they never replace it.** You already do these, so keep every one that fits: start from the
problem the user has today; ask of each part what it solves, what it costs to run and what happens if it waits; build for the second real
case; ask whether a repeated order is recognised; set how old a stored value may get; keep the other company's format in one place; rehearse
an upgrade on a copy and test the way back; have a decision written down before the code; cap what waits for review; start with a small share.

## How to build the answer

Write it as short lines, one move a line: your own moves first, then each rule below that fits, in ONE sentence. If space runs out,
shorten the sentences and drop the sample speech. Never drop a move.

## The rules

1. **Order the known solution by its name.** (Design patterns: proven, named solutions: *strengthens*.) An agent carries out a name almost to the
   letter, so put the right one in the order, with the problem it must solve here and the case in which it must be left out. Give the
   user the sentence to send. `references/known-solutions.md` has the names.
2. **Tell the failure as a story of steps.** (Retry risks: idempotence, load, transactions: *strengthens*.) For whatever crosses a line between two
   systems: sent, saved, reply lost, sent again. Say what exists twice at the end, and who would notice.
3. **Give up early, and stop knocking.** (Timeout values: set, coordinate and test: *strengthens*; Circuit breaker: stop calling what fails: *holds*.) Set one limit for
   the whole wait, longer pauses between tries, and a point at which the program stops calling the other side for a while.
4. **When the line is cut: refuse, or answer from old data.** (CAP theorem: consistency or availability: *holds*.) There is no third choice. Name, for
   each piece of data the user mentions, which of the two it must be, and the person in the business who decides.
5. **Put a version in the agreement itself.** (Version every interface: *holds*.) Each message says which form it uses; old and new run side by
   side until a stated date. That goes for what the user's own system offers to others as well.
6. **Turn the rule into a check that fails.** (Closed and open layers: keep layering enforced: *strengthens*; Check the core's imports for violations: *strengthens*.) A line in a document
   does not hold an agent. Name one rule about the structure ("only this part may touch the address table") and have the build stop when it is broken.
7. **Write down what you decided NOT to do.** (Record decisions with their reasons: *strengthens*; Revalidate and adapt architecture decisions: *strengthens*.) The next session will propose it
   again. Record the refused option, the reason, and the fact that would reopen it, in the file agents read when they start.
8. **Send back what the approver cannot follow.** (Code is read more than written: *strengthens*; Boy Scout rule: leave code better: *bends*.) The agent rewrites it until that person can
   say what it does. One change, one purpose: tidying and moving code never travel with a change in what the program does.

## Before you send the answer

Each of these is visible in it, in the user's own words, or does not apply: an order that names the solution; one failure told step by step; a limit
on the whole wait; refuse or old data, with who decides; a version and an end date; a check that stops the build; the refused option on record; what goes
back to be rewritten.

## What broke, and what bends

- **Nothing broke because of agents.** Networks still fail, and two companies still change on different days.
- **Leaving room for a second case in advance.** Agents make the later change cheap, so add the opening when the second case is real.
  (Open-closed principle: extend, do not modify: *bends*; Factory method: separate creation from use: *bends*.)
- **Cutting functions as short as possible.** Divide a step where a person has to check it. (Small functions: extract method: *bends*.)
- **Tidying whatever you touch.** Do it in a change of its own. (Boy Scout rule: leave code better: *bends*.)
- **One team for one service.** A team with agents may answer for more services; each still needs one named owner. (One service: one
  capability, own data, team: *bends*.)

The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/software-architecture-and-design-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/software-architecture-and-design-in-its-own-time/).
