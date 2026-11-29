# Dataset Documentation

## 1. General Information

- **Dataset Title:** Gaming vs Academic Performance
- **Filename:** `Gaming_Academic_Performance.csv`
- **Source / Repository:** Kaggle
- **URL:** https://www.kaggle.com/datasets/willianoliveiragibin/gaming-and-academic-performance
- **License:** CC0: Public Domain (free for educational and commercial use)
- **Date Retrieved:** November 28, 2026
- **Dimensions:** 8,000 rows × 14 columns

> [!NOTE]
> This dataset meets MAC 1 Section 3.2 requirements: publicly available from a recognized repository (Kaggle), CC0 licensed, and contains 8,000 rows — well above the 1,500-row minimum guideline.

---

## 2. Predictive Objective & Target Variable

- **Task Type:** Supervised Regression (with an unsupervised K-Means Clustering extension — Stage 9).
- **Original Target Column:** `grades` — student's recorded academic grade (nominally 0–100).
- **Engineered Target (`grades_clean`):**
  - 134 values exceeded 100 (clipped to 100).
  - 0 values fell below 0.
  - `grades_clean = grades.clip(0, 100)` — all 8,000 rows are retained.
- **Primary Metric:** Mean Squared Error (MSE), supplemented by RMSE, MAE, and R².
- **Leakage Note:** `student_id` is a row identifier with no predictive value and is dropped before modeling.

---

## 3. Data Dictionary

| # | Column | Cleaned Name | Data Type | Observed Values / Range | Missing | Role in Pipeline |
|---:|---|---|---|---|---:|---|
| 1 | `student_id` | Dropped | Integer | 1 – 8000 | 0 | Dropped (row identifier, no predictive value) |
| 2 | `age` | `age` | Integer | 16 – 24 | 0 | Predictor (numeric, scaled) |
| 3 | `gender` | `gender` | Categorical | Male, Female, Other | 0 | Predictor (One-Hot Encoded) |
| 4 | `gaming_hours` | `gaming_hours` | Float | 0.0 – 8.0 | 0 | Predictor (numeric, scaled) |
| 5 | `study_hours` | `study_hours` | Float | 1.0 – 10.0 | 0 | Predictor (numeric, scaled) — strongest positive predictor (r = +0.73) |
| 6 | `sleep_hours` | `sleep_hours` | Float | 4.0 – 9.0 | 0 | Predictor (numeric, scaled) |
| 7 | `attendance` | `attendance` | Float | 60.0 – 100.0 | 0 | Predictor (numeric, scaled) |
| 8 | `gaming_genre` | `gaming_genre` | Categorical | FPS, RPG, Casual | 0 | Predictor (One-Hot Encoded) |
| 9 | `social_activity` | `social_activity` | Float | 0.0 – 5.0 | 0 | Predictor (numeric, scaled) |
| 10 | `device_usage` | `device_usage` | Float | 1.1 – 13.95 | 0 | Predictor (numeric, scaled) |
| 11 | `reaction_time_ms` | `reaction_time_ms` | Float | varies | 0 | Predictor (numeric, scaled) |
| 12 | `addiction_score` | `addiction_clean` | Float | clipped to ≥ 0 | 0 | Predictor (numeric, scaled) — 107 negative values clipped |
| 13 | `stress_level` | `stress_level` | Categorical | Low, Medium, High | 0 | Predictor (One-Hot Encoded) |
| 14 | `grades` | `grades_clean` | Float | clipped to [0, 100] | 0 | **Target Variable** — 134 values > 100 clipped |

**Engineered Feature:**
- `study_to_gaming_ratio` = `study_hours / (gaming_hours + 0.1)` — captures productive-to-gaming time balance.

---

## 4. Observed Data Quality Issues

| Issue | Column(s) | Count | Resolution |
|---|---|---|---|
| Grades exceeding 100 | `grades` | 134 rows | Clipped to 100 → `grades_clean` |
| Negative addiction scores | `addiction_score` | 107 rows | Clipped to 0 → `addiction_clean` |
| Duplicate rows | All | 0 | None needed |
| Missing values | All | 0 | None needed |

---

## 5. Key Statistics

| Statistic | `grades_clean` | `study_hours` | `gaming_hours` | `addiction_clean` |
|---|---|---|---|---|
| Count | 8,000 | 8,000 | 8,000 | 8,000 |
| Mean | ~65 | ~5.46 | ~4.09 | ~14.14 |
| Std Dev | ~20 | ~2.58 | ~2.31 | varies |
| Min | 0 | 1.0 | 0.0 | 0 |
| Max | 100 | 10.0 | 8.0 | varies |

---

## 6. Key Correlations with `grades_clean`

| Feature | Pearson r | Direction |
|---|---|---|
| `study_hours` | +0.73 | Strong positive |
| `reaction_time_ms` | +0.52 | Moderate positive |
| `gaming_hours` | −0.55 | Moderate negative |
| `addiction_clean` | −0.50 | Moderate negative |
| `device_usage` | −0.47 | Moderate negative |
| `sleep_hours` | +0.25 | Mild positive |
| `attendance` | +0.13 | Mild positive |
| `age` | ~0.01 | Negligible |

---

## 7. Notes on Dataset Nature

This is a **synthetic dataset** generated for academic and research purposes. While feature relationships mirror real-world patterns found in gaming and academic performance literature, real-world deployment of any trained model must be validated on actual student data with appropriate institutional ethics approval.
