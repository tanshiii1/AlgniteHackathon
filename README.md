# COVID-19 Hospital Treatment Plan: Length of Stay Prediction

This project builds an end-to-end machine learning pipeline to predict the length of a patient's stay, represented by the `Stay_Days` target variable, in COVID-19 hospital facilities. It includes data preprocessing, baseline model training, advanced gradient boosting evaluation, and feature interpretability.

---

## Dataset Overview

The dataset used is `COVID-19-Hospitals-Treatment-Plan.csv`. The data is split into training and testing sets using an 80/20 split with stratification on the target variable.

The features are categorized as follows:

* **Target Variable:** `Stay_Days`.


* **Numerical Features:** `Available_Extra_Rooms_in_Hospital`, `Patient_Visitors`, and `Admission_Deposit`.


* **Categorical Features:** `Hospital`, `Hospital_type`, `Hospital_city`, `Hospital_region`, `Department`, `Ward_Type`, `Ward_Facility`, `Bed_Grade`, `City_Code_Patient`, `Type_of_Admission`, `Illness_Severity`, and `Age`.



---

## Data Preprocessing Pipeline

The project utilizes `scikit-learn` to build a robust preprocessing pipeline, ensuring all features are appropriately formatted for machine learning models.

* **Data Cleaning:** Rows with missing values in the `Bed_Grade` and `City_Code_Patient` columns are explicitly dropped prior to processing.


* **Numerical Transformer:** Missing numerical values are imputed using the median strategy, followed by standardization using `StandardScaler`.


* **Categorical Transformer:** Missing categorical values are imputed using the most frequent strategy, followed by one-hot encoding with `handle_unknown='ignore'`.


* **Target Encoding:** The target variable `Stay_Days` is transformed into numerical classes (0 to 10) using `LabelEncoder` for compatibility with advanced models.


* **Artifact Export:** The fitted preprocessor object is saved to disk as `preprocessor.joblib` for future inference.



---

## Model Training and Evaluation

Three classification models were trained and evaluated on the processed data. The models were assessed using the Weighted F1-Score metric to account for class imbalances in the length-of-stay categories.

| Model | Weighted F1-Score | Status |
| --- | --- | --- |
| **Logistic Regression** | 0.3610

 | Baseline Model

 |
| **XGBoost Classifier** | 0.3923

 | Evaluated

 |
| **LightGBM Classifier** | 0.3934

 | Best Performing Model

 |

---

## Model Interpretability

To understand the key drivers behind the model's predictions, the project employs **SHAP (SHapley Additive exPlanations)**.

* A `TreeExplainer` is applied to the best-performing LightGBM classifier.


* SHAP values are calculated on a sample of 2,000 processed training instances.


* A SHAP summary bar plot is generated to display the top 15 most important features driving the model's decisions.
