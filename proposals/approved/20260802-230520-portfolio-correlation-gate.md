# Portfolio Correlation Gate for Strategy Adoption

**Priority:** high
**Labels:** approved, high-priority

## Summary

Introduce a portfolio-level correlation gate in `strategy_review.py` that rejects new strategy candidates whose return series correlates above ρ > 0.7 with any already-adopted strategy. This prevents the accumulation of redundant alpha clones, reduces operational overhead, and increases true diversification — directly improving portfolio Sharpe while cutting adopted strategy count by an estimated 40–60%.

## Owner Review

This proposal addresses a structural gap in the current alpha evaluation pipeline. Selecting strategies solely by individual Sharpe/IR is correct at the single-strategy level but blind to portfolio-level redundancy: ten 95%-correlated momentum variants are not ten independent alpha sources, they are one alpha source at ten times the execution cost and regime-change risk. The correlation gate is a standard and well-validated portfolio construction control. The threshold (ρ > 0.7) is a reasonable starting point and easy to tune. Expected improvement of +0.3–0.8 portfolio Sharpe and elimination of 40–60% of adopted strategies while maintaining or improving return is credible and consistent with diversification theory. No look-ahead bias risk in the gate itself — correlation is computed on historical return series already captured at adoption time.

## Maintainer Review

The proposal is concrete and immediately implementable. Target files (`evaluators/`, `strategy_review.py`, `knowledge.json`) are identified. The four implementation steps are unambiguous. The main assumption to verify upfront: does `knowledge.json`'s `done_adopted` entries store full return series, or only aggregate metrics? If only metrics, a lightweight return-series store needs to be added first (still S–M effort). A secondary edge case: when a new batch of candidates are all mutually correlated, the gate must define a tiebreaker (highest Sharpe of the correlated cluster wins). Optional visualization of the correlation matrix is a good addition for ongoing monitoring.

**Effort: S** (<1 day), assuming return series are already persisted in `knowledge.json`.

## Implementation Notes

1. Audit `knowledge.json` schema — confirm `done_adopted` entries include return series; add persistence if missing.
2. In `strategy_review.py`, after individual Sharpe/IR pass, load adopted-strategy return series and compute Pearson ρ against the candidate.
3. Reject candidate if max(ρ) > 0.7 across all adopted strategies; log which adopted strategy caused rejection.
4. Add tiebreaker rule: if multiple correlated candidates compete, keep the one with highest Sharpe.
5. (Optional) Generate a correlation matrix heatmap after each review cycle and write to `reports/`.
6. Unit test with synthetic correlated and uncorrelated return series.
