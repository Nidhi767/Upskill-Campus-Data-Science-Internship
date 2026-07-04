# Upskill Campus Data Science Internship

## Internship Details
- **Organization:** Upskill Campus & UniConverge Technologies Pvt Ltd (UCT)
- **Domain:** Data Science & Machine Learning
- **Duration:** 4 Weeks
- **Intern:** Nidhi

---

## Projects

### 🌾 Project 1 — Prediction of Agriculture Crop Production in India
**Objective:** Predict crop yield index using historical agricultural data across 55 crops over 5 years (2006-07 to 2010-11).

**Dataset:** Combined from multiple CSV sources — 275 rows × 9 columns covering crop production index, area index, yield index and cost of cultivation.

**Models Used:**
| Model | MAE | RMSE | R² Score |
|---|---|---|---|
| Linear Regression | 9.5502 | 19.2268 | 0.9916 |
| Random Forest | 8.7784 | 22.4078 | 0.9886 |

**Best Model:** Random Forest Regressor (R² = 0.9886)

---

### ⛏️ Project 2 — Quality Prediction in a Mining Process
**Objective:** Predict the percentage of silica concentrate (impurity) in iron ore output using real-time sensor data from a flotation plant.

**Dataset:** 737,453 rows × 24 columns of industrial sensor readings recorded from March to September 2017. 50,000 rows sampled for model training.

**Models Used:**
| Model | MAE | RMSE | R² Score |
|---|---|---|---|
| Linear Regression | 0.8277 | 1.0418 | 0.1431 |
| Random Forest | 0.3679 | 0.5568 | 0.7552 |

**Best Model:** Random Forest Regressor (R² = 0.7552)

---

## Tech Stack
- Python
- Google Colab
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

---

## Weekly Progress
| Week | Work Done |
|---|---|
| Week 1 | Project selection, dataset download, environment setup |
| Week 2 | Exploratory Data Analysis (EDA), visualizations |
| Week 3 | Model building — Linear Regression & Random Forest |
| Week 4 | Hyperparameter tuning using GridSearchCV, final results |

---

## Results Summary
- **Crop Production Project** achieved an outstanding R² score of **0.9886** — 98.86% prediction accuracy
- **Mining Quality Project** achieved a solid R² score of **0.7552** — 75.52% prediction accuracy
