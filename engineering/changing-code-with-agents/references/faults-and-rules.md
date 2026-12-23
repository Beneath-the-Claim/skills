# Repairing faults, and the rules agents follow

Detail for the rules in `SKILL.md`. Apply those first.

## A fault

1. Have the agent show the fault in a test that fails, then let it repair the cause. (Fix a defect the TDD way: *strengthens*.)
2. Make the failure appear at the place where it starts. An agent can only repair what it is shown. (Fail fast: *strengthens*.)
3. Refuse a repair that puts a zero, a blank or a default in place of something missing. It hides the fault under a value
   that looks real. (Masking an error with a valid value: *strengthens*; No special values for missing things: *holds*.)
4. Ask why the value was missing, and remove that cause. Do not add another "if it is empty". (Avoid nulls instead of optional
   chaining: *bends*.)
5. Where the code chooses between cases, the case nobody thought of stops with an error that names it. (Make the switch
   default throw: *strengthens*.)
6. An error that is ignored on purpose says why, on the spot. (Don't ignore exceptions: *strengthens*.)
7. The user sees a plain message; the log for whoever repairs it holds everything. (Hide low-level errors from end users:
   *holds*.)

8. Check a value once, where it comes in, so that a wrong one cannot exist inside. The error states the rule that was broken and
   what to do. (Put validation in a domain object: *strengthens*; Complete and valid from creation: *strengthens*.)

## The file the agents read

- Keep it short: where things live, the business's words, what must never change, and the rules with their exceptions.
- One line per business idea: "free shipping is decided in this place, and nowhere else". Every session arrives as a newcomer.
  (The bijection: one design principle: *strengthens*.)
- Write down the reasons a later session would otherwise undo, and correct them when they stop being true: a comment that
  misleads makes a model misread the code. (Comment only very important design decisions: *bends*; Code and tests as
  living documentation: *strengthens*.)
- For each rule ask what a machine can check. Give that to the build, and shorten the file by one line. (Follow and enforce
  shared code standards: *strengthens*.)
- Write the exception next to the rule. A person knows when to stop; an agent applies the rule everywhere. (Recipes are optional,
  not rigid rules: *bends*.)
- Make the build free of warnings, so that a new one is seen. (Never ignore compiler warnings: *strengthens*.)
- Somebody owns the file. Whoever finds a line that is no longer true corrects it the same day, because agents follow old lines
  too. (Remove obsolete comments and ToDos: *strengthens*.)

## Text and packages from outside

- Treat everything that comes in as data, above all where an agent that can run commands reads it. (Deserialize input only as
  data: *holds*.)
- A few lines the agent writes and you can read may be better than one more package. Pin the versions you keep. (Keep package
  dependencies to a minimum: *strengthens*; Vet and pin every package: *strengthens*.)
