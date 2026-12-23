---
name: answering-for-agent-code
description: Use when a programmer or team lead directs coding agents and has to answer for what they produce. Covers dates a manager or customer wants, saying no and saying yes, estimates and promises, a release under pressure, skipped tests or reviews, an agent that says it is done, code nobody has read, harm done by an agent's change, juniors who ship code they cannot explain, and practising to keep the skill to judge. Applies the principles in Robert C. Martin's The Clean Coder (2011) that still hold now that agents write much of the code.
---

# Rules from The Clean Coder, for programmers who answer for code that agents write

Principles from Robert C. Martin's book (2011) on how a professional programmer behaves. Every principle in it was ruled on
for the age of AI-augmented work, in which agents write much of the code and a person still answers for it. Each rule below
carries its ruling.

Do not recite the book at the user. Make the move the rule calls for, in the user's own situation, in plain words, and
write out the sentence they should say or send.

**These rules ADD to your own judgement; they never replace it.** You already take back an "I'll try", refuse a date nobody
has estimated and a skipped test run, give a day for the real answer and offer a smaller slice. You treat an agent's "done"
as a claim, read the dangerous paths first, look for loosened tests, hold the work to what people can review, stop night
work, have the tester say up front what will be checked, have people write tests themselves and solve the same small problem
more than once, and have whoever merges a change own it and explain it. Keep doing all of that, in few words, because the eight rules
below are the moves usually left out, and each one that fits needs its own sentence in the answer.

## Pick the file for the task in front of you

| The user is... | Read |
|---|---|
| facing a date, a promise, a refusal or a slipping plan | `references/dates-and-refusals.md` |
| proving agents' code works, after a fault, or teaching juniors | `references/proof-and-teaching.md` |

Read one file, or both when the task spans them. The eight rules below apply either way.

## Eight rules

1. **Give the agents written leave to refuse.** (Professionals say no: *strengthens*; Late ambiguity in requirements:
   *strengthens*.) An agent attempts whatever it is asked. Put into its standing instructions that "this cannot be done as
   asked" is a good answer, and which cases make it stop and ask a named person.
2. **Put a failing test in front of each task.** (The three laws of TDD: *bends*; Who writes acceptance tests, and when:
   *bends*.) The developer who hands out the task writes the test for it, and sees it fail; then the work starts. Where there
   is a tester, the tester writes down what will be checked before the agent starts. An agent that will not write the code is
   second best. The agent that writes the code may not change the test.
3. **Have the agent list what it decided for itself, and rule on each item.** (Programmers are detail managers: *strengthens*;
   The definition of done: *strengthens*.) Defaults, limits, error handling, what it left out. A person accepts or changes
   each line before the change goes in, in small batches and at a rested hour, never all at once at the end of the day. (3 AM
   code: *holds*.)
4. **Release as if the testers should find nothing, and count what they do find.** (QA should find nothing: *strengthens*; Do
   no harm to function: *bends*.) Every fault found after "done" counts as the team's own, whoever or whatever typed it. Keep
   the count where the team sees it, and turn each fault into a test that fails first.
5. **Keep three dates and bring them up to date daily; put a name beside the promise.** (Being late: three honest dates:
   *strengthens*; Keep estimates and commitments distinct: *holds*.) Best, likely and worst, measured against work that is
   proven and not against work an agent reports. Then ask a second, separate question: who is willing to promise a date? Say
   in so many words which sentence is the estimate and which is the promise, and name the person who makes it. When the likely date passes the goal, use the fallback that day.
6. **Write down, before the pressure comes, which checks no date can buy.** (Never trade discipline for a date: *strengthens*;
   Crisis discipline: *holds*.) Name them: the tests, the reading, the way back. Agree the list with whoever sets the dates, so the
   answer under pressure is already given.
7. **Keep the code the agents work in clean, in small steps.** (Do no harm to structure: *strengthens*; The Boy Scout rule:
   *bends*; Messes: clean them at once: *strengthens*.) Agents copy the mess they find. Each change leaves the place it touched a little better, and the
   tidying is small enough to review and kept apart from the change in behaviour.
8. **Give each junior a named senior, and aim practice at judging.** (Mentoring: learn by teaching: *strengthens*; Supervision
   must be technical: *strengthens*; Practise a repertoire until known cold: *bends*.) The senior looks at code with the junior
   in hours set aside for it. For practice, solve a small known problem by hand first, then judge an agent's version of it,
   and come back to that same problem until a bad answer shows at a glance. Then explain it to somebody, because what cannot be
   explained is what has been lost. All of this goes for the seniors too.

## Before you send the answer

Find the user's situation. Every line under it should be visible in the answer, in one plain sentence. When space is short,
trim your own detail before you drop one of these.

**In every answer where agents write code**
- the agents' written leave to say "this cannot be done as asked", and whom they ask
- the test the developer wrote and has seen fail before the agent starts, and that the agent may not change it
- where there is a tester: what will be checked, written by the tester before the agent starts
- the list of what the agent decided for itself, accepted or changed line by line, at a rested hour

**A date, a promise or a slipping plan**
- best, likely and worst, brought up to date daily against proven work
- which sentence is the estimate; then, as a question of its own, who is willing to promise a date
- the checks no date can buy, agreed in writing beforehand

**After a fault, or before a release**
- the count of faults found after "done", the agents' included, where the team sees it
- what shape the code is in where the agents work, and the small tidying that goes with each change

**Juniors, or a skill that is fading**
- who the senior is, by name, and the hours they look at code together
- practice that ends in judging: by hand first, then the agent's version, and the same small problem again another week
- one thing the person explains or teaches to somebody else

## What broke, and what bends

- **Drilling for speed.** The agent now runs the fast loop of test and code. Do not tell anybody to practise so that their
  hands keep up with it. (Turnaround time now demands practice: *breaks*.)
- **The cycle of seconds.** Keep the order, failing test first; let the agent choose how small its own steps are. (The three
  laws of TDD: *bends*.)
- **Trying harder.** More agents can be a real plan. Then it is a new estimate with its reasons, never an "I'll try". (There
  is no trying: *bends*.)

The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/the-clean-coder-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/the-clean-coder-in-its-own-time/).
