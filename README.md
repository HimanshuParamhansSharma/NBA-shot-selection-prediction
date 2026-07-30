# NBA-shot-selection-prediction
# NBA Shot Selection Prediction – Capstone Project

# 🏀 NBA Shot Selection Prediction – Capstone Project

## 📌 Executive Summary

This project analyzes the shot selection data of Kobe Bryant over his 20-year NBA career (**30,697 shot attempts**) to build a predictive classification model that determines whether a shot attempt results in a made field goal (`shot_made_flag`). 🎯

Through exploratory data analysis, feature engineering, and robust cross-validation, multiple machine learning models—including Logistic Regression, Decision Trees, Random Forests, Gradient Boosting, K-Nearest Neighbors, Naive Bayes, XGBoost, and Deep Neural Networks (TensorFlow/Keras)—were trained and evaluated. 🤖

Model evaluation focused on **Accuracy, F1-Score, Confusion Matrix, and Log Loss**, with **Logistic Regression** emerging as the most reliable and interpretable baseline model for shot success prediction. 📊

---

## 🛠️ Technical Stack & Dependencies

The project is implemented in **Python 3.x** using the following key libraries:

- **🐍 Data Manipulation & Analysis:** `pandas`, `numpy`
- **🎨 Data Visualization:** `matplotlib`, `seaborn`
- **⚙️ Machine Learning & Preprocessing:** `scikit-learn` (`StandardScaler`, `LabelEncoder`, `GridSearchCV`, `KFold`)
- **🚀 Gradient Boosting:** `xgboost`
- **🧠 Deep Learning:** `tensorflow`, `keras` (`Sequential` API, `Dense`, `EarlyStopping`)

---

## 📈 Dataset Overview

- **📋 Total Records:** 30,697 shot attempts
- **🗺️ Features:** 25 contextual features (court location coordinates `loc_x`, `loc_y`, shot distance, shot zone area/basic/range, action type, game event ID, period, time remaining, opponent, matchup, etc.)
- **⚖️ Class Balance:**
  - **🏷️ Labeled Records:** 25,697 shots
  - **❓ Unlabeled Test Records:** 5,000 shots (where `shot_made_flag` is missing)
  - **🎯 Career Success Rate:** ~44.62% made field goals

---

## 🔬 Methodology & Workflow

1. **🔍 Exploratory Data Analysis (EDA):**
   - Assessed spatial court distributions via spatial coordinates (`loc_x`, `loc_y`, `lat`, `lon`).
   - Analyzed shot efficiency across different periods, distance buckets (`shot_distance`), and shot zone categories (`shot_zone_area`, `shot_zone_basic`).
   - Inspected missing value distribution and data types across features.

2. **🧹 Data Preprocessing & Feature Engineering:**
   - Isolated the 5,000 holdout test samples with missing labels for final prediction.
   - Handled categorical encoding for high-cardinality features like `action_type`, `opponent`, and `matchup`.
   - Scaled numeric features using `StandardScaler` for distance-based and gradient-based algorithms (KNN, Logistic Regression, Neural Networks).

3. **🏗️ Model Development & Evaluation:**
   - Evaluated models using K-Fold Cross-Validation and Hyperparameter Tuning (`GridSearchCV`).
   - Compared probabilistic classification outputs via **Log Loss** alongside standard accuracy and F1-score metrics.

---

## 🏆 Key Results & Insights

- **📊 Baseline Performance:** Kobe Bryant's empirical career field goal percentage in this dataset is **44.62%**.
- **🏅 Model Selection:** Logistic Regression provided the most stable log loss and balanced accuracy while avoiding overfitting on high-cardinality shot action descriptions.
- **📍 Shot Spatial Impact:** Distance to basket (`shot_distance`) and shot location (`shot_zone_basic`) served as the strongest linear predictors of shot outcomes.

---

## 🚀 Future Scope

- **🧠 Advanced Deep Learning:** Implementing specialized spatial architectures (e.g., CNNs on binned court heatmaps) to capture non-linear spatial court dynamics.
- **⏱️ Contextual Feature Expansion:** Incorporating real-time defender distance, fatigue tracking, and game score differential.
- **💻 Model Deployment:** Packaging the predictive pipeline into a REST API or web dashboard for real-time strategy visualization.
<br>
 Author - Himanshu Sharma
