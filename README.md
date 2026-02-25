# 🥍 NCAA Lacrosse Expected Goals (xG) Modeling & Performance Intelligence System

## 📌 Project Overview

This project builds an Expected Goals (xG) modeling system for NCAA lacrosse shot events, designed to quantify shot quality and provide coach-facing performance insights.

The system predicts the probability that a shot results in a goal using spatial geometry, biomechanical context, and defensive pressure features — and explains each prediction using SHAP-based interpretability.

Rather than evaluating outcomes alone, this system evaluates decision quality and process efficiency.

---

# 🎯 Sports Analytics Objective

In competitive lacrosse environments, raw goal totals do not reflect:

- Shot difficulty  
- Defensive pressure  
- Player mechanics  
- Spatial positioning  

This project answers the key performance question:

> Given the location and context of a shot, how likely should it have resulted in a goal?

By modeling expected probability, teams can separate skill, decision-making, and variance.

---

# 🧠 Modeling Strategy

## Ensemble-Based Approach

### 1️⃣ Random Forest (Baseline Benchmark)
- 200 trees  
- Balanced class weighting  
- Nonlinear decision modeling  

### 2️⃣ XGBoost (Primary xG Model)
- 300 boosting rounds  
- Regularized tree boosting  
- Subsample + column sampling control  
- Monotonic constraint applied to defensive pressure variable  

The final Expected Goals value is defined as:

```
xG = XGB_Goal_Prob
```

### Monotonic Constraint (Domain-Driven Modeling)

A monotonic constraint ensures:

- As a shot becomes **unchallenged**, predicted goal probability does not decrease.

This embeds sport-specific logic directly into the model architecture.

---

# 🏗 Feature Engineering Philosophy

Features were engineered to reflect real-game mechanics and spatial logic.

## Spatial Geometry
- `Shot_Distance`
- `Shot_Angle`

## Tactical Context
- `Challenged`
- `Unchallenged`
- `Hands_Free`
- `Feet_Set`

## Shooting Mechanics
- Motion type (Overhand, Sidearm, Underhand, Behind-the-back)
- Handedness encoding

Boolean normalization and one-hot encoding ensure consistent modeling across game logs.

Feature alignment safeguards are implemented during inference to preserve training consistency.

---

# 🔍 Explainable AI for Coaching Insight

To move beyond black-box predictions, the system integrates:

- SHAP TreeExplainer  
- Per-shot feature contribution analysis  
- Waterfall visualizations  
- Automated embedding into Excel workflows  

Each shot includes:
- xG probability  
- Positive and negative feature contributions  
- Visual explanation artifact  

This enables:
- Tactical review sessions  
- Shot selection auditing  
- Defensive pressure impact analysis  
- Transparent player performance breakdowns  

---

# 📊 Evaluation Framework

The modeling process includes:

- 80/20 train-test split  
- Accuracy measurement  
- Confusion matrix analysis  
- Class imbalance handling  

Balanced weighting addresses typical scoring imbalance in lacrosse datasets.

---

# 🛠 Workflow Architecture

This system is structured like a deployable performance analytics tool:

1. Load structured shot data from Excel  
2. Apply preprocessing and feature engineering  
3. Train ensemble models  
4. Generate Expected Goals probabilities  
5. Compute SHAP explanations  
6. Append predictions to Excel  
7. Embed per-shot waterfall visualizations  

The result is a coach-ready analytics workbook rather than a static notebook output.

---

# 💻 Technology Stack

- Python  
- Pandas / NumPy  
- Scikit-Learn  
- XGBoost  
- SHAP  
- OpenPyXL  
- Matplotlib  

---

# 🗂 Project Structure

```
NCAA Lacrosse Performance Analytics/
│
├── NCAA_Lacrosse_Performance_Analytics_&_xG_Modeling_System.ipynb
├── SHAP_Analysis_Output_EX1.png
├── SHAP_Analysis_Output_EX2.png
├── .gitignore
└── README.md
```

**Dataset excluded due to size and confidentiality.**

---

# ⚙️ How To Run

## 1️⃣ Install Dependencies

```bash
pip install pandas numpy scikit-learn xgboost shap openpyxl matplotlib
```

(Optional: create virtual environment first.)

---

## 2️⃣ Update Dataset Path

Modify the dataset path inside the notebook:

```python
df = pd.read_excel("YOUR_DATASET_PATH.xlsx")
```

---

## 3️⃣ Execute Notebook Sequentially

Running all cells will:

- Train models  
- Generate xG predictions  
- Compute SHAP explanations  
- Export enriched Excel file with embedded visuals  

---

# 🏆 Sports Analytics Skills Demonstrated

- Expected Goals (xG) modeling  
- Spatial + contextual feature engineering  
- Ensemble tree-based methods  
- Domain-aligned monotonic constraints  
- Interpretable AI for performance review  
- Automated analytics deployment  
- Stakeholder-facing ML outputs  

---

# 🚀 Strategic Impact

This project reflects the ability to:

- Translate sport mechanics into quantitative models  
- Integrate interpretability into performance workflows  
- Deliver coach-consumable analytics tools  
- Combine modeling rigor with practical application  

It demonstrates both technical depth and competitive performance insight within a sports analytics framework.
