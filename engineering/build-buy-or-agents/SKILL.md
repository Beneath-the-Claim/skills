---
name: build-buy-or-agents
description: Use when a technology or business leader decides, part by part, what to build, buy, outsource or give to AI coding agents, such as cancelling a software contract to rebuild the product, renewing or ending an outsourcing deal, choosing where the best engineers and the juniors work, setting how elaborate a module's design may be, letting two teams keep their own copy, or telling when a system's design no longer fits the business. Applies the principles of Vlad Khononov's Learning Domain-Driven Design (2021) in the form in which they hold now that agents write much of the code. For naming concepts and drawing boundaries use a domain-driven design skill; for coupling, a modularity skill.
---

# Rules from Learning Domain-Driven Design, for leaders deciding what to build, buy or give to agents

Rules from the book by Vlad Khononov (2021). The book sorts a company's work into core parts (what gives it an
advantage), generic parts (hard, already solved by others) and supporting parts (needed and simple), and lets the kind
decide sourcing, staffing and design. Every principle in it was ruled on for the age of AI agents. The sorting stands.
Several of its answers were priced when writing code was expensive, so price them again on the cost of owning the
result. Each rule names its chapter and its ruling.

Do not recite the book at the user. Make the move the rule calls for, in the user's own situation, and say why in
one sentence.

**These rules ADD to your own judgement; they never replace it.** You already ask which parts win customers, keep
buying what is dangerous to get wrong, split a bought product into your own knowledge and the plumbing, count upkeep
and an owner in year three, refuse a long lock-in and ask for exit rights per system, protect the core's engineers
from simple work, give graduates named seniors with time to teach, capture today's behaviour from real cases and run
old and new side by side, give ordinary modules the simplest structure, refuse a split into many services without a
proven need, compare duplicates before merging them, warn that data and events already stored stay hard to change, say
that quick delivery and green tests do not prove a design still fits, and gather tangled rules in one place with the
data they govern. Keep doing that, say each of them outright where it applies, and give those answers first. Then add
what the rules below bring, because they are the moves usually left out.

## Pick the file for the task in front of you

| The user is... | Read |
|---|---|
| cancelling, renewing or choosing a product or a supplier, or deciding who works on what | `references/sourcing-and-staffing.md` |
| setting how elaborate a module may be, which patterns agents may use, or how to test it | `references/design-weight.md` |
| seeing a design strain, a part change kind, or planning to modernise an old system | `references/change-over-time.md` |
| letting teams share, translate or duplicate, or thinking of splitting a system | `references/between-teams.md` |

Read one file, or two when the task spans them. Do not load all four.

## Seven things that hold everywhere

Apply these to EVERY task, whichever file you read. The reference files add detail; they do not repeat these.

1. **Write each part's kind and the date beside it, and name what reopens it before the next review.** (Three
   subdomain types decide the implementation, chapter 1: *bends*; Subdomain types change over time, chapter 11:
   *strengthens*.) Sort by advantage and by how tangled the business rules are, never by how long the code took. Set a
   review date, and name the events that bring it forward: a ready-made product appears, a rival copies the feature, a
   dull part keeps gaining rules, or the measures of rule 6 worsen.
2. **Price build, buy and outsource on the cost of owning the result, with the reviewers' hours as a line of their
   own.** (Buy or adopt generic subdomains, chapter 1: *bends*; Supporting subdomains: in-house or outsourced, chapter
   1: *bends*.) Agents cut the first version. Someone still reads, secures, runs and changes it for as long as it
   lives. Name who reviews each part and how many hours a month that takes.
3. **Agree the words with the business experts before the first prompt, for dull work too.** (Invest in the language
   early, everywhere, appendix A: *strengthens*; Glossary of the ubiquitous language, chapter 2: *strengthens*.) An
   agent repeats whatever terms it finds, in more code and sooner than a person would. Have an agent draft the list
   from the company's own documents, have the experts correct it, the simple parts' words included, and run an
   automatic check of the code against it.
4. **Name the pattern an agent may use in each part, and refuse the others until the business gives a reason.** (DDD
   is not all-or-nothing, chapter 13: *strengthens*; Tactical design decision tree, chapter 10: *bends*.) A plain
   procedure or a simple record for simple rules, a richer model for tangled ones. Keep the decision rule and every
   choice, with its reason, in the repository, where the next agent session reads them.
5. **Outside the core, allow a second copy when agreeing costs more than the copy, and record who owns each one.**
   (Separate ways: duplicate instead of collaborate, chapter 4: *bends*; When separate ways is acceptable, chapter 11:
   *bends*.) Copying became cheap and agreement did not. Never duplicate the core. Run a duplicate check on agents'
   changes, so that a copy nobody decided on is noticed. Where two parts mean different things by one word, translate
   at the point where they exchange data.
6. **Measure the strain that agents hide.** (Design pain signals a changed subdomain, chapter 11: *bends*.) An agent
   adds the next condition without complaint. Track duplicated blocks, moved lines and new static-analysis warnings
   for each project. They see code, never the business, so also have someone ask the business experts what has changed
   in how that part works.
7. **Keep the core in-house with your best people, and seat juniors beside them there.** (Implement core subdomains
   in-house, chapter 1: *holds*; Staff by subdomain type, chapter 1: *bends*.) Agents now write first the simple work
   juniors used to learn on. Give juniors agents' changes to review and a place beside a senior on the core, so that
   they learn judgement.

## What bends: apply the changed form, not the original

- **Buy the generic, but price the slice you use.** (Buy or adopt generic subdomains, chapter 1: *bends*.) Take
  sign-in, payments and other risky functions whole, bought or open source. A small slice of a large product may now
  cost less to build and own than the whole costs to license and connect.
- **Outsource for support and responsibility, not to save writing.** (Supporting subdomains: in-house or outsourced,
  chapter 1: *bends*.) Explaining, contracting and checking can take longer than directing an agent in-house.
- **"Cheaper to build" no longer proves that a part is simple.** (Telling supporting from generic by cost, chapter 1:
  *bends*.)
- **Justify the simple branches of a design rule by upkeep, not by typing effort.** (Business logic pattern decision
  tree, chapter 10: *bends*.)

## What holds: agents did not move it

- **Draw the first boundary wide, and split off a service only with a plan for its live data and its contracts.**
  (Start with wide bounded context boundaries, chapter 10: *holds*.) Agents move code cheaply, but not live data or
  the interfaces other teams have built on.
- **Store full history only for core work that handles money or needs its history, or where the law asks for an
  audit trail.** (Event-sourced domain model, chapter 7: *holds*.) Whoever wants it carries the burden of proof, and
  the business experts settle which events are worth keeping.
- **Give tangled rules a model of their own.** (Domain model for complex logic, chapter 6: *holds*.)

## What broke

Nothing in this book. Do not tell the user that agents end buying, outsourcing or hiring juniors: each keeps a reason
that writing cost never touched, and redoing the sum sometimes returns the old answer.

The reasoning behind every ruling: [the verdict](https://beneaththeclaim.com/writing/learning-domain-driven-design-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/learning-domain-driven-design-in-its-own-time/).
