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

## Delivered In The July 28 2026 Upgrade

1. Added the Substance Pass ahead of the pattern categories: specificity floor,
   argument spine, and produce order. Text can clear all twenty categories and
   still be empty, and the categories cannot add substance that was never in the
   draft.
2. Split category 6 by surface form. The word-count variance test applies to
   continuous prose only; list forms are tested for skeleton variety, because
   forcing length variance into bullets costs scannability and machine parsing.
3. Replaced token matching with move matching throughout. Phrase lists are
   illustrative and go stale as soon as a draft writes around them.
4. Added triad counting to category 19 and the dropped-actor case to category 18.
5. Added Copy Edit mode with a mechanics checklist and leak scan.
6. Added `examples/sample-near-miss.md` and `examples/sample-false-positive.md`,
   closing backlog item 3.
7. Ranked a specificity-floor failure above every other detector signal.

## Capability backlog

1. Add before/after samples for professional writing, portfolio copy, resumes,
   and client-facing drafts.
2. Add a short prompt starter for each new mode.
3. Test the modes against weak human prose and careful AI-assisted prose. The
   strong-human-prose case is now covered by `examples/sample-false-positive.md`
   and the clean-but-empty case by `examples/sample-near-miss.md`; the remaining
   gap is a draft with real substance and heavy residue, where the correct
   output is a wording fix rather than an evidence request.

## Acceptance criteria

- The product never claims that it can prove AI authorship.
- No output gives a quality score, risk band, flag count, or pass/fail result.
- Every review names a concrete copy improvement and, when useful, a suggested
  rewrite.
- Rewrite output preserves facts, voice, and domain specificity.
- Examples show false-positive caution and process evidence.
- Public copy avoids "detect AI with accuracy" style claims.
