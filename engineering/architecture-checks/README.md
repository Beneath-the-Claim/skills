# Rules from *Software Architecture Metrics*, as a skill for teams whose agents change an existing system

Rules from *Software Architecture Metrics* by Christian Ciceri and nine co-authors (2022): the principles for measuring a
system's design that still hold, or hold harder, now that AI agents write much of the code. Nothing in the book broke; the
principles that bend are given in the form in which they still hold.

Free. One folder in the open Agent Skills format: `architecture-checks/SKILL.md` plus three reference files. Copy the
folder into your agent's skills directory.

- Why each rule got its ruling: [the verdict](https://beneaththeclaim.com/writing/software-architecture-metrics-in-the-age-of-ai/)
- The book in its own world: [the review](https://beneaththeclaim.com/writing/software-architecture-metrics-in-its-own-time/)

The skill is not affiliated with, sponsored by or endorsed by the book's authors or publisher, and quotes none of the
book. *Software Architecture Metrics* is a trademark of O'Reilly Media, Inc.

## Tested

Tested twice, one version at a time, each on three tasks the skill had never seen. An AI model did the work: one copy that had
read only the verdict wrote the tasks, others answered each task three times with the skill and three times without, and two
more scored the answers blind against criteria fixed in advance. The first version raised the share of expected moves from
0.7 to 1.9 of 5, and the second, this one, from 0.2 to 1.6. No move the model makes on its own was lost.

Two limits. The tasks ask for moves a good model tends to leave out, so the low scores without the skill do not measure the
model in general, and most of the expected moves were missed with it too. In the first test one criterion was read more
strictly for the answers without the skill; read evenly, its 0.7 becomes 1.0.

With the skill, answers give a business number a normal range by hour and day, show the load on each reviewer, look for
circular dependencies before a system is split, and cause a failure on purpose to see the alarm go off.

Five moves are not among its rules, so say them yourself. Never give a score to an agent as its goal. Read the size of the
changes beside the four delivery metrics. Check the latest deployment first when something breaks. Count the agents in both
estimates of a price. Break old circular dependencies while they are small. The tests asked for the first four, and no answer
made any of them, with the skill or without.
