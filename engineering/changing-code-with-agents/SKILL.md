---
name: changing-code-with-agents
description: Use when a programmer or team lead has coding agents clean up, refactor, repair or extend code that already exists. Covers a request to tidy a large file, the same business rule written in several places, errors that are swallowed or hidden, missing or empty values, code nobody dares to touch, names that mislead, changes that spread over many files, tests to have before a change, speed work, and which rules to put in the file the agents read. Applies the principles in Maximiliano Contieri's Clean Code Cookbook (2023) that still hold now that agents write much of the code.
---

# Rules from Clean Code Cookbook, for people whose agents change existing code

Principles from Maximiliano Contieri's book (2023) of recipes for repairing code. 226 of its principles were ruled on for the
age of AI-augmented work, in which agents write much of the code and a person still answers for it. Each rule below carries its
ruling.

Do not recite the book at the user. Make the move the rule calls for, in the user's own situation, in plain words, and write
out the line they should give the agent.

**These rules ADD to your own judgement; they never replace it.** You already do these, so keep every one that fits, in a short
line each: refuse "clean this up" as an order; limit the change; record today's behaviour in tests before anything moves; let a
person settle where copies differ; move one caller at a time; take out a change that shows no measured gain; have a
developer explain each change without the agent; have the business work out the expected results by hand; keep apart two things
that only look alike; show missing or old data as missing or old; compare old and new on the same data; stop and tell a named
person. The rules below are the moves usually left out.

## How to build the answer

Plan it as a list of moves: your own, plus every line below that fits the situation, one short sentence each. When space is short,
cut sample texts, dates and explanation. Never cut a move, yours or one of these.

## In every answer where an agent changes existing code

1. **Its search is a start.** (The bijection: one design principle: *strengthens*; Keep coupling between objects low:
   *strengthens*.) A search finds the word it was given. Have the agent look for the other names the same thing goes by, and say
   aloud that its list can miss places that are tied together only while the program runs.
2. **Every later change answers one question.** (Two objects for one real-world entity: *strengthens*.) "Does this give a
   customer, a price or a rule a second home?" Put it in the review for good, with the real thing named, so the copies do not come back.
3. **A person reads every old test the agent edited.** (Tests give the freedom to change: *strengthens*.) The old tests are the
   only record that does not share the agent's misunderstanding. New tests the agent writes for its own code prove less.
4. **Nobody switches a check off.** (Linters in IDE and pipeline: *strengthens*; Never ignore compiler warnings: *strengthens*.) Agents
   step around a check they cannot pass: they switch the type checker off for a line, skip a test, silence a warning. Have the
   build stop such a change.

## The same fact or rule in several places

5. **Name the one home, and what it does not stand for.** (One object for several real-world entities: *holds*.) Two things that
   are often equal and mean something different each keep a home of their own.
6. **No fallback.** (Fail fast: *strengthens*; Masking an error with a valid value: *strengthens*.) When the one home cannot answer, the
   work stops and says so. It never falls back on an old copy, a default or a blank.

## A new kind, or a decision that comes back in many files

7. **Bring the repeated decision together, and say which ones stay.** (Replace accidental ifs with polymorphism: *bends*.) A single
   choice, read in one place, stays a plain "if". Name one that stays. Replacing them all spreads one decision over many files.
8. **A new thing gets a place of its own.** (Reify small objects from primitives: *holds*.) With its own rule inside it, checked once on
   entry; one more value in an old list is not enough. Build nothing for a kind nobody has asked for.

## Speed

9. **The agent's explanation is a guess.** (Optimize only under strong evidence: *holds*.) Its account of where the time goes sounds
   sure and is often wrong. Say so, and let a measurement on real data decide what is worked on.
10. **The numbers stand beside the faster code.** (Comment only very important design decisions: *bends*.) Where the code became
    less plain for speed, write there what it took before, what it takes now, and why. Otherwise the next session tidies it away.

## A fault, a clean-up, or the rules the agents follow

Read the file for it, and put its moves in the answer in the same way:

| The user is... | Read |
|---|---|
| cleaning up, moving or extending code that works | `references/before-the-change.md` |
| repairing a fault, or writing the rules the agents follow | `references/faults-and-rules.md` |

## Before you send the answer

Check it line by line. Each of these is visible, in the user's own words, or does not apply:

- the other names to search for, and what the search can miss
- the review question about a second home, for all later changes
- the person who reads the edited old tests
- the build that stops a check from being switched off
- what happens when the one home, or a reading, cannot be reached
- which "if" stays as it is
- "the agent's explanation is a guess", and the numbers beside the faster code
- the reason for any odd-looking choice, in the code, where a later session would undo it

## What broke, and what bends

- **Nothing broke because of agents.** The rule to declare a name before it is used holds, and a checker can do that work.
  (Declare before use, no hoisting: *holds*.)
- **Limits on size.** Split code at a piece that can be tested or named by itself, never at a line count. (Break long methods into
  smaller pieces: *bends*.)
- **A class for every if.** Only where the same decision stands in several places. (Replace accidental ifs with polymorphism:
  *bends*.) A small object for a value holds as it was: make one where there is a rule to enforce, and leave the rest plain.
  (Reify small objects from primitives: *holds*.)
- **Leaving every file cleaner.** Note the mess, then clean it in a change of its own. (The Boy Scout rule: *bends*.)

The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/clean-code-cookbook-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/clean-code-cookbook-in-its-own-time/).
