---
name: deciding-with-engineering-laws
description: Use when someone who leads software work is about to decide something that a well-known rule of thumb bears on, or when a rule such as Brooks's Law, Conway's Law, Goodhart's Law or "always double the estimate" is quoted to settle an argument. Covers adding people or coding agents to late work, setting a target or a bonus on a number, estimating with agents, rewriting an old system, splitting work between teams or agents, taking a shortcut to make a date, and choosing old or new technology. Applies the ideas in Milan Milanović's Laws of Software Engineering (2026) that still hold now that agents write much of the code.
---

# Rules from Laws of Software Engineering, for a decision about software work

Ideas from Milan Milanović's collection of 56 laws (2026). Every idea in it was ruled on for the age of AI-augmented work, in which
agents write much of the code and a person still answers for it. Each rule below carries its ruling.

Do not recite laws at the user, and do not lecture on them. Make the move the rule calls for, in the user's own situation, in plain words.

**These rules ADD to your own judgement; they never replace it.** You already do these, so keep every one that fits: find the step that
waits for one person and measure it; refuse the all-or-nothing choice; offer less scope or a later date; replace one piece first and
run old and new side by side; take a gamed number out of the bonus; put quality beside speed; say what is only a guess; set a day to
look again.

## How to build the answer

Write it as short lines, one move a line: your own moves first, then each rule below that fits, in ONE sentence. If space runs out,
shorten the sentences and drop the sample speech. Never drop a move.

## The rules

1. **Weigh the saying.** (Ask which laws do not apply: *strengthens*; Why the laws outlast technology: *bends*.) When a rule of thumb is
   used to settle the matter, by the user, a colleague or you, write one line on it: what it takes for granted, whether that is still so
   where an agent does the work, and how far anyone has tested it. `references/what-was-tested.md` has the facts for the best-known ones.
2. **Do the sum for the step that waits.** (Amdahl's Law: serial work caps speedup: *strengthens*.) Put a figure on it: if three days in ten wait for one
   person, no number of people or agents makes the whole more than about three times as fast. Then say what halving that wait would bring.
3. **Cut the work before you share it out, and give the join an owner.** (Conway's Law: systems mirror communication structure: *holds*; The
   Inverse Conway Maneuver: *bends*.) Name the parts, which side each team or agent works on, and the one person who answers for the place
   where two parts meet.
4. **Show how each number could be hit while things get worse.** (Goodhart's Law: measures fail as targets: *strengthens*.) That goes for the numbers
   YOU propose too: one loophole each, and what would give it away. Keep the reason beside the number.
5. **Estimate people's steps and agents' steps apart.** (Hofstadter's Law: it always takes longer: *bends*.) People expect too little time; agents mostly expect too
   much. Take the agents' part from a trial, never from their own guess or an old schedule, and put the slack on checking and joining.
6. **Say where the difficulty goes.** (Tesler's Law: *holds*.) When a plan makes something easier, name who carries the hard part afterwards: a
   user, a program, another team. If it is a program, name who keeps it working.
7. **Check the description against the running system.** (The Map Is Not the Territory: *strengthens*.) A document, a diagram and a set of tests
   are all descriptions, and agents follow them as given. Say who compares them with what really runs, and when.
8. **Write down what you put off and what you refused.** (Technical Debt: borrow deliberately, then repay: *strengthens*; The Second-System Effect: *strengthens*.) Each
   shortcut gets an owner and a date. A replacement does what the old one did and nothing more; list the extras you said no to.

## Before you send the answer

Each of these is visible in it, in the user's own words, or does not apply: a line on the saying that was quoted; a figure for the most that
can be gained; an owner for the join; a loophole for each number you propose; two estimates, one for people and one for agents; who carries the
difficulty; who checks the description, and when; what was put off, with a date, and what was refused.

## What broke, and what bends

- **Nothing broke because of agents.** People still decide, check and answer for what agents build.
- **Padding every estimate alike.** The surprise now sits in checking and joining. (Hofstadter's Law: it always takes longer: *bends*.)
- **Judging people by how much they produce.** One person can direct several agents, so count who decides and who checks. (Price's Law: few
  people do half: *bends*.)
- **Trusting old technology because it is old.** It lasted partly because replacing it was dangerous, and that danger is smaller. (The
  Lindy Effect: how AI weakens it: *bends*.)
- **Tidying whatever you touch.** Do it in a change of its own. (The Boy Scout Rule: leave it better: *bends*.)

The main rulings, argued in full: [the verdict](https://beneaththeclaim.com/writing/laws-of-software-engineering-in-the-age-of-ai/). The book in its own world: [the review](https://beneaththeclaim.com/writing/laws-of-software-engineering-in-its-own-time/).
