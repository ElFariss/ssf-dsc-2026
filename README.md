# SSF 2026 — Tembok Ratapan Solo

This repository contains the executed technical report for Tembok Ratapan Solo's long-horizon multi-station river water-level forecasting project at Sebelas Maret Statistics Fair (SSF) 2026.

## Competition Result

![SSF 2026 first-place certificate](assets/ssf_2026_first_place_certificate.jpeg)

**Tembok Ratapan Solo** received **Juara 1 SSDS** at Sebelas Maret Statistics Fair 2026.

## Model Pipeline

![Static-gating seasonal mixture-of-experts pipeline](assets/ssf_2026_model_pipeline.png)

The notebook documents a static-gating seasonal mixture of experts for a 242-day blind forecast horizon. It combines three training-derived experts: recent-30 seasonal correction, recent-90 seasonal correction, and a two-year seasonal analogue. A global convex gate combines their forecasts into the final water-level prediction.

## Repository Layout

| Path | Contents |
| --- | --- |
| [notebook/Tembok_Ratapan_Solo_SSF_2026_Technical_Report.ipynb](notebook/Tembok_Ratapan_Solo_SSF_2026_Technical_Report.ipynb) | Executed technical report: methodology, temporal validation, baselines, expert-level attribution, SHAP verification, and final submission construction. |
| [assets/](assets) | The SSF certificate and model-pipeline illustration rendered above. |
| [datasets/](datasets) | Local location for the original competition data; data files are intentionally not versioned. |
| [REPRODUCIBILITY.md](REPRODUCIBILITY.md) | Required inputs and steps to rerun the notebook. |
| [requirements.txt](requirements.txt) | Minimal Python dependencies. |

## Authors

Aditya Akbar · Muhammad Faris El Hakim · Taqiyudin Miftah Adn
