# Sample False Positive

Strong prose that trips surface heuristics and must be left alone. Use it to
check that a review does not flatten an expert voice into general-audience copy.

**The passage below is invented for illustration.** The figures are concrete
because the lesson is that a number tied to a decision is not laundering, but
nothing here is evidence and none of it may be copied into a writer's draft.

## Input

> The migration moved 340 tables across four cutover windows. We kept the legacy
> write path live for eleven days after the last window, because the finance
> close still ran against the old schema and nobody wanted to debug a
> reconciliation break during quarter end. That cost us two weeks of dual-write
> maintenance and one very bad on-call rotation. I would do it again.

## What a careless review flags, and why each is wrong

**"Condensed expert prose" (category 5).** The second sentence is long and
carries several clauses. It is not a capability stack. It states one decision,
its reason, and its scope, in that order, and splitting it would separate the
choice from the constraint that drove it. Category 5 targets comma-separated
catalogs that hide the actor. Here the actor is in the first word.

**Domain vocabulary as residue.** Cutover window, legacy write path, dual-write,
reconciliation, schema, on-call rotation. These are the reader's working
language, not jargon standing in for meaning. Replacing them with plainer words
would cost precision and signal that the writer has not done this work.

**"Noun chains" (category 18).** "Legacy write path" and "dual-write
maintenance" are compound technical nouns with fixed referents, not
nominalizations hiding a decision.

**Numbers as metric laundering (category 15).** 340 tables, four windows, eleven
days, two weeks. Each is attached to a decision or a cost. None is decorative.

## What the Substance Pass finds

It passes on the first check. The paragraph carries a bounded event with a
duration, numbers with their mechanisms, an explicitly named tradeoff, a
decision, and the person who made it. It also carries the cost of the decision
and a stated position about it, which is category 8 and category 20 satisfied at
the same time.

Rhythm: 9 words, 39, 12, 5. A person wrote that, or a person shaped it.

## Priority action

None. Report that the passage does not need revision and say what it is doing
well, so the writer knows which habits to keep.

A review that manufactures a finding here trains the writer to remove the
specificity that made the passage work. That failure is more expensive than
missing a real flag, because it is invisible: the resulting draft is cleaner,
shorter, and worthless.
