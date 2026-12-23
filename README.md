# Skills from Beneath the Claim

Free skills for AI coding agents, each built from a book reviewed on
[Beneath the Claim](https://beneaththeclaim.com/writing/series/books/). Every book gets a review in the world it
was written for and a verdict on which of its ideas still hold now that agents write much of the code. A skill
carries the principles that held into the agent's own context, and lists the ones that broke so an agent does
not apply them by habit.

Each skill is one folder in the open [Agent Skills](https://agentskills.io/specification) format: a `SKILL.md`
plus reference files. Each version of a skill was tested on three tasks written by an AI agent that had not seen
the skill, and scored by other agents that did not know which answers had used it. The table gives the published
version's result. Some skills made no difference in the test, and the table shows that too. Every result, with what
it does and does not show, is in the skill's README.

Some of the reviews and verdicts the skills link to are not published yet. Those links open when they are.

## Skills

Expected moves made out of 5, with the skill and without it.

### Engineering

| Skill | Book | With | Without |
|---|---|---|---|
| [`answering-for-agent-code`](engineering/answering-for-agent-code/) | Robert C. Martin, *The Clean Coder* (2011) | 3.5 | 0.7 |
| [`architecture-checks`](engineering/architecture-checks/) | Christian Ciceri and nine co-authors, *Software Architecture Metrics* (2022) | 1.6 | 0.2 |
| [`build-buy-or-agents`](engineering/build-buy-or-agents/) | Vlad Khononov, *Learning Domain-Driven Design* (2021) | 2.3 | 0.9 |
| [`changing-code-with-agents`](engineering/changing-code-with-agents/) | Maximiliano Contieri, *Clean Code Cookbook* (2023) | 2.2 | 2.3 |
| [`data-engineering-lifecycle`](engineering/data-engineering-lifecycle/) | Joe Reis and Matt Housley, *Fundamentals of Data Engineering* (2022) | 1.9 | 1.9 |
| [`deciding-with-engineering-laws`](engineering/deciding-with-engineering-laws/) | Milan Milanović, *Laws of Software Engineering* (2026) | 2.8 | 0.8 |
| [`distributed-architecture-trade-offs`](engineering/distributed-architecture-trade-offs/) | Neal Ford, Mark Richards, Pramod Sadalage and Zhamak Dehghani, *Software Architecture: The Hard Parts* (2021) | 4.4 | 3.1 |
| [`domain-driven-design`](engineering/domain-driven-design/) | Eric Evans, *Domain-Driven Design* (2003) | 4.2 | 2.3 |
| [`keeping-code-simple`](engineering/keeping-code-simple/) | John Ousterhout, *A Philosophy of Software Design* (2018, second edition 2021) | 1.9 | 1.0 |
| [`measuring-delivery`](engineering/measuring-delivery/) | Nicole Forsgren, Jez Humble and Gene Kim, *Accelerate* (2018) | 2.4 | 0.4 |
| [`modern-software-engineering`](engineering/modern-software-engineering/) | David Farley, *Modern Software Engineering* (2021) | 4.6 | 4.4 |
| [`ordering-designs-from-agents`](engineering/ordering-designs-from-agents/) | Kristian Köhler, *Software Architecture and Design* (2025) | 3.1 | 1.3 |
| [`preparing-work-for-agents`](engineering/preparing-work-for-agents/) | Hitesh Mohapatra and Amiya Kumar Rath, *Fundamentals of Software Engineering* (second edition, 2025) | 3.5 | 1.5 |
| [`programmer-craft`](engineering/programmer-craft/) | Andrew Hunt and David Thomas, *The Pragmatic Programmer* (1999, 2019) | 4.6 | 4.0 |
| [`shipping-agent-written-code`](engineering/shipping-agent-written-code/) | Dave Farley, *The Software Developers' Guidebook* (2025) | 2.7 | 0.6 |
| [`testing-agent-written-software`](engineering/testing-agent-written-software/) | Bernard Homès, *Fundamentals of Software Testing* (second edition, 2024) | 1.9 | 0.4 |

### Organisation

| Skill | Book | With | Without |
|---|---|---|---|
| [`briefing-developers-and-agents`](organisation/briefing-developers-and-agents/) | Jeff Lawson, *Ask Your Developer* (2021) | 4.4 | 2.6 |
| [`designing-teams-and-agents`](organisation/designing-teams-and-agents/) | Matthew Skelton and Manuel Pais, *Team Topologies* (second edition, 2025) | 2.7 | 1.3 |
| [`judging-claims-in-a-mania`](organisation/judging-claims-in-a-mania/) | "Adam Smith" (George Goodman), *The Money Game* (1968) | 1.8 | 0.0 |
| [`mythical-man-month`](organisation/mythical-man-month/) | Frederick P. Brooks Jr., *The Mythical Man-Month* (1975, 1995) | 4.4 | 3.1 |
| [`running-agent-work`](organisation/running-agent-work/) | Jeffrey Liker, *The Toyota Way* (second edition, 2021) | 3.0 | 0.3 |
| [`testing-a-strategy`](organisation/testing-a-strategy/) | Richard Rumelt, *Good Strategy Bad Strategy* (2011) | 2.6 | 0.7 |
| [`working-across-cultures`](organisation/working-across-cultures/) | Erin Meyer, *The Culture Map* (2014) | 4.3 | 3.7 |

## Install

**Claude Code**, as a plugin from this repository:

```
/plugin marketplace add Beneath-the-Claim/skills
/plugin install domain-driven-design@beneaththeclaim
```

**Any agent that reads Agent Skills** (Claude Code, GitHub Copilot, Cursor, Codex, Gemini CLI and others): copy
the skill's folder, for example `engineering/domain-driven-design/`, into your agent's skills directory.

**Claude apps**: upload the skill's folder as a zip in Claude's skill settings.

## Not affiliated

The skills are not affiliated with, sponsored by or endorsed by the books' authors or publishers. Each is a set
of rules written after reviewing the book it names, uses the names of the book's ideas as short labels, and reproduces
no passage from it. A title is named
only to say which book a skill comes from. *The Pragmatic Programmer* is a trademark of The Pragmatic
Programmers, LLC, and *Software Architecture: The Hard Parts*, *Software Architecture Metrics*,
*Fundamentals of Data Engineering*, *Learning Domain-Driven Design* and *Clean Code Cookbook* of O'Reilly Media, Inc.; the other titles belong to their owners. *The Culture Map* is also the name of The Culture Map Inc., which runs its author's website; the
skills are not affiliated with it either. Nor are they affiliated with Toyota.

## Licence

MIT. See [LICENSE](LICENSE).
