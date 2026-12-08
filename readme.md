# Case Study No. 17: Wine Quality Grading for a Nashik Vineyard

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3%2B-F7931E?logo=scikit-learn&logoColor=white)
![Dataset](https://img.shields.io/badge/UCI%20Dataset-Wine%20Quality%20(ID%3A%20186)-8B1E3F)
![Status](https://img.shields.io/badge/Progress-EDA%20Complete%20(1%2F5)-success)

> **Executive Summary:** Replacing a slow, inconsistent human wine-tasting panel at a Nashik vineyard with an interpretable, class-weighted ensemble grading system driven by 11 physicochemical laboratory measurements.

---

## Table of Contents
1. [Business Problem & Objectives](#1-business-problem--objectives)
2. [End-to-End Pipeline Architecture](#2-end-to-end-pipeline-architecture)
3. [Dataset & Chemical Feature Reference](#3-dataset--chemical-feature-reference)
4. [Key Findings from EDA (`01_eda.ipynb`)](#4-key-findings-from-eda-01_edaipynb)
5. [Repository Structure](#5-repository-structure)
6. [Setup & Execution](#6-setup--execution)
7. [Deliverables Progress Tracker](#7-deliverables-progress-tracker)

---

## 1. Business Problem & Objectives

A Nashik vineyard currently grades every wine batch using a human tasting panel, creating bottlenecks and subjective scoring variance. Using the official UCI Wine Quality datasets (Red and White), this study builds an automated lab-chemistry grading workflow mapped to five course outcomes:

| Objective | Course Outcome | Core Goal |
| :--- | :--- | :--- |
| **1. Descriptive Statistics & EDA** | `FDS-CO3` | Summarize all 11 chemical features, flag IQR outliers without deleting spoilage signals, and plot quality-score distributions. |
| **2. Framing Choice** | `FDS-CO4` | Benchmark continuous `0–10` regression against 3-class classification (`Poor`, `Average`, `Premium`) and justify the operational choice. |
| **3. Ensemble Learning** | `MLB-CO3` | Train and compare **Random Forest**, **AdaBoost** (with sample-weight update equations), and **Gradient Boosting**. |
| **4. Class Imbalance Handling** | `MLB-CO3` | Apply class/sample weighting to boost recall on rare `Poor` and `Premium` batches and quantify the precision/accuracy trade-off. |
| **5. Feature Importance** | `MLB-CO5` | Rank chemical drivers via permutation importance on held-out test sets and compare Red vs. White wine chemistry. |

---

## 2. End-to-End Pipeline Architecture

```text
  UCI Lab Chemistry CSVs (Red: 1,599 | White: 4,898)
                         │
                         ▼
       ┌───────────────────────────────────┐
       │   1. Exploratory Data Analysis    │  ──► Summary stats, IQR outlier flags,
       │         (01_eda.ipynb)            │      skewness audit & correlation maps
       └─────────────────┬─────────────────┘
                         │
                         ▼
       ┌───────────────────────────────────┐
       │   2. Target Framing Comparison    │  ──► Regression (0–10) vs. 3-Class Tiers
       │  (02_framing_comparison.ipynb)    │      (Poor <=4 | Avg 5–6 | Prem >=7)
       └─────────────────┬─────────────────┘
                         │
                         ▼
       ┌───────────────────────────────────┐
       │ 3. Ensembles & Class Weighting    │  ──► Random Forest, AdaBoost, GBM
       │ (03_ensembles_and_importance)     │      (Unweighted vs. Balanced Recall)
       └─────────────────┬─────────────────┘
                         │
                         ▼
       ┌───────────────────────────────────┐
       │  4. Permutation Importance &      │  ──► Red vs. White Chemical Drivers +
       │     Winemaker Brief               │      1-Page Vineyard Action Guide
       └───────────────────────────────────┘
