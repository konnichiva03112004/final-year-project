# CareSight � Modular Description

CareSight is a health screening application that predicts the risk of Diabetes and Hypertension using two trained machine learning models. The project work was done in two environments. Model training and data preparation was done in Google Colab. The web application was built and run in VS Code using Streamlit.

---

## Module 1 � Data Cleaning (Google Colab)

Both datasets were prepared in Google Colab before training.

For the diabetes dataset the raw CSV was loaded and inspected for null values and duplicates. Zero values in columns like Glucose, BloodPressure, SkinThickness, and BMI were replaced with NaN since they are medically invalid. Missing values were imputed using the column median. Class balance was checked on the Outcome column.

Diabetes dataset columns used for training:
- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- BMI
- DiabetesPedigreeFunction
- Age
- Outcome (target label)

For the hypertension dataset the same steps were followed. Categorical columns like Gender, Medical_History, Smoking, and Sporting were label-encoded. Missing numeric values were imputed using median or mean.

Hypertension dataset columns used for training:
- Age
- Gender
- Medical_History
- Smoking
- BMI
- Sporting
- Systolic_BP
- Diastolic_BP
- Hypertension_Tests (target label)

---

## Module 2 � Model Training and Evaluation (Google Colab)

Three algorithms were trained on both datasets and compared against each other.

Algorithms trained:
- Logistic Regression
- Random Forest
- XGBoost

Each model was evaluated using Accuracy, Precision, Recall, and F1 Score. The model with the best combination of these metrics was selected for each disease.

---

## Module 3 � Model Selection and Export

After comparing all three algorithms the best model for each disease was selected and saved using joblib.

For Diabetes, XGBoost gave the best accuracy, precision, and recall. It was saved as dibetes_xgboost_best_model.pkl inside the model_dibetest folder.

For Hypertension, Random Forest gave the best accuracy, precision, and recall. It was saved as best_hypertension_model.pkl inside the model_hypertension folder.

Both pkl files were downloaded from Google Colab and placed into the VS Code project folder.

---

## Module 4 � VS Code Application (Streamlit)

The application was built in VS Code using Streamlit. The main file is app.py. It loads both pkl model files at startup and provides a browser-based UI for patient screening.

**Authentication**
Users register with a username and password. Passwords are stored as SHA-256 hashes. Login validates credentials against the stored hash. The dashboard is only accessible after a successful login.

**Patient Profile**
After login the user fills in shared details including full name, mobile number, address, age, and gender. These are saved in a local SQLite database file called health_app.db and are reused across both prediction forms.

**Diabetes Prediction**
The user enters the following inputs:
- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- BMI
- DiabetesPedigreeFunction
- Age (pre-filled from profile)

The inputs are passed to the XGBoost model. The model returns a probability score which is mapped to a risk band. Below 0.40 is Low Risk, 0.40 to 0.70 is Medium Risk, and above 0.70 is High Risk. The result is shown as a color-coded card.

**Hypertension Prediction**
The user enters the following inputs:
- Age (pre-filled from profile)
- Gender (pre-filled from profile)
- Medical_History
- Smoking
- BMI
- Sporting
- Systolic_BP
- Diastolic_BP

The inputs are passed to the Random Forest model. The same Low, Medium, High risk band logic is applied and the result is shown as a color-coded card.

**Report Export**
After both predictions are done the user can generate a combined health report. The report includes patient name, age, gender, prediction results, risk levels, and probability scores. It can be downloaded as a TXT file or a formatted PDF.

---

## Module 5 � Fingerprint Integration (Planned)

This module is not yet implemented but is planned for a future version. The session state already has placeholder flags for fingerprint readiness.

**Why fingerprint?**
Fingerprint ridge patterns are genetically determined and carry signals related to metabolic and cardiovascular health. The pattern type and ridge count can be used as additional risk indicators alongside the clinical inputs.

- Arch pattern is a genetic signal for diabetes predisposition
- Whorl pattern is a genetic signal for hypertension predisposition
- Loop pattern is neutral with no strong directional signal
- Low ridge count indicates higher diabetes risk
- High ridge count indicates higher hypertension risk

**Planned steps:**

1. The user uploads or captures a fingerprint image in the app.
2. The image is converted to grayscale and enhanced using histogram equalization.
3. Thresholding is applied to generate a binary ridge map.
4. A fixed ROI is selected and ridge count is computed from white-pixel density.
5. Pattern type is detected with simple logic and encoded as Arch=0, Loop=1, Whorl=2.
6. The base model probability is generated using current clinical inputs and `predict_proba`.
7. A disease-specific multiplier is computed from pattern type and ridge count.
8. Final probability is calculated as `base_probability * multiplier`.
9. Multiplier is clamped to 0.95-1.12 and final probability is clamped to 0.0-1.0.

**Important architecture rule (fixed):**

- Existing diabetes and hypertension `.pkl` models remain unchanged.
- No retraining is required for this integration layer.
- No input shape changes are allowed in deployed models.
- Fingerprint signals are applied only as post-processing adjustment.

**Multiplier rules:**

Diabetes adjustment:
- Pattern: Arch +0.05, Loop +0.00, Whorl +0.02
- Ridge count: <30 +0.05, 30-50 +0.00, >50 -0.05

Hypertension adjustment:
- Pattern: Whorl +0.07, Loop +0.00, Arch +0.02
- Ridge count: >50 +0.05, 30-50 +0.00, <30 -0.03

---

*Project: CareSight Diabetes and Hypertension Screening*
