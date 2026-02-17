# HeartAttackPred

Project Overview

Cardiovascular diseases (CVDs) are a leading cause of mortality in India. This project aims to support clinical decision-making by identifying key predictors of heart disease tailored to the unique demographic and clinical profile of South Asians—often referred to as the "Asian Indian Phenotype".

Key Objectives:

    Identify significant lifestyle and clinical predictors for heart attack risk.

    Develop and evaluate regression models to predict continuous cholesterol levels.

    Build classification models to distinguish between "At Risk" and "No Risk" patients.

Dataset Information

The study uses the Heart Attack Risk and Prediction Dataset in India (sourced from Kaggle), consisting of real clinical records.

    Records: ~10,000 

    Target Variables:

        Heart_Attack_Risk: Binary classification (At Risk / No Risk).

        Cholesterol_Level: Continuous numerical value in mg/dL.

    Key Predictors: Age, Gender, Smoking Status, Diet, Physical Activity, BMI (Obesity), Diabetes, Hypertension, Systolic/Diastolic BP, and Stress Level.

Methodology
1. Exploratory Data Analysis (EDA)

    Distributions: Cholesterol levels followed an approximately normal distribution (range: 150–300 mg/dL), concentrated in the borderline-high range.

    Correlation: A heatmap revealed weak linear relationships among numerical predictors (all ∣r∣<0.03), indicating high complexity and non-linear interactions in the data.

    Categorical Trends: Patients with chronic conditions (diabetes, hypertension) showed a higher proportion of "At Risk" labels.

2. Inferential Statistics

    Hypothesis Testing: Conducted two-sample t-tests and Chi-Square tests at α=0.05.

    Unexpected Findings: Surprisingly, traditional risk factors like smoking, diabetes, and even age did not show statistically significant associations with heart attack risk in this specific dataset, suggesting potential data quality limitations.

3. Model Building & Evaluation
Regression (Cholesterol Prediction)

The following models were implemented to predict continuous cholesterol levels:

    Linear Regression: Initial R-squared of 0.002.

    Box-Cox Transformation: Improved residual stability with λ=0.7.

    Random Forest & KNN: Used for capturing non-linear patterns.

    Polynomial Regression (Best Model): A 4th-degree polynomial model achieved the best fit (R2=0.0058), significantly outperforming the simple linear model.

Classification (Heart Attack Risk)

Binary classification was performed to predict risk categories:

    Logistic Regression: Achieved 69.93% accuracy but suffered from zero specificity (predicted everyone as "At Risk").

    XGBoost & Random Forest: Explored for higher performance.

    Quadratic Discriminant Analysis (QDA) (Best Model): Provided the highest AUC of 0.5174, effectively handling complex decision boundaries.

Key Findings

    Model Performance: While models were statistically significant, they exhibited low predictive power (low R-squared and AUC near 0.52), indicating that the available predictors did not reliably distinguish risk groups in this dataset.

    Data Quality: The project highlights the critical importance of data quality in clinical machine learning. The lack of expected correlations suggests a need for more nuanced genetic and longitudinal markers.

    Asian Indian Phenotype: The analysis reinforces that traditional Western risk indicators (like BMI) may be less effective for the Indian population compared to metabolic markers like triglycerides.

Technologies Used

    Language: R

    Libraries: caret, xgboost, randomForest, MASS (for QDA/LDA).
