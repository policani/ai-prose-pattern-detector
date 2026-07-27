# Anti-Slop Operating Model: Transfer Record

## Purpose

This is the single maintenance record for transferring the July 2026 anti-slop
operating-model upgrade to another product. It records what changed, where it
changed, and the portable behavior to preserve. The product purpose remains copy
improvement; detection is only a diagnostic input. This is not a runtime file.

## Change Summary

The detector changed from a primarily surface-level prose-pattern check into a
copy-improvement workflow with four review lanes:

1. Copy problems: visible generic, AI-shaped, or over-processed language.
2. Reader-trust problems: whether claims, actors, evidence, limits, and consequences
   are clear.
3. Process evidence: optional materials that show the writer's inputs and
   decisions without trying to verify authorship.
4. Contribution and expectation: potential reader value plus context-sensitive
   disclosure advice.

These lanes are deliberately independent. Do not turn them into an AI-authorship
verdict, authenticity verdict, or a single "slop" label.

## Files Changed In This Module

| File | Change | Portable requirement |
|---|---|---|
| `AGENTS.md` | Added Reader-Trust, Process-Evidence, and Thinking Review modes; added separation and disclosure rules. | Update the active agent instructions and trigger list. |
| `CLAUDE.md` | Mirrored `AGENTS.md` for Claude-compatible runtime behavior. | Keep equivalent runtime instructions synchronized where both files exist. |
| `detector-settings.md` | Added independent review dimensions, context prompts, and dimension-specific output discipline. | Do not use a grade, flag count, or aggregate label. |
| `references/prose-quality-rubric.md` | Added contextual anti-slop, contribution, default-model framing, expectation/disclosure, process-evidence, and unfinished-thinking passes. | Preserve the boundary between a signal and a verdict. |
| `README.md` | Repositioned the product as reader-trust and prose-quality support; documented new modes and boundaries. | Make the non-detection stance visible to users, not only agents. |
| `examples/sample-reader-trust-review.md` | Added a four-lane text-and-context review example. | Include an example that labels unsupported dimensions as unknown. |
| `examples/sample-process-evidence-review.md` | Added a non-certifying process-evidence example. | Show transparent AI-use explanation without a human-authorship claim. |
| `PRODUCT_IMPROVEMENT_PLAN.md` | Updated the delivered work and remaining backlog. | Keep future work traceable after transfer. |

## Portable Rules

- AI-like wording is not proof of AI use, careless process, or low value.
- Human-written wording is not proof of trustworthiness or reader value.
- A final AI-assisted draft can reflect substantial human direction and revision.
- Process evidence may organize a transparency account; it cannot authenticate a
  creator or prove that a work is thoughtful.
- Recommend AI-use disclosure only when the role of AI could materially change a
  reasonable reader expectation in that communication setting.
- Evaluate contribution as a signal: specific perspective, useful distinction,
  evidence, tradeoff, synthesis, or productive question. Do not call it a truth
  or originality verdict.
- Route explicitly unfinished ideas into thinking support before applying an
  external-ready prose judgment.
- If context is missing, review text-only signals and say what is not
  established rather than guessing.

## Minimum Transfer Checklist

1. Add distinct modes or prompts for text patterns, reader trust, process
   evidence, and unfinished thinking.
2. Add the four-lane output structure with a concrete rewrite priority, not a grade.
3. Add context prompts for audience, communication setting, central claim, AI
   role, evidence, and whether the idea is settled.
4. Add contextual disclosure guidance and a prohibition on authorship verdicts.
5. Provide one text-only example and one process-evidence example.
6. Update public positioning so "AI detector" is not the promised outcome.
7. Record the destination files and deviations below when this model is reused.

## July 2026 Copy-Improvement Correction

The product purpose is to help writers avoid slop and make better copy—not to
score prose. The implementation therefore replaced risk bands, flag counts,
composites, and pass/fail outputs with a Copy Check that identifies the one or
two changes most likely to improve the draft. Preserve this correction in every
future transfer, including any user-facing labels and examples.

## Transfer History

| Date | Destination | Files updated | Deviations or follow-up |
|---|---|---|---|
| 2026-07-27 | `ai-prose-pattern-detector` | Initial implementation listed above. | Baseline source module. |

Add one row for each future application of this operating model.
