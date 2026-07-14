# Malaria Severity Prediction Using Supervised Machine Learning Models (Ghana Context)

**Status:** 🚧 In development — Phase 3 (Environment & Repository Setup)

## Overview

This project explores whether supervised machine learning models can classify malaria
case severity — non-malarial infection (nMI), uncomplicated malaria (UM), or severe
malaria (SM) — using haematological (blood) parameters, based on data collected in
Ghana. It is a student research/portfolio project developed as part of independent
study in AI/ML/Data Science, and is informed by a literature review on AI-driven
clinical decision support systems in sub-Saharan African healthcare settings
(see `docs/`).

**This is a research prototype, not a diagnostic or clinical decision-making tool.**
It has not been clinically validated and is not intended for use on real patients.
See [Limitations & Ethical Considerations](#limitations--ethical-considerations) below.

## Motivation

Malaria remains Ghana's leading cause of morbidity, accounting for a large share of
outpatient visits and hospital admissions nationally. Most published disease-prediction
ML projects rely on datasets collected in Western populations, which raises real
questions about whether their findings transfer to Ghanaian clinical contexts. This
project uses a dataset actually collected in Ghana, and is built with the long-term
(post-graduation, non-clinical) goal of exploring how such tools might one day support
— not replace — health workers in resource-constrained clinics.

## Dataset

- **Source:** Haematological data from 2,207 participants collected in Ghana
  (Morang et al.), publicly hosted on Kaggle.
- **Classes:** non-malarial infection (nMI), uncomplicated malaria (UM), severe
  malaria (SM).
- **Note on provenance:** Before redistributing or committing any portion of this
  dataset, its Kaggle license/usage terms must be checked and respected. Raw data is
  **not** committed to this repository — see `data/raw/README.md` for the download
  procedure instead.

## Project Structure

```
malaria-risk-prediction-ghana/
├── data/
│   ├── raw/            # Original data (gitignored — see data/raw/README.md)
│   └── processed/       # Cleaned/engineered data (gitignored)
├── notebooks/            # Exploratory analysis notebooks
├── src/                  # Reusable Python modules (preprocessing, features, eval)
├── models/                # Saved trained models (gitignored)
├── reports/
│   └── figures/           # EDA and evaluation plots
├── docs/                  # Model card, methodology notes
├── tests/                 # Unit tests for src/ functions
├── environment.yml        # Conda environment (reproducible setup)
├── CITATION.cff
└── README.md
```

## Setup

```bash
conda env create -f environment.yml
conda activate malaria-ml
```

Then select the `malaria-ml` kernel in VS Code / Jupyter.

## Methodology (living section — updated as phases complete)

1. Data acquisition & inspection
2. Exploratory data analysis
3. Cleaning & preprocessing
4. Feature engineering
5. Baseline model (logistic regression)
6. Candidate model comparison (Decision Tree, Random Forest, SVM, KNN, Naive Bayes,
   Gradient Boosting)
7. Evaluation (recall, precision, F1, ROC-AUC, confusion matrix — not accuracy alone)
8. Explainability (SHAP)

Full details will be documented in `docs/methodology.md` as each phase completes.

## Results

_To be added once modeling is complete._

## Limitations & Ethical Considerations

- Trained on a single dataset from one study population; may not generalize to all
  regions/clinics in Ghana.
- Requires a full blood count (haematological panel), which is not available at the
  smallest rural health posts — this determines which tier of facility this work is
  realistically relevant to.
- Not clinically validated. Not a substitute for diagnosis by a qualified health
  worker. Intended, at most, as a decision-support / triage-flagging aid for a human
  clinician to confirm — never an autonomous diagnostic tool.
- Full discussion in `docs/model_card.md` (filled in once a model exists).

## License

Code in this repository is released under the MIT License (see `LICENSE`). This does
**not** extend to the dataset, which retains its original source license.

## Citation

See `CITATION.cff`.

## Author

Cosmos Kyeremeh — BSc Computer Science and Engineering, University of Mines and
Technology (UMaT), Tarkwa, Ghana.
