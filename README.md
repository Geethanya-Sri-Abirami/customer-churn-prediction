📊 CUSTOMER CHURN PREDICTION WITH RULE-BASED LOGIC

📌 PROJECT OVERVIEW

    This project predicts customer churn using machine learning models and improves clarity with rule-based logic. The goal is to identify customers at risk of leaving and provide practical insights.

🎯 OBJECTIVES

    1. Predict customer churn
    2. Compare multiple ML models
    3. Improve recall for business impact
    4. Implement interpretable rule-based logic

📊 DATASET

    Telco Customer Churn Dataset - Kaggle
    Features include:
    - Tenure
    - Monthly Charges
    - Total Charges
    - Contract type
    - Services used

    Dataset not uploaded due to size constraints. Please download from Kaggle.
    Dataset link: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

⚙️ WORKFLOW

    1. Data cleaning
    2. Outlier detection and simulation
    3. Outlier treatment
    4. Feature engineering
    5. Encoding and scaling
    6. Model training
    7. Model comparison
    8. Rule-based logic

🤖 MODELS USED

    - Logistic Regression (Baseline)
    - Random Forest (Primary)
    - XGBoost (Advanced)
    - Rule-Based Logic (Interpretability)

📈 RESULTS

    Model	            Accuracy	Precision	Recall	F1 Score
	Logistic Regression	0.804	    0.663	    0.532	0.591
	Random Forest	    0.793	    0.656	    0.460	0.541
	XGBoost	            0.674	    0.444	    0.882	0.590
	Rule-Based	        0.619	    0.395	    0.823	0.533

🧠 KEY INSIGHTS

    1. Recall is prioritized to reduce churn loss
    2. XGBoost achieved the highest recall of 0.88
    3. The rule-based model achieved a strong recall of 0.82 with clarity

🏆 FINAL MODEL

    XGBoost is chosen as the final model due to its superior recall

🔍 RULE-BASED LOGIC

    1. Built using data-driven patterns
    2. Uses multi-condition rules
    3. Provides business-friendly explanations

🚀 CONCLUSION

    This project shows a hybrid approach that combines machine learning and rule-based systems to achieve both strong performance and clarity.

📦 INSTALLATION

    pip install -r requirements.txt

▶️ HOW TO RUN

    Run notebooks in order:

        01_outlier_detection.ipynb
        02_outlier_simulation.ipynb
        03_simulated_outlier_detection.ipynb
        04_preprocessing.ipynb
        05_preprocessed_report.ipynb
        06_model_training.ipynb
        07_rule_based_logic.ipynb
        08_model_comparison.ipynb

👤 AUTHOR

    Geethanya Sri Abirami. M
"# customer-churn-prediction" 
