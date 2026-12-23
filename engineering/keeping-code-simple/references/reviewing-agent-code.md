# Reviewing what an agent wrote

Detail for a review. The seven moves in `SKILL.md` apply; this file does not repeat them.

## Read in this order

1. **The interfaces, without opening the bodies.** If you cannot tell how to use a module from its signature and
   comment, that is the finding. The reader's difficulty settles it, whatever the author says. (Readers, not writers,
   judge complexity, chapter 2: *strengthens*.) A fresh agent session given only the interface is a second reader: ask
   it to write a call, and see what it gets wrong.
2. **The names**, with a search for each new one.
3. **What the change should have reached and did not**, from the list of files the agent opened.
4. **The errors**: what is caught, what the caller learns, and whether a test forces it.
5. **The bodies**, only where the first four raised a question or a mistake would be costly.

## What to look for, and what to ask for

| You see | Ask for |
|---|---|
| A class that hides little behind its interface | What decision does it hide? If none, fold it into its caller (Modules should be deep, not shallow, chapter 4: *holds*) |
| A method that passes its arguments on unchanged | Remove it, or give it work of its own (Pass-through methods, chapter 7: *holds*) |
| The same decision in two files | One home for it, and the other place asks (Information leakage, chapter 5: *holds*) |
| Classes that follow the order of the steps, such as read, then change, then write | Group by what must be known, not by when it happens (Temporal decomposition, chapter 5: *holds*) |
| Two methods you cannot understand apart | Join them, or move the boundary (Conjoined methods, chapter 9: *holds*) |
| An `if` for one special case in general code | A design in which the normal case covers it (Eliminate special cases in code, chapter 6: *holds*) |
| The same handler copied to many callers | One visible handler higher up (Exception aggregation, chapter 10: *holds*) |
| A bug fix with a new test | The test failing before the fix, then passing (Write the failing test before a bug fix, chapter 19: *strengthens*) |
| Code made faster | A measurement before and after, or take it out (Measure before and after modifying, chapter 20: *strengthens*) |

## What to send back

Name the flaw and the place; an agent repairs a named flaw far better than "improve the design". Send the design
findings first, and hold the small ones until the shape is settled.
