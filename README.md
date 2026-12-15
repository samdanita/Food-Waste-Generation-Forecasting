# Food Waste Generation Forecasting

Forecasting how much food waste a school cafeteria produces each day, to support better meal planning.

**Course:** TSA301_M2, Time Series Analysis, Royal University of Phnom Penh  
**Group G03:** Phon Rachna Reaksa, Him Vuthy, Soeun Sereisontik, Han Kimheng, Sek Samdanita  
**Checkpoint:** A3.1, Problem and Data Suitability (tag `checkpoint-1`)

## Research question

How accurately can ARIMA, Exponential Smoothing and Prophet forecast next-day cafeteria food waste, and do they beat simple baselines by enough to help a kitchen plan?

## Contents

| Path | What it is |
| --- | --- |
| `docs/proposal.md` | Project proposal |
| `docs/dataset_documentation.md` | Source, licence, variables, known issues |
| `docs/team_roles.md` | Roles and responsibilities |
| `notebooks/01_initial_data_exploration.ipynb` | Initial data exploration |
| `data/raw/` | Original file, unchanged |
| `data/processed/` | Cleaned daily data made by the notebook |
| `figures/` | Charts made by the notebook |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_initial_data_exploration.ipynb
```

## Data credit

Kuusisto, A., Latva, J., & Wilén, E. (2026). *Food waste dataset: secondary school in Finland 2024-2025* (v1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.20825233. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes made: columns renamed, total waste, weekday and period columns added, `PW g` dropped from the processed file.
