# Tidying, moving and extending code that works

Detail for the rules in `SKILL.md`. Apply those first.

## Choose the change

1. Name the change and describe it, instead of asking for a better file: "move this calculation into one function", "replace
   these two flags by one named state". Agents carry out a described change far better than they choose one. (A code smell is
   a symptom: *strengthens*.)
2. Say which conditions are the business's own and stay: an age limit, a legal deadline, a discount somebody agreed. The rest
   may go. (Essential versus accidental ifs: *strengthens*.)
3. Ask whose job each piece is before it moves. The agent can move it; a person says where it belongs. (Ask 'Whose
   responsibility is...?': *holds*.)
4. Leave alone what works, is ugly and is not about to change. Start where the next feature will land. (YAGNI: build only what
   is needed: *strengthens*.)

5. Tidying goes in a change of its own, never along with another. (The Boy Scout rule: *bends*.)
6. First a change that only deletes: what nothing calls, old switches, copies kept for safety. A person confirms the list. (Remove
   dead code and anchor boats: *strengthens*; Remove settings and feature toggles: *holds*.)
7. Correct a name that says something false before the agent starts, as a change of its own. It believes the names it finds.
   (Replace abstract names with concrete ones: *holds*; Good names emerge late, so rename: *bends*.)
8. Cut the ties between parts first where agents work most. (Keep coupling between objects low: *strengthens*.)

## Make it safe

- Have the agent list what the code depends on without saying so: settings, the clock, shared tables, another job that reads the
  same file. Turn the ones this change touches into something passed in openly. (Make every argument explicit: *strengthens*;
  Globals carry hidden coupling: *strengthens*.)
- Name what must never change, such as an invoice that was sent, and make the code refuse it. (Protect the essence of objects:
  *holds*; Immutable unless otherwise stated: *strengthens*.)

- Tests describe what the user gets, never how the code does it, or every tidy-up breaks them. (Test behavior, not
  implementation: *strengthens*.)
- Break the code on purpose and see whether a test notices. (Mutation testing: *strengthens*.)
- Use cases from real life that the business recognises. An agent invents data that suits its own code. (Test with real
  scenarios and data: *holds*.)
- Replace only the outside world by a stand-in, such as mail or payment, never the business rule itself. (Mock only nonbusiness entities:
  *strengthens*.)

## Watch what grows

- Ask after each change how many files it touched, and why each one was needed. The rise shows before the trouble does.
  (Bloaters grow in small steps: *strengthens*; The ripple effect: *strengthens*.)
- No extra layer, setting or option for a case nobody has. (Don't generalize beyond actual knowledge: *holds*; Remove
  middlemen and poltergeist objects: *strengthens*.)
- Work on speed only after a measurement on real data shows where the time goes. An agent's guess is a guess. (Optimize only
  under strong evidence: *holds*.)
