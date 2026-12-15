# Tembok Ratapan Solo - SSF 2026 Water-Level Forecasting

<p align="center">
  <img src="assets/pipeline-overview.gif" alt="SSF 2026 Water-Level Forecasting Pipeline Overview" width="100%">
</p>

## Achievement

![SSF 2026 first-place certificate](assets/ssf_2026_first_place_certificate.jpeg)

**Tembok Ratapan Solo won Juara 1 SSDS at Sebelas Maret Statistics Fair (SSF) 2026.**

The team consists of **Aditya Akbar, Muhammad Faris El Hakim, and Taqiyudin Miftah Adn**. Our work addresses long-horizon water-level forecasting for the Bengawan Solo monitoring network: predicting 242 future days at 30 monitoring stations when no new target observation becomes available after deployment begins.

---

## Abstract

Long-horizon hydrological forecasting is fundamentally different from one-step prediction. A model can exploit yesterday's observed water level during training, yet that signal disappears after the first day of a 242-day blind deployment. Recursive forecasts would then feed predicted values back into later predictions, allowing error to accumulate across the horizon.

We therefore develop a **leakage-aware static-gating seasonal mixture of experts**. The method is deliberately non-recursive: it combines station- and observation-hour-specific seasonal structure with robust corrections for the most recent river state. Its three experts are a 30-day recency-corrected seasonal forecast, a 90-day recency-corrected seasonal forecast, and a two-year seasonal analogue. A non-negative global convex gate combines them into a single forecast. The model is evaluated with five chronological, non-overlapping 72-day blocks and a separate 242-calendar-day no-update stress test. The executed report also provides exact expert-level attribution and SHAP consistency checks.

## Problem Setting

Bengawan Solo is an approximately 600 km river system whose floods can affect public safety, infrastructure, and economic activity. The competition asks for `tma_mdpl` - water level in metres above sea level - for every station-time pair in a blind period.

| Quantity | Value |
| --- | --- |
| Monitoring network | 30 stations |
| Sampling frequency | 3 observations per day: 06:00, 12:00, and 18:00 |
| Historical observations | 84,396 rows, 1 January 2023 to 18 September 2025 |
| Blind-test horizon | 19 September 2025 to 18 May 2026 (242 days) |
| Required predictions | 21,780 station-time rows |
| Evaluation metric | Root Mean Squared Error (RMSE), lower is better |

The long blind horizon is the essential constraint. Once forecasting begins, the true `tma_mdpl` value is unavailable; a short-lag autoregressive model cannot keep receiving the actual state of the river. This work instead forecasts directly from historical seasonal structure and pre-deployment residual information.

## Data Understanding and Design Rationale

Exploratory analysis showed why a single global absolute-level model was insufficient. Station datums are highly heterogeneous: historical medians range from roughly 1.05 mdpl at Arjowinangun - Pacitan to more than 143 mdpl at Ngadipiro. The model must therefore preserve station identity and observation hour rather than treating all rows as measurements on one shared scale.

The data also contain structured coverage gaps rather than simple random missing values. For example, the period 4-28 February 2025 contains only 10 of 2,250 expected station-time slots. Some stations have long gaps and some enter the record later than others. A random split or naive imputation would hide this operational structure, so all principal evaluation is chronological.

At the same time, the evidence supports both persistence and recurrence. Median same-series correlation is strongest at a one-day lag, but annual and two-year recurrence remain positive. The model therefore does not force a choice between recent state and seasonality: recent residuals correct a seasonal base, while a two-year analogue supplies a complementary long-cycle reference. Robust median residuals are used because isolated spikes and rapid reversals can disproportionately affect an RMSE objective.

## Method: Static-Gating Seasonal Mixture of Experts

![Model pipeline](assets/ssf_2026_model_pipeline.png)

For each station and observation hour, the method first creates an annual seasonal lookup from historical data. The lookup uses a 21-day Gaussian calendar neighbourhood and exponentially recency-weighted observations, with a 548-day decay scale. If the exact station-hour-calendar combination is sparse, deterministic station and station-hour fallbacks keep every forecast defined.

The forecast is then built by three parallel experts:

| Expert | Construction | Purpose |
| --- | --- | --- |
| **Recent-30** | Annual seasonal base plus the station's median residual from the latest 30 days; the correction decays as `exp(-tau / 365)`. | Retains the most recent local river state without recursive rollout. |
| **Recent-90** | The same seasonal base, with a 90-day robust residual window and the same horizon decay. | Provides a more stable medium-term recent-state estimate. |
| **Two-year seasonal analogue** | A station-hour seasonal curve derived from the corresponding history about two years earlier; it falls back to the permitted station seasonal centre when that history is unavailable. | Supplies a distinct seasonal reference when year-to-year patterns differ. |

The final forecast is a convex combination,

`y_hat = w_30 f_30 + w_90 f_90 + w_2y f_2y`,

where every weight is non-negative and `w_30 + w_90 + w_2y = 1`. The gate is **static**: it learns one global weight vector rather than a different input-conditioned gate for every row. This choice keeps the deployment path lightweight, reproducible, and analytically interpretable.

## Leakage-Aware Validation Protocol

The primary validation consists of five consecutive 72-day blocks starting on 19 September 2024. For a fold, all seasonal curves, residual corrections, and expert predictions are rebuilt using only rows before that fold's start date. The five held-out blocks contain 30,109 unique station-time observations with zero duplicate station-timestamps.

For the gate, the first fold uses equal weights. Each later fold learns convex weights only from earlier held-out predictions, never the fold being scored. This makes the reported nested blend a chronology-respecting estimate rather than a score obtained by optimizing on its own evaluation block. The report additionally records a separate full 242-day historical holdout, with no target updates, to test whether a method chosen on 72-day folds remains viable across the deployment-length horizon.

## Results

The executed notebook reports the following pooled results over the five chronological validation blocks.

| Method | Pooled RMSE |
| --- | ---: |
| Equal-weight seasonal ensemble | **1.270808** |
| Nested seasonal ensemble | **1.278818** |
| Recent-30 expert | 1.290902 |
| Recent-90 expert | 1.310042 |
| Two-year seasonal analogue | 1.377765 |
| Last observed station level | 1.433203 |
| Calendar-only LightGBM | 1.441955 |
| Station historical mean | 1.485197 |
| One-year seasonal naive | 2.464152 |

The equal-weight ensemble is marginally smaller on this pooled out-of-fold comparison. The nested blend remains the primary chronology-aware gating result because its weights are constrained to information available before each scored block. Its pooled RMSE is **1.278818** and its mean fold RMSE is **1.206164**. A diagnostic deployment fit using all out-of-fold predictions reaches 1.262518, but it is explicitly retained as a post-validation diagnostic rather than a nested held-out claim.

The 242-day no-update stress test further evaluates the deployment condition. The pre-holdout calibrated blend records RMSE **1.313103** on 19,489 rows, 2.68% above the primary nested score. It remains competitive with the individual experts and improves over the calendar-only LightGBM baseline (1.373839), the two-year expert (1.387719), the one-year seasonal naive baseline (1.520522), and persistence (1.537331). The test also shows that one global gate is not universally optimal: Recent-90 is the smallest individual result in that specific stress interval (1.306274). This is reported as a limitation, not hidden by a single headline score.

## Interpretability and XAI

The proposed model is directly explainable because it is a linear convex mixture of three expert forecasts. For the deployment fit, the report obtains weights of 0.662317 for Recent-30, 0.000000 for Recent-90, and 0.337683 for the two-year analogue. The contribution of an expert can therefore be computed exactly from its forecast and weight; no surrogate explanation is required.

SHAP is used as a verification layer rather than as a substitute for this algebra. The executed report confirms that Linear SHAP reproduces the analytical expert attribution exactly, with a maximum SHAP-versus-analytical difference of 0.0 and a maximum reconstruction error of approximately `5.68e-14`. A local explanation for Wonogiri Dam at 16 November 2024 06:00 decomposes a 127.6434 forecast into a 54.9897 base value, a 46.8067 Recent-30 contribution, a zero Recent-90 contribution, and a 25.8470 two-year contribution. The notebook also uses TreeSHAP only for the auxiliary calendar-only LightGBM baseline, where raw calendar and station features are actual model inputs.

## Scope and Limitations

This repository preserves a compact, reproducible technical report rather than a claim that one small model solves all hydrological regimes. Important limitations are explicit:

- The labeled history spans roughly 2.7 years, providing only a few annual cycles.
- Station and fold performance varies; pooled RMSE does not imply uniform reliability across locations or seasons.
- The historical 242-day stress test matches no-update length but is not the exact calendar period of the blind test.
- The final gate is global, so it cannot adapt its weights by station, season, or horizon distance.
- The raw-only design intentionally excludes available exogenous hydrometeorological inputs such as rainfall, soil moisture, pressure, ENSO, and MJO.
- The preserved artifact establishes leakage-aware fitting and weight chronology, while prior human model-development exposure cannot be retrospectively treated as a fully nested hyperparameter-search record.

Natural extensions include station-conditional and horizon-adaptive gates, hydrometeorological covariates, and explicit upstream-downstream river-network structure.

## Reproducing the Technical Report

The project notebook reads only the original competition `train.csv` and `test.csv` from Kaggle's mounted competition directory or from the original canonical ZIP. It does not search for generated predictions, previous submissions, or hidden labels. See [REPRODUCIBILITY.md](REPRODUCIBILITY.md) for the exact data contract and environment setup.

| Path | Description |
| --- | --- |
| [notebook/Tembok_Ratapan_Solo_SSF_2026_Technical_Report.ipynb](notebook/Tembok_Ratapan_Solo_SSF_2026_Technical_Report.ipynb) | Executed report containing EDA, method, chronological validation, stress test, XAI, and submission construction. |
| [assets/](assets) | SSF certificate and pipeline illustration. |
| [datasets/](datasets) | Reserved local location for original competition data; data are intentionally not versioned. |
| [requirements.txt](requirements.txt) | Minimal dependencies for the notebook. |

## References

1. Tashman, L. J. (2000). Out-of-sample tests of forecasting accuracy. *International Journal of Forecasting*, 16(4), 437-450.
2. Jacobs, R. A., Jordan, M. I., Nowlan, S. J., & Hinton, G. E. (1991). Adaptive mixtures of local experts. *Neural Computation*, 3(1), 79-87.
3. Bates, J. M., & Granger, C. W. J. (1969). The combination of forecasts. *Operational Research Quarterly*, 20(4), 451-468.
4. Huber, P. J. (1981). *Robust Statistics*. Wiley.
5. Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.). OTexts.
6. Ke, G., et al. (2017). LightGBM: A highly efficient gradient boosting decision tree. *NeurIPS 30*.
