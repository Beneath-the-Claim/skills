# Merging, releasing, and who owns what

Detail for the rules in `SKILL.md`. Apply those first.

## One route to production

- Every change takes the same route, the urgent ones included, and the route records what was checked. (Deployment
  Pipeline: *strengthens*.)
- Fast checks first, for a verdict in minutes; then the thorough ones on that same build. (The Simplest Deployment
  Pipeline: *holds*.)
- The agent that made a change stays on it until the route has given its verdict. (Be the First to See Your Mistakes:
  *bends*.)
- Broad tests of the whole system at the end of the route force large batches. Prefer narrow tests that say where the
  fault is, and keep the broad ones for a few journeys that matter most. (End-to-End Testing as a Gate: *strengthens*;
  Choose the Right Testing Strategy: *strengthens*.)
- Where another team's service is involved, a contract test states what each side may rely on. (Contract Testing Between
  Microservices: *strengthens*.)
- Set a pass or fail line for speed and load. Only a person moves it. (Pass/Fail Performance Thresholds: *strengthens*.)
- After a release, check at once that it is up and configured correctly, then let a few users have it first. (Smoke Tests
  and Configuration Checks: *holds*; Canary Release: *holds*.)

## An unreliable test

1. Treat it as a failure. Only a named person, never the agent, may take it out of the blocking set, with a date by which
   it is repaired and back.
2. Find which of the three causes it has: shared data, waiting for time, an environment nobody can rebuild.
3. Repair the cause for the whole suite, not only for this test.
4. Until then, treat every failure as real. An agent cannot tell a flaky test from a fault of its own.

## What to measure

Put the share of changes that cause trouble, and the time to recover, beside speed. Agents raise speed cheaply, so speed
alone hides the cost. (Put Measures in Place: DORA Metrics: *strengthens*.)

## Owning the result

- Whoever directed the agent answers for the outcome. ('It's Not My Problem': *strengthens*.)
- Code that no person has read is the new silo: a second person can explain every part before it grows.
- Newer engineers need time at the keyboard with an experienced guide beside them, because agents take away the practice
  they used to learn from. (Strong-Style Pairing: *strengthens*.)
