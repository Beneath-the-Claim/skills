# Known solutions, and how to order one

Use the row that fits. The name goes in the order to the agent; the plain words go to the user. Every row says when to leave it out.

| The trouble, in plain words | The name to order | What it costs | Leave it out when |
|---|---|---|---|
| The other side answers late or not at all (Timeout: bound every blocking call: *holds*) | A timeout on every call, shorter inside than outside | Somebody must choose and test the number | The connection is meant to stay open |
| A short hiccup on the other side (Retry with backoff for short failures: *holds*) | A retry with growing pauses, a few tries, and a key on each request so that a repeat is recognised | The whole wait gets longer | A person is waiting, or the error is a refusal and not a hiccup |
| The other side stays down (Circuit breaker: stop calling what fails: *holds*) | A circuit breaker: stop calling, try again after a while | More parts to watch; callers must expect an instant "no" | The call never leaves the same machine |
| One slow part drags the rest down (Bulkhead: isolate resources in compartments: *holds*) | A bulkhead: a fixed share of capacity for each part | Spare capacity that often stands idle | One part does all the work anyway |
| Part of the page can be missed (Graceful degradation to a minimum: *holds*) | Graceful degradation: say what still works without it | Each fallback must be thought out and shown to users | Nothing useful is left without it |
| Two systems do not speak the same form (Adapter/Wrapper: translate an existing interface: *holds*) | An adapter: one place that knows the other side's form | One more layer to read | You own both sides and can change them together |
| Two people change the same record (Optimistic locking: check the version: *holds*) | Optimistic locking: refuse a save on an old version | The user must be told and must choose | Only one person or program ever changes the record |
| One piece of business runs through several services (Saga: local transactions across services: *holds*) | A saga: small finished steps, each with a way to undo it | Others can see the half-finished state | One database can do it in one go |
| A change is saved but the message about it is lost (Transactional outbox: commit message with data: *holds*) | A transactional outbox: save the message with the change, send it after | Messages may arrive twice or out of order | Nobody else needs to hear of it |
| Several ways to do one job (Strategy: interchangeable algorithms behind an interface: *holds*) | A strategy: each way behind the same agreed point | The caller must know which to choose | There is one way and no second one yet |
| Data grows without end (Steady state: automate data cleanup: *holds*) | A clean-up job with a rule on how long to keep things | The law may set the period | The volume is small and known, and none of it is about people or under a legal period |

A pattern in the order is an instruction, so check one thing when the work comes back: is the named solution there, and did it bring
company nobody asked for?
