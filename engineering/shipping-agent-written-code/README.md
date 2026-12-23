# Rules from *The Software Developers' Guidebook*, as a skill for people who direct coding agents

Practices from Dave Farley's *The Software Developers' Guidebook* (2025): the ones that still hold, or hold harder, now
that agents write much of the code. Nothing in the book breaks; the practices that bend are given in the form in which
they still hold.

Free. One folder in the open Agent Skills format: `shipping-agent-written-code/SKILL.md` plus two reference files. Copy
the folder into your agent's skills directory. It works on its own, without the *Modern Software Engineering* skill.

- The book on its own terms: 3.3 of 5. In the age of AI-augmented work: 4.1 of 5. The verdict in a line: small steps and
  one pipeline strengthen, and nothing breaks.
- The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/the-software-developers-guidebook-in-the-age-of-ai/)
- The book in its own world: [the review](https://beneaththeclaim.com/writing/the-software-developers-guidebook-in-its-own-time/)

The skill is not affiliated with, sponsored by or endorsed by the book's author or publisher. It names
the book's ideas in short labels, some of them the book's own words, and reproduces no passage from it.

## Where these ideas stand in the book

The skill names each idea it rests on beside its ruling: *strengthens* (agents make the reason for it more pressing),
*holds* (unchanged) or *bends* (the core survives, the practice changes). By chapter of the book:

- **How To Build A Deployment Pipeline:** Deployment Pipeline; The Simplest Deployment Pipeline; Everything Under Version Control; Commit to Releasable Within an Hour
- **Continuous Integration Top Tips:** Be the First to See Your Mistakes; Continuous Integration; Little or No Branching; Fix Within Ten Minutes or Revert; Commit at Least Once a Day
- **Testing in Production:** End-to-End Testing as a Gate; Smoke Tests and Configuration Checks; Canary Release
- **Eliminate Intermittent Tests:** Choose the Right Testing Strategy; Tests Falsify, They Do Not Prove; Eliminate Intermittent Tests; Control the Test Environment
- **Get Started with Microservices:** Contract Testing Between Microservices
- **Test Software Performance:** Pass/Fail Performance Thresholds
- **Starting A New Project:** Put Measures in Place: DORA Metrics; Work in Small Steps; Set Up the Development Environment
- **Avoid Common Software Development Pitfalls:** 'It's Not My Problem'; Avoid Happy-Path Magical Thinking
- **Pair Programming Patterns:** Strong-Style Pairing; Ping Pong Pairing; Driver and Navigator; Shared Knowledge and Code Ownership; Adopt Pairing as Default, Flexibly
- **Writing Better User Stories:** User Stories, Not Technical Requirements; What the Software Does, Not How; Start with the Simplest Scenario; A Story Is a Placeholder for Conversation
- **Get Started With Behaviour Driven Development (BDD):** Given-When-Then; Collaborate in a Ubiquitous Language
- **Beginners Guide To TDD (Test Driven Development):** Red, Green, Refactor; Predict the Test's Outcome; Fake Dependencies at Points of Measurement; TDD Is About Design; Coverage Is a Side Effect, Not a Goal; Specify What, Not How
- **TDD Top Tips:** Minimise and Abstract the Edges; Refactor Continuously, Preserving Behaviour
- **Refactoring Legacy Code:** Approval Testing; Refactor to Testability; Incremental Legacy Refactoring in Steps
- **Acceptance Test Driven Development:** Acceptance Test Driven Development
- **Organising Software Development Teams:** Small Teams of 5 to 9

## Tested

Two versions were tested, each on three tasks written by an AI agent that had seen the verdict and not the skill. The version
here, the second, made **2.7 of 5 expected moves with it and 0.6 without**; the first made 1.9 with it and 1.2 without. Three fresh runs per
task and arm, answers filed under random ids, two blind graders who agreed on 118 of 120 scores in the second round, and
six hidden control answers per round that scored 5 and 0 as they should.

What that means and what it does not:

- The bare model already makes some of these moves: it has a person accept a changed figure, and it tells a team to
  correct the agents' notes whenever a session gets something wrong.
- The gains are about proof: today's behaviour recorded beyond the code being changed, a check that no test went missing,
  acceptance checks in the user's words, and a contract test where two teams' work meets.
- Gaps remain: in the second test four of the fifteen expected moves appeared in none of the six answers to the task that
  called for each: larger steps where behaviour is already recorded, tests and tidying inside every feature task, a team's
  size counted in people who decide, and code that is awkward to test read as code to restructure.
- The second version cost one move the model makes on its own: keeping the agents' notes corrected as a standing task.
  The first cost four, among them a person writing or approving the test first.
- The test shows that answers make the moves. It does not show that the advice would work.
- Author, answering model and graders were AI of the same model family. Three runs a cell.

After the test an AI agent that had no part in making it checked the skill, and two lines were corrected: who may set an unreliable test aside, and
what may be removed from old code. The test was not run again.
