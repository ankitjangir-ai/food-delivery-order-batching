# Food Delivery Order Batching: Can Smarter Batching Cut Delivery Distance, Cost and Emissions?

A simulation of food-delivery order batching on two synthetic Indian cities, Hubli-Dharwad (Tier 2) and Hyderabad (Tier 1), built from public Eternal (Zomato) annual-report data to test how much distance, cost and CO2e could be saved when nearby orders share one delivery partner. The method is platform-neutral and applies to any food-delivery service; Zomato data is used only to calibrate the simulated cities.

## The story behind it

One evening, two friends and I ordered from the same restaurant to the same campus destination between 8:21 and 8:23 PM. Zomato assigned three separate delivery partners. I started wondering whether that kind of inefficiency matters at scale. The full story is in [docs/motivation.md](docs/motivation.md), and the three bills (personal details redacted) are in [docs/evidence/](docs/evidence/).

**An honest framing:** this is a simulation on synthetic cities using public data. Three orders are an anecdote, not proof, and I cannot see Zomato's real dispatch logic. The simulation tests whether the pattern could matter at scale.

## Results

Change versus a greedy dispatch baseline, from the corrected re-run (v2). **Q** is the 1.5 km rule (rounded from a patent example) and is the headline. **P** is the same-zone-only rule, and **Avg** is the mean of the two. In these simulated cities P and Q admit almost the same orders, so their results are very close (identical in Hubli-Dharwad). Full detail is in [docs/key_findings.md](docs/key_findings.md).

| | Hubli-Dharwad (Q) | Hyderabad (Q) |
|---|---|---|
| Orders per day | 1,515 | 16,856 |
| Partners used | 135 to 136 (+0.7%) | 994 to 974 (-2.0%) |
| Total distance | -0.9% | -0.7% |
| Orders batched | 28 (1.85%) | 262 (1.55%) |
| Missed batch count | 25 to 12 (-52%) | 924 to 180 (-80.5%) |
| Estimated daily cost | -0.7% | -0.9% |
| Annual saving (Rs crore, simulated city) | 0.0098 | 0.0928 |

National projection (rule Q, based on about 2.36 million daily orders): about **INR 13.19 crore and 2,036.2 tonnes CO2e per year**, about 865,736 litres of petrol per year, and a rough equivalent of 33,937 trees (illustrative only). Avg and P give almost the same figures (INR 13.18 and 13.16 crore).

These are indicative estimates from two simulated cities, not measurements and not a forecast of any platform's savings. Only about 1.5 to 1.9% of orders end up batched, which is why the effect is small. Hubli-Dharwad uses one more partner under batching, and its result rests on 28 batched orders. An earlier run reported larger savings; it was affected by partner state carried over between runs and by a depot placed at the mean of the destinations, and the numbers here are from the corrected re-run.

![Hyderabad core result](figures/hyderabad/batching/core_result_comparison.png)
![Hubli-Dharwad core result](figures/hubli_dharwad/batching/core_result_comparison.png)

## How it works

The project flow, from city construction to the national projection, is in [docs/project_flow.md](docs/project_flow.md). Methods are in [docs/methodology.md](docs/methodology.md) and the formulas in [docs/formulas.md](docs/formulas.md).

## Repository map

| Folder | Contents |
|---|---|
| `notebooks/` | Colab notebooks for Hubli-Dharwad, Hyderabad and the national models |
| `data/` | Generated city, restaurant and order files for each city |
| `models/` | Trained classifiers for each city |
| `results/` | Metrics and dispatch logs for the baseline, batching and national runs |
| `figures/` | Charts for each stage |
| `docs/` | Motivation, methodology, findings, limitations and evidence |

## How to run

The notebooks run in Google Colab. Install pinned libraries from `requirements.txt` if you run locally. Run order, upload tables and file names are in [notebooks/README.md](notebooks/README.md). Keep the two cities' files separate.

## Limitations

Synthetic cities, generated destinations, an unknown real dispatch logic and a two-city scaling assumption all limit what these results show. See [docs/limitations.md](docs/limitations.md).

## Data sources

- Eternal annual reports, FY24 to FY26
- CDP Scope 3 emissions disclosures
- Census of India

## Author and contact

Ankit Jangir, Data Science and AI student at IIIT Dharwad

- GitHub: [ankitjangir-ai](https://github.com/ankitjangir-ai)
- LinkedIn: [Ankit Jangir](https://www.linkedin.com/in/ankit-jangir-34831b327)
- Email: ankitjangir112233@gmail.com

Released under the MIT License.
