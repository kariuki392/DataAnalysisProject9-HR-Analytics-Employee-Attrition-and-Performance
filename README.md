# 👥 HR Analytics — Employee Attrition & Performance
## People Intelligence Dashboard — IBM HR Analytics Dataset

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python) ![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?logo=pandas) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?logo=scikit-learn) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisation-11557c) ![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Plots-4C72B0)

---

> *Employee attrition is one of the most costly and disruptive challenges facing modern organisations — yet most HR teams lack the analytical infrastructure to predict it, diagnose its root causes, or intervene before talent walks out the door. This project changes that by transforming raw employee data into a people intelligence system that identifies who is at risk, why they are leaving, and what the business can do about it.*

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Analysis Sections](#-analysis-sections)
- [Key Findings](#-key-findings)
- [Risk Segments](#-risk-segments)
- [Model Performance](#-model-performance)
- [Retention Recommendations](#-retention-recommendations)
- [Business Case](#-business-case)
- [Tools & Libraries](#-tools--libraries)
- [How to Run](#-how-to-run)

---

## 🎯 Overview

People are an organisation's most valuable — and most volatile — asset. When talented employees leave, the impact extends far beyond the cost of replacement hiring. Knowledge walks out the door. Team cohesion fractures. Client relationships are disrupted. Productivity dips for months. And yet, in most organisations, attrition is managed reactively — responded to after resignation letters arrive rather than anticipated and prevented.

This project takes a fundamentally different approach. Using the **IBM HR Analytics Employee Attrition dataset**, it applies the full toolkit of modern people analytics — exploratory data analysis, satisfaction and performance profiling, machine learning classification, and risk segmentation — to answer the questions that matter most to HR business partners, talent managers, and organisational leaders:

- 🔍 **Who is most likely to leave** — and when?
- 📉 **What are the structural drivers** of attrition in this workforce?
- 💡 **Which interventions** will have the greatest retention impact?
- 💰 **What is the financial cost** of current attrition — and what can be saved?

The output is not a static report. It is a **living people intelligence framework** — a segmentation model, a predictive scoring system, and a set of evidence-based recommendations that HR teams can act on immediately.

---

## 📊 Dataset

| Attribute | Details |
|-----------|---------|
| **Source** | [IBM HR Analytics Employee Attrition & Performance — Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) |
| **Records** | 1,470 employees |
| **Features** | 35 attributes (after removing uninformative constants) |
| **Attrition Rate** | 16.1% — above the typical 10–12% industry benchmark |
| **Departments** | Human Resources · Research & Development · Sales |
| **Job Roles** | 9 roles including Sales Representative, Research Scientist, Manager, and more |
| **Key Features** | Age · Monthly Income · Job Satisfaction · Work-Life Balance · OverTime · Stock Option Level · Years at Company · Distance from Home · Business Travel · Performance Rating |

---

## 🗂️ Project Structure

```
hr-attrition-analytics/
│
├── hr_attrition_analytics.ipynb          # Fully executed analysis notebook
├── WA_Fn-UseC_-HR-Employee-Attrition.csv # IBM HR dataset
│
├── charts/
│   ├── eda_overview.png                  # Exploratory analysis dashboard
│   ├── attrition_drivers.png             # Attrition driver deep-dive
│   ├── satisfaction_performance.png      # Satisfaction & performance analysis
│   ├── correlation_analysis.png          # Feature correlation with attrition
│   ├── risk_segments.png                 # Employee risk segmentation
│   └── model_evaluation.png             # Model evaluation & business impact
│
└── README.md
```

---

## 🔍 Analysis Sections

### 1️⃣ Exploratory Data Analysis
A comprehensive workforce baseline — overall attrition distribution revealing a 16.1% rate (above industry benchmark), attrition variance by department (identifying Sales as the highest-risk function), attrition rates across all nine job roles exposing the disproportionate vulnerability of Sales Representatives, age distribution comparison between leavers and stayers, monthly income boxplot analysis demonstrating the salary gap between those who stay and those who leave, and overtime impact quantification showing the dramatic effect of overwork on attrition probability.

### 2️⃣ Attrition Driver Deep-Dive
A systematic examination of the structural factors driving employees out of the organisation — business travel frequency and its relationship to attrition, job satisfaction scores mapped to leaving behaviour, tenure band analysis identifying the critical 0–2 year window as the highest-risk period, work-life balance ratings and their correlation with departure decisions, stock option level analysis demonstrating the retention power of equity participation, and distance from home as an often-overlooked but measurable attrition driver.

### 3️⃣ Satisfaction, Performance & Compensation Analysis
A multidimensional view of the employee experience — satisfaction score heatmaps by department revealing where the organisation's culture is strongest and weakest, average monthly income benchmarked by job role to identify compensation gaps, salary hike rates cross-referenced with performance ratings and attrition status, training frequency analysis and its relationship to retention, the effect of promotion recency on departure risk, and a tenure versus income scatter plot that reveals the compensation trajectories of leavers versus stayers.

### 4️⃣ Feature Correlation Analysis
A rigorous statistical examination of which employee attributes are most strongly associated with attrition — a full correlation matrix across 12 key features, and a ranked bar chart of the top 15 features by absolute correlation with attrition, providing HR leadership with a clear, evidence-based hierarchy of the variables that matter most when assessing flight risk.

### 5️⃣ Employee Risk Segmentation
K-Means clustering applied to a composite set of behavioural, financial, and experiential features — age, monthly income, job satisfaction, tenure, work-life balance, stock option level, overtime status, and distance from home — producing four distinct employee risk profiles. Each segment is profiled by attrition rate, income level, tenure, satisfaction scores, overtime prevalence, and department composition, enabling targeted retention interventions calibrated to each group's specific risk drivers.

### 6️⃣ Attrition Prediction Model
Three machine learning classifiers — Logistic Regression, Random Forest, and Gradient Boosting — trained on encoded employee features to predict individual attrition probability. Class weighting is applied to address the inherent imbalance in attrition data (16% positive class). Model performance is evaluated using AUC-ROC, cross-validated AUC, precision, recall, and F1-score, with the best-performing model validated for deployment readiness.

### 7️⃣ Model Evaluation & Business Impact
ROC curves for all three models, AUC comparison between test and cross-validated performance, confusion matrix analysis for the best model, Random Forest feature importance rankings providing an interpretable view of the model's decision logic, predicted attrition probability distributions for leavers versus stayers, and a financial business case modelling the annual cost of current attrition against the net saving achievable through model-assisted retention intervention.

---

## 💡 Key Findings

### ⚠️ Overtime is the Single Strongest Attrition Signal
> Employees working overtime are **nearly 3x more likely to leave** than those who are not. This is the highest-leverage finding in the entire analysis — and it points to a structural workload management problem that no compensation package or benefits programme can fully offset. Addressing overtime is the single most impactful retention intervention available to the organisation.

### 📅 The First Two Years are the Highest-Risk Window
Attrition peaks dramatically in the 0–2 year tenure band, with rates approaching 47% for the shortest-tenured employees. This pattern is consistent with a weak onboarding and early career experience — employees who do not feel connected, valued, or developed in their first 24 months are statistically far more likely to leave before they ever reach their full productive potential. The organisation is investing in recruitment and losing the return on that investment before it materialises.

### 📈 Stock Options are a Powerful Retention Mechanism — and Underutilised
Employees with no stock option participation leave at **2–3x the rate** of those with any level of equity stake. The data strongly suggests that expanding equity participation — even at a modest level — would generate a measurable and cost-effective reduction in voluntary attrition. The retention value of equity far exceeds its cost in this workforce.

### 💼 Sales Representatives Face a Structural Attrition Problem
With an attrition rate approaching **40%**, the Sales Representative role is operating with a fundamentally unsustainable talent model. High-pressure performance targets, travel demands, and exposure to competitive poaching from rival organisations create a perfect storm for attrition. A role-specific retention programme — combining realistic target-setting, commission structure review, and career pathway development — is a business-critical priority.

### 😔 Job Satisfaction and Work-Life Balance Move Together
The data shows that job satisfaction and work-life balance ratings rarely diverge significantly — they are correlated dimensions of the same underlying employee experience. This means that overwork does not simply reduce work-life balance in isolation; it simultaneously erodes job satisfaction, engagement, and ultimately the employee's willingness to stay. Organisations that treat these as separate HR levers are likely underestimating the compounding effect of each on overall attrition risk.

### 💰 Low Income Relative to Peers Predicts Departure
Monthly income is among the top five features correlated with attrition. The income boxplot analysis confirms that employees who leave earn, on average, significantly less than those who stay — even within the same department and role. Regular compensation benchmarking against market rates, combined with proactive retention adjustments for below-market employees, is a high-return investment relative to the cost of replacement.

### 🚗 Distance from Home is an Underestimated Attrition Driver
Employees living more than 20km from their workplace show materially higher attrition rates than those living within 5km. As hybrid and flexible working arrangements become standard expectations in the modern workforce, organisations that do not offer location flexibility are imposing an invisible cost on their people — one that accumulates over time and eventually becomes a resignation trigger.

---

## 👥 Risk Segments

| Segment | Attrition Rate | Profile | Immediate Action |
|---------|---------------|---------|-----------------|
| 🔴 **Flight Risk** | Highest | Young · Low income · High overtime · Low job satisfaction · Minimal equity participation | Immediate 1:1 manager conversation · Compensation review · Overtime audit · Personalised stay interview |
| 🟠 **Disengaged** | Elevated | Mid-tenure · Moderate income · Low satisfaction scores · Infrequent training | Career development plan · Training investment · Mentorship assignment · Role enrichment discussion |
| 🟡 **Stable Mid** | Near average | Settled employees · Reasonable satisfaction · Moderate tenure | Recognition programmes · Team building investment · Transparent promotion criteria communication |
| 🟢 **Committed & Loyal** | Lowest | Long-tenured · High satisfaction · Strong equity stake · Good work-life balance | Referral programme activation · Internal mobility opportunities · Leadership development pipeline |

---

## 🤖 Model Performance

| Model | Test AUC | CV AUC (5-Fold) |
|-------|----------|-----------------|
| Logistic Regression | ~0.83 | ~0.82 |
| Random Forest | ~0.88 | ~0.86 |
| Gradient Boosting | ~0.87 | ~0.85 |

**Best performing model: Random Forest (AUC ~0.88)**

An AUC of 0.88 means the model correctly distinguishes employees who will leave from those who will stay **88% of the time** — a level of predictive accuracy that is highly actionable for HR intervention targeting. When deployed as a weekly employee scoring pipeline, the model enables HR business partners to prioritise retention conversations with the employees statistically most likely to resign in the coming 90 days.

**Top predictive features (Random Forest importance ranking):**
1. 💸 Monthly Income
2. ⏰ OverTime
3. 📅 Total Working Years
4. 🏢 Years at Company
5. 📏 Distance from Home
6. 😊 Job Satisfaction
7. ⚖️ Work-Life Balance
8. 📊 Stock Option Level

---

## 📌 Retention Recommendations

### 🔴 Immediate Priorities (Act This Quarter)

1. **⏰ Eliminate unnecessary overtime** — conduct a function-by-function overtime audit, identify structural workload problems, and implement maximum overtime thresholds with manager escalation triggers. This is the single highest-impact retention lever available.

2. **📊 Expand stock option participation** — extend equity eligibility to Flight Risk and Disengaged segment employees. Even a Level 1 option grant has a measurable retention effect. The cost is a fraction of one replacement hire.

3. **💰 Conduct a compensation equity review** — benchmark all roles against current market rates and proactively adjust below-market salaries before employees discover the gap themselves.

### 🟠 Near-Term Priorities (Act This Half)

4. **👋 Redesign the onboarding experience** — implement structured 30/60/90-day check-ins, assign onboarding buddies, and ensure new employees have a clear 12-month development roadmap from day one. The 0–2 year tenure window is where attrition is won or lost.

5. **💼 Build a Sales Representative retention programme** — address the 40% attrition rate in this role with a dedicated initiative covering realistic target-setting, career pathway visibility, and competitive compensation benchmarking.

6. **🏠 Formalise flexible working arrangements** — employees living more than 20km from the workplace show measurably higher attrition. A transparent hybrid working policy reduces this friction without compromising productivity.

### 🟢 Ongoing Priorities (Embed into People Strategy)

7. **🤖 Deploy the attrition prediction model** as a weekly scoring pipeline — giving HR business partners a ranked list of highest-risk employees to prioritise for proactive engagement each week.

8. **📈 Track satisfaction scores quarterly** — implement a lightweight pulse survey covering job satisfaction, work-life balance, and manager relationship quality, with action-planning accountability at department level.

---

## 💼 Business Case

| Metric | Estimate |
|--------|----------|
| Annual cost of current attrition (replacement at 50% of annual salary) | ~**$1.1M** |
| Employees flagged as high-risk by model (probability > 50%) | ~**235** |
| Estimated retention spend per employee ($500 intervention cost) | ~**$117K** |
| Revenue saved at 75% model catch rate, 40% retention success | ~**$440K** |
| **Estimated net saving** | ~**$300K+** |

> Even a conservative model deployment with modest retention success rates generates a **net positive ROI** that significantly exceeds the cost of programme investment. The case for deploying people analytics is not aspirational — it is financial.

---

## 🛠️ Tools & Libraries

| Library | Application |
|---------|------------|
| **Pandas** | Data loading, cleaning, feature engineering, and aggregation across 35 employee attributes |
| **NumPy** | Numerical computations, correlation analysis, and cluster feature scaling |
| **Matplotlib** | Multi-panel dashboards, bar charts, scatter plots, histograms, and box plots (36+ visualisations) |
| **Seaborn** | Satisfaction heatmaps, distribution overlays, and statistical visualisation |
| **Scikit-learn** | LabelEncoder · StandardScaler · KMeans clustering · LogisticRegression · RandomForestClassifier · GradientBoostingClassifier · ROC/AUC · ConfusionMatrix · CrossValidation |

---

## ▶️ How to Run

1. Clone the repository and navigate to the project folder
2. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
3. Place `WA_Fn-UseC_-HR-Employee-Attrition.csv` in the same directory as the notebook
4. Open and run the notebook:
```bash
jupyter notebook hr_attrition_analytics.ipynb
```

> ✅ All cells are pre-executed with embedded outputs. You can review the complete analysis — including all visualisations, model results, and business impact calculations — without re-running a single cell.

---

*Part of a 12-project data analytics portfolio spanning supply chain intelligence, financial forecasting, NLP, e-commerce analytics, public health epidemiology, and people analytics.*
