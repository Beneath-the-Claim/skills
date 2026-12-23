# Proof, faults and teaching

Detail for the rules in `SKILL.md`. Apply those first.

## Before an agent starts

1. Turn the request into a test the business would accept as "done", in words they can read. (Acceptance tests serve
   communication and clarity: *strengthens*.) If two people read it differently, settle that first.
2. See the test fail, for the reason you expect. A test that has never failed has shown nothing. (TDD is not a magic formula:
   *strengthens*.)
3. Put the plan and the next step in a file, so that a person or a new session can pick the work up. (Keep context outside your
   head: *strengthens*.)
4. Say how many tries the agent has before it stops and hands over. Agents dig fast and rarely stop on their own. (Blind alleys: stop
   digging: *strengthens*.)

## After a fault got through

- Write the test that would have caught it and see it fail on the old code.
- Ask where else the same decision was made. Look at the list of what the agent decided.
- Have every check run on every change, and treat a red run as the day's first job, with one named owner. (Continuous integration
  runs every test: *strengthens*; Stop the presses on broken builds: *bends*.)

## Teaching juniors

- "The agent wrote it" is no answer to "why did this change go in?". Say so kindly and once, and show what you would have checked.
  (Noncommittal language plays the victim: *strengthens*.)
- Before high-stakes work a junior does the same kind of work beside a senior. (Supervised practice before high-stakes work:
  *strengthens*.)
- The agent may explain; the senior shows what to refuse and when to stop. (Mentoring by manual and by observation: *bends*; A true
  mentor, not hard knocks: *holds*.)
- Teams can practise together: one small problem, everybody solves it, then all of them judge the agents' versions. (The Coding Dojo:
  *strengthens*.)
