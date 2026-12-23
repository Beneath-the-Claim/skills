# Rules from *Clean Code Cookbook*, as a skill for people whose agents change existing code

Ideas from Maximiliano Contieri's *Clean Code Cookbook* (2023): the ones that still hold, or hold harder, now that agents write
much of the code and a person still answers for it. Nothing in the book breaks because of agents; the ideas that bend
are given in the form in which they still hold.

Free. One folder in the open Agent Skills format: `changing-code-with-agents/SKILL.md` plus two reference files. Copy the
folder into your agent's skills directory.

- The book on its own terms: 2.7 of 5. In the age of AI-augmented work: 4.2 of 5. The verdict in a line: one home for each idea
  strengthens, size rules bend.
- The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/clean-code-cookbook-in-the-age-of-ai/)
- The book in its own world: [the review](https://beneaththeclaim.com/writing/clean-code-cookbook-in-its-own-time/)

The skill is not affiliated with, sponsored by or endorsed by the book's author or publisher. It names
the book's ideas in short labels, some of them the book's own words, and reproduces no passage from it.

## Where these ideas stand in the book

The skill names each idea it rests on beside its ruling. Some labels need a word of explanation: a bijection is one object for each
real thing, an anchor boat is code kept just in case, a poltergeist is a short-lived object that only calls another, to reify is to
give an idea an object of its own, YAGNI means building only what is needed, and hoisting lets code use a name before it is declared.

By chapter of the book:

- **Chapter 1, Clean Code:** A code smell is a symptom; Recipes are optional, not rigid rules
- **Chapter 2, Setting Up the Axioms:** Fail fast; The bijection: one design principle; Two objects for one real-world entity; One object for several real-world entities
- **Chapter 3, Anemic Models:** Protect the essence of objects; The ripple effect; Complete and valid from creation
- **Chapter 4, Primitive Obsession:** Put validation in a domain object; Reify small objects from primitives
- **Chapter 5, Mutability:** Immutable unless otherwise stated; Mutation testing; Linters in IDE and pipeline; Declare before use, no hoisting
- **Chapter 6, Declarative Code:** Ask 'Whose responsibility is...?'; Masking an error with a valid value
- **Chapter 7, Naming:** The Boy Scout rule; Replace abstract names with concrete ones; Good names emerge late, so rename
- **Chapter 8, Comments:** Comment only very important design decisions; Remove obsolete comments and ToDos
- **Chapter 9, Standards:** Follow and enforce shared code standards
- **Chapter 10, Complexity:** Remove settings and feature toggles; Remove middlemen and poltergeist objects
- **Chapter 11, Bloaters:** Break long methods into smaller pieces; Bloaters grow in small steps
- **Chapter 12, YAGNI:** YAGNI: build only what is needed; Remove dead code and anchor boats; Don't generalize beyond actual knowledge; Code and tests as living documentation
- **Chapter 13, Fail Fast:** Make the switch default throw
- **Chapter 14, Ifs:** Essential versus accidental ifs; Replace accidental ifs with polymorphism
- **Chapter 15, Null:** No special values for missing things; Avoid nulls instead of optional chaining
- **Chapter 16, Premature Optimization:** Optimize only under strong evidence
- **Chapter 17, Coupling:** Keep coupling between objects low; Make every argument explicit
- **Chapter 18, Globals:** Globals carry hidden coupling
- **Chapter 20, Testing:** Tests give the freedom to change; Test behavior, not implementation; Test with real scenarios and data; Mock only nonbusiness entities; Fix a defect the TDD way
- **Chapter 21, Technical Debt:** Never ignore compiler warnings
- **Chapter 22, Exceptions:** Don't ignore exceptions; Hide low-level errors from end users
- **Chapter 25, Security:** Deserialize input only as data; Keep package dependencies to a minimum; Vet and pin every package

## Tested

Twice, each version on three tasks written by an AI agent that had seen the verdict and not the skill, three runs with the skill
and three without, scored blind against criteria fixed in advance. AI models gave the answers and the scores too. **Neither version
made the answers better.**

| Version | Without the skill | With it |
|---|---|---|
| 1 | 1.56 of 5 expected moves | 1.00 |
| 2, this one | 2.33 of 5 | 2.22 |

Some of what version 2 names reaches the answers. Each move was scored on the one task that called for it, with three
answers without the skill and three with it. Two warnings went from none of the three to all three: an agent's search can miss
places, and its explanation of old code can be wrong. A person who reads the edited old tests went from one in three to all
three. The answers stayed about the same length, so this pushed out moves the model makes by itself: an automatic check that
refuses retired names went from all three to none. Use it as a list to hold beside your own judgement.

After the test an AI agent that had no part in making it checked the skill, and two sentences that claimed more than their evidence were corrected. The
test was not run again.
