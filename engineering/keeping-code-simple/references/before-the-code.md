# Before an agent writes the code

Detail for planning. The seven moves in `SKILL.md` apply; this file does not repeat them.

## The order of work

1. **Survey.** An agent lists every place that already holds part of the decision, without editing. A person rules on
   the differences: some are bugs, some are requirements.
2. **Two designs, two central ideas.** Useful pairs: the caller asks for an action or reports an event; the module
   holds the state or the caller passes it in; one general operation or one for each use.
3. **Choose by three questions, put to the agent for each design.** Could a smaller interface
   still do everything today's callers ask? Would each operation serve more than the one case it was written for? How
   much code must today's caller write around it? (Three questions for
   interface generality, chapter 6: *bends*, because someone now has to ask them.) Aim for an interface a little more
   general than today's caller, and build only what is needed now. (Somewhat general-purpose modules, chapter 6:
   *holds*.)
4. **Interface comments, agreed.** They are the brief for the agent that writes the body, and the last cheap moment to
   change the design.
5. **Tests handed over after the interfaces are settled**, and failures handed back to the agent to repair. An agent
   sent from one test to the next will not stop to design. (Test-driven development is tactical programming, chapter
   19: *holds*.)

## What an interface comment says

What the operation does, in terms of what the caller sees. Each argument with its unit and limits. The result. Side
effects. Each error the caller must deal with, and each awkward case that is normal behaviour. What must be true before
the call. It leaves out how the work is done. (What an interface comment contains, chapter 13: *holds*; Formal and
informal parts of an interface, chapter 4: *strengthens*.)

## Decide where the hard part goes

- **Inside the module, before several generated callers each solve it their own way.** (Pull complexity downwards,
  chapter 8: *holds*.) A setting the module could work out for itself is work passed to the caller. (Avoid
  configuration parameters, chapter 8: *holds*.)
- **A decision that has to live in more than one place gets a note where the change begins**, listing the other files,
  in words a search will find. (Document cross-module decisions where developers look, chapter 13: *strengthens*.)
- **Give values that must not be mixed up their own types.** (Different names or types for different kinds, chapter 14:
  *strengthens*.) A type rejects the mistake on every line without anyone's attention.
