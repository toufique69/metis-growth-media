# Media Optimization with METIS — Active Learning for Higher OD

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toufique69/metis-growth-media/blob/main/METIS_Media_Optimization.ipynb)

> **Note:** This repository is a **proof-of-concept prepared for testing purposes for another research lab** —
> a starting-point active-learning workflow, not a validated production pipeline. It was **finalized with the
> assistance of Claude Opus 4.8 (Anthropic).** Author: **Md Toufique Hasan**.

## Overview — what this is and why
This project optimizes the **composition of a microbial growth medium** to maximize cell growth,
measured as **optical density at 600 nm (OD₆₀₀)**. Seven medium components can each be set to a range of
concentrations; the aim is to find the combination that gives the **highest OD** (current best = **1.017**).

The challenge: the seven components and their allowed values produce **206,976 possible recipes** — far too
many to test in the lab. So instead of brute force, this project uses **active learning** with **METIS**
(a published tool that runs in Google Colab). METIS learns from the experiments done so far and recommends
the **most informative experiments to run next**, so the medium can be improved in a few lab rounds rather
than thousands of trials.

**Starting point:** 3 experiments (an *Optimum*, a *Maximum*, and a *Minimum* recipe). This notebook feeds
those to METIS and asks for the **best 25 combinations to test next** and a **prediction of the best
condition** — the exact workflow requested.

## The problem in detail
- **Assay:** microbial culture; growth read as OD₆₀₀ after incubation.
- **7 variables (per litre):** Glucose, Maltose, Cellobiose, Peptone, Yeast Extract, K₂HPO₄ (in g) and
  Tween 80 (in µL). Each has a minimum, maximum, and step size (from the Excel).
- **Fixed conditions:** pH 7, inoculum 0.1, 37 °C, 36 h, OD read at 600 nm, no shaking.
- **Objective:** maximize OD₆₀₀ — push it above the current best of 1.017.

## Why active learning / METIS (the reasoning)
Testing 206,976 recipes is impossible, and guessing wastes lab effort. Active learning solves this by
**modelling the data you already have and choosing the next experiments that teach the model the most**
about where high OD lives. Each round: predict → recommend → test in the lab → add results → repeat. Over a
few rounds this concentrates experiments on the best region and typically improves the objective far faster
than trial-and-error. METIS is a ready-made active-learning workflow built exactly for this, which is why the
task specifies it.

## Files in this folder
| File | What it is |
|------|-----------|
| `METIS_Media_Optimization.ipynb` | **The main deliverable** — open in Google Colab, Run all. METIS produces the 25 recommendations + the best predicted condition. |
| `Results_0.csv` | The 3 experiments in METIS input format (7 component columns + a `yield` column = OD). |
| `Recommendations_Round1_25.csv` | The 25 combinations METIS recommends to test next (also generated inside the notebook). |
| `METIS_Round1_Report.html` | A standalone visual summary (open in any browser, works offline — for sharing/showing results). |
| `Data_Updated.xlsx` | The original input data (3 combinations, intervals, growth conditions). Unchanged. |
| `Data_Instruction.docx` | The original task instructions. Unchanged. |
| `requirements.txt` | The exact package versions this was tested with (for reproducibility). |
| `LICENSE` | MIT license — **edit the copyright name**. METIS is a separate project, fetched at runtime. |

## How to run it (Google Colab)
1. Click the **Open in Colab** badge above (or go to https://colab.research.google.com → **File ▸ Upload notebook** → `METIS_Media_Optimization.ipynb`).
2. **Runtime ▸ Run all.** At Step 2 it pauses: upload `Results_0.csv`, or click **Cancel** to use the 3 built-in experiments.
3. **Step 3** prints the 25 combinations + the best predicted condition — all produced by METIS (runs in ~10–30 s).
   **Step 4** offers a one-click download of `Recommendations_Round1_25.csv`.

## How METIS is used (and one honest caveat)
METIS recommends experiments using an **ensemble of XGBoost models** ranked by its **UCB acquisition**
(`exploitation·predicted-OD + exploration·model-uncertainty`). Step 3 calls METIS's own
`bayesian_optimization()` function on the data and returns the 25 combinations.

**The catch with only 3 experiments:** METIS's *default* tree settings (designed for 20+ data points) cannot
split just 3 samples and would return a meaningless constant value. The notebook fixes this by configuring
METIS's ensemble for a tiny dataset (shallow trees, `min_child_weight = 1`) — a documented, deliberate
setting, not a mistake — so METIS learns a coarse landscape and gives real recommendations. Two honest points:
- With 3 points METIS predicts **almost the same OD (~0.96) for all 25**, so it cannot finely *rank* them yet.
  Treat them as an equally-informative set and test as many as you can.
- METIS's single "best predicted condition" comes out **nutrient-heavy** (~82 % of each component's range).
  That is tree coarseness at 3 points — your *Maximum* mix (everything high) actually measured only 0.35. The
  notebook includes an **optional Gaussian-process cross-check** (a smoother model) that points back to an
  **interior** recipe near your current best (predicted OD ≈ 1.01). METIS is the submission; the GP is a
  second opinion for discussion.

## The iterative loop (this is how OD climbs above 1.0)
1. Run the 25 experiments in the lab (vary only the 7 components; keep pH, inoculum, temperature, time and shaking fixed).
2. Add the 25 measured ODs as new rows in `Results_0.csv` (fill the `yield` column).
3. Re-run the notebook. METIS re-learns with more data; once you pass ~15–20 points, set `RANDOM_CV = True`
   in Step 3 to use METIS's full `RandomizedSearchCV` search — predictions and ranking become sharp.
4. Repeat for 2–4 rounds, each concentrating experiments where improvement is most likely.

**Honest limitation:** no method — METIS or otherwise — can *guarantee* OD > 1.0 from only 3 experiments. The
25 recommendations are a sound round-1 exploration set; reliable gains come from iterating.

## A useful observation from the 3 experiments
*Optimum* mix → OD **1.017**, *Maximum* (all components high) → **0.35**, *Minimum* (all low) → **0.106**.
So "more of everything" is *worse* — the best recipe is an **interior** one, which is exactly what these
experiments are designed to find.

## Reproducibility
The notebook downloads METIS's `utils.py` **pinned to a fixed commit** (`6eb5766`), so the code is frozen even
if METIS updates. The **exact** 25 rows/values in `Recommendations_Round1_25.csv` depend on the installed
xgboost & numpy versions (XGBoost tree predictions are version-sensitive); on Colab they may differ slightly,
but the scientific conclusion (all 25 predicted ≈0.96, interior optimum) is stable. `requirements.txt` records
the tested versions.

## License
MIT — see `LICENSE` (© 2026 Md Toufique Hasan). Note: **METIS** (Pandi et al.) is a separate project with its
own license; this repository does **not** redistribute it — the notebook fetches METIS's `utils.py` at runtime.

## Method & credit
- Round-1 recommendations and best-condition: **METIS** (`bayesian_optimization()`, XGBoost ensemble + UCB).
- Optional cross-check: Gaussian-process regression (scikit-learn).
- METIS: Pandi et al., *A versatile active learning workflow for optimization of genetic and metabolic
  networks*, Nature Communications 2022. Code: https://github.com/amirpandi/METIS
- Repository finalized with the assistance of **Claude Opus 4.8** (Anthropic).
