# 🚢 Project Titanic: Structural Disparity & Evacuation Behavior Analysis

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-orange.svg)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Data_Visualization-green.svg)](https://seaborn.pydata.org/)

An end-to-end Exploratory Data Analysis (EDA) of the Kaggle Titanic dataset. This repository bridges the gap between raw data profiles and corporate-grade behavioral storytelling, showcasing how physical ship layouts, social strata, and maritime rules dictated survival vectors.

🎯 **Core Objective:** Map out multi-layered insights for stakeholders while explicitly preserving and documenting the real-world debugging iterations of an engineering pipeline.

---

## 🎯 Executive Summary: The Survival Story

* **Gender & The Chivalry Framework:** Evacuation policies rigidly enforced "women and children first" as an institutional protocol. This social dynamic marks gender as the primary splitting feature of the entire system.
* **Socioeconomic Stratification:** Wealth directly dictated spatial location. First-class passengers didn't just purchase comfort—they bought proximity to the boat deck, clearer streams of crisis communication, and immediate crew attention.
* **The Demographic Port Illusion:** Passengers embarking from Cherbourg (`C`) statistically show higher survival rates. This is a classic **demographic interaction trap**—Cherbourg simply carried a heavily biased concentration of high-fare, first-class travelers.
* **The Deck Anatomy Paradox:** After safely accounting for missing data, lower-middle decks (**Decks D and E**) actually out-survived top luxury decks (**Decks A and B**). Top-deck passengers delayed evacuation due to a false sense of security, while lower-middle suites benefited from active door-to-door crew alerts.
* **The Solo Traveler Penalty:** Traveling completely alone incurred a heavy penalty. Solo travelers lacked immediate micro-networks to exchange information, build physical momentum, and navigate the chaos of restricted access points.

---

## 🧠 The Debugging Log (Critical Thinking Showcase)

This notebook explicitly preserves real programming traps to demonstrate authentic engineering auditing practices. Rather than displaying sanitized, copy-pasted results, the pipeline breaks down via a **Symptom $\rightarrow$ Root Cause $\rightarrow$ Correction** cycle.

### 1) The Global Mode Imputation Trap (`Cabin` Feature)
* **Symptom:** The engineered structural deck plots showed an artificial, highly unrealistic spike on **Deck B**, dominating the ship's actual topology.
* **Root Cause:** Applying a blind `.fillna(mode)` approach across a high-cardinality, sparse column where $77\%+$ of data points were naturally missing.
* **The Fix:** Isolated missing values as an independent informative category (`'U'` for Unknown) before using string slicing (`.str[0]`) to extract raw deck geometry.

### 2) The Column-Slicing Imputation Trap (`Age` Feature)
* **Symptom:** Downstream cohort slicing via `pd.cut()` compressed the distribution to zero, dropping adult passengers into infant bins.
* **Root Cause:** The compact code shortcut `.fillna(numerical_data.mean().iloc[0])` targeted the first indexing position of the dataframe slice, accidentally stamping the mean of the binary target `Survived` ($0.38$) across 177 rows instead of the true age mean ($29.7$).
* **The Fix:** Explicitly referenced the series container string to isolate the pure mathematical mean scalar before filling null states.

### 3) The Logical Headcount Omission (`Family_Size` Feature)
* **Symptom:** Group analytics registered solo travelers as "0-person groups," skewing category boundaries.
* **Root Cause:** Calculating party aggregates purely as $SibSp + Parch$, which counts accompanying relatives but completely omits the anchoring passenger.
* **The Fix:** Refactored the math boundary to include the reference individual: $Family\_Size = SibSp + Parch + 1$.

---

## 💻 Notebook Architecture & Code Flow

The pipeline is sequentially grouped into modular stages designed for reproducibility:

1. **Schema Profiling:** Initial null auditing using missingness counts and `sns.heatmap(data.isnull())`.
2. **Matrix Slicing:** Explicit separation of data streams into `categorical_data` and `numerical_data` arrays.
3. **Macro Correlation:** Matrix generation using `.corr()` alongside a Pearson evaluation heatmap to diagnose feature collinearity.
4. **Univariate Analysis:** Population shape mapping using `sns.histplot()` and `sns.countplot()` to isolate skewness.
5. **Survival Analytics:** Cross-tabulations mapped to multi-variable count plots detailing Class, Age, Titles, Ports, Decks, and Group Status.

---

## 📊 Visual Analytics Sandbox

### 1. Numerical Feature Correlations
`[INSERT YOUR CORRELATION HEATMAP HERE]`
* **Business Insight:** Instantly reveals how socioeconomic tiers, pricing metrics, and family configurations linearly interact with survival labels.
* **Technical Analytics:** Maps Pearson coefficients ($r$) to identify multicollinearity barriers and protect future modeling steps.

### 2. Structural Topology (Deck Location vs Survival)
`[INSERT YOUR DECK COUNTPLOT HERE]`
* **Business Insight:** Highlights the lower-middle deck survival anomaly, challenging the assumption that top floors were safest.
* **Technical Analytics:** Preserves the structural integrity of missingness by displaying the `'U'` class rather than manufacturing synthetic records.

### 3. Cohesion Analytics (Travel Status vs Survival)
`[INSERT YOUR TRAVEL STATUS COUNTPLOT HERE]`
* **Business Insight:** Clear visual proof of the severe survival penalty faced by isolated individuals during evacuation.
* **Technical Analytics:** Evaluates discrete headcounts utilizing a robustly adjusted anchoring baseline ($+1$).

---

## 🛠️ How to Re-Run This Pipeline
1. Clone this repository to your workstation:
   ```bash
   git clone [https://github.com/yourusername/titanic-survival-analysis.git](https://github.com/yourusername/titanic-survival-analysis.git)