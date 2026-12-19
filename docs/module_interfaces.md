# Internal Module Interfaces

**Project:** MIC AIML Build Cycle — Team 5  
**Status:** Proposed baseline contract for confirmation by Tier 1, Tier 2 and backend owners.

## 1. Boundary and data flow

The host application explicitly sends `query`, `retrieved_chunks`, and `generated_answer` to the middleware. The middleware does not retrieve documents or generate the primary answer.

The backend orchestrates: (1) validate request, (2) run Tier 1, (3) run Tier 2, (4) validate both outputs, (5) pass normalized risks to Tier 3, and (6) return the score and Tier 1 flagged claims. All models run locally using free/open-weight resources. The demo remains grounded in the fixed, pre-ingested project corpus.

## 2. External request

```python
{
    "query": str,
    "retrieved_chunks": list[str],
    "generated_answer": str
}
```

`retrieved_chunks` may be empty if retrieval returns no evidence. Empty evidence must never be treated as proof that an answer is supported.

## 3. Tier 1 — claim decomposition and NLI

### Function boundary

```python
def analyze_claims(generated_answer: str, retrieved_chunks: list[str]) -> dict:
    ...
```

The Tier 1 owners may choose the module path, but should keep the agreed function name and return keys stable after confirming them with the backend owner.

### Required return shape

```python
{
    "tier1_risk": 0.25,
    "claims": [
        {
            "claim": "The event took place in 1914.",
            "entailment": 0.80,
            "contradiction": 0.05,
            "neutral": 0.15,
            "status": "supported"
        }
    ],
    "flagged_claims": ["A contradicted or insufficiently supported claim."]
}
```

| Field | Type | Meaning |
|---|---|---|
| `tier1_risk` | float | Normalized Tier 1 risk in [0, 1] |
| `claims` | list[object] | Extracted atomic claims and their NLI assessment |
| `claim` | string | One checkable claim |
| `entailment` | float | Claim-level NLI entailment probability |
| `contradiction` | float | Claim-level NLI contradiction probability |
| `neutral` | float | Claim-level NLI neutral probability |
| `status` | string | `supported`, `contradicted`, or `uncertain` |
| `flagged_claims` | list[string] | Claims with status `contradicted` or `uncertain` |

The three NLI probabilities must be finite, each in [0, 1], and sum to approximately 1.0 (allowing floating-point tolerance).

### Proposed baseline status and risk rule

For each claim, assign the status corresponding to the largest NLI probability:

- `supported`: entailment is largest.
- `contradicted`: contradiction is largest.
- `uncertain`: neutral is largest.

Calculate:

```text
claim_risk = contradiction + neutral
tier1_risk = mean(claim_risk across all extracted claims)
```

`flagged_claims` contains every claim with status `contradicted` or `uncertain`. Tier 3 does not select or modify flagged claims; it only calculates the combined trust score.

This is a transparent baseline, not a calibrated probability. The Tier 1 owners must confirm this aggregation rule before implementation. If they propose a different rule, document and agree on it with Adnan and Siddharth before backend integration.

### Tier 1 validation

- `tier1_risk` must be finite and in [0, 1].
- `claims` and `flagged_claims` must be lists.
- Every claim must contain all required fields and valid NLI probabilities.
- Empty or unusable decomposition is a tier failure; never convert it to zero risk.
- Tier 1 must not label a claim supported merely because no retrieved chunks were supplied.

## 4. Tier 2 — semantic entropy

### Function boundary

```python
def calculate_semantic_entropy(query: str, generated_answer: str) -> dict:
    ...
```

Tier 2 owns local-model sampling, embeddings, clustering, entropy calculation and normalization. The backend consumes the normalized risk and does not guess how raw entropy should be normalized.

### Required return shape

```python
{
    "tier2_risk": 0.30,
    "semantic_entropy": 0.42,
    "sample_count": 5,
    "cluster_count": 2
}
```

| Field | Type | Meaning |
|---|---|---|
| `tier2_risk` | float | Normalized semantic-disagreement risk in [0, 1], consumed by Tier 3 |
| `semantic_entropy` | float | Raw semantic entropy; finite and non-negative |
| `sample_count` | int | Number of generated samples actually used |
| `cluster_count` | int | Number of semantic clusters produced |

Example values are illustrative, not measured. Tier 2 owners must document the exact normalization formula and selected sample count. The normalized `tier2_risk` is the only Tier 2 value passed to Tier 3.

### Tier 2 validation

- `tier2_risk` must be finite and in [0, 1].
- `semantic_entropy` must be finite and non-negative.
- `sample_count` must be a positive integer.
- `cluster_count` must be an integer from 1 through `sample_count`.
- Sampling, embedding or clustering failure must be reported; never replace it with zero risk.

## 5. Tier 3 — weighted combination

Existing implementation:

```python
from middleware.tier3.scoring import calculate_trust_score

trust_score = calculate_trust_score(
    tier1_risk=tier1_result["tier1_risk"],
    tier2_risk=tier2_result["tier2_risk"],
)
```

```text
combined_risk = (0.60 * tier1_risk) + (0.40 * tier2_risk)
trust_score = 1.0 - combined_risk
```

Tier 3 accepts only normalized risks in [0, 1], not raw NLI probabilities or raw semantic entropy. Weights are provisional baseline choices, not empirically calibrated parameters.

## 6. Backend orchestration responsibilities

- Validate the external request.
- Call Tier 1 with `generated_answer` and `retrieved_chunks`.
- Call Tier 2 with `query` and `generated_answer`.
- Validate both tier outputs.
- Pass only `tier1_risk` and `tier2_risk` to Tier 3.
- Return `trust_score` and Tier 1's `flagged_claims`.
- Return an explicit error if a required tier fails or returns invalid data.

A zero risk means a tier ran and detected no risk. It must never mean that the tier failed or did not return a result.

## 7. Edge cases to test and agree

| Case | Required handling |
|---|---|
| Empty `retrieved_chunks` | Tier 1 must not claim evidence support. Tier 1 owners must choose/document an explicit no-evidence assessment or tier failure. |
| Empty `generated_answer` | Reject as invalid external request. |
| Decomposition returns no claims | Tier 1 failure; do not return `tier1_risk = 0`. |
| Tier 1 model unavailable | Explicit tier failure. |
| Tier 2 model/sampling unavailable | Explicit tier failure. |
| NaN, infinity or out-of-range tier risk | Reject invalid tier output. |
| Tier 1 and Tier 2 disagree | Preserve both signals; Tier 3 applies the documented weighted baseline. |
| No retrieval evidence | Do not describe the result as evidence-grounded. |

## 8. Acceptance checklist

- [ ] Tier 1 owners confirm function boundary, output keys, status labels and risk aggregation.
- [ ] Tier 2 owners confirm function boundary, output keys, normalization formula and sample count.
- [ ] Siddharth confirms imports and orchestration sequence.
- [ ] All tier risks are finite numbers in [0, 1].
- [ ] Missing or failed tier output never becomes zero risk.
- [ ] Tier 1 owns `flagged_claims`; Tier 3 only calculates the score.
- [ ] Tests cover valid output, malformed output and model failures.
