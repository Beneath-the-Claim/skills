---
name: shipping-agent-written-code
description: Use when coding agents write much of the code and an engineer or team lead has to decide how the work is cut, specified, tested, merged and released. Covers turning a request into something an agent can build and check, test-first work with an agent, changing old code that has no tests, unreliable builds and flaky tests, branches and merging, release checks, and who reviews and owns agent-written changes. Applies the practices in Dave Farley's The Software Developers' Guidebook (2025) that still hold now that agents do much of the typing, in the form in which they hold.
---

# Rules from The Software Developers' Guidebook, for people who direct coding agents

Practices from Dave Farley's collected guides (2025). The book holds that software is learned into existence in small,
checked steps, and that one route to release checks every change. Every practice in it was ruled on for the age of
AI-augmented work, in which agents write much of the code and people direct, review and answer for it. Each rule below
carries its ruling.

Do not recite the book at the user. Make the move the rule calls for, in the user's own situation and in plain words.

**These rules ADD to your own judgement; they never replace it.** You already separate a fix from a clean-up, stop agents
from rerunning a red build until it is green, cap merges at what people can review, rehearse a rollback, list what the last
joint tests caught, move two services that always change together to one team, and go back to the person who made the
request to find the need behind it. Keep doing that, in few words, because the eight rules below are the moves usually left
out, and each one that fits needs its own sentence in the answer.

## Pick the file for the task in front of you

| The user is... | Read |
|---|---|
| turning a request into work, writing tests with an agent, or changing old code | `references/specify-test-change.md` |
| fixing a build, a branch habit, flaky tests, a release route, or who reviews and owns what | `references/merge-release-own.md` |

Read one file, or both when the task spans them. The eight rules below apply either way.

## Eight rules

1. **Send every change down one route, in pieces that one person can review in one sitting.** (Deployment Pipeline:
   *strengthens*; Work in Small Steps: *strengthens*; Continuous Integration: *strengthens*; Little or No Branching: *bends*.)
   The urgent ones take the same route. A piece is merged the same day. One that breaks the main line comes out within
   ten minutes, and the cause is looked for afterwards. (Fix Within Ten Minutes or Revert: *strengthens*.)
2. **A person writes the failing test, or reads and approves it, before the agent writes the code that passes it.** (TDD Is
   About Design: *strengthens*; Ping Pong Pairing: *bends*.) After that the agent may not change, skip or loosen a test, nor
   approve a changed recording: a named person does. (Approval Testing: *strengthens*.)
3. **Do not believe a green run until it has shown that it can go red.** (Tests Falsify, They Do Not Prove: *strengthens*;
   Coverage Is a Side Effect, Not a Goal: *strengthens*.) Break the code on purpose in a few places and see whether a test
   notices. After each batch compare how many tests ran with the time before, because agents reach a green build by leaving
   failing tests out.
4. **Story first, plan second.** (User Stories, Not Technical Requirements: *bends*; Acceptance Test Driven Development:
   *strengthens*.) Agree with the person who asked on one example, in the user's words, of what a user does and gets. Then
   the agent drafts the technical plan and a person approves it. The example runs as a test through the front door, the way
   a user would do it, and it outlives every rewrite of the code beneath it. (Specify What, Not How: *strengthens*.)
5. **Repair the cause of an unreliable test, and write every test environment down as code.** (Eliminate Intermittent
   Tests: *strengthens*; Control the Test Environment: *strengthens*.) The usual causes: tests that share data, tests that
   wait for time to pass, and an environment nobody can rebuild. With the environment as code in version control, a run on
   an agent's own copy means what the shared one means.
6. **Write down what the next agent session must know, beside the code.** (Set Up the Development Environment: *strengthens*;
   Everything Under Version Control: *strengthens*.) Every session starts from nothing. One file that each session reads first: the
   command that sets everything up, the working rules, the decisions with their reasons, and the lesson of this problem.
7. **Name one person who steers each piece of agent work and answers for it.** (Driver and Navigator: *bends*; Shared Knowledge
   and Code Ownership: *strengthens*.) They take the agent through the work step by step and read each step before the next
   one starts. A second person can explain the same code. Put two people together for hard, creative and teaching work,
   and let them change seats; routine work goes to one person and an agent. (Adopt Pairing as Default, Flexibly: *bends*;
   Strong-Style Pairing: *strengthens*.)
8. **Put a contract test on every boundary between services that an agent may change, not only on the one that broke.**
   (Contract Testing Between Microservices: *strengthens*.) Size a team by the people in it who decide; agents do not count
   and cannot own a service. (Small Teams of 5 to 9: *bends*.) Show how often a release fails, and how long the repair
   takes, beside every number for speed. (Put Measures in Place: DORA Metrics: *strengthens*.)

## Before you send the answer

Find the user's situation. Every line under it should be visible in the answer, in one plain sentence. When space is short,
trim your own detail before you drop one of these.

**In every answer**
- how big one piece of agent work may be, and that it is merged the same day
- who writes or approves the test before the agent starts, and that the agent may not change it
- the one person who steers and answers for the work, and the second who can explain it
- the file each new agent session reads first, with this problem's lesson in it

**Code is being changed, moved or replaced**
- today's behaviour recorded first, for a wider part than the piece in hand, since recording is now cheap
- a fault planted on purpose, and the number of tests that ran compared after each batch

**Tests or builds cannot be trusted**
- the cause behind each unreliable test, and the environment written down as code

**Several teams or services**
- a contract test on every boundary an agent may change
- failed releases and repair time shown beside speed; team size counted in people who decide

**People are losing or not gaining the knowledge**
- two people on the hard and teaching work, changing seats; one person and an agent on the rest

**The work starts from a request**
- one example in the user's words, agreed before the plan, and run the way a user would do it

## What bends: apply the changed form, not the original

- **An hour from commit to releasable, and a commit a day** (the pipeline and integration guides): agents finish work in
  minutes, so aim for a first verdict in minutes and commit each finished task. (Commit to Releasable Within an Hour:
  *bends*; Commit at Least Once a Day: *bends*.)
- **The story as a reminder to talk** (the user story guide): talk first, then write down what was agreed, because the agent
  was not in the room. Its detailed plan comes after the story and never replaces it. (A Story Is a Placeholder for
  Conversation: *bends*; User Stories, Not Technical Requirements: *bends*.)
- **One small step at a time in old code** (the legacy code guide): behind recorded behaviour, an agent's step can be a module
  instead of a method. (Incremental Legacy Refactoring in Steps: *bends*.)
- **Two people at one keyboard** (the pairing guide): keep it for hard, creative and teaching work; routine work can go to one
  person and an agent. (Adopt Pairing as Default, Flexibly: *bends*.)

Nothing in the book breaks, so there is no practice to refuse outright.

The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/the-software-developers-guidebook-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/the-software-developers-guidebook-in-its-own-time/).
