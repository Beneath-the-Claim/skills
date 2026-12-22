# How heavy a design may be, and how to test it

Read this when the user is setting how elaborate a module may be, which patterns agents may use, or how to test. The
rules in `SKILL.md` still apply; this file adds the detail.

## The decision rule to put in the repository

Ask in this order, for one part at a time (Business logic pattern decision tree, chapter 10: *bends*; Architecture
follows the business logic pattern, chapter 10: *holds*):

| The part... | Pattern | Architecture | Most tests |
|---|---|---|---|
| is core, and handles money, needs deep insight into its own history or must keep an audit trail | event-sourced model | commands and queries apart | unit |
| has tangled rules | domain model | rules in the middle, technology at the edges | unit |
| has simple rules over complicated data | record objects | layers with a service layer | integration |
| has simple rules and simple data | one plain procedure per operation | as few layers as possible | end to end |

It is a starting point and allows exceptions, each with a written reason (A design heuristic, not a rule, chapter 10:
*bends*). For each part, write down: its kind and date, the pattern allowed, the reason, and who can change it.

## Keep agents inside it

- **Start with the simple pattern; move up when the rules demand it.** (Prefer simple tools over advanced patterns,
  chapter 10: *strengthens*; Choose what fits now, evolve later, chapter 11: *strengthens*.) Agents make a later move
  cheaper too, which makes starting simple the safer bet.
- **"Core" is not a licence for heavy patterns.** (A core business may need simple software, appendix A:
  *strengthens*.) If the profit comes from something other than clever software, heavy patterns only add weight.
- **Never let one style rule the whole system.** (No one architecture for everything, chapter 8: *bends*.) Separate
  the parts first (Architectural slices per subdomain, chapter 8: *strengthens*), because an agent copies the code
  around it and carries the wrong pattern across a mixed module.
- **Ask what rule each heavy object protects.** (Aggregates everywhere, in name only, appendix A: *strengthens*.) A
  model turns every noun into a neat-looking object on request. No rule to protect, no object.
- **Keep plain procedures out of the core.** (Transaction script, chapter 5: *strengthens*.) An agent that sees part
  of the code writes the same rule again, and the copies drift.
- **Simplify an overbuilt simple module when you next change it, not as a project of its own.** (Overdesign: domain
  models everywhere, chapter 5: *strengthens*.) People pay for its weight at every review.

## Test it

- **Have a person write or check the expected results.** (Testing strategy follows the patterns, chapter 10: *bends*.)
  An agent that misread the requirement puts the same mistake in the code and in its test.
- **Follow the pattern**: many fast unit tests for tangled rules (Testing pyramid for domain models, chapter 10:
  *strengthens*), integration tests for record objects (Testing diamond for active record, chapter 10: *holds*), and
  whole-workflow tests for plain procedures, which survive an agent's complete rewrite (Reversed testing pyramid for
  transaction scripts, chapter 10: *strengthens*).
