# Rules from *Ask Your Developer*, as a skill for leaders who brief developers and agents

Rules from Jeff Lawson's *Ask Your Developer* (2021): the ideas that still hold, or hold harder, now that agents
write much of the code. One idea breaks, story points as each team's trend, and the skill says not to apply it; the
ideas that bend are given in the form in which they still hold.

Free. One folder in the open Agent Skills format: `briefing-developers-and-agents/SKILL.md` plus two reference files.
Copy the folder into your agent's skills directory.

- The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/ask-your-developer-in-the-age-of-ai/)
- The book in its own world: [the review](https://beneaththeclaim.com/writing/ask-your-developer-in-its-own-time/)

The skill is not affiliated with, sponsored by or endorsed by the book's author or publisher. It names
the book's ideas in short labels, some of them the book's own words, and reproduces no passage from it.

## Tested

On three tasks written by an AI agent that had read the verdict and not the skill, answers made **4.4 of 5 expected moves with it and
2.6 without**. Three fresh runs per task and arm, answers filed under random ids, two blind graders who agreed on
115 of 120 scores, and six hidden control answers that scored 5 and 0 as they should.

What that means and what it does not:

- The bare model already makes some of these moves: it replaces activity counts with a customer measure, refuses to
  cure a late project with more agents or contractors, will not read a pull-request count as progress, and keeps
  some work for juniors to do without agents.
- The gains are about ownership: small teams each led by one person whose only job is the mission, a written
  hypothesis before each project, only people who understand a change merging it, a named person paged for what an
  agent wrote, and juniors trained to frame problems and judge agent output.
- One move scored lower with the skill: one answer of three put a single team on the customers' problem instead of
  asking each department to bring its own problem rather than a ready-made use case.
- The test shows that answers make the moves. It does not show that the advice would work.
- Author, answering model and graders were the same model family. Three runs a cell, one skill version, one run of
  the test.

The skill was written against what the bare model leaves out on three other tasks, made for its development. The
bare model already turned feature tickets into problem briefs, counted the cost of running what agents build, made
the requesting team own a change in production and dropped story points. It did not put developers in front of
customers on a schedule, buy for what a vendor's code hides, name one leader whose only job is the mission, cap
work at what reviewers can finish, or keep the learning with the people. Those are the moves in the five rules of
`SKILL.md`.

After the test an AI agent that had no part in making it checked the skill, and four lines were corrected: when a
cheap copy is not worth building, the four things a team trades, the chapter one idea comes from, and what the book
says about story points. The test was not run again.
