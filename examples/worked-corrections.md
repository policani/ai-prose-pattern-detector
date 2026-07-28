# Worked Corrections

One before/after pair per category. The rubric describes each move; this file
shows it. Read it when a description alone is not enough to recognize the
pattern in a live draft, or when a writer asks what a fix actually looks like.

Three rules govern every pair here.

**Every figure below is invented for illustration.** No number, company, or
claim here is evidence, and none may be copied into a writer's draft. These
pairs demonstrate sentence shape only.

**The After must pass the whole rubric, not just its own category.** A
correction that trades one tell for another teaches the wrong lesson. Several
of these were rewritten because the first attempt fixed a triad by building a
different triad.

**The After adds no facts the Before did not have,** except where the note says
the writer must go get them. Most of these corrections are subtractions and
reorderings. Where a correction requires evidence, that is the finding: the
draft needs material, not language.

---

## 1. Autopilot transitions

**Before:** Furthermore, it is worth noting that the migration reduced query
latency. Moreover, the team completed it ahead of schedule.

**After:** The migration cut query latency. The team finished two weeks early.

Both transitions announced structure without carrying logic. "It is worth
noting" is always deletable; if it were not worth noting it would not be in the
draft.

## 2. Lifeless verbs and decorative adjectives

**Before:** This robust framework enables teams to streamline their workflows by
leveraging cutting-edge automation.

**After:** The framework runs the deploy steps engineers used to run by hand.

One real verb replaced three vague ones. The adjectives went because nothing in
the sentence proved them, and an unproven adjective reads as a claim the writer
could not support.

## 3. Empty generalization

**Before:** In today's rapidly evolving landscape, observability plays a crucial
role for modern engineering teams.

**After:** We could not tell which service caused the outage until we added
tracing.

The general claim was replaced by the specific situation that would have
produced it. Any writer who believes the first sentence has a version of the
second, and the second is the one worth reading.

## 4. Formulaic contrast

**Before:** This is not just a documentation process, it is a comprehensive
operating model.

**After:** The documentation process gives leaders one place to see decisions,
risks, owners, and delivery status.

The contrast elevated without clarifying: the second half was larger-sounding,
not more precise. Watch for the reworded variants, which are the same move.
"The real question isn't whether we document, it's whether anyone reads it"
fails identically.

## 5. Condensed expert prose

**Before:** The platform delivers governance, stakeholder alignment, decision
cadence, executive visibility, delivery readiness, and cross-functional
accountability.

**After:** The platform tracks which decisions are waiting on a sponsor and
which releases have passed readiness review.

Six category labels became two things a reader can picture. Four of the six
were not lost; they were never present, because a label is not a capability.

## 6a. Synthetic rhythm, continuous prose

**Before:** Caching reduces latency by storing frequently accessed data closer
to the application. This approach minimizes the number of database queries
required per request. Teams should evaluate caching strategy based on data
volatility and access patterns.

**After:** Caching cuts latency by keeping hot data near the application. Fewer
queries reach the database. How much that helps depends on how often your data
changes, and for write-heavy tables it can help very little.

Sentence lengths went from 13, 11, 12 to 10, 5, 20. No fact was added. The last
sentence also stopped hedging, which is category 8 resolving itself once the
rhythm made room for a real position.

## 6b. Synthetic rhythm, list form

**Before:**

- Built a reporting pipeline that processed [N] sources, reducing manual work [PCT].
- Built a validation service that checked [N] formats, reducing errors [PCT].
- Built a scheduler that ran [N] jobs, reducing overnight failures [PCT].

**After:**

- Built a reporting pipeline across [N] sources, cutting manual consolidation [PCT].
- When two teams disagreed on file formats, wrote a validation service for the
  12 that mattered and dropped ingest errors [PCT].
- The overnight scheduler failed most Sundays until we serialized [N] jobs by
  dependency. Failures fell [PCT].

Same facts, three shapes. Do not fix this by varying length; the Before items
are already different lengths. The repeated opening verb and the identical
action-figure-outcome skeleton were the tell.

## 7. Redundancy and over-explanation

**Before:** Rate limiting controls how many requests a client can make in a
window. In other words, it restricts how often a user can call an endpoint. This
helps prevent abuse by ensuring no single client overwhelms the system.

**After:** Rate limiting caps how many requests a client can make in a window,
which is what stops one client from crowding out the rest.

Three sentences, one idea. The second paraphrased the first and the third
explained a consequence the reader had already drawn.

## 8. Mechanical objectivity

**Before:** Both SQL and NoSQL databases have their strengths and weaknesses.
The right choice depends on the specific use case.

**After:** Start with Postgres. Move off it when you have a measured reason,
which for most teams never arrives.

The hedge was concealing a recommendation the writer held and the evidence
supported. Balance is only honest when the evidence is actually balanced.

## 9. Tell-tale formatting

**Before:**

- **Portability**: Containers run anywhere the runtime exists.
- **Isolation**: Each container operates independently.
- **Scalability**: Containers scale horizontally.

**After:** Containers run anywhere the runtime exists. That is the whole reason
to use them; isolation and horizontal scaling follow from it.

Three bolded labels for three short clauses. The formatting was doing
organizational work the content did not need, and it hid the fact that two of
the three items were consequences of the first rather than peers of it.

## 10. Lexical tells

**Before:** This proven methodology empowers teams to drive meaningful outcomes
across the organization.

**After:** Teams that run this checklist before a release catch about [PCT] of
config errors earlier.

Four collocations replaced by one checkable claim. If the writer cannot supply
the number, the correct output is to cut the sentence, not to soften it.

## 11. Structural phrase tells

**Before:** Here's the thing: whether it's latency, throughput, or cost, at its
core observability is about knowing what your system is doing.

**After:** Observability means you can answer a question about production
without shipping new code.

A scaffold, a trailing tricolon, and an "at its core" opener all arrived before
any thought did. Three skeletons in one sentence is common and usually means the
writer had not yet decided what to say.

## 12. Anaphora runs

**Before:** Some teams need faster builds. Some teams need better tests. Some
teams need fewer services.

**After:** Teams ask for faster builds, better tests, or fewer services, usually
in that order and usually needing the third.

Collapsing the run into one sentence freed the space that made an observation
possible. A run of three is almost always a list wearing a costume.

## 13. Abstract escalation

**Before:** We established an operating model for cross-functional delivery
governance.

**After:** We started a Thursday review where the three team leads agree what
ships Monday.

The abstraction named a category; the replacement names the meeting. If the
writer cannot name the meeting, the artifact, or the decision, there may not be
an operating model.

## 14. Causal overreach

**Before:** My dashboard drove a [PCT] increase in retention.

**After:** Retention rose [PCT] the quarter we shipped the dashboard, alongside a
pricing change I did not work on.

"Drove" claimed sole causation the evidence did not support. The After is
weaker as a boast and far stronger as a claim, because it survives the follow-up
question.

## 15. Metric laundering

**Before:** Managed a [AMOUNT] portfolio.

**After:** Held [SUBSET] of the [AMOUNT] portfolio unfunded through Q3, because the
capacity forecast did not support the start dates.

The figure showed scale; the replacement shows a decision. Note the test: delete
the number from the Before and the sentence loses nothing.

## 16. Generic portability

**Before:** I partner with stakeholders to deliver business value.

**After:** I sit between finance and engineering during close, and I decide which
defects wait until after.

The Before fits any person at any company in any year. Portability is the
cheapest failure to detect and the hardest to fix, because fixing it requires
material rather than editing.

## 17. Self-labels and invisible claims

**Before:** A results-driven strategic leader and trusted partner to executives.

**After:** Told a VP the launch date was wrong six weeks out, and rebuilt the
plan around the date that held.

The label asks the reader to believe something. The event lets them conclude it.
Three labels became one bounded incident.

## 18. Vague referents and passive fog

**Before:** This was addressed through improved alignment and optimization of
the execution process.

**After:** Two teams were duplicating intake. We merged the queues and gave one
lead the final call.

"This," "alignment," "optimization," and "execution process" hid the problem,
the actor, and the decision. Nominalizations are where accountability goes to
disappear.

## 19. Symmetry saturation

**Before:** I build systems that are clear, durable, and honest. Work does not
start, advance, or count as done until it is explicit, owned, and evidenced.

**After:** I build systems that stay honest under pressure. Nothing counts as
done until someone owns it and can show the evidence.

Three triads in two sentences. The After keeps the position and drops the
cadence. Balanced phrasing is doing the persuading whenever the underlying claim
is thin, which is why this concentrates in short bios and profile copy.

## 20. Frictionless hero narrative

**Before:** I identified the bottleneck, rebuilt the pipeline, and cut
processing time by half.

**After:** I rebuilt the pipeline and cut processing time by half. The first
attempt made it slower, because I spent three weeks optimizing the wrong stage.

The clean arc removed the only part that makes the rest believable. Do not
invent friction the source does not show; ask the writer what went wrong, and
if nothing did, reduce the claim instead.
