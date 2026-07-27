# AI Prose-Pattern Detector Prose Quality Rubric

Use this rubric to identify visible prose patterns that make writing sound
machine-shaped, over-processed, or generic. Patterns are signals, not proof of
authorship.

## Quick Scan

Use these questions to identify meaningful copy problems. Do not score them;
find the few changes most likely to make the writing sound more thoughtful,
specific, and human.

1. Does it open with filler before naming the real point?
2. Does it rely on vague verbs such as utilize, leverage, enable, optimize, or
   facilitate?
3. Does it use decorative adjectives such as robust, seamless, innovative,
   comprehensive, or transformative without proof?
4. Does it repeat the same point in adjacent sentences?
5. Do most sentences have the same length and structure?
6. Is there no sign of a person making a judgment, choosing a tradeoff, or
   speaking from experience?
7. Does it hedge every claim even when the evidence supports a clear position?
8. Does formatting carry more weight than the content?
9. Does it use familiar AI collocations such as actionable insights, meaningful
   outcomes, deep dive, unlock, or game-changer?
10. Does it end with a generic closer that could fit almost any topic?

## Category 1 - Filler Openings And Autopilot Transitions

Common tokens:
Furthermore, Moreover, Additionally, In conclusion, In summary, Overall,
Ultimately, That being said, It is worth noting, With that in mind, Needless to
say, As mentioned earlier, Moving on, On the other hand.

Pattern:
- the sentence exists to announce structure instead of adding meaning
- every paragraph opens with a transition
- the last sentence restates the paragraph

Fix:
- remove the throat-clearing
- start with the claim, decision, or evidence
- use transitions only when the logical relationship would otherwise be unclear

## Category 2 - Lifeless Verbs And Decorative Adjectives

Vague verbs:
utilize, leverage, facilitate, streamline, optimize, empower, enable, enhance,
implement when build, add, run, test, or change would be clearer.

Decorative adjectives:
robust, seamless, cutting-edge, innovative, comprehensive, scalable,
state-of-the-art, best-in-class, dynamic, impactful, holistic, transformative,
next-generation, industry-leading.

Pattern:
- the sentence sounds positive but does not name what happened
- a general verb hides the concrete action
- adjectives imply proof the sentence does not provide

Fix:
- choose the real verb
- delete adjectives unless a metric, example, or constraint earns them
- name the actor and action

## Category 3 - Empty Generalization

Common openings:
In today's landscape, With the rise of, In the modern era, When it comes to,
Across industries, It is important to note that.

Common padding:
plays a crucial role, has become increasingly important, offers numerous
benefits, cannot be overstated, serves as a foundation for, helps teams make
informed decisions.

Pattern:
- grammatically correct but informationally thin
- could appear in almost any article on the topic
- avoids the specific problem, audience, or tradeoff

Fix:
- replace the general claim with the specific situation
- use a concrete example
- delete the sentence if it only warms up the reader

## Category 4 - Formulaic Contrast

Common forms:
- "It is not X, it is Y."
- "This is not about X; it is about Y."
- "Not just X, but Y."
- "More than X, it is Y."

Why it matters:
Contrast is a useful project-management and scope-setting move. It becomes a
tell when it appears repeatedly or when the second half merely sounds bigger
than the first half.

Pattern:
- false opposition between two ideas that can both be true
- abstract escalation: tool -> operating model, process -> culture, task ->
  transformation
- repeated use in the same piece

Fix:
- state the positive point directly
- name the actual scope boundary
- use "the practical distinction is..." when a contrast is truly needed
- replace the slogan with an example

## Category 5 - Condensed Expert Prose

Signals:
- five or more comma-separated capabilities, methods, outcomes, or risks
- long noun stacks: portfolio governance decision cadence operating model
  alignment
- slash-heavy labels: strategy/ops/governance/reporting/cadence
- one sentence carries too many ideas

Pattern:
- the prose sounds knowledgeable but cramped
- readers must unpack the sentence before they can use it
- action disappears behind categories

Fix:
- split the sentence
- choose the primary claim
- name who does what
- turn secondary ideas into a second sentence or remove them

## Category 6 - Synthetic Rhythm

Signals:
- sentences cluster around the same length
- every paragraph has the same number of sentences
- lists have perfect parallel structure even when the ideas do not need it
- the tone never shifts

Pattern:
- the draft sounds polished but airless
- nothing feels discovered, chosen, or emphasized

Fix:
- vary sentence length
- let one sentence be blunt
- combine or split paragraphs based on meaning
- remove unnecessary parallelism

## Category 7 - Redundancy And Over-Explanation

Common bridges:
In other words, Put simply, Simply put, What this means is, This means that,
This helps ensure, This is important because, which in turn.

Pattern:
- one idea appears three ways
- the final sentence summarizes what was already clear
- obvious implications are spelled out

Fix:
- keep the strongest version
- delete the echo
- add new information or stop

## Category 8 - Mechanical Objectivity

Signals:
- every claim is hedged
- tradeoffs are balanced when the evidence supports a choice
- passive voice hides the decision-maker
- no sentence shows experience, preference, or judgment

Pattern:
- the prose refuses to commit
- it sounds safe but not useful

Fix:
- commit when the evidence supports it
- name the tradeoff
- say what you would do and why

## Category 9 - Tell-Tale Formatting

Signals:
- bold keyword plus colon on every bullet
- nested headings for tiny sections
- tables for two or three simple items
- every section has the same shape

Pattern:
- formatting creates the illusion of structure
- the page looks organized before the thinking is clear

Fix:
- use paragraphs for connected thought
- keep bullets for scan-worthy lists
- remove decorative bolding
- let section structure follow the content

## Category 10 - Lexical Tells

Frequent phrases:
actionable insights, meaningful outcomes, deep dive, unlock, game-changer,
North Star, pain points, paradigm shift, tapestry, testament to, at its core,
delve into, foster a culture of, drive alignment, robust and scalable,
seamless integration.

Pattern:
- familiar phrase does the work of a fresh observation
- the reader recognizes the sentence before finishing it

Fix:
- replace with a specific claim
- use plain words
- name the object, action, and consequence

## Category 11 - Structural Phrase Tells

Sentence skeletons that recur in model output regardless of topic.

Frequent forms:
- trailing tricolon: "whether it's X, Y, or Z"
- span opener: "From X to Y, ..."
- "The short answer is... The long answer is..."
- "Here's the thing:"
- forced analogy: "Think of it like/as..."
- "At its core, X is about Y"
- rhetorical-question scaffolding: "So what does this mean? It means..."
- em-dash aside pairs used several times per page as the default emphasis move

Pattern:
- the skeleton arrives before the thought
- the same skeleton repeats across unrelated paragraphs

Fix:
- say the point without the scaffold
- keep at most one deliberate instance per piece

## Category 12 - Anaphora Runs

Signals:
- three or more consecutive sentences opening with the same word or frame
  ("That is what X is for. That is what Y is for. That is what Z is for.")
- "Some need X. Some need Y. Some need Z." chains past three items
- parallel sentence skeletons repeated verbatim across a section
  ("A asks whether... B asks whether... C asks whether...")

Pattern:
- deliberate anaphora is a strong device once per piece; repeated runs read
  as template output

Fix:
- collapse the run into one sentence with a list
- vary the verb or frame after the second instance
- keep one intentional run if it carries the piece's signature rhythm

## Category 13 - Abstract Escalation And Management-Speak

Signals:
- a concrete action is upgraded into an "operating model," "strategic
  transformation," "governance architecture," or similar abstraction without
  naming what changed
- a sentence substitutes a capability label for the actual work
- a bigger-sounding noun replaces a concrete artifact, decision, or result

Fix:
- name the action, decision, artifact, or observable change
- retain the abstract term only when the next clause proves it

## Category 14 - Causal Overreach

Signals:
- the prose implies that participation caused a business result without a
  supported mechanism
- "drove," "enabled," "ensured," "transformed," or "resulted in" does more
  causal work than the evidence supports
- a clean before-and-after story omits constraints, other actors, or uncertainty

Fix:
- distinguish direct action, contribution, control, and outcome
- name the mechanism or use a narrower verb

## Category 15 - Metric Laundering

Signals:
- an impressive number appears without explaining the writer's, subject's, or
  organization's action, decision, or why the number matters
- scale, exposure, or volume is presented as a performance result
- the metric could be removed without changing the actual claim

Fix:
- connect the number to the decision, control, outcome, or consequence
- remove a decorative metric rather than implying unsupported impact

## Category 16 - Generic Portability

Signals:
- a sentence could be moved to another organization, industry, subject, or
  writing context with only a name swap
- a claim is technically true but gives no distinctive context, constraint, or
  judgment

Fix:
- add the smallest real detail that makes the claim specific
- if no such detail exists, cut the claim instead of polishing it

## Category 17 - Self-Labels And Invisible Claims

Signals:
- self-description substitutes for proof: "strategic leader," "trusted
  partner," "thought leader," "results-driven," "mature organization," or
  "leading program" without evidence
- a claim asks the reader to infer competence from tone rather than evidence

Fix:
- replace the label with one observable action, decision, or consequence

## Category 18 - Vague Referents And Passive Fog

Signals:
- "this," "that," "it," or "the work" has no clear antecedent
- passive construction hides who decided, acted, or was accountable
- a nominalization such as "alignment," "optimization," or "execution" hides
  the actor and action

Fix:
- name the actor, action, object, and accountable decision where supported

## Category 19 - Symmetry Saturation

Signals:
- repeated balanced triads, paired clauses, or equally weighted phrases make
  every sentence sound manufactured
- parallelism is carrying the energy because the underlying point is thin

Fix:
- keep the one strongest claim and vary the surrounding sentence shape

## Category 20 - Frictionless Hero Narrative

Signals:
- every example moves smoothly from problem to solution to win
- the prose makes the writer sound uniformly right, central, or successful
- tradeoffs, limits, uncertainty, and other contributors disappear

Fix:
- restore the real constraint, decision boundary, or limited claim
- do not invent friction; reduce the claim if the source does not show it

## Prioritization

Do not assign a score, risk band, flag count, or pass/fail result. In a review,
identify the pattern that most weakens the draft's voice or usefulness, quote a
representative excerpt, and give the smallest meaningful rewrite. Group repeated
examples of the same pattern instead of turning a revision conversation into an
inventory.

## Reader-Trust Gate

Run this pass even when few surface patterns appear. For each central claim, ask:
- Could this sentence be transplanted to another person or company unchanged?
- Does the verb claim more causality, ownership, or outcome than the proof?
- Does each number carry a decision, consequence, or control rather than scale?
- Can the reader identify the actor, action, context, constraint, and result?
- Does the prose sound frictionless because it omits the limit of the claim?

Any "yes" requires a targeted revision before external use. The gate is about
reader trust, not proving authorship.

## Contextual Anti-Slop Review

Use this pass when the request is about slop, publishing readiness, reader
attention, or trust. It supplements the prose-pattern categories; it does not
replace them with an AI-authorship test.

Keep the following dimensions separate. Report only what the supplied text and
context support.

### 1. Copy Problems

Use the existing categories. This asks whether the language
looks statistically average, generic, over-processed, or mechanically shaped.
It cannot establish who wrote the piece, how it was made, or how much care it
received.

### 2. Reader-Trust Problems

Ask:

- Does the reader know the writer's central claim and why it matters here?
- Can the reader distinguish observation, sourced fact, interpretation, and
  recommendation?
- Is the actor and accountable decision visible where the claim requires it?
- Are meaningful limits, uncertainty, dependencies, or tradeoffs omitted?
- Does the text consume attention without giving a specific insight, decision,
  evidence, or useful question in return?

Report exact passages and a concrete correction. Do not assume this problem means
the author used AI.

### 3. Contribution Signals

This is a positive, non-verdict pass. Look for evidence that the piece gives the
reader something beyond an easily generated central answer:

- a specific perspective rooted in experience, sources, or a defined context
- a useful distinction that changes how the reader sees a decision or problem
- a stated tradeoff, constraint, or counterargument
- an original synthesis of identified inputs
- a question that productively opens further thought or conversation

Do not call a piece original, true, or high quality merely because one signal is
present. If no signal is visible, say that the supplied text does not yet show a
clear contribution and name the smallest missing element.

### 4. Default-Model Framing

Flag only when a familiar, generic idea appears to be inserted without serving
the piece's actual claim. Examples include an AI topic that automatically turns
into an ethics-and-governance list, or a business topic that defaults to a
transformation-and-alignment conclusion.

Ask: "Would removing this standard framing make the thesis less clear?" If not,
recommend removing it or replacing it with a context-specific claim. Do not
interpret familiar framing as proof of AI generation.

### 5. Expectation And Disclosure

Use only if the user provides the communication setting and the AI role. The
question is not "Was AI used?" It is "Would this use materially change what the
reader reasonably thinks this exchange represents?"

Higher-expectation settings can include personal correspondence, direct
messages, comments presented as an individual's immediate response, testimonials,
or professional expertise offered as first-hand work. A public article whose
writer directed, checked, and stands behind the argument may call for a brief
process note rather than a warning. Routine grammar and style assistance does
not automatically require disclosure.

When disclosure is warranted, recommend a factual, proportionate statement of
the role AI played. Never require an unsupported claim of wholly human or wholly
AI authorship.

## Process-Evidence Review

Run this optional pass when a writer wants to show how a piece was developed.
Accept an initial note or voice transcript, sources, early drafts, revision
history, a thesis, intended reader, and a description of AI's role. Report:

- materials supplied
- decisions or judgment visible in those materials
- evidence gaps and unsupported claims
- whether a contextual disclosure would help readers understand the process

This review organizes evidence; it does not verify provenance. A large number of
drafts, typed words, or detector results is not proof that a piece is thoughtful
or human-written.

## Unfinished-Thinking Triage

When a writer says the idea is exploratory, do not assess it as finished public
prose. Help the writer turn an unresolved draft into a stronger thesis by asking
only the questions that matter:

1. What claim are you testing?
2. What two or more interpretations are still in tension?
3. What experience, source, or observation anchors the claim?
4. Who needs to act or think differently if the claim is right?
5. What evidence or argument would change your mind?

Move to a Reader-Trust Review only after the writer identifies the intended
audience and a publishable claim.
