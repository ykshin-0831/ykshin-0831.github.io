<div align="center">

# Yeong Kyeong Shin

**Statistical Modeling · Machine Learning · Financial Risk**

Lab Researcher, Artificial Intelligence & Business Model Laboratory, Kyung Hee University

[![Portfolio](https://img.shields.io/badge/Portfolio-ykshin--0831.github.io-0A3D62?style=flat-square)](https://ykshin-0831.github.io/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--9079--6642-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0008-9079-6642)
[![SSRN](https://img.shields.io/badge/SSRN-Preprint-1F4E79?style=flat-square)](https://ssrn.com/abstract=7682931)
[![Email](https://img.shields.io/badge/Email-yk__shin%40khu.ac.kr-555555?style=flat-square)](mailto:yk_shin@khu.ac.kr)

</div>

---

## About

I study whether the skill that financial risk models report holds up under fair evaluation, and what a risk figure leaves out by the time it reaches investors. My work combines exact metric decompositions, simulation-based null distributions, preregistered and split-sample designs, and multiple-testing control, applied to crash early warning, portfolio risk engines, and textual analysis of corporate disclosures.

- **Education:** B.A. in International Studies, Kyung Hee University (2026)

## Research Interests

- Forecast evaluation and validation of financial risk models
- How investors read and use risk information
- Early-warning systems for market crashes
- Textual analysis of corporate risk disclosure
- Multiple testing, replication, and equivalence testing
- Reproducible and preregistered empirical research

## Working Papers

1. **How Much of Crash Early Warning Is Early? Separating Pre-Onset Warning from In-Progress Detection**<br>
   **Yeong Kyeong Shin** (sole author) · Under review at *Journal of Forecasting*, 2026<br>
   Decomposes ROC-AUC into pre-onset and in-progress components and shows that most measured crash-warning skill reflects detection of declines already under way.<br>
   [Project page](https://ykshin-0831.github.io/crash-early-warning.html) · [Preprint (SSRN)](https://ssrn.com/abstract=7682931) · [Code](https://github.com/ykshin-0831/crash-ews-preonset)

2. **Risk Disclosure Quality and Stock Liquidity: Evidence from Embedding-Based Textual Analysis of Korean Unstructured Corporate Filings**<br>
   **Yeong Kyeong Shin**, Jangho Gil · Under external peer review at *Asia-Pacific Journal of Accounting & Economics*, 2026<br>
   Measures the breadth, renewal, and firm specificity of risk disclosures in 32,314 Korean annual reports using sentence embeddings and semi-supervised classification, and relates them to stock liquidity and distress outcomes.<br>
   [Project page](https://ykshin-0831.github.io/risk-disclosure-nlp.html)

3. **MD&A Narrative Composition and Corporate Distress: Boilerplate Displacement of Firm-Specific Risk Disclosure in Korean Listed Firms**<br>
   **Yeong Kyeong Shin**, Jangho Gil · Manuscript in preparation

## Research Projects

### AI Guard — Validating a Portfolio Risk Engine
*AI & Business Model Laboratory, Kyung Hee University · Team Lead (6 members) · Sep 2025 – Present*

Statistical validation of a prototype engine that reports one-day 99% VaR and CVaR for Korean equity portfolios. I led the team building the prototype, designed and ran the validation, independently re-implemented the estimators and backtests, and led the breach-clustering study.

- Compared Gaussian, Student-t, historical simulation, and filtered historical simulation (FHS) models on 300 random portfolios using Kupiec, Christoffersen, and dynamic quantile tests, and benchmarked FHS against GARCH-t, GJR-GARCH-t, and GARCH-EVT, none of which improved on it.
- FHS was selected on 2018–22 data under a rule fixed in advance (Kupiec rejections: 4% of portfolios vs. 88% for the original Gaussian model). On 2023–26, which an earlier whole-period backtest had already covered, it was rejected for 0% (Gaussian: 71%).
- Breaches still cluster. In 2023–26 the Christoffersen test flagged 48% of portfolios, almost entirely due to two double-crash episodes (August 2024 and March 2026); faster-decaying EWMA volatility (λ = 0.85) and a pooled LightGBM quantile model with market-stress features both reduced clustering but failed more coverage tests.
- A survey of an online investment community cut the screen from more than twelve indicators to losses in won and short scenarios. For structured products the screen adds expected shortfall: on a hypothetical three-year note, 3.8% of simulated outcomes lost principal, so the 95% VaR showed no loss, while the 95% expected shortfall was 38% of principal.
- Revaluing on stored scenarios instead of re-running the simulation made a six-asset recalculation about 15 times faster; incremental revaluation showed no consistent gain at that size and was dropped.
  
[Project page](https://ykshin-0831.github.io/ai-guard.html)

### Bitcoin Drawdown Early Warning
*FBA Quant Research Group · 3 members · Dec 2025 – Present*

Tested whether a Fourier-based instability signal from one-minute Binance data warns of sustained 4% Bitcoin drawdowns better than volatility alone. I proposed the core signal, rebuilt the system as a tested package, and ran its out-of-sample validation.

- Out of sample, the frozen spectral rule caught 17 of 66 episodes versus 14 for an equal-budget volatility rule (McNemar *p* = 0.58).
- The signal behaves mainly as a volatility measure; this finding motivated the sole-authored paper on pre-onset warning.

[Project page](https://ykshin-0831.github.io/btc-early-warning.html)

## Methods & Tools

| Area | Methods and tools |
| --- | --- |
| Statistics & Inference | Forecast evaluation (quantile and QLIKE loss, Clark–West and Diebold–Mariano tests, model confidence sets); VaR and ES backtesting (Kupiec, Christoffersen, and DQ tests with Monte Carlo calibration, power analysis); multiple testing (Benjamini–Hochberg, Holm, split-sample replication); equivalence tests and minimum detectable effects; panel regression, difference-in-differences, and event studies; block bootstrap, permutation, and Monte Carlo null tests; preregistration |
| Machine Learning | Gradient boosting (LightGBM, XGBoost, scikit-learn HistGradientBoosting); regularized logistic and quantile regression; time-aware validation (purged splits, tuning on a held-out year, frozen one-shot evaluation); ROC-AUC decomposition; feature ablation against simple baselines |
| NLP | Sentence embeddings (KoSimCSE, BGE-M3, OpenAI text-embedding-3-small); semi-supervised classification; Korean text processing (KSS, OKT); n-gram Jaccard and TF-IDF similarity; sentiment lexicons |
| Quantitative Finance | VaR and expected shortfall (filtered historical simulation, GARCH, EVT, CAViaR), EWMA and HAR volatility models, Monte Carlo and Sobol quasi-Monte Carlo pricing, derivatives and Greeks, factor models |
| Programming | Python (pandas, NumPy, scikit-learn, pytest), R, Stata, MATLAB, SQL, Git |
| Data | OpenDART, Korea Exchange, Binance minute data, Bloomberg |

## About This Repository

This repository contains the source (HTML, CSS, and static assets) of my portfolio website, deployed with GitHub Pages. Research code is maintained in separate repositories where publicly available.

<sub>Last updated: November 2026</sub>
