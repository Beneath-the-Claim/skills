# Shaping a platform, and giving agents a remit, handoffs and access

Detail for rules 3 to 6 of `SKILL.md`. Apply the six rules there first.

## The platform

- **Keep it as small as it can be and still speed its users up.** Agents make a feature cheap to build and leave the
  cost of owning, explaining and learning it. For each request ask what it would take off its users and who will run it in
  two years; refuse what only the builder wants. (Thinnest viable platform, chapter 5: *strengthens*.)
- **Count agents among its users.** They need stable interfaces, documentation that matches the behaviour, clear error
  messages, and status they can read without asking a person. (Developer experience for platform users, chapter 5:
  *strengthens*; Platform as a product, chapter 5: *bends*.)
- **Judge it by what it lifts off its users,** not by what it ships. (Platform team, chapter 5: *strengthens*.)
- **Write its mission and a few principles down,** so that people and agents can tell what does not belong in it. (Platform
  mission and explicit principles: *strengthens*.)
- **Offer the easy path; do not mandate it.** Where safety needs a rule, put the rule in the permissions. (Golden paths over
  mandates: *bends*.)

## A remit for a group of agents

One page, agreed before the group starts:

1. Its purpose, one of four: carry a stream of work to users, coach other teams, hold one hard specialism, or run a service.
2. The human team that owns it, and the person to call.
3. What it may read, call and change, and what it may never touch.
4. When it must stop and ask.
5. What it leaves behind: the log, the evidence for each change, and the faults it found.
6. The date on which the remit is looked at again. Weeks, not months.

(Trust AI agent groups like teams, the Afterword: *bends*; Four fundamental team topologies, chapter 5: *holds*.)

## A handoff between agents

- Question each one first: would one agent with the whole context do this better? Splitting work by job title (one
  analyses, one writes, one tests) copies an old department, and each step loses context. (Conway’s law, chapter 1:
  *strengthens*.)
- Keep an independent check, such as a separate reviewer of the result, where the risk needs one. That is a control, not a
  step in the chain.
- What crosses: the goal, the limits, the decisions already made with their reasons, the interface agreed, and how the result
  will be checked. All of it at once, in writing, not over several turns.
- What an agent says about why it did something is a statement, not a record. Rely on the change, the tests and the
  log.

## Access between teams

| The two teams... | Their agents may |
|---|---|
| work closely together, until a stated date | read and propose changes in both teams' systems, with an owner approving |
| have one using the other's service | use the documented interface, and nothing behind it |
| have one coaching the other | read what the coached team shows them, and change nothing |
| have named none of these | nothing, until someone names one |

(Three team interaction modes, chapter 7: *holds*; Define and limit team interactions, chapter 7: *strengthens*;
X-as-a-Service interaction mode, chapter 7: *strengthens*; Extended collaboration blends architecture, chapter 7:
*strengthens*.)
