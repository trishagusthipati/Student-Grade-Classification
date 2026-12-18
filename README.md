# Student Grade Prediction — Decision Tree Analysis

An end-to-end machine learning pipeline that ingests raw academic records, performs data quality remediation, and trains Decision Tree models to predict final letter grades. Developed and executed in Google Colab using Python's scientific computing stack.

---

## Overview

This project demonstrates a complete supervised learning workflow — from dirty data to evaluated model — on a real-world-style student performance dataset. The pipeline is fully reproducible and designed for educational and portfolio purposes.

---

## Objectives

- Remove duplicate and redundant records
- Impute and correct missing or corrupted values
- Explore feature relationships through visual analytics
- Train Decision Tree models for grade prediction
- Evaluate with regression metrics (MSE, MAE, R²) and classification metrics

---

## Dataset

**File:** `trisha_decision_tree.xlsx` · **Sheet:** `Data`

| Column | Type | Description |
|---|---|---|
| `student_id` | string | Unique student identifier |
| `section` | categorical | Class section (A / B / C) |
| `internal_marks` | numeric | Internal assessment score (0–40) |
| `exam_marks` | numeric | Final examination score (0–60) |
| `attendance_pct` | numeric | Attendance percentage (0–100) |
| `assignments_done` | numeric | Assignments completed (0–10) |
| `grade` | categorical | Target label — A / B / C / D |

---

## Data Quality Remediation

| Issue | Treatment |
|---|---|
| Exact duplicate rows | Removed via `drop_duplicates()` |
| Duplicate `student_id` entries | Retained first occurrence |
| Inconsistent section casing (`b`, `c`, `a`) | Normalised to uppercase; invalid values → mode |
| Missing numeric values | Median imputation |
| Missing categorical values | Mode imputation |
| Out-of-range / typo values (`278.4`, `367.4`, `308.3`, `-22`, `-1`, `-8`, `96.7`) | Set to `NaN`, then median-imputed |
| Grade label inconsistency | Standardised to uppercase; encoded `D=0, C=1, B=2, A=3` |

---

## Exploratory Visualisations

1. **Grade Distribution** — count plot across A/B/C/D
2. **Internal vs Exam Marks** — scatter plot coloured by grade
3. **Correlation Heatmap** — feature relationships with encoded target

---

## Models

### Decision Tree Regressor (primary)
- Criterion: `squared_error`
- Full depth (`max_depth=None`) for maximum fit
- Evaluated with MSE, MAE, R² on train and test splits
- Tree structure visualised via `plot_tree`

### Decision Tree Classifier (recommended)
- Full depth
- Evaluated with accuracy and per-class precision/recall/F1
- Statistically appropriate for categorical target

---

## Results

| Model | Train MSE | Train MAE | Train R² | Test R² |
|---|---|---|---|---|
| Decision Tree Regressor | ≈ 0.000 | ≈ 0.000 | ≈ 1.000 | Lower (overfit gap) |

> **Note:** With `max_depth=None`, the tree memorises training data, yielding MSE → 0, MAE → 0, R² → 1 on the training set. This is expected overfitting behaviour, not true generalisation. A depth-sweep table (depth 3 → None) is included to illustrate the bias–variance trade-off. The classifier's test accuracy is the honest performance measure.

---

## Technology Stack

| Layer | Tools |
|---|---|
| Language | Python 3.10+ |
| Data Processing | pandas 2.x, NumPy |
| Modelling | scikit-learn 1.x |
| Visualisation | matplotlib 3.x, seaborn 0.13 |
| I/O | openpyxl |
| Environment | Google Colab |

---

## Usage

### Google Colab (recommended)
1. Open the notebook in Colab
2. Upload `trisha_decision_tree.xlsx`
3. Execute cells sequentially
