# Media Optimization with METIS — Active Learning for Higher OD

**Round 1 notebook:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toufique69/metis-growth-media/blob/main/METIS_Media_Optimization.ipynb)
**Round 2 notebook:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toufique69/metis-growth-media/blob/main/METIS_Media_Optimization_Round2.ipynb)

> **Note:** This repository is a **proof-of-concept prepared for testing purposes for another research lab** —
> a starting-point active-learning workflow, not a validated production pipeline. It was **finalized with the
> assistance of Claude Opus 4.8 (Anthropic); Round 2 with Claude Fable 5.** Author: **Md Toufique Hasan**.

## 🔄 Status: Round 2 (current)

**Round 1 is complete.** All 25 recommended combinations were tested in the lab
(`NewTask_07.08.26/Result_Recommendations_Round1_25.csv`); best OD improved **1.017 → 1.562 (+54 %)**,
led by combination **#25** (Glucose 2, Maltose 13, Cellobiose 10, Peptone 15, Yeast Extract 20,
K₂HPO₄ 8, Tween 80 500), with **#15** (1.456) and **#24** (1.326) close behind.

**Round 2 (this round)** answers the follow-up instruction: generate 25 new combinations **centered on
#25 / #15 / #24**, systematically adjusting concentrations around them, targeting **OD₆₀₀ > 2.0**.
The Round-2 notebook scores the 5,608-candidate trust region (5,605 untested) exhaustively with a
METIS-style XGBoost-ensemble UCB and selects **21 model-guided recipes** (per-center quotas + a
batch-diversity rule) plus **4 designed one-factor probes** (controlled Glucose and K₂HPO₄
comparisons at the winners), then cross-checks the selection against METIS's own
`bayesian_optimization()`.
Outputs: `Recommendations_Round2_25.csv` / `.xlsx` and `METIS_Round2_Report.html`.

## Overview — what this is and why
This project optimizes the **composition of a microbial growth medium** to maximize cell growth,
measured as **optical density at 600 nm (OD₆₀₀)**. Seven medium components can each be set to a range of
concentrations; the aim is to find the combination that gives the **highest OD** (best at the start of
the campaign = **1.017**; now **1.562** after Round 1).

The challenge: the seven components and their allowed values produce **206,976 possible recipes** — far too
many to test in the lab. So instead of brute force, this project uses **active learning** with **METIS**
(a published tool that runs in Google Colab). METIS learns from the experiments done so far and recommends
the **most informative experiments to run next**, so the medium can be improved in a few lab rounds rather
than thousands of trials.

**Starting point (Round 1):** 3 experiments (an *Optimum*, a *Maximum*, and a *Minimum* recipe). The
Round-1 notebook fed those to METIS and asked for the **best 25 combinations to test next** and a
**prediction of the best condition** — the exact workflow requested. Round 2 now continues from the
28 experiments that resulted.

## The problem in detail
- **Assay:** microbial culture; growth read as OD₆₀₀ after incubation.
- **7 variables (per litre):** Glucose, Maltose, Cellobiose, Peptone, Yeast Extract, K₂HPO₄ (in g) and
  Tween 80 (in µL). Each has a minimum, maximum, and step size (from the Excel).
- **Fixed conditions:** pH 7, inoculum 0.1, 37 °C, 36 h, OD read at 600 nm, no shaking.
- **Objective:** maximize OD₆₀₀ — the campaign started at 1.017; Round 1 reached 1.562; Round 2 targets > 2.0.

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
| `METIS_Media_Optimization_Round2.ipynb` | **Round-2 deliverable** — open in Colab, Run all. Produces the 25 Round-2 recommendations (CSV + XLSX). |
| `Results_1.csv` | All 28 experiments in METIS input format (3 seed + 25 measured Round-1 results; 7 component columns + `yield` = OD). |
| `Recommendations_Round2_25.csv` / `.xlsx` | **The 25 Round-2 combinations to test** (produced with the pinned versions below; the CSV is the authoritative numeric copy — the xlsx matches it to 15 significant digits). |
| `METIS_Round2_Report.html` | Round-2 standalone visual summary + lab protocol (open in any browser, works offline). |
| `NewTask_07.08.26/` | The Round-2 instruction (`Instruction_2.docx`) and the measured Round-1 results as delivered by the lab. |
| `METIS_Media_Optimization.ipynb` | Round-1 deliverable (kept as record) — 25 recommendations from the 3 seed experiments. |
| `Results_0.csv` | The 3 seed experiments (Round-1 input). |
| `Recommendations_Round1_25.csv` | The 25 Round-1 recommendations — all tested; results in `NewTask_07.08.26/`. |
| `METIS_Round1_Report.html` | Round-1 visual summary (kept as record). |
| `Data_Updated.xlsx` | The original input data (3 combinations, intervals, growth conditions). Unchanged. |
| `Data_Instruction.docx` | The original task instructions. Unchanged. |
| `requirements.txt` | The exact package versions this was tested with (for reproducibility). |
| `LICENSE` | MIT license (© 2026 Toufique Hasan). METIS is a separate project, fetched at runtime. |

## How to run it (Google Colab)
**Round 2 (current):**
1. Click the **Round 2** Colab badge above (or upload `METIS_Media_Optimization_Round2.ipynb` at https://colab.research.google.com).
2. **Runtime ▸ Run all.** At Step 2 it pauses: upload `Results_1.csv`, or click **Cancel** to use the
   28 built-in verified results. (The notebook *stops with an error* if fewer than 28 rows are loaded —
   Round-2 recommendations from less data would be silently wrong.)
3. **Step 5** prints the 25 recommendations and saves `Recommendations_Round2_25.csv` / `.xlsx`;
   **Step 6** runs the METIS concordance check (~1–5 min); the final cell offers one-click downloads.

**Round 1 (complete, kept as record):** same flow via the Round-1 badge with `Results_0.csv`.

## How METIS was used in Round 1 (kept as record — and one honest caveat)
*This section describes the Round-1 notebook; the Round-2 method is summarized in the Status section
above and in Method & credit below.*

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
  **interior** recipe near the then-best recipe (predicted OD ≈ 1.01). METIS is the submission; the GP is a
  second opinion for discussion.

## The iterative loop (Round 2 and beyond)
1. Run the 25 Round-2 experiments in the lab (vary only the 7 components; keep pH, inoculum,
   temperature, time and shaking fixed). **Also re-culture #25 as a 26th replicate control** — its
   OD 1.562 is a single unreplicated measurement anchoring the whole round.
2. Append the 25 new rows (plus the control) with their measured `yield` (OD) to `Results_1.csv`
   and save the result as `Results_2.csv` — this follows METIS's own `Results_{round}.csv` convention.
3. Re-run the Round-2 notebook on the grown dataset (upload `Results_2.csv` in Step 2) for Round-3
   recommendations, re-centering on the new best performers.
4. If any culture reaches OD > 2.0, replicate it before declaring the target met.

**Honest limitation (updated for Round 2):** even with 28 experiments, no model tested *meaningfully*
outperforms a constant-mean predictor in held-out error (XGBoost: 5-fold-CV MAE 0.248 vs ≈0.25 for the
held-out constant baseline — a difference well inside noise at n = 28; GP: leave-one-out MAE 0.280 vs
0.252, i.e. worse), and Round-1 calibration was loose
(predicted ≈0.96 for all 25; measured 0.34–1.56). Tree ensembles also cannot predict above the best
OD they have seen (1.562), so every Round-2 `pred_OD` is below 2.0 *by construction*. The Round-2
batch therefore relies on **where it samples** (a trust region around the three winners), **batch
diversity** (no two of the 21 model-guided picks differ in fewer than 2 components; the 4 probes are
deliberate one-factor contrasts), and **designed probes** — not on fine model ranking. OD > 2.0 is
the experimental target, not a model promise.

## A useful observation from the 3 experiments
*Optimum* mix → OD **1.017**, *Maximum* (all components high) → **0.35**, *Minimum* (all low) → **0.106**.
So "more of everything" is *worse* — the best recipe is an **interior** one, which is exactly what these
experiments are designed to find.

## Reproducibility
Both notebooks download METIS's `utils.py` **pinned to a fixed commit** (`6eb5766`), so the code is frozen even
if METIS updates. The **exact** recommendation rows depend on the installed xgboost & sklearn versions
(XGBoost tree predictions and CV winners are version-sensitive); on Colab they may differ slightly. The
**shipped `Recommendations_Round2_25.csv` / `.xlsx` are the authoritative Round-2 set** — produced by executing
the Round-2 notebook end-to-end with the pinned versions in `requirements.txt`. The Round-2 selection layer
itself (exhaustive scoring + deterministic tie-breaking) contains no random pooling, which removes the main
source of run-to-run variation that Round 1 had.

## License
MIT — see `LICENSE`. Note: **METIS** (Pandi et al.) is a separate project with its
own license; this repository does **not** redistribute it — the notebook fetches METIS's `utils.py` at runtime.

## Method & credit
- Round-1 recommendations and best-condition: **METIS** (`bayesian_optimization()`, XGBoost ensemble + UCB).
- Round-2 recommendations: METIS-style XGBoost-ensemble UCB (exploration √2 ≈ 1.41, the early-round
  coefficient from METIS's example campaigns, as in Round 1) over exhaustively-enumerated trust-region
  candidates, with per-center quotas, a batch-diversity rule and designed probes; cross-checked against
  METIS's own `bayesian_optimization()` on the same candidate sets.
- Second opinion in both rounds: Gaussian-process regression (scikit-learn).
- METIS: Pandi et al., *A versatile active learning workflow for optimization of genetic and metabolic
  networks*, Nature Communications 2022. Code: https://github.com/amirpandi/METIS
- Repository finalized with the assistance of **Claude Opus 4.8** (Anthropic); Round 2 with **Claude Fable 5**.
