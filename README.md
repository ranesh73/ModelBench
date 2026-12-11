# ModelBench — Intelligent ML Model Benchmarking Platform (v2.0)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ranesh73/ModelBench/blob/main/ModelBench_v2_Complete.ipynb)

An open-source, reproducible **default-hyperparameter** tabular machine learning benchmarking and evaluation workbench built for **Google Colab** and local Python environments with a 5-tab **Gradio** interface. No paid APIs or external proprietary services required.

## Key Features
- **Automated Dataset Intelligence:** Profiles CSV, TSV, and Excel files for missing values, `±inf` entries, mixed scalar types, exact duplicates, class imbalance, probable identifiers, and heuristic target leakage.
- **Leak-Free Preprocessing & Validation:** Derives all schema filters, imputers, scalers, and encoders strictly from `X_train` (refitted per CV fold). Supports standard stratified/random splits, entity-isolated `group` splits, and chronological `time` splits.
- **9 Baseline Models per Task:** Benchmarks 9 classification or 9 regression algorithms simultaneously (Linear/Logistic, Ridge, Lasso, Decision Tree, Random Forest, Extra Trees, KNN, SVM, Naive Bayes, HistGradientBoosting, and XGBoost).
- **Production Latency & Footprint Metrics:** Measures single-threaded (`n_jobs=1`) 1-row median latency, batch per-sample throughput, `p95` latency, training time, and serialized `.joblib` size.
- **CV-First & Balanced Ranking:** Ranks candidates via k-fold training CV mean (with `within_1_se` tie flags) or hold-out metrics with deterministic 95% bootstrap confidence intervals, plus a `log10`-normalized composite score balancing accuracy, speed, and size.
- **Portable Deployment Exports:** Packages the winning pipeline into `.joblib`, plain-text `.meta.json` (checked before unpickling), standalone `.zip` bundles with `predict_example.py`, and `.csv`/`.json`/`.md` reports.

## Quick Start
1. Click the **Open In Colab** badge above (or run `ModelBench_v2_Complete.ipynb` locally).
2. Run all cells to launch the interactive 5-tab **ModelBench** Gradio interface.
3. Upload a CSV/TSV/Excel dataset (or pick one of the 5 built-in demo datasets), select your target column, and click **Start Benchmark**.
