# Plan

## Hypotheses (to fill before running)
- Which presentation change do I expect to move judge accuracy most, and why?
- Will Hindi items show lower judge accuracy than matched English items?
- At what confidence threshold would routing to a human be worth its cost?

## Dataset construction
- Which domains give verifiable items with one clearly correct answer?
- How will the fluent-but-wrong answer be made subtly wrong, not obviously wrong?
- How will items be checked and frozen before any judging runs?

## Conditions
- Position swap: same pair in both orders, everything else identical.
- Verbosity padding and English vs Hindi versions of the same items.
- Reference-guided judging, and confidence-based routing to a human.

## Metrics
- Judge accuracy and flip rate under position swap, by condition.
- Calibration: does stated confidence match actual accuracy?
- Routing curve (accuracy vs % sent to human) and cost per judgement.

## Risks and limitations
- Small pilot: what effect sizes can 120–200 items actually detect?
- Dataset leakage or judge familiarity with the items — how to check?
- What would make the results not generalise beyond these judge models?
