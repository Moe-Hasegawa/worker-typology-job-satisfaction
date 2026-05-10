# Data

## `processed_data.csv`

The cleaned, encoded, and imputed dataset used by `notebooks/analysis.ipynb`. Contains **20,281 rows × 57 columns** corresponding to employed respondents in the European Social Survey Round 5 with valid job satisfaction responses. All clustering features are country-within z-scored, occupation and task type are one-hot encoded with reference categories dropped, and country fixed effects are included as 26 country dummies (reference: Belgium).

This file is sufficient to reproduce all results from the **Clustering**, **Prediction**, **Determinants of Satisfaction**, and **Robustness Checks** sections of the notebook without requiring the raw data.

## Raw data (not included)

The raw ESS Round 5 dataset is not redistributed in this repository.

To rerun the **Preprocessing** section of the notebook end-to-end, obtain the ESS Round 5 integrated file from the ESS data portal and save it as `data/raw_data.csv` in this folder. The notebook expects the raw file at `../data/raw_data.csv` (relative to the notebook).
