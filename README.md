# GOLC-Phase-Prediction: Predicting Liquid Crystalline Phase Formation in Graphene Oxide Using Machine Learning

> **Research Paper:** "Revisiting Liquid Crystalline Phase Formation in Chemically and Electrochemically Exfoliated Graphene Oxide Using Machine Learning"

___


## Project Highlights
* **Integrates experimental datasets** from 20 peer-reviewed studies (2011–2025) mapping 106 distinct experimental observations.
* **Implements multiple ML classification frameworks** including Random Forest, Gradient Boosting, and XGBoost to predict isotropic, biphasic, and nematic states.
* **Achieves a Test Accuracy of 0.889** and macro-averaged $F_1$-score of 0.886 using Gradient Boosting/XGBoost on Chemically Exfoliated GO (CGO).
* **Evaluates cross-synthesis generalization** on an independent test dataset of Electrochemically Exfoliated GO (ECGO) to assess model transferability.

___

## Data source

The dataset was compiled manually from 20 peer-reviewed papers spanning 2011–2025.
* **Raw data:** `data/raw/lc_dataset.xlsx`
* **Cleaned data:** `data/processed/go_lc_clean.csv`

___

## Setup & Installation

### 1. Clone the repository
```bash
git clone [https://github.com/Vahe-Mkrtchyan/GOLC-Phase-Prediction.git](https://github.com/Vahe-Mkrtchyan/GOLC-Phase-Prediction.git)
cd go_lc_project



## Workflow Overview

| Step | Notebook / Script | Description |
| :---: | :--- | :--- |
| 1️⃣ | `notebooks/data_cleaning.ipynb` | Preprocesses and cleans the literature dataset, managing class weights and solvent types. |
| 2️⃣ | `notebooks/eda.ipynb` | Performs exploratory data analysis to analyze the univariate and phase-stratified distributions of GO properties. |
| 3️⃣ | `notebooks/correlations.ipynb` | Computes Spearman rank correlation matrices to quantify dependencies between concentration, sheet geometry, and phases. |
| 4️⃣ | `notebooks/train.ipynb` | Trains the machine learning classifiers (Tree-based & Logistic Regression) using Stratified 5-Fold Cross-Validation. |
| 5️⃣ | `notebooks/test.ipynb` | Evaluates final model performance on the held-out validation set of chemically exfoliated GO. |
| 6️⃣ | `notebooks/new_test.ipynb` | Tests the cross-synthesis generalization of the models against the independent electrochemical exfoliation dataset. |


## Models and Features

The machine learning models use physically interpretable descriptors derived from graphene oxide sheet geometry and dispersion properties to classify the liquid crystalline phases into three distinct states:
* **`0`** : Isotropic
* **`1`** : Biphasic
* **`2`** : Nematic

### Key Descriptors Used:

* **Concentration (mg/mL):** Identified via Spearman rank correlation ($r = 0.554$) as the dominant experimental driver triggering liquid crystalline ordering.
* **Lateral Size ($L$, $\mu\text{m}$) & Aspect Ratio ($AR$):** Functioning as critical secondary structural descriptors that heavily influence phase onset thresholds.
* **Thickness ($t$, $\text{nm}$):** An extracted morphological feature cross-referenced during the dataset compilation to evaluate flake dimensions.
* **Solvent Indicators:** One-hot encoded categorical variables capturing the unique properties of different dispersion mediums (e.g., Water, DMF, NMP).


## Research Context

In this work, we developed a machine learning (ML) framework to predict GOLC phase behavior and to compare chemically and electrochemically exfoliated GO systems.This study demonstrates the potential of machine learning for accelerating the prediction of liquid crystalline phase formation in GO dispersions, while providing new insights into the synthesis-dependent behavior of graphene oxide liquid crystals. The proposed framework offers a pathway toward the rational design and optimization of next-generation 2D liquid crystalline materials for photonic, sensing, and energy-related applications.