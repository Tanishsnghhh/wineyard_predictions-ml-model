Case Study No. 17: Wine Quality Grading for a Nashik Vineyard

Predicting wine quality from physicochemical laboratory measurements to replace slow, inconsistent human tasting panels with an automated, interpretable grading pipeline.

1. Problem Statement & Objectives

A Nashik vineyard currently grades every wine batch using a human tasting panel, which introduces delays and subjective inconsistency. Using the official UCI Wine Quality datasets (Red and White), this project evaluates lab chemistry features to build a reliable quality-grading system:

Descriptive Statistics & EDA (FDS-CO3): Summarize all 11 physicochemical properties, flag IQR outliers without losing spoilage signals, and visualize quality-score distributions.

Framing Choice (FDS-CO4): Compare continuous 0–10 regression against 3-class classification (Poor, Average, Premium) with a justified operational recommendation.

Ensemble Models (MLB-CO3): Train and benchmark Random Forest, AdaBoost (including sample-weight update mechanics), and Gradient Boosting classifiers.

Imbalanced Class Handling (MLB-CO3): Apply class/sample weighting to boost recall on rare Poor and Premium batches and quantify the precision/accuracy trade-off.

Feature Importance (MLB-CO5): Rank chemical drivers using permutation importance on held-out test sets and compare Red vs. White wine chemistry.

2. Dataset Overview

Source: UCI Machine Learning Repository — Wine Quality (ID: 186) (Cortez et al., 2009)

Files:

winequality-red.csv — 1,599 red wine batches (11 features + 1 target, semicolon-separated)

winequality-white.csv — 4,898 white wine batches (11 features + 1 target, semicolon-separated)

Input Features (11): fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol

Target Variable (quality): Sensory score (0–10 scale), mapped for classification into:

Poor (0): quality <= 4

Average (1): quality in [5, 6]

Premium (2): quality >= 7

3. Repository Structure

CASE_STUDY_17/
├── data/
│   ├── winequality-red.csv
│   ├── winequality-white.csv
│   └── winequality.names
├── notebooks/
│   ├── 01_eda.ipynb                        # Deliverable 1: Descriptive stats, IQR outliers, distributions
│   ├── 02_framing_comparison.ipynb         # Deliverable 2: Regression vs. 3-Class Classification
│   └── 03_ensembles_and_importance.ipynb   # Deliverables 3 & 4: Ensembles, class weighting, permutation importance
├── reports/
│   ├── framing_report.md                   # Deliverable 2: Side-by-side framing justification
│   └── winemaker_brief.md                  # Deliverable 5: 1-page plain-language brief for the vineyard
├── figures/                                # Exported high-resolution plots
└── README.md


4. Setup & Usage

Clone the repository and navigate to the project root:

git clone <your-repo-url>
cd CASE_STUDY_17


Create a virtual environment and install dependencies:

python -m venv venv
source venv/bin/activate        # macOS/Linux
# venv\Scripts\activate         # Windows
pip install pandas numpy matplotlib seaborn scikit-learn jupyter


Run the notebooks in order:

notebooks/01_eda.ipynb

notebooks/02_framing_comparison.ipynb

notebooks/03_ensembles_and_importance.ipynb

5. Deliverables Checklist

[x] EDA Notebook (01_eda.ipynb): Summary statistics, skewness audit, IQR outlier flags, quality distributions, and correlation heatmaps.

[ ] Framing Report (02_framing_comparison.ipynb & reports/framing_report.md): Side-by-side comparison of regression vs. 3-class classification.

[ ] Ensemble Notebook (03_ensembles_and_importance.ipynb): Random Forest, AdaBoost (with sample-weight update equations), and Gradient Boosting with unweighted vs. weighted recall tables.

[ ] Importance Plot (figures/): Red vs. White permutation importance rankings.

[ ] Winemaker Brief (reports/winemaker_brief.md): One-page, jargon-free operational summary for Nashik vineyard decision-makers.