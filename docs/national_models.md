# National Models

The two city results are combined to estimate effects at national scale. All figures come from the corrected re-run (v2).

## Inputs
- Financial and distance results from both cities
- Eternal annual report figures for platform scale (food delivery orders FY24 to FY26: 753 M, 853 M, 979 M; 3-year average 861.67 M per year)
- UK DESNZ emission factor for petrol (2.35372 kg CO2e per litre) and an assumed 40 km per litre, giving 0.0588 kg CO2e per km
- Petrol price Rs 111.21/L (Mumbai retail price, read on 27 August 2026, used for both cities)

## Financial model
The model scales each city saving to national level in four steps. (1) Per-order saving: each city daily cost saving is divided by its simulated daily orders (1,515 for Hubli-Dharwad, 16,856 for Hyderabad), separately for Q, Avg and P. (2) Blending: the two per-order savings are combined as a weighted average by simulated order share, 8.25% Hubli-Dharwad and 91.75% Hyderabad. (3) Scaling: the blended per-order saving is multiplied by national daily orders (861.67 M divided by 365, which is 2,360,731). (4) Annualising: the daily national saving is multiplied by 365. Q is the headline scenario; Avg and P are shown for completeness and differ by under 0.3%.

| | Q (headline) | Avg | P |
|---|---|---|---|
| Blended saving per order (Rs) | 0.1531 | 0.1529 | 0.1527 |
| National saving per day (Rs lakh) | 3.61 | 3.61 | 3.61 |
| National saving per year (Rs crore) | 13.19 | 13.18 | 13.16 |

Assumptions: the two simulated cities are treated as representative of all of India, the weighting follows simulated order counts rather than real city shares, and the per-order saving is the same at every order volume.
Notebook: `notebooks/national/financial_model.ipynb`
Figures: `figures/national/financial/`
Outputs: `results/national/national_financial.csv` and `.json`

## Environmental model
Estimated emissions reduction at national scale (rule Q): about **2,036.2 tonnes CO2e per year**, about 865,736 litres of petrol and the yearly absorption of about 33,937 trees (60 kg CO2e per tree per year, illustrative). Avg gives 2,032.8 tonnes and P gives 2,029.5 tonnes.
Notebook: `notebooks/national/environmental_impact.ipynb`
Figures: `figures/national/environmental/`
Outputs: `results/national/national_environmental.csv` and `.json`

## Reading these numbers
These are projections. They extend results from two simulated cities to a whole country, so they carry the assumptions of both cities and of the scaling step. They show the order of magnitude, not a forecast of any platform's savings.
