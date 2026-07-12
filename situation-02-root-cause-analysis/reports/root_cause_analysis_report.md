# ROOT CAUSE ANALYSIS REPORT
## Situation 2 — AI Quality Engineering Lab

> Generated: 2026-07-12T13:25:48Z
> Primary Root Cause: **Prompt Ambiguity** — Severity: **HIGH**
> Secondary Root Cause: **Intent Taxonomy Overlap** — Severity: **HIGH**
> Overall Impact: **CRITICAL**  |  Analysis Confidence: **MEDIUM**

---

## Executive Summary

The primary driver of instability is prompt ambiguity. The input activates 3 competing intents simultaneously, providing no unambiguous signal for the classifier to resolve. Intent taxonomy overlap further amplifies instability by creating competing interpretations for the same user request — billing_issue, cancel_order, and refund_request share significant semantic space. Confidence volatility and routing variance are observable symptoms of these root causes — not independent causes themselves.

---

## Evidence Base (Situation 1 Outputs)

| Metric | Value | Threshold | Status |
|--------|-------|-----------|--------|
| Consistency Rate | 40.0% | >= 85% | FAILED |
| Unique Intents | 4 | <= 2 | FAILED |
| Routing Flows | 4 | 1 | FAILED |
| Confidence Std Dev | 0.247 | < 0.05 | FAILED |
| Confidence Range | 0.03--0.91 | -- | -- |
| Confidence Clusters | 3 | 1 | FAILED |

---

## Causal Chain

```
Prompt Ambiguity
  └─► Intent Taxonomy Overlap
    └─► Non-Deterministic Routing
      └─► Confidence Volatility / Routing Variance / Semantic Drift
```

> Root Causes generate the problem.
> Contributing Factors amplify it.
> Observable Symptoms are consequences — not causes.

---

## Root Cause Ranking

### Root Causes

#### #1 — Prompt Ambiguity  `[Primary Root Cause]`
**Severity:** HIGH  |  **Score:** 80.0/100

The input activates multiple distinct intents simultaneously. No disambiguation strategy is applied at the input layer — the LLM must resolve genuine semantic uncertainty at inference time. Controlled experiments proved this is the primary causal driver: removing the ambiguity produced near-perfect consistency.

**Evidence:** Ambiguity level: HIGH. 3 intents triggered simultaneously: billing_issue, cancel_order, refund_request. 

**Situation 3 Fix:** Implement semantic disambiguation at the input layer. Detect multi-intent inputs and resolve them before classification.

#### #2 — Intent Taxonomy Overlap  `[Secondary Root Cause]`
**Severity:** HIGH  |  **Score:** 64.8/100

billing_issue, cancel_order, and refund_request share significant semantic space. When an ambiguous input is presented, the classifier cannot distinguish between them cleanly — producing competing interpretations and split probability mass.

**Evidence:** Primary competing pair: billing_issue ↔ cancel_order (overlap score 32.4%). Top-2 co-occurrence: 44.0% of runs. Pearson r=-0.288.

**Situation 3 Fix:** Redefine intent boundaries with mutually exclusive semantic criteria. Add explicit decision rules for overlapping domains.

### Contributing Factors

#### Non-Deterministic Routing  `[Contributing Factor]`
**Severity:** HIGH  |  **Score:** 70.4/100

When multiple intents compete, no routing priority hierarchy exists to resolve the ambiguity. The routing outcome is determined by whichever intent wins the probabilistic competition — which varies per run.

**Evidence:** 4 routing flows activated from identical input. Collision rate: 64.0%. Routing changed 37 times across 50 runs.

**Situation 3 Fix:** Add routing priority rules and confidence threshold guards. Define explicit tiebreakers when multiple intents are viable.

### Observable Symptoms

> These are measurable consequences of the root causes — not independent causes.

| Symptom | Metric | Explanation |
|---------|--------|-------------|
| Confidence Score Volatility | σ=0.247, range 0.03–0.91, 3 confidence clusters | When two intents hold near-equal probability mass, confidence collapses. The obs... |
| Semantic Response Drift | mean drift 0.6425 (HIGH — from Situation 1) | Responses drift because the selected intent changes per run. The LLM generates c... |
| Routing Variance | 4 distinct flows from identical input | 4 distinct routing flows activated from identical input. Routing variance is dow... |
| Low Consistency Rate | 40.0% consistency rate (baseline — from Situation 1) | 40% consistency is the aggregate result of all competing causal factors. It meas... |

---

## Analyzer Findings

### Intent Overlap Analysis

Primary overlap: **billing_issue ↔ cancel_order** (score: 32.4%)

| Pair | Overlap Score | Top-2 Co-occurrence | Pearson r |
|------|--------------|--------------------|-----------| 
| billing_issue vs cancel_order | 32.4% | 44.0% | -0.288 |
| shipping_issue vs general_support | 28.8% | 48.0% | 0.869 |
| billing_issue vs refund_request | 8.2% | 4.0% | -0.863 |
| cancel_order vs general_support | 7.9% | 4.0% | 0.010 |
| cancel_order vs refund_request | 6.1% | 0.0% | -0.008 |

### Prompt Ambiguity Analysis

**Input:** `Fui cobrado errado e quero cancelar minha assinatura`
**Ambiguity Level:** HIGH
**Triggered Intents:** billing_issue, cancel_order, refund_request

| Keyword | Triggered Intent |
|---------|-----------------|
| `cobrado` | billing_issue |
| `errado` | billing_issue |
| `cancelar` | cancel_order |
| `assinatura` | cancel_order |

### Routing Collision Analysis

**Unique routing flows:** 4
**Collision rate:** 64.0%
**Routing instability score:** 70.4/100
**Routing transitions across 50 runs:** 37

| Routing Flow | Count | % |
|-------------|-------|---|
| Order Cancellation Flow | 18 | 36.0% |
| Billing Support Flow | 18 | 36.0% |
| Refund Flow | 10 | 20.0% |
| General Support Queue | 4 | 8.0% |

### Confidence Variance Analysis

**Range:** 0.03--0.91  |  **Mean:** 0.5414  |  **Std Dev:** 0.2467  |  **Interpretation:** MODERATE

> Note: Confidence volatility is classified as an **Observable Symptom**, not a root cause. It is a downstream consequence of intent competition caused by prompt ambiguity and taxonomy overlap.

**Clusters detected:** 3

| Cluster | Count | Mean | Min | Max | Matched Profile |
|---------|-------|------|-----|-----|-----------------|
| 1 | 4 (8%) | 0.060 | 0.030 | 0.080 | Profile 1 — Critical Uncertainty |
| 2 | 12 (24%) | 0.300 | 0.250 | 0.340 | Profile 2 — Weak Interpretation |
| 3 | 34 (68%) | 0.683 | 0.500 | 0.910 | Profile 4 — Fairly Confident |

---

## Engineering Conclusion

The primary driver of instability is prompt ambiguity. The input activates 3 competing intents simultaneously, providing no unambiguous signal for the classifier to resolve. Intent taxonomy overlap further amplifies instability by creating competing interpretations for the same user request — billing_issue, cancel_order, and refund_request share significant semantic space. Confidence volatility and routing variance are observable symptoms of these root causes — not independent causes themselves.

---

## Situation 3 Priorities

The following interventions should be addressed in priority order:

1. Implement semantic disambiguation at the input layer. Detect multi-intent inputs and resolve them before classification.
2. Redefine intent boundaries with mutually exclusive semantic criteria. Add explicit decision rules for overlapping domains.
3. Add routing priority rules and confidence threshold guards. Define explicit tiebreakers when multiple intents are viable.

---

*AI Quality Engineering Lab — Root Cause Analysis Division*