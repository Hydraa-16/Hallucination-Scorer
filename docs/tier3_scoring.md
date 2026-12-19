# Tier 3: Trust Score Calculation

## 1. Purpose

Tier 3 combines normalized risk estimates from Tier 1 (claim-grounding analysis) and Tier 2 (semantic-disagreement analysis) into a single trust score. The score is an estimate of answer reliability, not a calibrated probability that the answer is correct.

## 2. Inputs

- `tier1_risk`: normalized claim-grounding risk from Tier 1.
- `tier2_risk`: normalized semantic-disagreement risk from Tier 2.

Both inputs must be finite numeric values in [0, 1]. A value of 0 means the tier detected no risk; 1 means maximum detected risk. Tier 3 must not receive raw NLI probabilities or raw semantic entropy. Tier 1 and Tier 2 produce normalized risks.

## 3. Weights and formula

Baseline weights: Tier 1 = 0.60; Tier 2 = 0.40.

```text
combined_risk = (0.60 * tier1_risk) + (0.40 * tier2_risk)
trust_score = 1.0 - combined_risk
```

Tier 1 receives the larger initial weight because it directly evaluates claims against retrieved evidence. Tier 2 provides a complementary disagreement signal. These are provisional design choices, not empirically calibrated parameters. Full isotonic/Platt calibration is stretch work, not a baseline requirement.

## 4. Implementation

```python
from middleware.tier3.scoring import calculate_trust_score

score = calculate_trust_score(tier1_risk=0.50, tier2_risk=0.25)
```

For these illustrative inputs, combined risk is 0.40 and trust score is 0.60. The current function validates types and ranges, rejects booleans and non-finite values, and rounds the result to six decimal places.

## 5. Integration rules

- Backend passes only `tier1_risk` and `tier2_risk` to Tier 3.
- Both tier outputs must be present and valid before scoring.
- Missing, failed or invalid tier output must be handled as an explicit backend error.
- Never substitute zero risk for a missing tier result.
- `flagged_claims` are owned by Tier 1 and passed through by the backend. Tier 3 does not select, rewrite or rank them.

## 6. Limitations

Weights are initial design assumptions, not empirically validated parameters. Tier 1 and Tier 2 can make errors or disagree. Semantic disagreement does not necessarily indicate hallucination. Retrieval quality affects claim-grounding assessments. The score is a weighted baseline, not a calibrated probability or ground truth.
