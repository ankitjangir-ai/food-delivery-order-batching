# Hyderabad (Tier 1)

## Why this city
A large Tier 1 metro, used to test whether results hold in a much bigger and denser market.

## Setup
Built with the same method as Hubli-Dharwad, so results are directly comparable.
Notebooks: `notebooks/hyderabad/`
Data: `data/hyderabad/`

## Greedy baseline
From `results/hyderabad/baseline/baseline_metrics.json` (16,856 orders):
- Partners used: 994
- Total distance: 86,194.87 km
- Average delivery distance: 2.79 km (restaurant to customer leg)
- Missed batch count: 924 (5.48% of orders)
- Estimated daily cost: Rs 279,381.74

## Batching scenarios
Same two eligibility rules as Hubli-Dharwad:
- **Q (headline):** orders within a 1.5 km proximity threshold, rounded from a patent example.
- **P (sensitivity):** orders in the same zone only, an assumption made for this project.
- **Avg:** the mean of P and Q.

P and Q admit almost the same orders: 260 under P and 262 under Q. Under Q there are 127 batch trips, and 126 of them stay within one zone.

## Batching result
Change vs greedy baseline:

| Metric | Q (headline) | Avg | P |
|--------|--------------|-----|---|
| Partners used | 994 to 974 (-2.0%) | 994 to 974 (-2.0%) | 994 to 974 (-2.0%) |
| Total distance (km) | 85,567.63 (-0.7%) | 85,568.85 (-0.7%) | 85,570.07 (-0.7%) |
| Orders batched | 262 (1.55%) | 261 | 260 (1.54%) |
| Missed batch count | 924 to 180 (-80.5%) | 924 to 181 (-80.4%) | 924 to 182 (-80.3%) |
| Estimated daily cost | Rs 276,838.01 (-0.9%) | Rs 276,841.40 (-0.9%) | Rs 276,844.79 (-0.9%) |

One of the 16,856 orders was left unassigned under batching.

## Financial estimate
Simulated annual cost saving for the city (daily saving x 365):

| Q (headline) | Avg | P |
|--------------|-----|---|
| Rs 0.0928 crore | Rs 0.0927 crore | Rs 0.0926 crore |

The Q estimate of Rs 0.0928 crore is about Rs 9.3 lakh per year for the city.

## How it differs from Hubli-Dharwad
- Hyderabad needs 20 fewer partners under batching (-2.0%), while Hubli-Dharwad needs one more (+0.7%).
- Percentage savings in cost (-0.9% vs -0.7%) and distance (-0.7% vs -0.9%) are similar.
- The absolute annual saving is larger in Hyderabad (Rs 0.0928 crore vs Rs 0.0098 crore), because the city has far more orders (16,856 vs 1,515).

## Figures
`figures/hyderabad/`: baseline, batching, greedy_vs_smart, financial
