# AI Prose-Pattern Detector

AI Prose-Pattern Detector is an agent-readable copy-improvement toolkit. It
helps writers produce clearer, more specific, more natural copy that does not
sound generic, over-processed, or AI-shaped.

It does not claim to prove who wrote a draft. Instead, it gives writers a
practical review system for visible AI-likeness and prose-quality patterns:
filler openings, lifeless verbs, decorative adjectives, formulaic contrast,
condensed expert prose, mechanical rhythm, generic closers, and formatting that
looks more organized than the thinking underneath it. Its 20 pattern categories
and reader-trust gate also catch generic portability, causal overreach,
decorative metrics, vague ownership, and frictionless success stories.

A substance check runs before any of that. Prose can clear all twenty categories
and still be clean, neutral, and forgettable, and no amount of line editing will
save it. The specificity floor asks whether each paragraph or list entry carries
a proper noun, a number with the mechanism that produced it, a bounded event, a
named limit, or a decision with an actor. A unit carrying none of those is
filler, and smoothing its wording makes it worse. The argument spine asks whether
the piece has a claim, whether anything could falsify it, and whether its
sections build on each other or merely sit side by side. When the writer's
material cannot supply the missing detail, the correct output is an evidence
request or a recommendation to cut, never a better sentence.

Pattern detection is the diagnostic, not the final purpose. The toolkit separates
those visible patterns from three related but distinct
questions: whether the reader can trust the claim, whether the creator can show
their process and judgment, and whether the piece contributes a useful
perspective. It does not prove AI authorship or grade the morality of AI use.
It never scores prose: no category totals, risk bands, or pass/fail counts.

## What It Does

- Runs a specificity and argument check before any wording review, so an empty
  draft gets an evidence request instead of a polish pass.
- Runs quick copy checks on pasted prose.
- Produces detailed audits with exact excerpts and rewrite suggestions.
- Rewrites text while preserving the user's facts, claims, and domain detail.
- Runs a mechanics-only copy edit, including a leak scan for internal file
  paths, tool names, and agent references left in reader-facing text.
- Matches moves rather than tokens, so a banned construction reworded is still
  caught.
- Tests rhythm against the surface form: word-count variance for continuous
  prose, skeleton variety for bullets and capability lines.
- Helps agents produce prose that sounds clear, specific, and human without
  becoming casual or vague.
- Centralizes customization in one settings file.
- Runs a contextual anti-slop review without treating AI use as the verdict.
- Organizes optional process evidence, including early notes, sources, drafts,
  thesis, intended reader, and the stated role of AI.
- Suggests proportionate disclosure only when the AI role could materially alter
  a reader's reasonable expectation of the exchange.

## Why It Exists

AI-assisted writing often fails in two opposite ways. Some drafts become generic
and padded. Others become compressed expert prose: long noun chains,
comma-packed capability catalogs, and scope-setting phrases that sound sharp
once but robotic after repeated use.

AI Prose-Pattern Detector treats both as quality problems. The goal is not to
make every piece sound informal. The goal is to preserve judgment, specificity,
and voice.

## Package Structure

```text
AI Prose-Pattern Detector/
  AGENTS.md
  CLAUDE.md
  README.md
  LICENSE.md
  PRODUCT_IMPROVEMENT_PLAN.md
  detector-settings.md
  references/
    prose-quality-rubric.md
  examples/
    sample-input.md
    sample-audit.md
    sample-rewrite.md
    sample-reader-trust-review.md
    sample-process-evidence-review.md
    sample-near-miss.md
    sample-false-positive.md
    worked-corrections.md
  anti-slop-operating-model-transfer.md
```

`AGENTS.md` and `CLAUDE.md` are identical by design so the package works in
Codex-style and Claude-style workspaces without a rename. Edit both together.

`references/prose-quality-rubric.md` is the canonical pattern library. A copy
living in another module should record the date it synced and note any
deliberate adaptation, so divergence reads as a choice rather than as drift.

## Quick Start

Use the folder as an agent project or copy its contents into a supported AI
workspace.

1. Put `AGENTS.md`, `detector-settings.md`, and `references/` in the project.
2. Paste prose into the agent chat.
3. Ask for one of the supported modes:
   - `/ai-prose-check`
   - `/prose-pattern`
   - `copy check` (also accepts `flag check`)
    - `audit this`
    - `copy edit` (also accepts `proofread`)
    - `rewrite using the detector`
    - `produce this in a natural voice`
    - `reader trust review`
    - `process evidence review`
    - `is this ready to publish?`

Examples are optional. They show the intended output style but are not required
for normal use. Two of them are calibration cases worth reading before you trust
a review: `sample-near-miss.md` is prose that passes every pattern category and
still says nothing, and `sample-false-positive.md` is strong expert prose the
detector should leave alone. `worked-corrections.md` gives one before/after pair
per category when a description alone will not identify the move.

## Modes

Copy Check:
Identifies the few text patterns most likely to make the copy sound AI-shaped,
quotes representative excerpts, and gives one priority fix. This is a writing
diagnostic, not an authorship finding or score.

Audit:
Orders the most consequential copy problems first and gives suggested rewrites.
A substance failure outranks every wording failure, because a piece with no
claim does not need a line edit.

Copy Edit:
Mechanics only: grammar, agreement, tense, punctuation, dash and quote style,
hyphenation, citation formatting, figure consistency between body and notes,
name capitalization, and link integrity. It also scans for internal file paths,
workspace and tool names, and agent references left in reader-facing text. It
does not change voice or structure; those come back as Copy Check findings.

Rewrite:
Returns revised prose first, preserving meaning and factual claims. When a
wording fix would require changing protected content, it reports the conflict
and stops rather than resolving it.

Produce:
Sets the claim, the evidence and its limits, the reader's takeaway, and the
falsifier before drafting, then uses the rubric silently. Drafting first and
subtracting tells afterward produces polished slop.

Reader-Trust Review:
Separates applicable findings into copy problems, reader-trust problems,
contribution signals, and expectation/disclosure. It identifies what the text
supports and labels the rest as unknown rather than guessing.

Process-Evidence Review:
Organizes supplied notes, sources, drafts, and the stated role of AI into visible
judgment, evidence gaps, and any useful disclosure. It does not certify that a
person authored the text or used AI responsibly.

Thinking Review:
Routes an unfinished idea into a short thesis-building conversation instead of
mistaking exploratory writing for publishable slop.

## Customization

All behavior settings live in `detector-settings.md`:

- default mode
- rewrite strength
- protected content
- condensed prose thresholds
- contrast phrase policy
- output preferences
- reader-trust gate
- contextual anti-slop dimensions and disclosure posture

The rubric file defines the pattern library. The agent guide tells the agent
when to load which files.

## Example Use

```text
/ai-prose-check

This is not just a reporting process, it is a comprehensive operating cadence
that leverages stakeholder alignment, governance, prioritization, visibility,
decision quality, and execution discipline to drive meaningful outcomes.
```

The detector should flag formulaic contrast, vague verbs, decorative
abstraction, and compressed comma-heavy prose. A better rewrite would name the
practical function of the process and split the crowded sentence.

## Responsible Use

AI Prose-Pattern Detector should not be used to accuse a writer of using AI.
Many flagged patterns also appear in human business writing, especially rushed
executive drafts, consulting prose, and technical documentation. A clean
draft with few visible patterns still needs a real point, evidence, and an
appropriate relationship with its reader.

Use it as a writing quality gate: identify weak patterns, preserve the real
thinking, make reader expectations explicit where needed, and improve the copy.

## Applying This Operating Model Elsewhere

The implementation record in
`anti-slop-operating-model-transfer.md` identifies the changes, affected files,
and portable rules for adapting the model to another module.

## Suggested GitHub Metadata

Repository description:

> Agent-readable copy-improvement toolkit. It checks whether a draft says
> anything before it checks how the draft sounds, then corrects AI-shaped and
> generic prose into clearer, more specific writing. No scores, no authorship
> verdicts.

## License

Source code and scripts are licensed under MIT. Documentation, prompts, templates, examples, and other non-code materials are licensed under CC BY 4.0 with attribution to Marco Policani. See `LICENSE.md`.

Suggested topics:

```text
writing
prose
ai-writing
ai-detection
ai-prose
prompt-engineering
editing
style-guide
agent-workflow
quality-assurance
portfolio-project
```
