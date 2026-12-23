---
name: preparing-work-for-agents
description: Use when someone who leads or orders software work is about to hand it to coding agents, or has to judge what came back. Covers a long specification nobody has tried out, a date worked out from lines of code, green tests that say nothing about the right answer, wishes that change halfway, repairs that treat the symptom, and an old system people are afraid to touch or want to replace. Applies the ideas in Hitesh Mohapatra and Amiya Kumar Rath's Fundamentals of Software Engineering (second edition, 2025) that still hold now that agents write much of the code.
---

# Rules from Fundamentals of Software Engineering, for work you hand to agents

Ideas from a university textbook by Hitesh Mohapatra and Amiya Kumar Rath (second edition, 2025). Every idea in it was ruled on for the
age of AI-augmented work, in which agents write much of the code and a person still answers for it. Each rule below carries its ruling.

Do not teach the textbook to the user. Make the move the rule calls for, in the user's own situation, in plain words.

**These rules ADD to your own judgement; they never replace it.** You already do these, so keep every one that fits: say yes to a small
first part and no to the whole; refuse a date drawn from lines of code and give a range from measured work; sit with the people who will use
it and go through old, awkward jobs; have the right answers worked out by hand before the build, by someone other than the agent; start testing
where money or private data can go wrong; run old and new side by side; keep each fact in one place; have the agent look for what already
exists, list its questions before it builds, and read the reasons behind earlier choices; name one person who approves; say who repairs it
next year; count the hours for checking.

## How to build the answer

Write it as short lines, one move a line: your own moves first, in no more than a third of the answer, then each rule below that fits, in ONE
sentence that holds the whole move. If space runs out, shorten the sentences and drop the sample speech. Never drop a move.

## The rules

1. **Put everything you know into every order.** (User involvement from the beginning: *strengthens*; Requirement analysis: elicit, analyze, record: *strengthens*.) An agent seldom asks and
   remembers nothing. The aim, the people who will use it and their work, and the limits go along with every request, also when it is for one small step.
2. **Ask the users what can go.** (User involvement from the beginning: *strengthens*; Software prototyping: when and which kind: *strengthens*.) Their views serve to make the work simpler: which form, step or
   double entry should the new system leave out? Show them two or three screens they can click before any document is final.
3. **Cut the work into steps one person can check.** (Phased development life cycle (SDLC): *bends*; Quality gates between stages: *strengthens*.) What a person can check sets the size, never what the agents can produce. What fails goes back
   and is put right before the next step starts. Plan dates for the rounds and hours for the checking.
4. **Write the specification a piece at a time, and correct it.** (Software requirements specification (SRS): *bends*; Control changes through one process: *strengthens*.) When a finished step shows that the text was wrong, the text is
   changed that same day. A new wish changes the text first, with what it touches and which wish gives way, and then the program.
5. **Settle what is right before there is code, and let a person hold the tests against it.** (Early test planning across the life cycle: *strengthens*; Decision table, decision tree, structured English: *strengthens*.) The business
   fills in the right answer for every combination, the awkward ones first; `references/tables-and-lists.md` has a table to copy. Afterwards somebody who did not write the code reads the agent's tests beside the request.
6. **Choose an old part for its record, not for the typing it saves.** (Software reuse: more than code: *bends*; Reuse savings: count the costs: *strengthens*.) Ask what exists, how long it has run and what was reported wrong and corrected in that
   time. Put it in front of the agent, and test it again in its new place.
7. **Read a running system before you change it, and leave the reasons behind.** (Reverse engineering: *strengthens*; Documentation for users and programmers: *strengthens*.) An agent reads it, changes nothing and writes its rules in plain words,
   which the people who know the business correct. Why it is built this way goes in a note that every agent gets at the start of every session.
8. **Each fact in one place, and what matters most set apart.** (Data normalization: three normal forms: *holds*; Modularity: well-defined, independent components: *strengthens*; Debugging with assertions and execution history: *strengthens*.) Have the agent search for the
   second copy. Give the part that must not go wrong one narrow way in, so that a change elsewhere cannot alter it, and write into it what must always be true.
9. **Repair by method.** (Debugging process: six steps: *strengthens*; Learn from the defect records: *strengthens*; Retest after correction (regression testing): *strengthens*.) First a test that fails because of the fault, then the repair, then every test again, then a search for
   the same mistake in other places. Write down in which step it got in: the wish, the design, the code or the tests. Four in one step means that step needs a check.
10. **Trust what somebody can explain, and count what the machine lets through.** (Black-box models are hard to trust: *bends*; AI takes over routine work: *bends*; Human validation in critical areas: *holds*.) Nothing goes live until one of your own people can say in
   their own words how it reaches its answer. A machine reviewer is an extra pair of eyes: people keep reading what could hurt most, and you go on counting what it missed.

## Before you send the answer

Each of these is visible in it, in the user's own words, or does not apply: the whole aim in every order; what can go; steps the size of one person's check; the text corrected; the
right answers first, and a person who holds the tests against them; the old part's record; the old rules and the reasons written down; the important part set apart; the failing test
before the repair; somebody who can explain it, and the count of what slipped through.

## What broke, and what bends

- **Going through the steps once.** Agents rewrite quickly, and they do better when failures are sent back. (Waterfall model: limited iteration as strength: *breaks*.)
- **Months and staff counted from lines of code.** (COCOMO: basic and intermediate models: *breaks*; Putnam's SLIM: effort spread over time: *breaks*.) Estimate from what is asked for and from your own recent work.
- **The complete specification, once and for all.** Write it a part at a time and keep it true. (Software requirements specification (SRS): *bends*.)
- **Reuse to save typing.** Choose the old part because it has been proved. (Software reuse: more than code: *bends*.)
- **Coverage as the measure of good testing.** It shows what no test has touched. (White-box testing: statement, branch, path coverage: *bends*.)

The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/fundamentals-of-software-engineering-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/fundamentals-of-software-engineering-in-its-own-time/).
