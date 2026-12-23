# From a request to a tested change, in new code and in old

Detail for the rules in `SKILL.md`. Apply those first.

## From a request to something an agent can build

1. Ask who is stuck and what should happen for them instead. A request that names a table, a screen or a job is a solution:
   find the need behind it. (User Stories, Not Technical Requirements: *bends*; What the Software Does, Not How: *holds*.)
2. Write one or two examples with the person who asked: the situation, what the user does, what they get. Start with the
   simplest one that is worth something to a real user. (Given-When-Then: *holds*; Start with the Simplest Scenario:
   *holds*.)
3. Use one word for one thing in the talk, the example, the test and the code. (Collaborate in a Ubiquitous Language:
   *strengthens*.)
4. Then let the agent draft its plan from the examples, and have a person approve it.
5. Ask "what happens if...?" for the paths that fail: twice at once, too late, half done, gone. (Avoid Happy-Path Magical
   Thinking: *holds*.)

## The loop with an agent

1. A person writes or approves the test. The agent says how it expects the test to fail, then runs it and sees it fail that
   way. (Red, Green, Refactor: *bends*; Predict the Test's Outcome: *holds*.)
2. The agent makes the smallest change that passes it.
3. The agent tidies what it wrote; the tests still pass.
4. Merge. Then the next test.

Keep the slow and unpredictable parts (the network, the clock, other systems) at the edges, thin and replaceable, so that
most checks run in seconds. (Minimise and Abstract the Edges: *holds*; Fake Dependencies at Points of Measurement:
*holds*.)

## Old code without tests

1. Record what the code does today, oddities included, for the paths you will touch. This is a recording of behaviour and
   not a statement of what is right.
2. A person holds the recording. When a change alters it, a person decides whether the new result is wanted; the agent
   never re-approves it.
3. Make the part you need testable, then make the change. (Refactor to Testability: *strengthens*.)
4. Never mix a change of behaviour with a change of structure in one merge. (Refactor Continuously, Preserving Behaviour:
   *strengthens*.)
5. Remove dead code and stale comments, in a merge of their own.
