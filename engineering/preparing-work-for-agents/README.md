# Rules from *Fundamentals of Software Engineering*, as a skill for handing work to agents

Ideas from the textbook by Hitesh Mohapatra and Amiya Kumar Rath (second edition, 2025): the ones that still hold, or hold harder, now that agents
write much of the code and a person still answers for it. The ideas that bend are given in the form in which they still hold.

Free. One folder in the open Agent Skills format: `preparing-work-for-agents/SKILL.md` plus its reference file. Copy the folder into your agent's
skills directory.

- The book on its own terms: 2.0 of 5. In the age of AI-augmented work: 3.9 of 5. The verdict in a line: one pass through the work breaks, and
  settling the right answers before the code is worth more.
- The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/fundamentals-of-software-engineering-in-the-age-of-ai/)
- The book in its own world: [the review](https://beneaththeclaim.com/writing/fundamentals-of-software-engineering-in-its-own-time/)

The skill is not affiliated with, sponsored by or endorsed by the book's authors or publisher. It names
the book's ideas in short labels, some of them the book's own words, and reproduces no passage from it.

## Where these ideas stand in the book

The skill names each idea it rests on beside its ruling. By chapter of the book:

- **Chapter 1:** User involvement from the beginning
- **Chapter 2:** Software prototyping: when and which kind; Phased development life cycle (SDLC); Waterfall model: limited iteration as strength
- **Chapter 3:** Measurable and testable requirements; Requirements documentation: enough, and traced; Requirement analysis: elicit, analyze, record; Software requirements specification (SRS); Documentation for users and programmers
- **Chapter 4:** Control changes through one process; COCOMO: basic and intermediate models; Putnam's SLIM: effort spread over time
- **Chapter 6:** Decision table, decision tree, structured English; Modularity: well-defined, independent components
- **Chapter 9:** Data normalization: three normal forms
- **Chapter 10:** Debugging with assertions and execution history; Debugging process: six steps; Retest after correction (regression testing)
- **Chapter 11:** Boundary value analysis; Early test planning across the life cycle; Acceptance testing with the user's data; White-box testing: statement, branch, path coverage
- **Chapter 12:** Reverse engineering
- **Chapter 14:** Quality gates between stages; Learn from the defect records
- **Chapter 15:** Software reuse: more than code; Reuse savings: count the costs
- **Chapter 17:** AI takes over routine work
- **Chapter 18:** Black-box models are hard to trust
- **Chapter 19:** Human validation in critical areas

## Tested

Twice, each time on three tasks written by an AI agent that had seen the verdict and not the skill, three runs with the skill and three without, scored
blind against criteria fixed in advance. The answers and the scores came from AI too. The first version did not help: 0.33 of 5 without it, 0.39 with it. It was rewritten from the verdict's
rulings and tried on three new tasks:

| Task | Without the skill | With it |
|---|---|---|
| An auction house for used farm machinery: one program from a page and a half of notes | 0.50 of 5 expected moves | 3.67 |
| Library reminders for books already returned, and a fourth repair by an agent | 2.00 | 2.83 |
| A chain of garden centres: a year's plan with three developers | 2.00 | 4.00 |
| **All three** | **1.50 of 5** | **3.50 of 5** |

Add four moves yourself. One was lost with the skill: on the library task, take a repair that failed three times away from the agent and give it to a person
(all three answers without the skill, none with it). Three stood in none of the six answers to the task that called for them: keep time in the plan for
changing what is already built, settle in words what a status such as "returned" means, and work out a project's size from what users put in and get out.
`SKILL.md` is version 2.

Keep personal data, passwords and anything confidential out of what you hand over. Rule 1 asks for everything you know about the work and does not say
this.
