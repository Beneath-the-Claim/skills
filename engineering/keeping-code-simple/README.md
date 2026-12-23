# Rules from *A Philosophy of Software Design*, as a skill for engineers who direct coding agents

Rules from *A Philosophy of Software Design* by John Ousterhout (second edition, 2021): the design principles that
still hold, or hold harder, now that AI agents write much of the code. Nothing in the book broke; the principles that
bend are given in the form in which they still hold.

Free. One folder in the open Agent Skills format: `keeping-code-simple/SKILL.md` plus three reference files. Copy the
folder into your agent's skills directory.

- The main rulings, argued in full: [the
  verdict](https://beneaththeclaim.com/writing/a-philosophy-of-software-design-in-the-age-of-ai/)
- The book in its own world: [the
  review](https://beneaththeclaim.com/writing/a-philosophy-of-software-design-in-its-own-time/)

The skill is not affiliated with, sponsored by or endorsed by the book's author or publisher. It names
the book's ideas in short labels, some of them the book's own words, and reproduces no passage from it.

## Tested

Tested once, on three tasks the skill had never seen, written by an AI agent that had read the verdict and not the
skill. Each task was answered three times with the skill and three times without, and two other agents scored the
answers blind against five criteria a task, fixed in advance. The skill raised the average from 1.0 to 1.9 of 5.

The gain was uneven. Planning the clean-up of a large class went from 0 to 3.0: every answer with the skill asked for a
second design on a different central idea, a search for each new name and the list of files the agent had searched for
or opened, and no answer without it did. Error handling around an outside service went from 2.0 to 2.3. Documenting an
undocumented system went from 1.0 down to 0.5, so do not reach for the skill there.

After the test an AI agent that had no part in making it checked the skill, and three lines were corrected: it now
says that it is not for documenting an existing system, a method's name is judged together with its class, and a
comment also states what an operation promises its caller. The test was not run again.
