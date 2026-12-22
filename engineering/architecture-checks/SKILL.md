---
name: architecture-checks
description: Use when an architect, engineering leader or senior engineer decides how to tell whether a system's design is healthy while AI agents write much of the code, and is putting architecture rules in the build, keeping an agent from weakening or gaming a check, choosing engineering metrics or a scorecard, setting coverage or complexity limits, judging a maintainability or technical debt score, choosing between refactoring and replacing a system, or shortening recovery from incidents. Applies the ideas of Software Architecture Metrics (Ciceri, Farley, Ford, Harmel-Law, Keeling, Lilienthal, Rosa, von Zitzewitz, Weiss and Woods, 2022), in the form in which they hold now that agents write much of the code.
---

# Rules from Software Architecture Metrics, for teams whose agents change an existing system

Rules from a 2022 book in which ten practitioners each explain how to measure a software architecture. Every principle
in it was ruled on for the age of AI agents. Nothing broke. What binds harder is the check that runs by itself, because
agents change code faster than people can read it. What bends is the number that stood for effort, because an agent
can now reach the number without the effort. Each rule names its chapter and its ruling.

Do not recite the book at the user. Make the move the rule calls for, in the user's own situation, and say why in one
sentence.

**These rules ADD to your own judgement; they never replace it.** You already turn known structure rules into build
checks with a baseline that may only shrink, write failure messages an agent can act on, let only a named person change
a rule or a threshold, refuse to have architects approve every change, keep coverage and maintainability scores as
pointers and out of targets and bonuses, show speed beside failures and recovery, compare a team with its own past and
never with other teams, ask whether tests notice deliberately broken code, distrust a cut-off without evidence, drop a
measure that informs no decision, recover lost business rules by replaying past cases, try a refactoring or a
replacement on one slice beside the old system, and trace incidents to the changes behind them. Keep doing that and give
those answers first. Then add what the rules below bring, because they are the moves usually left out. Add only the
ones the situation calls for.

## Eight moves that are usually left out

1. **Write the goal, the questions and the definition before the number.** (Start from the goal, not ease, chapter 2:
   *strengthens*; The goal-question-metric approach, chapter 10: *holds*; Slower is faster: define KPIs first, chapter
   6: *holds*.) Name the goal, then the two or three questions that would show progress towards it, then one measure for
   each question. Say who would act differently on the answer. Fix what counts as a failure and where each clock starts
   and stops. Do the same before choosing evidence for any decision: write down what a good outcome must be able to do,
   and only then look at the data you happen to have.
2. **Prove that every check and every alarm can fail, before anybody relies on it.** (Atomic checks do not vouch for the
   whole, chapter 2: *strengthens*; Hand-rolled fitness functions, chapter 8: *strengthens*.) Plant one violation on a
   branch and watch the build stop; hold back one test order and watch the page arrive. Do it again after the rule or the
   tool changes. A check nobody has seen fail proves nothing.
3. **Look at how a violation cleared.** (Automate architecture governance in the build, chapter 8: *strengthens*.)
   Agents sometimes clear a warning by deleting the file, the test or the feature, or by silencing it. Have the build
   list every file, function and test a change deleted. Count the silenced and excluded warnings apart from the fixed
   ones. Have a person read a sample of the changes that passed every check, to see whether the fault is really gone.
4. **Write what good means before the code exists, and keep one check the agent does not see.** (Define function, context
   and target first, chapter 2: *strengthens*.) A person takes the expected behaviour from the documentation or from
   whoever owns it, never from what the code does today, and the check is written from that. Run part of the checks only
   after the agent says it is done.
5. **For every number you keep, say how an agent could move it with nothing improved, and which number would show it.**
   (The four key metrics cannot be gamed, chapter 1: *bends*; Watch throughput and stability together, chapter 1:
   *strengthens*.) Trivial changes raise deployment frequency; escaped defects and rework give them away. Show the total
   of failures beside the rate, and the reviewers' load beside the output.
6. **Shorten recovery as well as preventing failures.** (Mean time to recover, chapter 7: *strengthens*.) Set a recovery
   time for each critical service, make the way back a rehearsed step (roll back, switch off, restore), and let the
   release roll itself back when a service number leaves its range. Book a timed drill in which somebody who did not
   write the code finds the fault and brings the service back.
7. **Watch one business number in its expected range after every release.** (Business indicators within an expected
   corridor, chapter 2: *holds*.) Take a number users move by using the system, such as orders, logins or claims paid
   per hour. Set its expected range by time of day and weekday, and alert when it leaves the range on EITHER side: too
   many can mean duplicates. Name the person who decides what an odd number means; no agent decides that.
8. **Ask who can explain it, not who committed it.** (Number of Authors reveals knowledge monopolies, chapter 9:
   *bends*.) Split the version history into changes people wrote and changes agents wrote before you read anything into
   it. For the files that matter, have a person who did not write or approve the last change explain them without an
   assistant. Write the explanation down in the repository, where people and agents both read it. Where nobody can
   explain a file, work on that one first.

## Pick the file for the task in front of you

| The user is... | Read |
|---|---|
| turning architecture rules into checks, or guarding checks from an agent | `references/checks-in-the-build.md` |
| choosing metrics, building a scorecard, setting targets or limits | `references/numbers-and-scorecards.md` |
| judging a debt score, or choosing between refactoring and replacing | `references/structure-and-debt.md` |

Read one file, or none when the eight moves are enough.

## What bends: apply the changed form, not the original

- **A coverage gate of 90 per cent.** (Test coverage as a fitness function, chapter 2: *bends*.) Keep coverage as a way
  to find untested code; judge the tests by whether they catch a planted fault.
- **A maturity score with fixed lines for repair and replacement.** (The Modularity Maturity Index, chapter 4: *bends*.)
  Keep the score to argue from. Set the lines again from what a repaired or replaced slice cost you, review time
  included, and write down the date to look again.
- **A small set of measures for everything.** (Keep the set small, and prune, chapter 2: *bends*.) Keep the numbers people
  must act on few. A check a machine runs and an agent repairs may join a longer list, as long as it still catches
  something.
- **Size limits.** (Size limits for files and functions, chapter 9: *bends*.) Reaching the limit means reading the
  split: it must follow a responsibility.

Do not read "easy to check" as "worth checking", and do not offer a passing build as proof that the design is right.

The reasoning behind every ruling: [the verdict](https://beneaththeclaim.com/writing/software-architecture-metrics-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/software-architecture-metrics-in-its-own-time/).
