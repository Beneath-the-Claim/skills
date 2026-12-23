# Two things to copy: the table of combinations and the list of needs

## The table of combinations

Use it when the outcome depends on two or more conditions. (Decision table, decision tree, structured English: *strengthens*.) The example is made up: a hire firm's late fee.

| Returned late? | Customer has a contract? | Part of the order missing? | Right answer | Who confirmed it |
|---|---|---|---|---|
| no | no | no | no fee | Planning |
| yes | no | no | full daily rate | Planning |
| yes | yes | no | contract rate | Sales |
| yes | yes | yes | ? | nobody yet |

- Count the lines: two answers for each of three conditions give eight combinations. Four lines are missing here, and each is a question.
- Leave a combination out only when it cannot happen, and write down why.
- For every number with a limit, add three lines: just below, on the limit, just above. (Boundary value analysis: *holds*.)
- The person who knows the rule fills in the answers. The agent may build the empty table; it may not fill in the right answers.
- The finished table goes to the agent with the order, and to whoever tests. (Early test planning across the life cycle: *strengthens*.)

## The list of needs

| Nr | What is needed | Who asked | How we will see that it works | Seen working on |
|---|---|---|---|---|
| 1 | A planner moves a delivery and the invoice follows | Planning | Move three of last month's deliveries, compare the invoices | |
| 2 | Invoices match the old ones to the cent | Invoicing | Twenty old jobs through both | 12 January |

- A need nobody can check goes back to the person who asked. (Measurable and testable requirements: *strengthens*.)
- Before going live, read the last column from top to bottom. An empty cell is work the agent did not do or nobody looked at. (Requirements documentation: enough, and traced: *strengthens*.)
- A change adds a line or changes one. It never lives only in a chat. (Control changes through one process: *strengthens*.)

## The conditions for "done", agreed in advance

Run it on the user's own data, with the user present, and agree before the build what will count as passing.
(Acceptance testing with the user's data: *strengthens*.) A builder's own report, a person's or an agent's, does not count.
