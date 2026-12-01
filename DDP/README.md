# Telemetry-Driven CPU Load Estimation with Tree Ensembles

Code for the paper *"Telemetry-Driven CPU Load Estimation with Tree Ensembles: A Server-Wise and Chronological Evaluation on Data Center Traces"* (submitted to *Electronics*, MDPI).

## Contents

| File | What it does | Paper sections |
|---|---|---|
| `DDP_reviewer_experiments.ipynb` | Data loading and sampling, CPU load estimation under random, server-wise and chronological splits, feature-set ablation, permutation importance, next-interval forecasting | 4.1–4.6, Tables 2 and 4–6, Figures 4–9 |
| `DDP_scheduling_simulation.ipynb` | Trace-driven consolidation simulation (CPU and memory constraints, sticky placement) | 3.7 and 4.7, Table 7, Figure 10 |
| `requirements.txt` | Python packages | — |

## Data

The notebooks use `dataset1_combined.csv` from the public University of Melbourne cloud traces:
https://doi.org/10.5281/zenodo.10069402

Each notebook downloads the file automatically (about 585 MB) if it is not already present.

## How to run

1. Open a notebook in Google Colab (File → Upload notebook) or in Jupyter.
2. Run all cells. On a Colab CPU runtime, `DDP_reviewer_experiments.ipynb` takes about 2–3 hours, and `DDP_scheduling_simulation.ipynb` takes about 15 minutes.
3. Results (CSV tables and 300-dpi figures) are written to `/content/results` and `/content/results_sched` and downloaded as zip files.

All random seeds are fixed to 42.

## Software

Python 3.13, pandas 2.2.3, NumPy 2.4.6, scikit-learn 1.6.1, LightGBM 4.6.0, XGBoost 3.4.1.

## Citation

If you use this code, please cite the paper (details will be added after publication).
