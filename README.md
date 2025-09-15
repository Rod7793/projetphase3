# Predicting Seasonal Flu Vaccine Uptake Using Logistic Regression
<hr>

## 1. Business Context & Objective
A public health agency aims to optimize its vaccination campaigns for seasonal flu by targeting individuals most likely to accept the vaccine.  
Objective: Build a robust machine learning model to predict vaccine uptake for the seasonal flu vaccine, allowing for more efficient outreach and resource allocation.<br>

## 2. Data Overview
The dataset used for this project consists of the following files:<br>
- *training_set_features.csv*: Contains 36 demographic, behavioral, and attitudinal features for 26,707 individuals.<br>
- *training_set_labels.csv: Binary targets indicating whether each individual accepted the *seasonal vaccine.<br>
- *submission_format.csv*: Specifies the required format for submitting the predictions.<br>

## 3. Methodology
### Reproducible ML Pipeline with sklearn:<br>
- Imputation for missing values: Median for numeric features, mode for categorical features.<br>
- Encoding of categorical variables: OneHotEncoder to handle categorical data.<br>
- Feature scaling: StandardScaler used to normalize numerical features.<br>
- Strict leakage prevention: Ensuring no target information is included in the preprocessing.<br>

### Modeling:
- Baseline Model: Logistic Regression (chosen for its interpretability and effectiveness in this case).<br>
- Advanced Model: Although other models like Random Forest were tested, Logistic Regression was found to perform the best.<br>
- Hyperparameter tuning: Conducted using cross-validation to ensure optimal model performance.<br>

### Evaluation:
- Cross-validation: Stratified 5-fold cross-validation to preserve class distribution.<br>
- Metrics: F1-score, ROC-AUC, Precision, and Recall to evaluate the model’s predictive ability.<br>
- Business Mapping: The model helps quantify how predictions improve the targeting of individuals for vaccination campaigns, thus improving resource allocation.<br>

### Interpretability:
- Feature Importance Analysis (Logistic Regression): Identifying the most influential features that predict vaccine uptake.<br>
- SHAP values: Used to explain individual model predictions, providing transparency and interpretability.<br>

## 4. Recommendations

- Prioritize High-Risk Individuals: Use the predicted probabilities to target individuals most likely to accept the seasonal flu vaccine, ensuring efficient use of resources.<br>
- Adjust Prediction Threshold: Modify the threshold based on available resources, balancing precision and recall to optimize outreach.<br>
- Tailored Communication: Customize messaging based on the key features identified by the model to improve engagement and vaccine acceptance.<br>
- Model Refinement: Continuously improve the model by incorporating additional data and exploring more advanced models to enhance prediction accuracy.<br>
- Monitor Effectiveness: Regularly evaluate the impact of the targeted outreach to refine strategies and ensure successful vaccination campaigns.<br>

## 5. Conclusion
The Logistic Regression model has demonstrated its effectiveness in predicting seasonal vaccine uptake, offering a reliable method for targeting individuals most likely to accept the vaccine. This allows public health agencies to allocate resources more efficiently and improve the success of vaccination campaigns. The use of cross-validation and robust evaluation metrics ensures that the model is reliable and its predictions can be trusted for practical decision-making. Future improvements could include incorporating additional data sources and experimenting with more complex models to refine predictions further.