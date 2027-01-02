# Quant Alpha & Risk Suite — Interactive Showcase

[![GitHub Pages](https://github.com/haokunli-student/quant-alpha-risk-suite/actions/workflows/pages/pages-build-deployment/badge.svg)](https://haokunli-student.github.io/quant-alpha-risk-suite/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Live Web Showcase (GitHub Pages):** `https://haokunli-student.github.io/quant-alpha-risk-suite/`

![Quant Alpha & Risk Suite — Desktop Showcase Preview](assets/showcase_preview.png)

A zero-dependency, bilingual (English / 中文) interactive web showcase that explains an end-to-end **3-stage quantitative finance research and risk engineering suite** in plain language for both technical reviewers and non-quant stakeholders.

## Included Open-Source Repositories
1. **Stage 01 — Upstream ML Alpha**: [`cross-sectional-ml-alpha-lab`](https://github.com/haokunli-student/cross-sectional-ml-alpha-lab)
   * Purged & embargoed walk-forward CV (`2010–2026`, `885` weeks) across 16 liquid ETFs (`Ridge`, `LightGBM`, `XGBoost`, rank-averaged ensemble, and causal `EMA-4` turnover smoothing).
2. **Stage 02 — Factor Neutralization**: [`ff-factor-neutralization-audit`](https://github.com/haokunli-student/ff-factor-neutralization-audit)
   * `54`-fold rolling OOS (`1975–2026`) FF5 factor beta orthogonalization, drift-adjusted turnover, and `0–20 bps` transaction-cost realism.
3. **Stage 03 — Portfolio & Crisis Risk**: [`multi-asset-risk-studio`](https://github.com/haokunli-student/multi-asset-risk-studio)
   * Pure-NumPy causal 2-state Gaussian HMM vs. rolling VaR across `5,028` trading days (`2007–2026`), historical crisis replay (`2008`, `2020`, `2022`), and interactive Streamlit dashboard.

## Preview Locally
Open `index.html` directly in any modern browser, or serve locally:
```bash
python -m http.server 8000
```

## Disclaimer
Educational and research demonstration only — not investment advice.
