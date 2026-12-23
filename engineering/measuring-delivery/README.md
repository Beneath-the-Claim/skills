# Rules from *Accelerate*, as a skill for teams whose agents write much of the code

Rules from *Accelerate* (2018; its authors are Nicole Forsgren, Jez Humble and Gene Kim): the ideas on measuring and improving software
delivery that still hold, or hold harder, now that AI agents write much of the code. Nothing in the book broke; the ideas that
bend are given in the form in which they still hold.

Free. One folder in the open Agent Skills format: `measuring-delivery/SKILL.md` plus three reference files. Copy the folder into
your agent's skills directory.

- The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/accelerate-in-the-age-of-ai/)
- The book in its own world: [the review](https://beneaththeclaim.com/writing/accelerate-in-its-own-time/)

The skill is not affiliated with, sponsored by or endorsed by the book's authors or publisher. It names
the book's ideas in short labels, some of them the book's own words, and reproduces no passage from it.

## Tested

Twice, one version at a time, each on three tasks the skill had never seen, written by an AI agent that had read the verdict
and not the skill. Each task was answered three times with the skill and three times without it, and two more agents scored
the answers blind, without knowing which was which, against five expected moves a task.

| Version | With the skill | Without it |
|---|---|---|
| 1 | 1.5 of 5 | 1.4 of 5 |
| **2, this one** | **2.4 of 5** | **0.4 of 5** |

Version 1 did not help, so it was rewritten. The two versions had different tasks, so compare across a row and not down a column.
The agents that had the skill were told to read it first, and the test shows that answers make these moves, not that the advice
works. Two more limits: the tasks ask for moves a good model tends to leave out, so the low score without the skill says little
about the model in general, and the answers with the skill still missed more than half of the expected moves.

Two moves stand in its rules, and yet none of the six answers to the task that called for them made either. Ask for them
yourself: cut the work before an agent starts on it, and let a person decide when a test is red.

After the test an AI agent that had no part in making it checked the skill, and four sentences were corrected: what an agent may do about a red test, which wait
to remove, what to set as a leader's target, and the years of the book's surveys. The test was not run again.
