---
name: briefing-developers-and-agents
description: Use when a leader decides what developers and coding agents work on, and how. Covers writing briefs for developers and agents, deciding what to build and what to buy now that agents make building cheap, organising teams and ownership around agent-written code, funding experiments and big bets, putting developers in touch with customers, deciding who answers for code an agent wrote, and measuring teams once story points stop meaning anything. Applies the ideas of Jeff Lawson's Ask Your Developer (2021) that still hold now that agents write much of the code, in the form in which they hold.
---

# Rules from Ask Your Developer, for leaders who brief developers and agents

Rules from Jeff Lawson's book (2021). The book holds that every company is becoming a software company, so the
people who build its software should get problems to solve, not orders to carry out, and should work close to the
customer, in small teams that own what they ship. Every idea in it was ruled on for the age of AI-augmented work,
in which agents write much of the code. Each rule names its chapter and its ruling.

Do not recite the book at the user. Make the move the rule calls for, in the user's own situation, and say why in one
sentence.

**These rules ADD to your own judgement; they never replace it.** You already turn feature tickets into problem
briefs with a named customer, evidence and a measure of success, let engineers decide the solution and write the
agent's task, build only what customers choose the company for and buy the rest, count the cost of running and
securing what agents build and not only of writing it, use a working prototype to negotiate with a vendor, run a
new build in shadow beside the old one, make the team that asks for a change own it in production, require someone
who understands a risky change to approve it, run blameless reviews, drop story points for outcomes and delivery
measures, and cut a year-long bet into a funded quarter with a metric. Keep doing that and give those answers
first. Then add what the rules below bring, because they are the moves usually left out.

## Pick the file for the task in front of you

| The user is... | Read |
|---|---|
| deciding what to build, what to buy, or when to look again | `references/build-and-buy.md` |
| organising teams, ownership, review, planning or measurement around agents | `references/teams-and-delivery.md` |

Read one file, or both when the task spans them. The five rules below apply either way.

## Five things that hold everywhere

1. **Give everyone who builds the customer's problem, and the customer.** (Share problems, not solutions, chapter 3:
   *strengthens*; Wear the Customer's Shoes, chapter 9: *strengthens*.) An agent builds exactly the solution it is
   handed, so a solution passed down without its problem now ships in days and nobody questions it. A written
   problem brief is not enough on its own: put the developers who direct the agents in front of customers on a
   fixed schedule, such as a support rotation or a standing customer call, and let them read what customers write
   unfiltered. Remove the relay between them: when a fix takes an agent minutes, the weeks a request spends passing
   from support to product to engineering are nearly all of its cost. A product manager links the developers to
   customers; never a shield between them. (Gatekeepers between customers and developers, chapter 9:
   *strengthens*; The customer-to-engineer relay, chapter 9: *strengthens*; Product Owner: bridge, not shield,
   chapter 10: *strengthens*.)
2. **Decide build or buy with the agents counted in, and buy for what the code hides.** (Build vs. Die, chapter 1:
   *strengthens*; Build AND Buy, chapter 2: *holds*.) A rival with agents will build whatever its customers touch,
   so build that. For everything else, ask what a vendor holds that no agent can write: licences, a regulator's
   approval, contracts with banks or carriers, the data from many customers. That is what a vendor's price
   should buy. Where it pays mostly for code an agent could write, count what your own copy would cost to run and
   secure before you build it. Before you buy an AI product, ask the developers who tried it in your own code, not the
   vendor's demo. Put the next review of each choice in the calendar, because a model or a vendor chosen today ages
   in months. (API companies sell solved problems, chapter 2: *bends*; Ask your developers what to buy, chapter 2:
   *strengthens*; Revisit build-or-buy over time, chapter 2: *strengthens*.)
3. **Give each team one leader whose only job is its mission, and keep the team small.** (Small teams and
   single-threaded leaders, chapter 8: *strengthens*.) Agents let a small team own what once took a department, so
   the limit on a team is no longer how many people type but what one leader and the team can understand, review and
   answer for. Name that leader for every product or service, give the team a customer, a mission and a measure,
   and let it decide what to build. Agents know a neighbouring team's service only through what that team wrote
   down, so keep its documentation accurate, and charge each team for the internal services and agent time it uses,
   so the cost is visible where the decision is made. (Microservices: split code with teams, chapter 2:
   *strengthens*; Price internal services, chapter 2: *strengthens*.)
4. **Write down the hypothesis before any bet, and limit work to what people can review.** (Experimentation is the
   prerequisite to innovation, chapter 5: *strengthens*; Write it down, chapter 5: *strengthens*.) Before an
   experiment or a big build, ask two questions: what will it prove, and would success matter to the business? Write
   the answers down, because executives forget the hypothesis and agents never knew it. Agents can start a hundred
   things at once; the bottleneck is people reviewing and finishing them, so cap the work in progress at what your
   reviewers can carry. When a project is late, add review capacity, not more people or agents, and divide the work
   before you add any. Keep pilots minimal by choice, because cost no longer forces it. (Vet experiments with two
   questions, chapter 5: *strengthens*; Anticipating change by limiting work in progress, chapter 10:
   *strengthens*; Mitosis: slow down to speed up, chapter 10: *bends*; Minimum viable product, the Foreword:
   *bends*.)
5. **Name who is paged for what an agent writes, and keep the learning with the people.** (Whoever writes it wears
   the pager, chapter 11: *bends*; DevOps: one owner, no hand-offs, chapter 11: *strengthens*.) The agent is never
   paged; the person who merged its change is, so only someone who understands a change may merge it. Put the
   security and safety bar in the tooling and the permissions, which agents cannot talk past, rather than in a
   reviewer's queue. When an agent's change fails, fix the system that let it through, not the developer who
   approved it. And protect the work that teaches developers to frame problems and judge an agent's output: hand
   juniors problems to own, not only tasks to supervise, because the skill that makes the pager safe is learned by
   doing. (A paved path, not a rule, chapter 11: *bends*; Self-service, without gatekeepers, chapter 11:
   *strengthens*; The true root cause is organisational, chapter 7: *strengthens*; Learning by doing, chapter 7:
   *bends*; Developers seek mastery, chapter 4: *strengthens*.)

## What bends: apply the changed form, not the original

- **The Ask Your Developer mindset** (chapter 3): ask not only who can build it, since many now can, but who can
  judge it and who will own it once it runs. (The Ask Your Developer mindset, chapter 3: *bends*)
- **Buy the back-office systems** (chapter 1): still buy the big ones; a small internal tool may now be cheaper to
  build with agents, if someone owns it. (Build vs. Buy suited back-office IT: *bends*)
- **The painted-door test** (chapter 5): a fake button is not always the cheapest test when agents build a real
  version in days; the real version still has to be run and secured. (The painted door test: *bends*)
- **Team sizes in developer effort** (chapter 10): size a team by what it can review and integrate, not by a head
  count, because agents add no meetings but multiply changes. (Negative returns beyond ten developers: *bends*)

## What breaks: do not apply it

**Story points as each team's trend** (Story points track each team's trend, chapter 10: *breaks*). The book's
advice was to watch whether each team grows more predictable and its own count rises. Once agents write the code, the count moves with the
agents, not the team, and a rising number becomes a target. Do not plan or judge teams by it, even per team; watch
what reaches customers instead (Ask what customer problem it solves, chapter 4: *strengthens*).

The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/ask-your-developer-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/ask-your-developer-in-its-own-time/).
