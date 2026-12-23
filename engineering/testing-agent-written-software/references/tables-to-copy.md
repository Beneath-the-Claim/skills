# Three small tables to copy

The examples are made up: a library that lends tools.

## What to test, and what not

(Risk-based testing sets the depth: *strengthens*; Risk matrix and risk priority number: *holds*.)

| What could go wrong | How likely (1 to 4) | How harmful (1 to 4) | What we do |
|---|---|---|---|
| Deposit is paid back twice | 2 | 4 | Hand-worked cases, and a person reads the code |
| Reminder goes out a day late | 3 | 2 | The ordinary tests |
| Colour of a button differs | 3 | 1 | No test; the shop manager accepts it |

- Set both numbers before you sort. A list without numbers fills up with "high".
- The product of the two is a rough order and nothing more: 1 times 4 and 2 times 2 come out the same and are not the same problem. Look at the harm first.
- A line with "no test" and a name is a decision. A line that is missing is an accident.

## The combinations

(Decision tables for interacting conditions: *strengthens*.)

| Member? | Returned late? | Tool damaged? | Right answer | Who confirmed it |
|---|---|---|---|---|
| yes | no | no | full deposit back | Desk |
| yes | yes | no | deposit minus one day | Desk |
| no | yes | yes | ? | nobody yet |

- Three conditions with two answers each give eight combinations. Five lines are missing here, and each is a question for the business.
- The agent may build the empty table. It may not fill in the right answers.
- For every number with a limit add three lines: just below, on the limit, just above. (Boundary value analysis: *holds*.)

## Every action in every state

(Test the impossible transitions too: *strengthens*.)

| State | lend | return | cancel | pay back |
|---|---|---|---|---|
| Booked | becomes lent | must be refused | becomes cancelled | must be refused |
| Cancelled | must be refused | must be refused | must be refused | ? |
| Lent | must be refused | becomes returned | must be refused | must be refused |
| Returned | ? | must be refused | must be refused | becomes closed |
| Closed | must be refused | must be refused | must be refused | must be refused |

- Fill in every cell. "Must be refused" is a test too, and it is the one people forget.
- An action that works where the table says it must be refused is a fault, even when nobody has complained yet.
