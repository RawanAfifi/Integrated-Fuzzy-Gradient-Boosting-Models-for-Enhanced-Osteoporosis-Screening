# 🦴 Osteoporosis Prediction using XGBoost and Fuzzy Logic

## 📌 Overview

This project investigates the use of **XGBoost** combined with **Fuzzy Logic** to improve osteoporosis prediction using the NHANES 2017–2020 dataset.

The project compares several machine learning pipelines, including baseline XGBoost, data balancing techniques, Type-1 Fuzzy Logic, and Interval Type-2 (IT2) Fuzzy Logic feature enrichment to evaluate their impact on prediction performance.

The primary objective is to enhance classification accuracy while improving the interpretability of the predictive model through fuzzy reasoning.

---

## 🚀 Features

- Osteoporosis risk prediction using XGBoost
- Feature engineering with Type-1 Fuzzy Logic
- Feature enrichment using Interval Type-2 (IT2) Fuzzy Logic
- Hyperparameter optimization using Randomized Search Cross Validation
- Class imbalance handling using SMOTE-Tomek
- Performance comparison between multiple experimental pipelines
- Automated experiment summaries and evaluation reports
- Visualization of model comparison results

---

## 🛠️ Technologies Used

- Python
- XGBoost
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- RandomizedSearchCV
- SMOTE-Tomek
- Fuzzy Logic (Type-1)
- Interval Type-2 Fuzzy Logic
- Jupyter Notebook

---

## 📂 Project Structure

```text
xgboost_final_codes/

│
├── data/
│   ├── mergedUpdated_osteo_2017_2020.csv
│   ├── nhanes_2017_2020_merged_tscores_fuzzy.csv
│   └── contradiction_score_only.csv
│
├── src/
│   │
│   ├── T1_original_INFUS/
│   │     ├── xgboost_raw_T1.py
│   │     ├── xgboost_smote_tomek_T1.py
│   │     ├── xgboost_fuzzy_T1.py
│   │     ├── xgboost_cv_smote_tomek_T1.py
│   │     └── results/
│   │
│   └── IT2_experiment/
│         ├── step1_it2_mf_specs.py
│         ├── step2_it2_variable_builder.py
│         ├── step3_it2_rule_builder.py
│         ├── step4_it2_enriched_system.py
│         ├── step5_it2_rule_activation_extractor.py
│         ├── Interval_type_2_fuzzy_logic_system_enriched_it2_extraction_XGBoost_randomized_search_cv.ipynb
│         └── IT2_results/
│
└── README.md
```

---

## ⚙️ Methodology

The project follows the following workflow:

1. Load and preprocess NHANES osteoporosis data.
2. Handle missing values and prepare the dataset.
3. Balance the classes using SMOTE-Tomek.
4. Generate fuzzy features using:
   - Type-1 Fuzzy Logic
   - Interval Type-2 Fuzzy Logic
5. Train XGBoost classifiers.
6. Optimize hyperparameters using Randomized Search Cross Validation.
7. Evaluate model performance.
8. Compare all experimental pipelines.

---

## 📊 Machine Learning Pipeline

- Data preprocessing
- Feature engineering
- Class balancing
- Fuzzy feature extraction
- Hyperparameter optimization
- Model training
- Performance evaluation
- Result visualization

---

## 📈 Models Compared

- Baseline XGBoost
- XGBoost + SMOTE-Tomek
- XGBoost + Type-1 Fuzzy Logic
- XGBoost + Interval Type-2 Fuzzy Logic
- Optimized XGBoost using RandomizedSearchCV

---

## 📊 Evaluation Metrics

The project evaluates model performance using standard classification metrics, including:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Cross-validation performance

---

## 📁 Outputs

The project generates:

- Experiment summaries
- Model comparison tables
- Optimized XGBoost results
- Performance visualizations
- Feature-enriched datasets
- Comparison plots

---

## 🧠 Skills Demonstrated

Through this project, I gained practical experience with:

- Machine Learning
- Explainable AI (XAI)
- XGBoost
- Feature Engineering
- Type-1 Fuzzy Logic
- Interval Type-2 Fuzzy Logic
- Medical Data Analysis
- Hyperparameter Optimization
- Randomized Search Cross Validation
- Class Imbalance Handling
- SMOTE-Tomek
- Data Visualization
- Model Evaluation
- Python Programming

---

## 📚 What I Learned

Working on this project helped me better understand:

- Building complete machine learning pipelines
- Integrating fuzzy logic with machine learning models
- Feature enrichment using fuzzy reasoning
- Handling imbalanced medical datasets
- Optimizing machine learning models
- Comparing multiple experimental approaches
- Evaluating predictive models using multiple metrics
- Improving model interpretability in healthcare applications

---

## 🔮 Future Improvements

Potential future enhancements include:

- Integration with deep learning models
- Explainability using SHAP and LIME
- Deployment as a web application
- Real-time clinical decision support
- Comparison with LightGBM and CatBoost
- Automated feature selection
- External dataset validation

---

## 👩‍💻 Author

**Rawan Ahmed**

Computer Engineering Graduate

Interested in Artificial Intelligence, Machine Learning, Medical AI, Computer Vision, and Explainable AI.

---

## ⭐ Repository Description

Machine learning framework for osteoporosis prediction using XGBoost, Type-1 Fuzzy Logic, and Interval Type-2 Fuzzy Logic with feature engineering, class balancing, and hyperparameter optimization.