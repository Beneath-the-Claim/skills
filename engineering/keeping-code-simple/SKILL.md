---
name: keeping-code-simple
description: Use when an engineer directs coding agents and wants the code to stay easy to understand and change - planning a module or feature before an agent builds it, choosing between designs, settling interfaces, reviewing an agent's pull request, deciding how errors and special cases are handled, naming things, writing or checking comments, splitting or joining methods and classes, or writing the standing instructions agents load. Not for documenting an existing system that has no comments. Applies the design rules of John Ousterhout's A Philosophy of Software Design (second edition, 2021) in the form in which they hold now that agents write much of the code.
---

# Rules from A Philosophy of Software Design, for engineers who direct coding agents

Rules from the book by John Ousterhout (second edition, 2021). The book holds that the hard part of software is
understanding it, so every design choice is judged by how much the next reader has to know. Every principle in it was
ruled on for the age of AI agents, and none broke. An agent writes code quickly, starts each session without memory,
and does not say when something was hard to name or describe. The reviewer did not write the code. So the rules about
what the code says for itself matter more, and the warnings a programmer used to feel have to be asked for. Each rule
names its chapter and its ruling.

Do not recite the book at the user. Make the move the rule calls for, on the user's own code, with the user's own
names, and say why in one sentence.

**These rules ADD to your own judgement; they never replace it.** You already settle the interface before the code,
ask for alternatives with the calling code written out, judge a module by what a caller must know, fold together
classes that only forward, give a decision that leaked into two places one home, put
the hard part inside the module and not in its callers, replace flags with named operations,
refuse line limits, follow a swallowed error to the user, test through the public interface, move old callers over in
small pull requests with a check against the old route, check who may see the data, keep a map of modules, and reserve
time for repair. Keep doing that and give those answers first. Then add what the rules below bring, because they are
the moves usually left out.

## Pick the file for the task in front of you

| The user is... | Read |
|---|---|
| planning a module, a feature or a change before an agent writes it | `references/before-the-code.md` |
| reviewing what an agent wrote, or deciding what to send back | `references/reviewing-agent-code.md` |
| writing the standing instructions agents load, or setting team habits | `references/standing-instructions.md` |

Read one file. Read two only when the task spans them.

## Seven moves usually left out

Use the ones the task calls for.

1. **Test every important name with a search.** (Names should be precise, chapter 14: *strengthens*; Use names
   consistently, chapter 14: *strengthens*.) Search the codebase for the proposed name. If the results are mostly
   something else, reject it. Judge a method's name together with its class, and keep a name that an interface, a
   framework or the neighbouring code already fixes. Names such as Manager, Handler, Processor, Helper, data and process fail this almost
   everywhere. A piece split off from a method has to pass it too. Use one name for one thing, so that one search finds every use. An agent finds code mostly by
   searching text, and meets each name fresh in every session.
2. **Ask the agent what was hard.** (Hard to Pick Name, chapter 14: *bends*; Hard to Describe, chapter 15: *bends*.)
   It will not volunteer this. Have it list what it struggled to name, what needed a long explanation, which special
   cases it added and what it assumed. Something hard to name is often two things: ask what one thing the name stands
   for, and split it if there is no answer.
3. **Ask which files it searched for and opened, and look for what is missing from the list.** (Unknown unknowns,
   chapter 2: *strengthens*.) A review shows what changed and never what was missed. Compare the list with the places
   you know the change should reach. Where a decision has to live in more than one place, leave a note where the change
   begins that names the others.
4. **Ask for a second design built on a different central idea.** (Design it twice, chapter 11: *strengthens*; Compare
   alternatives, then pick or combine, chapter 11: *holds*.) Left alone, a model offers variations on its first idea.
   Have each design state its central idea in one sentence; if the two sentences say the same, ask again and rule out
   the first idea by name. Compare them by what a caller must know and what each hides. The person who answers for the
   system chooses, or combines them.
5. **Have the interface comments written and agreed before any body exists.** (Write the comments first, chapter 15:
   *strengthens*; Keep implementation out of interface comments, chapter 13: *holds*.) One for each public operation:
   what it does, its arguments and result, its side effects, its errors. The agent that fills in the body knows only
   what was written down. Then read each comment as a test: if it is long, or has to explain the implementation, the
   design is shallow, however smoothly the comment reads. Ask a model that exact question about the interface, because
   models judge a named flaw much better than an open one. Hand the tests over once the interfaces are settled, and hand
   the failures back to the agent to repair.
6. **Decide yourself which awkward cases are normal behaviour, and which errors must stay visible.** (Define errors out
   of existence, chapter 10: *holds*; Taking exception hiding too far, chapter 10: *strengthens*; Rarely run handlers
   hide their bugs, chapter 10: *strengthens*.) Where an operation can treat the awkward case as normal, such as an
   empty result or a thing already deleted, no caller has to catch it: record that meaning in the interface comment.
   This fits only a few cases, and it changes a meaning; catching an error and returning nothing only hides it.
   Require a test that forces each remaining failure to happen.
7. **Check that the comments are true and give the reasons.** (Make time for comments up front, chapter 12: *bends*;
   Comments describe what isn't obvious from code, chapter 13: *strengthens*.) A generated comment reads well even when
   it is wrong, and a false one misleads the next session. Set aside review time in which someone who knows the
   intent supplies the why and checks the rest against the code.

## What bends: apply the changed form, not the original

- **Budget design in the hours people spend directing and reviewing**, not as a share of coding time. (Invest 10-20%
  of development time, chapter 3: *bends*.)
- **Improve the design as you go, but name the improvement and keep it out of the feature's pull request.** (Improve
  the design with every change, chapter 16: *bends*.)
- **Comment what a reader could not otherwise know**, in place of a comment on everything. (Comment every class,
  variable and method, chapter 13: *bends*.)
- **Change a convention when the new one is better, but convert every use and have a check reject the old form.**
  (Don't change existing conventions, chapter 17: *bends*.)

Nothing in the book broke. That is no reason to apply every rule: the book itself asks for moderation. A small script
needs none of this, and a finding that would not make the code easier to understand or change is not worth sending
back.

The reasoning behind the rulings: [the verdict](https://beneaththeclaim.com/writing/a-philosophy-of-software-design-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/a-philosophy-of-software-design-in-its-own-time/).
