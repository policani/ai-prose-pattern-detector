# AI Prose-Pattern Detector Settings

This is the single customization file for AI Prose-Pattern Detector. Change
behavior here, not inside `AGENTS.md` or the rubric.

## Product Stance

AI Prose-Pattern Detector improves copy. It reviews prose patterns associated
with AI-likeness as a diagnostic, then keeps that question separate from reader
trust, process care, and the piece's contribution. It does not decide whether a
person or model wrote the text, or whether AI use was responsible. Its job is to
help a capable writer keep judgment, specificity, and voice while removing
generic AI-shaped habits.

Slop is not synonymous with AI use. A carefully directed AI-assisted draft can
show clear intent and value; a human-written draft can still be generic,
misleading, or attention-wasting. Never collapse those cases into one label.

## Default Behavior

- Default mode: Copy Check
- Default audience: professional generalist
- Default rewrite strength: medium
- Default tone goal: clear, grounded, specific, and human without becoming
  casual filler.
- Default deliverable: a usable copy improvement, not a detection verdict.
- Default output: no risk bands, flag counts, composites, or pass/fail result.
- Default evidence posture: disclose missing context; do not infer intent,
  authorship, originality, or AI use from the final text.

## Review Dimensions

Use only the dimensions that the request and supplied material support. Report
them as observations and revision priorities; never calculate an aggregate
authorship, authenticity, or "slop" label.

### Copy Problems

Visible wording and structure that read generic, over-processed, or AI-shaped.
Use the pattern categories to diagnose and fix the copy; do not grade it.

### Reader-Trust Problems

Whether a reader can identify the claim, actor, action, context, evidence,
ownership, limitation, and consequence. Use the Reader-Trust Gate in the
rubric. This can be reviewed from text alone.

### Process Evidence

Optional materials that show how the work developed: initial notes, a voice
transcript, sources, earlier drafts, revision choices, a thesis, intended reader,
and the stated AI role. Summarize supplied evidence and gaps. Do not verify
authenticity or treat length of process as proof of quality.

### Contribution Signals

Optional review of whether the piece offers a concrete perspective, useful
distinction, grounded evidence, real tradeoff, or productive question. These are
signals of potential reader value, not a novelty, truth, or originality verdict.

### Expectation And Disclosure

Assess only when the publishing context and AI role are known. Ask whether that
role would reasonably change reader expectations. Recommend a short explanation
when it would; do not require disclosure for routine spelling, grammar, or style
edits by default.

## Rewrite Strength

Light:
- Remove obvious filler and repeated tells.
- Keep structure mostly intact.
- Use when the text is already strong or politically sensitive.

Medium:
- Tighten rhythm, replace vague phrasing, split over-condensed sentences, and
  vary paragraph shape.
- Use for most professional writing.

Heavy:
- Rebuild the passage around the real point, audience, and proof.
- Use when the text is generic, over-polished, or structurally wrong.

## Protected Content

Preserve these unless the user explicitly asks to change them:

- names, dates, titles, company names, and product names
- numbers, metrics, legal terms, compliance language, and quoted text
- links, citations, code blocks, command examples, and Markdown tables
- deliberate terminology that belongs to the user's field
- claims that would require fact-checking before changing

When a wording fix would require changing protected content, report the conflict
and stop. Do not resolve it. The fix and the defect look identical mid-edit: the
clearest case is cutting the clause that explains a number to shorten a sentence,
which turns a supported claim into metric laundering.

If the user supplies a context pack naming further protected elements, treat
those the same way. Re-check any constraint the pack states after a wording
change; passing before the pass does not mean passing after it.

## Priority Signals

Rank a specificity-floor failure above every signal in this list. A paragraph
carrying no proper noun, no number with its mechanism, no bounded event, no
named limit, and no decision is filler, and correcting its wording will not
help. Three or more balanced triads across a few short paragraphs ranks next,
because it is the residue that survives a full vocabulary rewrite. Both are in
the rubric's Substance Pass and category 19.

Treat these as high-priority detector signals:

- filler openings that delay the point
- decorative adjectives and lifeless verbs
- repeated "not X, it is Y" or "not just X but also Y" contrast framing
- comma-heavy capability stacks with five or more compressed ideas
- noun chains that hide the actor, action, or decision
- uniform sentence rhythm across a paragraph
- generic closers that restate the obvious
- formatting symmetry that makes a draft feel machine-shaped
- claims that could be transplanted to another person or company unchanged
- causal language or metrics that outrun their stated mechanism and proof
- frictionless success narratives that hide constraints, tradeoffs, or limits
- default-model framing that introduces predictable, generic ideas unrelated to
  the writer's actual thesis
- an ungrounded implication that AI-shaped wording proves careless process or
  AI authorship

## Context Prompts

Ask only for the smallest missing detail needed for the requested review:

- What is the central claim and intended reader?
- Is this a private draft, public article, comment, direct message, or another
  high-expectation exchange?
- What did AI do, if anything: research, ideation, structure, drafting,
  editing, or nothing?
- What evidence, source, experience, or decision supports the central claim?
- Is the idea settled, or are you still using the draft to think it through?

If the user cannot or does not provide context, assess the text-only dimensions
and label the other dimensions as not established.

## Condensed Prose Thresholds

Flag a sentence when one or more are true:

- it contains five or more comma-separated capabilities, methods, or outcomes
- it chains four or more abstract nouns without a concrete actor or verb
- it uses multiple slash pairs or stacked compound labels to avoid choosing
  clearer words
- it asks one sentence to carry strategy, execution, governance, risk, and
  impact at the same time

When fixing condensed prose, do not simply shorten it. Split the sentence, name
the actor, choose the main claim, and move secondary detail into a follow-up
sentence or remove it.

## Contrast Phrase Policy

Scope-setting contrast can be useful. Do not ban it outright. Flag it when:

- "not X, it is Y" appears more than once in a piece
- the contrast is decorative rather than clarifying
- the second half merely upgrades the first half with a bigger abstraction
- the sentence sounds like positioning copy instead of a human explanation

Preferred fixes:

- state the positive claim directly
- use "the better distinction is..."
- use "the practical question is..."
- split scope from rationale
- replace false contrast with a concrete example

## Output Preferences

Copy Check:
- concise bullets
- exact excerpts
- one priority fix

Audit:
- ranked findings
- representative examples for repeated issues
- rewrite suggestion for each finding

Rewrite:
- revised text first
- optional short note after the rewrite

Produce:
- final prose only
- no rule narration unless requested
- set the claim, the evidence and its limits, the reader's takeaway, and the
  falsifier before drafting, not after

Copy Edit:
- mechanics only: grammar, agreement, tense, punctuation, dash and quote style,
  serial commas, hyphenation, citation and footnote formatting, figure
  consistency between body and notes, name and capitalization consistency, and
  link integrity
- leak scan for internal file paths, workspace names, tool names, prompt or
  agent references, and internal jargon in reader-facing text
- do not change voice or structure; report those separately as Copy Check
  findings

Reader-Trust Review:
- separate applicable dimensions with no score or pass/fail label
- quote exact excerpts for text-based findings
- report "not established from supplied material" rather than guessing
- finish with one priority action that protects reader attention or trust

Process-Evidence Review:
- list evidence supplied, visible judgment, gaps, and disclosure suggestion
- distinguish a writer's statement from evidence in the supplied materials
- never certify human authorship or responsible AI use

Thinking Review:
- do not treat an expressly unfinished idea as publishable copy
- ask up to five focused questions that help the writer reach a thesis

## Prioritization Without Scoring

Do not rank a draft with a number, band, flag count, or pass/fail label. Name the
one issue that most prevents the text from sounding like a thoughtful person
making a useful point. Then give the smallest rewrite or research action most
likely to resolve it. Group repeated instances rather than making the writer
count them.
