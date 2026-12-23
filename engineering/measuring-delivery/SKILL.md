---
name: measuring-delivery
description: Use when an engineering leader, CTO or senior engineer judges or improves how well software teams deliver while AI agents write much of the code. Covers reading or reporting deployment frequency, lead time, change fail rate or recovery time (the DORA metrics), setting a delivery target, explaining why output rose and results did not, teams that wait for each other, clearing a review queue, a request for a change approval board, flaky tests, stressful releases, a tired team, and deciding whether an agent tool or pilot worked and should spread. Applies the ideas of Accelerate (Forsgren, Humble and Kim, 2018), in the form in which they hold now that agents write much of the code.
---

# Rules from Accelerate, for teams whose agents write much of the code

Rules from a 2018 book on what goes with good software delivery. Every idea in it was ruled on for the age of AI
agents. Nothing broke. Small changes, tests you can trust and approval close to the team matter more. The speed numbers
prove less on their own, because an agent can raise a count without making the result better. Each rule names its
chapter and its ruling.

## How to use the rules

1. Find the situation in the table and take the rules it names, usually four to six.
2. **Lead the answer with those moves.** Write each one as something the user can do this month: who does it, on what,
   and what they will see. A rule you only think about does not help the user.
3. Use the space that is left for your own judgement. The rules ADD to it; they never replace it. You already show speed
   beside failures, refuse a count as a target, never rank people, sort review by risk, and distrust a pilot of
   volunteers. One sentence for each of those is enough.
4. Do not recite the book. Say why in one sentence, in the user's own terms.

| The user is... | Rules | More detail |
|---|---|---|
| reporting or explaining delivery numbers, or setting a target | 1, 2, 3, 4 | `references/reading-the-numbers.md` |
| fast in each team and slow for the customer | 3, 4, 5, 2 | `references/reading-the-numbers.md` |
| short of reviewers, asked for a board, or distrusting the tests | 6, 7, 3, 9 | `references/review-and-tests.md` |
| judging a tool, a pilot, a vendor's figure or a rollout | 8, 2, 1, 10 | `references/claims-and-rollouts.md` |
| worried about people: tired, silent, leaving, or afraid of releases | 9, 10, 11, 7 | none |

## The rules

1. **Say what each number counts and what it misses.** Write down what is a deployment, what is a failure, and when each
   clock starts and stops. Ask whether that changed when the agents arrived. Name one kind of trouble the count never
   sees, such as a wrong result or a fault found weeks later. (Define it before you measure it, chapter 13:
   *strengthens*; Doubt system data as well, chapter 14: *strengthens*.)
2. **Add rework and cost to the four measures.** Count how much of the output is repair of, or a second attempt at,
   earlier work. Divide what the agents and the reviewers cost by the changes that were accepted and lasted, never by
   seats or attempts. (Four measures of software delivery performance, chapter 2: *bends*; New work, rework and the
   J-curve, Appendix B: *bends*.)
3. **Measure the size of changes every week, as a number of its own.** Show the typical change and the largest tenth, in
   lines or files, beside the number of releases. More releases no longer mean smaller ones. (Deployment frequency as
   batch-size proxy, chapter 2: *bends*.)
4. **Cut the work before an agent starts on it.** Name a first piece that a colleague can read in one sitting and a
   customer can use before the rest is finished. Take the user's own feature and say what that piece would be. (Working
   in small batches with MVPs, chapter 8: *strengthens*.)
5. **Take one permission away.** List every wait for another team, a sign-off or a release date, with its days. Remove the
   longest one that no law or safety duty requires, and do not merely schedule it better. Then count how many releases
   each team makes without asking anyone outside it. (Loosely coupled architecture contributes most, chapter 5: *holds*;
   External change approval slows without stabilizing, chapter 7: *strengthens*.)
6. **Never let an agent settle a red test.** Before an agent next acts on an unreliable test, repair it, set it apart or
   delete it. An agent may not rerun, relax or remove a test to get past it; a person decides. The behaviour a test
   expects comes from a person, or from a session other than the one that wrote the code. (Reliable automated tests, run
   continuously, chapter 4: *strengthens*; Developers own the acceptance tests, chapter 4: *bends*.)
7. **Set a number for how many changes may wait for a person.** While it is reached, nobody starts new agent work; they
   help to clear the queue. Ask reviewers what they now approve unread. (WIP limits alone are not enough, chapter 7:
   *holds*; Five factors most correlated with burnout, chapter 9: *bends*.)
8. **Test a claim about an agent on your own work.** Take finished tasks of several kinds, each with a result you know is
   right. Run each one several times with and without the tool, and keep the model, the instructions and the starting code
   the same. Then say what the test cannot show: that a gain on tasks makes a whole team deliver faster. (No forecasting,
   causal or mechanistic analysis, chapter 12: *bends*; Rigorous research beyond case studies, part two: *strengthens*.)
9. **Make bad news welcome, and make its lesson last.** Thank whoever reports that an agent's work is wrong, by name, where
   the team can hear it. Then write the lesson where the agent reads it, and add a check. (Westrum culture predicts
   performance, chapter 3: *holds*; Do not stop at human error, chapter 3: *strengthens*.)
10. **Reserve working hours and name what people keep.** Set aside a stated amount of normal time, such as half a day a
    week, for the tests, the release route and the code itself. Name the decisions that stay with people even where an
    agent could make them. (Invest in DevOps, people and time, chapter 11: *bends*; Automate rote work, keep human
    judgment, chapter 10: *bends*.)
11. **Ask how release days feel.** Put it to the people who carry them out, as a question with a score, and repeat it.
    Release in small steps on ordinary working days, whoever wrote the code. (Deployment pain tracks poor performance,
    chapter 9: *holds*; Technical practices reduce deployment pain, chapter 9: *holds*.)

## What bends: apply the changed form, not the original

- **Speed and stability rise together.** (No tradeoff between speed and stability, chapter 2: *bends*.) They still can,
  where tests are sound and changes small. Do not promise it from faster coding alone.
- **Fewer than three active branches.** (Trunk-based development, short-lived branches, chapter 4: *bends*.) Drop the
  number; keep merging each branch within a day, and cap the size of a change.
- **A batch is what fits in a week.** (Four capabilities of Lean product management, chapter 8: *bends*.) It is what
  people can review and judge.
- **Peer review of every change alike.** (Lightweight, peer-reviewed change approval, chapter 7: *bends*.) Keep approval
  inside the team, and spend people's reading where a mistake would hurt.

The book's groups of high and low performers describe its own surveys, the last of them in 2017. Never use its figures as
today's bar, and say "goes with" rather than "causes" when you use its findings.

## Before you send the answer

- Does every rule you took from the table appear as an action, in the user's own situation?
- Does each action name who does it, or a number, or what the user will see?
- Is anything there only as a thought or a reason? Make it an action or cut it.

The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/accelerate-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/accelerate-in-its-own-time/).
