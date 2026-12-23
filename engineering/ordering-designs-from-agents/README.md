# Rules from *Software Architecture and Design*, as a skill for ordering or judging a design

Ideas from Kristian Köhler's handbook (2025): the ones that still hold, or hold harder, now that agents write much of
the code and a person still answers for it. The ideas that bend are given in the form in which they still hold.

Free. One folder in the open Agent Skills format: `ordering-designs-from-agents/SKILL.md` plus its reference file. Copy the
folder into your agent's skills directory.

- The book on its own terms: 2.7 of 5. In the age of AI-augmented work: 4.1 of 5. The verdict in a line: what you have to name,
  decide and write down is worth more, and what only saved you typing or a later edit is worth less.
- The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/software-architecture-and-design-in-the-age-of-ai/)
- The book in its own world: [the review](https://beneaththeclaim.com/writing/software-architecture-and-design-in-its-own-time/)

The skill is not affiliated with, sponsored by or endorsed by the book's author or publisher. It names
the book's ideas in short labels, some of them the book's own words, and reproduces no passage from it.

## Where these ideas stand in the book

The skill names each idea it rests on beside its ruling. By section of the book:

- **2.2 Clean Code Principles:** Code is read more than written; Boy Scout rule: leave code better; Small functions: extract method
- **2.3 SOLID Principles:** Open-closed principle: extend, do not modify
- **3.2 Documenting the Software Architecture:** Record decisions with their reasons
- **4.8 Adapter/Wrapper:** Adapter/Wrapper: translate an existing interface
- **4.3 Strategy:** Strategy: interchangeable algorithms behind an interface
- **4 Software Patterns:** Design patterns: proven, named solutions; Factory method: separate creation from use
- **5.2 Software Architecture Styles:** Closed and open layers: keep layering enforced; One service: one capability, own data, team
- **5.3 Styles for Application Organization and Code Structure:** Check the core's imports for violations
- **5 Software Architecture, Styles, and Patterns:** Revalidate and adapt architecture decisions
- **6.2 Resilience Patterns:** Timeout: bound every blocking call; Retry with backoff for short failures; Circuit breaker: stop calling what fails; Bulkhead: isolate resources in compartments; Graceful degradation to a minimum; Steady state: automate data cleanup; Retry risks: idempotence, load, transactions; Timeout values: set, coordinate and test
- **6.4 Patterns for Interface Versioning:** Version every interface
- **7.7 Optimistic Locking Pattern:** Optimistic locking: check the version
- **7.8 Saga Pattern:** Saga: local transactions across services
- **7.9 Transactional Outbox Pattern:** Transactional outbox: commit message with data
- **7.2 The CAP Theorem:** CAP theorem: consistency or availability

## Tested

Once, on three tasks written by an AI agent that had seen the verdict and not the skill, three runs with the skill and three without,
scored blind against criteria fixed in advance. The answers and the scores came from AI agents too.

| Task | Without the skill | With it |
|---|---|---|
| A ferry company's sales app for crews without a connection | 2.00 of 5 expected moves | 3.33 |
| A water company's nightly file that seventeen outside parties read | 0.67 | 3.83 |
| A software founder whose approvals slowed | 1.33 | 2.00 |
| **All three** | **1.33 of 5** | **3.06 of 5** |

Add four moves yourself. One became rarer with the skill: a person, not an agent, keeps the written decisions up to date (on the
founder's task, one answer in three without it, none with it). Three came up in none of the six answers to the task that called for
them: mend failing tests before tidying, write a known solution's usual name in the code, and let a person choose how two lists that
drifted apart are brought back in step.

`SKILL.md` is still version 1. After the test an AI agent that had no part in making it checked the skill, and in `references/known-solutions.md` the advice on
when to leave out three of the solutions was corrected. The test was not run again.
