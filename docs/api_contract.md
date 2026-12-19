# Hallucination Scoring Middleware — API Contract

## 1. Purpose and boundary

This document defines the interface between the reference chat application and the hallucination-scoring middleware. The host application explicitly sends the user's query, retrieved evidence and generated answer. The middleware does not perform retrieval or generate the primary answer.

The reference application uses the project's fixed, pre-ingested corpus. Models run locally using free/open-weight resources.

## 2. Request

| Field | Type | Required | Description |
|---|---|---:|---|
| `query` | string | Yes | User's original question; must not be blank |
| `retrieved_chunks` | array[string] | Yes | Evidence chunks from the fixed corpus; may be empty |
| `generated_answer` | string | Yes | Answer produced by the host RAG pipeline; must not be blank |

Example:

```json
{
  "query": "What event marked the beginning of World War I?",
  "retrieved_chunks": ["The assassination of Archduke Franz Ferdinand in June 1914 triggered the July Crisis."],
  "generated_answer": "World War I began in 1914 following the assassination of Archduke Franz Ferdinand."
}
```

The example is illustrative. Runtime chunks must come from the actual retrieval pipeline.

## 3. Response

| Field | Type | Description |
|---|---|---|
| `trust_score` | number | Estimated trust score in [0, 1]; higher means lower estimated hallucination risk |
| `flagged_claims` | array[string] | Claims Tier 1 identifies as contradicted or uncertain based on retrieved evidence |

Example:

```json
{
  "trust_score": 0.82,
  "flagged_claims": ["An example claim requiring verification."]
}
```

The example score is illustrative, not a measured result.

## 4. Internal processing

1. Tier 1 receives `generated_answer` and `retrieved_chunks`; it decomposes claims, assesses them using NLI and returns `tier1_risk` plus `flagged_claims`.
2. Tier 2 receives `query` and `generated_answer`; it performs repeated local-model sampling, embedding, clustering and returns normalized `tier2_risk`.
3. Tier 3 receives only the two normalized risk values and calculates the trust score.
4. The API returns the trust score and Tier 1's flagged claims.

See `docs/module_interfaces.md` for exact internal schemas.

## 5. Scoring semantics

```text
combined_risk = (0.60 * tier1_risk) + (0.40 * tier2_risk)
trust_score = 1.0 - combined_risk
```

Both risk values must be finite numbers in [0, 1]. Weights are provisional baseline choices and may be revised after evaluation. The trust score is an estimate, not a calibrated probability or ground truth.

## 6. Validation and errors

| HTTP status | Meaning | Example |
|---|---|---|
| `200` | Scoring completed | Both tiers returned valid results |
| `422` | Invalid request | Missing field, wrong type, blank query/answer, malformed chunks |
| `503` | Required scoring component unavailable | Local model unavailable or a tier cannot complete |
| `500` | Unexpected internal failure | Unhandled middleware/backend error |

FastAPI's default validation response may be used for `422`. For middleware-generated errors, use a consistent JSON shape:

```json
{
  "detail": {
    "code": "TIER1_UNAVAILABLE",
    "message": "Tier 1 could not complete the scoring request."
  }
}
```

Suggested codes: `TIER1_UNAVAILABLE`, `TIER2_UNAVAILABLE`, `INVALID_TIER_OUTPUT`, `INTERNAL_ERROR`. Do not expose stack traces, secrets or local filesystem details. A failed or invalid tier result must never be replaced with zero risk. Do not return a normal trust score unless both required tier risks are valid.

## 7. Scope and constraints

- Middleware is called explicitly by the host application.
- Request fields are `query`, `retrieved_chunks` and `generated_answer`.
- The reference application uses the fixed, pre-ingested project corpus.
- Models run locally using free/open-weight resources.
- Open-domain chat, external RAG integrations, required user uploads and multiple demo RAG pipelines are outside the baseline.
- The trust score is a risk indicator, not ground truth.
