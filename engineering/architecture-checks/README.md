# Rules from *Software Architecture Metrics*, as a skill for teams whose agents change an existing system

Rules from *Software Architecture Metrics* by Christian Ciceri and nine co-authors (2022): the principles for measuring a
system's design that still hold, or hold harder, now that AI agents write much of the code. Nothing in the book broke; the
principles that bend are given in the form in which they still hold.

Free. One folder in the open Agent Skills format: `architecture-checks/SKILL.md` plus three reference files. Copy the
folder into your agent's skills directory.

- The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/software-architecture-metrics-in-the-age-of-ai/)
- The book in its own world: [the review](https://beneaththeclaim.com/writing/software-architecture-metrics-in-its-own-time/)

The skill is not affiliated with, sponsored by or endorsed by the book's authors or publisher. It names
the book's ideas in short labels, some of them the book's own words, and reproduces no passage from it. *Software Architecture Metrics* is a trademark of O'Reilly Media, Inc.

## Tested

Tested twice, one version at a time, each on three tasks the skill had never seen. An AI model did the work: one copy that
had read only the verdict wrote the tasks, others answered each task three times with the skill and three times without, and
two more scored the answers blind against criteria fixed in advance. The first version raised the share of expected moves
from 0.7 to 1.9 of 5, and the second, this one, from 0.2 to 1.6. None of the expected moves that the model made on its own
was lost. The test did not count moves outside its list, and some of those did go: in one task of the second test all three
answers without the skill told the team to stop adding features and to put two people on each critical part, and none of the
three with it did.

Three limits. The tasks ask for moves a good model tends to leave out, so the low scores without the skill do not measure
the model in general, and most of the expected moves were missed with it too. In the first test one criterion was read more
strictly for the answers without the skill; read evenly, its 0.7 becomes 1.0. And the test shows that answers make these
moves, not that the advice works: task writers, answering model and graders were all the same family of AI model, with three
runs a cell.

With this version, answers give a business number a normal range by hour and day, show the load on each reviewer, look for
circular dependencies before a system is split, and more often write a question beside the measure that answers it.

Four moves are not spelled out in its rules, so ask for them yourself. Never give a score to an agent as its goal. Read the
size of the changes beside the four delivery metrics. Check the latest deployment first when something breaks. Count the
agents in both estimates of a price. The second test asked for each of them in one task, and none of the six answers to that
task made it. A fifth, breaking old circular dependencies while they are small, stands only in a reference file.

After the test an AI agent that had no part in making it checked the skill, and three sentences in its reference files were
corrected: who confirms the tests that record today's behaviour, how far back to look at recovery times, and which small
repairs can go to agents in passing. The test was not run again.
