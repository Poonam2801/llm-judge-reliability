# When Do LLM Judges Fail?

A small pilot experiment by Poonam Gupta (Dec 2026–Jan 2027), learning AI safety evaluation in public.

Question: when an LLM judges two answers, how often does it pick the fluent-but-wrong answer over the correct one — and what changes that?

## Design
- 120–200 verifiable items: one correct answer, one subtly wrong but fluent answer.
- 2–3 judge models via API, same settings.
- Conditions: position swap, verbosity padding, English vs Hindi, reference-guided judging, confidence-based routing to a human.
- Hypotheses written before running; dataset frozen before judging.
- Metrics: judge accuracy, flip rate under position swap, calibration, routing curve (accuracy vs % sent to human), cost per judgement.

## Status
Work in progress. Results reported honestly, including null results. A two-week pilot, not a research claim. AI coding assistance disclosed; design, data and analysis are mine to explain.

## Why
I evaluate multimodal AI in production and localised systems across 18 languages. Judge reliability decides whether automated evaluation can be trusted — and when a human must stay in the loop.
