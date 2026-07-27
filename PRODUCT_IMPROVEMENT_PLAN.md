# Product Improvement Plan

Last updated: 2026-07-27

## Customer-language correction

Do not position this product as an AI detector or a prose-scoring system.
Customer language points to a different problem: people want to write better
copy that protects voice, clarity, credibility, and reader attention when a
draft sounds generic, over-processed, or falsely accused of being AI-written.

Use language such as:

- copy-improvement review;
- voice-preserving edits;
- concrete rewrite priorities;
- reader-trust and contribution review;
- false-positive caution;
- separate "sounds generic" from "is AI."

## Product gap

The package must use patterns to improve a real draft, not to assign a quality
score. The writer should leave with a clearer claim, stronger verb, sharper
example, useful distinction, or more honest scope. Detection language belongs
only in the explanation of why a specific rewrite will help.

## Delivered In The July 2026 Upgrade

1. Repositioned runtime instructions and README around copy improvement.
2. Removed risk bands, flag counts, composite scores, and pass/fail outputs.
3. Added Reader-Trust, Process-Evidence, and Thinking Review modes.
4. Added contextual contribution, disclosure, default-model framing, and
   unfinished-thinking guidance to the rubric.
5. Added reader-trust and process-evidence examples.
6. Added `anti-slop-operating-model-transfer.md` to record portable changes.

## Capability backlog

1. Add before/after samples for professional writing, portfolio copy, resumes,
   and client-facing drafts.
2. Add a short prompt starter for each new mode.
3. Test the modes against strong human business prose, weak human prose, and
   careful AI-assisted prose to ensure that each output produces an actionable
   improvement rather than a label.

## Acceptance criteria

- The product never claims that it can prove AI authorship.
- No output gives a quality score, risk band, flag count, or pass/fail result.
- Every review names a concrete copy improvement and, when useful, a suggested
  rewrite.
- Rewrite output preserves facts, voice, and domain specificity.
- Examples show false-positive caution and process evidence.
- Public copy avoids "detect AI with accuracy" style claims.
