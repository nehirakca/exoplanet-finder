# Exoplanet Finder

Detecting real exoplanet transits from NASA Kepler light curves using signal processing and a two-view 1D Convolutional Neural Network (PyTorch), evaluated on unseen stars against a tabular gradient-boosting baseline.

> **Status:** Work in progress — building step by step with reproducible experiments and star-level evaluation.

## Problem Overview

NASA's Kepler Space Telescope monitored the brightness of over 150,000 stars, flagging thousands of repeating brightness dips called **Threshold-Crossing Events (TCEs)**. Most TCEs are not planets — they are astrophysical false positives (such as eclipsing binary stars) or instrumental noise.

This project uses the **Kepler Q1–Q17 DR24 TCE table** (NASA Exoplanet Archive) together with long-cadence Kepler light curves (MAST Archive) to classify planet candidates (`PC`) from false positives (`AFP`, `NTP`) by learning the shape of phase-folded transits.

## Repository Structure

```text
Exoplanet Finder/
├── data/          # Raw and processed Kepler data (ignored by git)
├── notebooks/     # Exploratory data analysis and visual checks
├── src/           # Modular data processing, training, and evaluation scripts
├── results/       # Saved metric tables and portfolio visualizations
└── README.md
```

## Planned Milestones

- [x] Project scaffold, virtual environment, and repository setup
- [ ] Exploratory Data Analysis (EDA) on the Kepler DR24 TCE catalog
- [ ] Leakage-free star-level train / validation / test split (`kepid`)
- [ ] Light curve download, caching, transit-masked flattening, and global/local phase-folded views
- [ ] Tabular baseline model (period, duration, depth) with ROC-AUC & PR metrics
- [ ] Two-view 1D CNN architecture and training in PyTorch
- [ ] Error analysis, false-positive inspection, and Kepler-90 case study
- [ ] Final benchmark table, plots, and limitations write-up

## Results

*To be populated after baseline and CNN evaluation on the held-out test stars.*

| Model | Test ROC-AUC | Planet Precision | Planet Recall |
| :--- | :---: | :---: | :---: |
| Tabular Baseline (Period, Duration, Depth) | — | — | — |
| Two-View 1D CNN (Global + Local Views) | — | — | — |

## Limitations

*To be documented upon completion of error analysis (e.g., Kepler-only domain, DR24 label noise).*
