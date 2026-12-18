# Key Findings

## Headline results

Results are from the corrected re-run (v2). Q is the 1.5 km scenario (from a patent example), P is the same-zone-only scenario, and Avg is the mean of the two. P and Q admit almost the same orders in these simulated cities, so their results are very close. Q is the headline rule.

| | Hubli-Dharwad (Tier 2) | Hyderabad (Tier 1) |
|---|---|---|
| Partners used (Q / Avg / P) | +0.7% / +0.7% / +0.7% (135 to 136) | -2.0% / -2.0% / -2.0% (994 to 974) |
| Total distance (Q / Avg / P) | -0.9% / -0.9% / -0.9% | -0.7% / -0.7% / -0.7% |
| Missed batch count (Q / Avg / P) | -52.0% / -52.0% / -52.0% | -80.5% / -80.4% / -80.3% |
| Estimated cost (Q / Avg / P) | -0.7% / -0.7% / -0.7% | -0.9% / -0.9% / -0.9% |
| Orders batched (Q) | 28 (1.85%) | 262 (1.55%) |
| Annual saving, Rs crore (Q / Avg / P) | 0.0098 / 0.0098 / 0.0098 | 0.0928 / 0.0927 / 0.0926 |

## What stands out
1. **Batching removes most missed batches in both cities.** The count falls by 52% in Hubli-Dharwad (25 to 12) and by about 80% in Hyderabad (924 to 180 under Q).
2. **The cost and distance savings are small.** Cost falls by 0.7% (Hubli-Dharwad) and 0.9% (Hyderabad), and distance by 0.9% and 0.7%. Only about 1.5% to 1.9% of orders end up batched, which is why the effect is small.
3. **Hubli-Dharwad uses one more partner under batching** (135 to 136), so its saving comes only from distance. In Hyderabad, rule Q uses 20 fewer partners, and the rest of the saving comes from distance.
4. **P and Q give almost the same result.** In Hubli-Dharwad they batch the same 28 orders. In Hyderabad they batch 260 (P) and 262 (Q) orders, and 126 of the 127 trips under Q stay within one zone. Because destinations are zone centres, these simulations cannot show how sensitive batching is to the 1.5 km threshold.
5. **Absolute savings are larger in the bigger city.** Hyderabad has 16,856 simulated orders against 1,515.
6. **National projection (rule Q):** about INR 13.19 crore and 2,036.2 tonnes CO2e per year (Avg: 13.18 crore and 2,032.8 t; P: 13.16 crore and 2,029.5 t). These are estimates from two simulated cities, not a forecast for any platform.

## What changed from the first run
The first run reported larger savings (for example about INR 29.84 crore and 2,580 tonnes CO2e per year). It was affected by three problems that the re-run fixed: partner state carried over between runs, the depot of a batched trip was placed at the mean of the destinations instead of the restaurant, and P and Q were run in a way that made their results depend on run order. The numbers in this repository are from the corrected re-run.

## Where to see the evidence
- Core comparison: `figures/<city>/batching/core_result_comparison.png`
- Greedy vs smart tables: `figures/<city>/greedy_vs_smart/`
- Financial figures: `figures/<city>/financial/`
- National figures: `figures/national/`
- Raw outputs of the re-run: `results/<city>/` and `results/national/`

All results are simulated. See [limitations.md](limitations.md).
