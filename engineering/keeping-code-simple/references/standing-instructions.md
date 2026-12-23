# Standing instructions and team habits

Detail for the file every session loads. The seven moves in `SKILL.md` apply; this file does not repeat them.

## Lines worth having

- "Before you write code, look at how this file and its neighbours do it, and follow that." An agent is new to the file
  in every session. (When in Rome, chapter 17: *strengthens*.)
- "Search for a new name before you use it. If the results are mostly something else, choose another."
- "Finish with: the files you searched for and opened, what was hard to name or describe, the special cases you added,
  and what you assumed."
- "Write the interface comment first and stop for approval when you add or change a public interface."
- "When a decision lives in more than one place, leave a note at the first place naming the others."
- "Do not catch an error only to log it. Ask before you change what an operation treats as an error."
- "Write a comment only for what the code cannot say: what the operation promises its caller, the reason, the unit, the limit, the side effect."

## What to leave out

- **Limits on the length of a method or file.** Split where each part can be read alone and has a name a search will
  find. (Depth before length, chapter 9: *holds*.)
- **"Improve the design."** A model judges a named flaw well and an open question poorly.
- **Anything a tool can check.** A rule in the file is a reminder; a check that must pass is a rule. When a review finds
  the same thing twice, add it to the check. (Document conventions, then enforce them, chapter 17: *strengthens*.)

## What no instruction will fix

- **Someone has to ask, at each change, whether the design is still right.** Each session sees one task. (Stay strategic
  when modifying code, chapter 16: *strengthens*; Complexity is incremental: zero tolerance, chapter 2: *strengthens*.)
- **People lose the practice.** Design skill comes from drafting, criticism and revision, and agents now do most of the
  drafting. Have each engineer design something themselves regularly, and use reviews to practise. (Design skill comes
  from practice and revision, the Preface: *bends*; Use code reviews to practise design, chapter 1: *strengthens*.)
