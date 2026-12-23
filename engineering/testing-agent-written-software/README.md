# Rules from *Fundamentals of Software Testing*, as a skill for judging whether software has been tested enough

Ideas from Bernard Homès's companion to the entry exam for software testers (second edition, 2024): the ones that still hold, or hold harder, now
that agents write much of the code and most of the tests, and a person still answers for the release. The ideas that bend are given in the form in
which they still hold.

Free. One folder in the open Agent Skills format: `testing-agent-written-software/SKILL.md` plus its reference file. Copy the folder into your
agent's skills directory.

- The book on its own terms: 2.7 of 5. In the age of AI-augmented work: 4.0 of 5. The verdict in a line: choosing what to test by risk is worth
  more, and who tests, how early and when to stop need new terms.
- The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/fundamentals-of-software-testing-in-the-age-of-ai/)
- The book in its own world: [the review](https://beneaththeclaim.com/writing/fundamentals-of-software-testing-in-its-own-time/)

The skill is not affiliated with, sponsored by or endorsed by the book's author or publisher. It names
the book's ideas in short labels, some of them the book's own words, and reproduces no passage from it.

## Where these ideas stand in the book

The skill names each idea it rests on beside its ruling. By section of the book:

- **1.3. Paradoxes and main principles:** Pesticide paradox: vary the tests; Early testing and shift left
- **2.2. Test levels and test types:** Four test levels
- **2.3. Types of tests:** Confirmation tests and regression tests; Impact analysis to focus regression tests; ISO 25010 quality model; Nonfunctional tests: not after the functional ones
- **2.4. Test and maintenance:** Ask why a defect escaped
- **2.5. Oracles:** Test oracles and their valid range
- **3.2. Review process:** Individual preparation before the review meeting; Match the reviewers to the review; Review checklists that improve each time
- **3.4. Added value of static activities:** Reviews and inspections pay back
- **4.1. The test development process:** Traceability in both directions
- **4.2. Categories of test design techniques:** One test technique is never enough
- **4.3. Black-box techniques:** Decision tables for interacting conditions; Boundary value analysis; Test the impossible transitions too
- **4.4. Structure-based techniques:** Statement (instruction) testing and coverage
- **4.5. Experience-based technique:** Exploratory testing: learn, design, execute together
- **5.1. Test organization:** Independence: five levels, each with a price
- **5.2. Test planning and estimation:** Exit criteria for test activities; Metrics-based estimation from function points
- **5.6. Risk management:** Risk-based testing sets the depth; Risk matrix and risk priority number
- **6.2, on what tools cannot do:** Test automation: upkeep and risks
- **6.3, on choosing tools:** Start from the organization, not the tool; The full cost of a test tool; Pilot first, roll out by demand

## Tested

Once, on three tasks written by an AI agent that had seen the verdict and not the skill, three runs with the skill and three without, scored blind
against criteria fixed in advance. AI wrote and graded the answers too.

| Task | Without the skill | With it |
|---|---|---|
| A ferry company's loading program, one part-time tester, a date at Easter | 1.33 of 5 expected moves | 1.33 |
| A crane-hire firm, an outside testing company, and reading that is three weeks behind | 0.00 | 2.00 |
| An auction site whose late bids were lost three times | 0.00 | 2.33 |
| **All three** | **0.44 of 5** | **1.89 of 5** |

One point is doubtful, because "a machine checks every change" can also mean tests; without it the 1.89 would be 1.56. Three moves became rarer
with the skill: list what the request leaves open before anything is built, write down the conditions for going live before the building starts,
and say that passed tests do not count towards them. Six were in none of the six answers to the task that called for them: say at which level to
test, use a fresh agent session as a tester, warn that an AI reviewer misses much itself, ask for tests from the request and tests from the code,
ask whether one fault is hiding another, and send a person to explore without a script. On the auction task, where it was not scored, all three
answers with the skill did use a fresh session. Ask for all nine yourself.

After the test an AI agent that had no part in making it checked the skill, and three things were corrected: a test that belongs to no rule is now a question for a person and
no longer something that can go, the combinations to try are the ones that decide the answer, and an example table got a missing row. The test was not run again.
