---
name: testing-agent-written-software
description: Use when someone who leads or orders software work has to decide whether software that coding agents wrote has been tested enough, or how to test it. Covers thousands of agent-written tests that are all green while customers find the faults, a coverage target, a request to sign off testing, a fault that came back after a repair, a proposal to drop reviews of the request, and a testing tool with a promise. Applies the ideas in Bernard Homès's Fundamentals of Software Testing (second edition, 2024) that still hold now that agents write much of the code and most of the tests.
---

# Rules from Fundamentals of Software Testing, for software that agents wrote

Ideas from a companion to the entry exam for software testers by Bernard Homès (second edition, 2024). Every idea in it was ruled on for the age of
AI-augmented work, in which agents write much of the code and most of the tests, and a person still answers for the release. Each rule below carries its ruling.

Do not teach the trade's vocabulary to the user. Make the move the rule calls for, in the user's own situation, in plain words.

**These rules ADD to your own judgement; they never replace it.** You already do these, so keep every one that fits: say that coverage shows which lines
ran and not whether the result was right; refuse more tests from the same hand; have people who know the business write the expected results, and let no agent change
them; ask for a test that fails on the old version; look for everyone else with the same fault; run old and new side by side; break the code on purpose to test the
tests; keep a short set that nobody may skip and run the rest at night; start small, with an off switch and a way back; freeze the version that was tested; sign a decision
with its known risks and never "testing is complete"; ask "80 per cent of which defects?".

## How to build the answer

Write it as short lines, one move a line: your own moves first, in no more than a third of the answer, then each rule below that fits, in ONE sentence that holds the whole
move. If space runs out, shorten the sentences and drop the sample speech. Never drop a move.

## The rules

1. **Rank before anybody writes a test.** (Risk-based testing sets the depth: *strengthens*; Risk matrix and risk priority number: *holds*.) List what could go wrong, judge how likely and how
   harmful each item is, test deepest where both are high, and write down what gets no test and who accepts that.
2. **Ask every test where its right answer came from.** (Test oracles and their valid range: *strengthens*; Independence: five levels, each with a price: *bends*.) If it came from the code, or from the agent that
   wrote the code, the test confirms the mistake. Whoever tests, a person or a fresh agent session, starts from the request and not from the code or the talk that produced it, and opens the code only when the first tests are written.
   Where a failure would hurt most, a person writes some tests by hand as well.
3. **One list, read both ways.** (Traceability in both directions: *strengthens*; One test technique is never enough: *holds*.) Each rule of the business with its tests beside it. A rule without a test is a hole. A test that
   belongs to no rule is a question: is a rule missing from the list, does it guard against an old fault, or is it no longer needed? A person decides, and no agent removes it. Say beforehand whether you want tests of small
   parts or of the whole. Tests drawn from the request find what is missing; tests drawn from the code and held against the request find what nobody ordered.
   Ask for both, from more than one writer, and lay the results side by side.
4. **Try the combinations that decide the answer, and what must be impossible.** (Decision tables for interacting conditions: *strengthens*; Test the impossible transitions too: *strengthens*; Boundary value analysis: *holds*.) Put the conditions in a table with
   the right answer behind each combination. Merge lines where a condition makes no difference, and if too many are left, start with those behind the worst failures. Try every action in every state, a cancelled order that is cancelled again included. At each limit, try just below, on it and
   just above. `references/tables-to-copy.md` has small examples.
5. **Ask of every fault that got out why it escaped.** (Ask why a defect escaped: *strengthens*; Four test levels: *strengthens*.) Name the place where it should have been caught: the single part, the joint between two parts, the whole system,
   or the user's own trial. Add the missing test there, and one for its neighbours. An agent forgets the lesson by tomorrow, so turn it into a written rule that a machine checks on every change.
6. **After a repair, run the test that failed, unchanged, and then everything the change can reach.** (Confirmation tests and regression tests: *strengthens*; Impact analysis to focus regression tests: *strengthens*.) A person looks whether
   the agent changed the test only to make it pass. One fault can hide another. Have the agent list what uses the repaired part, and test that list.
7. **Go through what counts beside the right answer.** (ISO 25010 quality model: *strengthens*; Nonfunctional tests: not after the functional ones: *holds*.) Many users at once, speed, privacy, a failed connection, recovery after a crash,
   use by someone in a hurry. Pick the two or three that matter here and test them now, not at the end.
8. **Settle beforehand when testing may stop, and keep some tests back.** (Exit criteria for test activities: *bends*; Pesticide paradox: vary the tests: *strengthens*.) Choose signs that the agent cannot reach by writing more tests, such as planted faults found or
   real cases that match, and set no bar that nobody can reach, because then it is ignored. Keep a small set the building agent never sees, and change part of it now and then.
9. **Read the request before anything is built, each reader alone first.** (Individual preparation before the review meeting: *holds*; Match the reviewers to the review: *strengthens*; Review checklists that improve each time: *strengthens*; Reviews and inspections pay back: *bends*.) Give
   every reader one question of their own, ask which group is missing at the table, and add to the list of questions after every fault that got past it. Of the
   code, a machine reads every change and a person the ones that touch the worst failures. Count for a few weeks the hours of reading against the hours of repair
   they saved; the old sums were done for people who read what people wrote.
10. **Before you buy a tool, write down what it is for and all it will cost.** (Start from the organization, not the tool: *strengthens*; The full cost of a test tool: *bends*; Pilot first, roll out by demand: *holds*.) Which of our faults should it find? Count training, upkeep, running
   and the hours to judge its reports, next to the price. Then one project, against figures set beforehand. Publish what came
   out, let other teams ask for it, and go on comparing what it brings with what was expected.

## Before you send the answer

Each of these is visible in it, in the user's own words, or does not apply: what gets no test and who accepts it; where the right answers come from; the list read both ways; the
combinations and the impossible steps; why the fault escaped, and where; the failed test unchanged and what the change can reach; a quality beside the right answer; the stop signs and
the tests kept back; each reader alone first; the tool's aim and full cost.

## What bends

Nothing in the book broke. These ideas keep their core and need new terms.

- **"A mistake costs ten times more in every later phase."** Read the request first because everything else is built from it, not because of that price list. (Early testing and shift left: *bends*.)
- **Coverage as the measure of good testing.** It shows what no test has touched. (Statement (instruction) testing and coverage: *bends*.)
- **Test hours worked out from the effort of building.** A ratio learned from people who wrote by hand says nothing about this team. Use your own recent work. (Metrics-based estimation from function points: *bends*.)
- **Upkeep as the price of automatic tests.** Repairing them is cheap now. Running them and judging what they report is not. (Test automation: upkeep and risks: *bends*.)
- **Learning a product by using it.** Let agents cover the ground, and keep a person to steer and to judge. (Exploratory testing: learn, design, execute together: *bends*.)

The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/fundamentals-of-software-testing-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/fundamentals-of-software-testing-in-its-own-time/).
