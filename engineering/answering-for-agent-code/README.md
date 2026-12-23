# Rules from *The Clean Coder*, as a skill for programmers who answer for agents' code

Ideas from Robert C. Martin's *The Clean Coder* (2011): the ones that still hold, or hold harder, now that agents write much
of the code and a person still answers for it. The one practice that breaks is named so that nobody applies it by habit, and
the ideas that bend are given in the form in which they still hold.

Free. One folder in the open Agent Skills format: `answering-for-agent-code/SKILL.md` plus two reference files. Copy the
folder into your agent's skills directory.

- The book on its own terms: 3.3 of 5. In the age of AI-augmented work: 4.0 of 5. The verdict in a line: answering for the
  code strengthens, one practice breaks.
- The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/the-clean-coder-in-the-age-of-ai/)
- The book in its own world: [the review](https://beneaththeclaim.com/writing/the-clean-coder-in-its-own-time/)

The skill is not affiliated with, sponsored by or endorsed by the book's author or publisher. It names
the book's ideas in short labels, some of them the book's own words, and reproduces no passage from it.

## Where these ideas stand in the book

The skill names each idea it rests on beside its ruling. By chapter of the book:

- **Chapter 1, Professionalism:** Do no harm to function; QA should find nothing; Do no harm to structure; The Boy Scout rule; Practise a repertoire until known cold; Mentoring: learn by teaching
- **Chapter 2, Saying No:** Professionals say no; Negotiate to the best possible outcome; Say no when stakes are highest; Head off the disaster; There is no trying; Hold the estimate under pressure
- **Chapter 3, Saying Yes:** Telltale words of noncommitment; Noncommittal language plays the victim; I will . . . by . . .; Commit to actions, not outcomes; Raise a red flag early; Never trade discipline for a date
- **Chapter 4, Coding:** Being late: three honest dates; Hope is the project killer; Rushing: hold to your estimates; The definition of done; 3 AM code; Keep context outside your head
- **Chapter 5, Test Driven Development:** The three laws of TDD; TDD is not a magic formula
- **Chapter 6, Practicing:** Turnaround time now demands practice; The Coding Dojo
- **Chapter 7, Acceptance Testing:** Late ambiguity in requirements; Acceptance tests serve communication and clarity; Who writes acceptance tests, and when; Continuous integration runs every test; Stop the presses on broken builds
- **Chapter 9, Time Management:** Messes: clean them at once; Blind alleys: stop digging
- **Chapter 10, Estimation:** Keep estimates and commitments distinct; An estimate is a distribution; PERT trivariate analysis; Setting optimistic expectations
- **Chapter 11, Pressure:** Others' promises are not your commitment; Crisis discipline
- **Chapter 14, Mentoring, Apprenticeship, and Craftsmanship:** Mentoring by manual and by observation; A true mentor, not hard knocks; Supervised practice before high-stakes work; Supervision must be technical
- **Appendix A, Tooling:** Programmers are detail managers

## Tested

Two versions were tested, each on three tasks written by an AI agent that had read the verdict and not the skill. The
version here, the second, made **3.5 of 5 expected moves with it and 0.7 without**; the first made 3.3 with it and 1.2
without. Three fresh runs per task and arm, answers filed under random ids, two blind graders who agreed on 119 of 120
scores in each round, and six hidden control answers per round that scored 5 and 0 as they should.

What that means and what it does not:

- The gains are permission and proof: an agent that may report that something cannot be done, a list of the choices it made
  where the brief was silent, a test seen failing before it starts, no approvals by tired people, and hours in which the
  senior programmers still solve something by hand.
- Gaps remain. Four moves of the second test were made by none of the six answers to the task that called for them: going
  back over what was already built for behaviour nobody had chosen, telling the team aloud that "it cannot be done by then"
  is an allowed answer, letting a junior watch a senior refuse something, and having a senior check what a junior learned
  from an agent's explanations.
- The first version pushed out three moves the model makes by itself. The second lost none in its test, but two of those
  three moves were not asked for again there.
- The test shows that answers make the moves. It does not show that the advice would work.
- The writer of the tasks, the answering model and the graders were all AI models of the same family. Three runs a cell.
