# Hubli-Dharwad (Tier 2)

## Why this city
It is a Tier 2 city and the author's home region, and it provides the smaller-city counterpart to Hyderabad.

## Setup
Synthetic city built from official data (see [methodology.md](methodology.md)) with a road network from OSMnx.
Notebooks: `notebooks/hubli_dharwad/`
Data: `data/hubli_dharwad/`

## Greedy baseline
From `results/hubli_dharwad/baseline/baseline_metrics.json` (1,515 orders, all dispatched):
- Partners used: 135
- Total distance: 11,885.02 km
- Average delivery distance: 4.33 km (restaurant to customer leg)
- Missed batch count: 25 (1.65% of orders)
- Estimated daily cost: Rs 38,440.37

## Batching scenarios
Two eligibility rules are tested:
- **Q (headline):** orders within a 1.5 km proximity threshold, rounded from a patent example.
- **P (sensitivity):** orders in the same zone only, an assumption made for this project.
- **Avg:** the mean of P and Q.

In Hubli-Dharwad the two rules admit exactly the same 28 orders (14 trips, all within one zone), so P, Q and Avg give identical results.

In batched trips the depot is the restaurant. The first leg, from the restaurant zone to the first customer zone, uses the same rule as greedy dispatch, and later stops in the same zone add 0 km (destinations are zone centres).

## Batching result
Change vs greedy baseline (same for Q, Avg and P):

| Metric | Result |
|--------|--------|
| Partners used | 135 to 136 (+0.7%) |
| Total distance | 11,885.02 to 11,773.95 km (-0.9%) |
| Orders batched | 28 (1.85% of orders) |
| Missed batch count | 25 to 12 (-52.0%) |
| Estimated daily cost | Rs 38,440.37 to Rs 38,171.58 (-0.7%) |

Batching uses one more partner here, so the saving of Rs 268.79 per day comes entirely from distance.

## Financial estimate
Simulated annual cost saving for the city (daily saving x 365): about Rs 0.0098 crore, or Rs 0.98 lakh per year. The result rests on 28 batched orders, and the classifier test set has only 10 hold cases, so treat it with caution.

## Figures
`figures/hubli_dharwad/`: baseline, batching, greedy_vs_smart, financial
