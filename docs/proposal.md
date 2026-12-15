# Food Waste Generation Forecasting: Project Proposal

Group G03, TSA301_M2, A3.1 Checkpoint 1: Problem and Data Suitability

## 1. Problem and research question

Cafeterias decide how much to cook before they know how much will be eaten. Cooking too much creates waste, which costs money and harms the environment. A daily forecast would warn the kitchen about high-waste days in advance.

**Motivating question:** Can food waste be reduced through forecasting?

**Research question we can test:** How accurately can ARIMA, Exponential Smoothing and Prophet forecast next-day cafeteria food waste, and do they beat simple baselines?

The dataset records waste, not the amount of food prepared. We can therefore measure forecast accuracy and discuss how a kitchen could use it, but we cannot prove that forecasting causes a reduction.

**Objectives**

1. Describe the trend, weekly pattern and unusual days in daily food waste.
2. Forecast total waste one school day ahead with three models.
3. Compare the models with simple baselines on unseen days.
4. Explain how a kitchen could use the forecasts to plan portions.

## 2. Dataset

We use *Food waste dataset: secondary school in Finland 2024-2025* (Kuusisto, Latva and Wilén, 2026), published on Zenodo under CC BY 4.0: https://doi.org/10.5281/zenodo.20825233

| Item | Detail |
| --- | --- |
| Period | 8 August 2024 to 11 April 2025 |
| Size | 155 school days, one row per day |
| Target | Total waste (kg) = kitchen and serving waste + plate waste |
| Other variables | Number of diners, menu number (1 to 25) |
| Baseline period | First 135 days |
| Intervention period | Last 20 days, when the school introduced solutions to reduce waste |

Full details are in `docs/dataset_documentation.md`.

## 3. Data suitability

The data is suitable for short-term forecasting, with a weekly pattern that is real but modest.

| Check | Result |
| --- | --- |
| Missing values | 1 (kitchen waste, 2 September 2024) |
| Duplicate dates | 0 |
| Average total waste | 17.2 kg per day, ranging from 6.1 to 58.5 kg |
| Weekly pattern (baseline) | Friday highest at 23.0 kg, Tuesday lowest at 13.7 kg |
| White noise test | Rejected (Ljung-Box, lag 5, p = 0.008) |
| Stationarity | Trend-stationary (ADF p = 0.012; KPSS rejects a constant level but not a linear trend) |
| Best simple baseline | Mean of last 5 days, MAE 4.23 kg |

![Daily food waste](../figures/01_time_plot.png)

## 4. Method

| Model | Why we use it |
| --- | --- |
| ARIMA / SARIMA | Models autocorrelation, with a seasonal period of 5 school days |
| Exponential Smoothing | Adapts to the slowly falling level and the weekly pattern |
| Prophet | Handles gaps from closed days and lets us mark days before holidays |

- **Baselines:** naive, seasonal naive (5 school days) and mean of the last 5 days.
- **Evaluation:** rolling one-day-ahead forecasts on the last 30 baseline days, so each forecast uses only earlier data.
- **Metrics:** MAE, RMSE and MASE.
- **Success:** at least one model beats the best baseline MAE of 4.23 kg on those 30 days.
- **Intervention period:** kept out of training and model selection. At the end we compare actual waste with the forecast for those 20 days as a separate analysis.

## 5. Limits and risks

| Limit or risk | Response |
| --- | --- |
| Less than one year of data | Model weekly patterns only, not yearly seasonality |
| One school in Finland | Do not generalise to other cafeterias or to Cambodia |
| Large spikes, up to 58.5 kg | Report MAE with RMSE; test a day-before-holiday marker |
| The day's diner count is known only after lunch | Do not use it as a forecast input |
| Models may not beat the baselines | Report it honestly; it is still a valid result |

## 6. Team roles and responsibilities

| Role | Member | Responsibilities | Checkpoint 1 output |
| --- | --- | --- | --- |
| Project lead | Phon Rachna Reaksa | Plan, deadlines, GitHub repository, submission | Repository and tag |
| Data lead | Him Vuthy | Source, licence, cleaning, data dictionary | Dataset documentation |
| Analysis lead | Soeun Sereisontik | Plots, stationarity tests, interpretation | Exploration notebook |
| Modelling lead | Han Kimheng | ARIMA, Exponential Smoothing, Prophet, evaluation | Method section |
| Report lead | Sek Samdanita | Proposal, final report, slides | Project proposal |

Everyone reviews at least one other member's work and can explain the whole project.

## 7. References

- Kuusisto, A., Latva, J., & Wilén, E. (2026). *Food waste dataset: secondary school in Finland 2024-2025* (v1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.20825233
