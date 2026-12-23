# Review queues, approval and tests

Use this when changes arrive faster than people can read them, or when nobody trusts the tests.

## The queue

1. **Limit what is open, show it, and learn from production.** A limit alone does little. Put the waiting changes where
   everybody sees them, with their age, and bring what happened in production back to whoever directed the change. (WIP limits
   alone are not enough, chapter 7: *holds*; Deployments hidden from development teams, chapter 9: *strengthens*.)
2. **Whoever directed the agent is the author.** Somebody else approves, and the record names both, with the agent and its
   instructions. (Segregation of duties without a board, chapter 7: *bends*.)
3. **Spend reading by risk.** Write the list of areas where a mistake would hurt, and let the owner of that risk help write it.
   Everything else gets the automated checks and a light look. Sample the light group every week, to test the line you drew.
   (Lightweight, peer-reviewed change approval, chapter 7: *bends*.)
4. **To the people who ask for a board:** offer their rule as an automated check, written with them, that runs on every
   change. A board sees a change late and knows it least. (External change approval slows without stabilizing, chapter 7:
   *strengthens*; Infosec enables developers, not late inspection, chapter 6: *strengthens*.)
5. **Ask the reviewers,** in private: what do you approve unread, how many hours a day do you read, what would you drop first?
   Rotate the work, cut it, or stop starting. (Five factors most correlated with burnout, chapter 9: *bends*.)

## The tests

1. **Measure the random failures:** run the suite ten times on code nobody changed, and list every test that did not give the
   same answer each time. (Reliable automated tests, run continuously, chapter 4: *strengthens*.)
2. **Take those out of the agents' sight first.** While a test lies, an agent that reads it will "repair" working code or bend
   the test. Move it aside, name an owner and a date, then fix it or delete it.
3. **Write the agents' rule down:** an agent may correct its own change and run the test again. It never reruns, skips, loosens or
   removes a red test to get past it; it reports the test, and a person decides. Have the build list every test a change
   touched, and have a person read that list.
4. **Take the expected result from the need, not from the code.** A person states it, or a fresh session does from the
   requirement, before it sees the code. (Developers own the acceptance tests, chapter 4: *bends*.)
