# Project Workflow

## 1. Project Purpose

This project provides a modern Streamlit user interface for screening diabetes and hypertension using already trained machine learning models.

## 2. Main Workflow

### Step 1: Registration

- A new user opens the app.
- The user creates a username and password.
- The account is stored in the SQLite database.

### Step 2: Login

- The user logs in using the registered username and password.
- The system verifies the password hash from SQLite.

### Step 3: Patient Details Entry

- After login, the app opens the patient registration page.
- The user enters:
  - Full name
  - Mobile number
  - Address
  - Age
  - Gender
- These details are saved in SQLite.

### Step 4: Dashboard Access

- Once the profile is complete, the user enters the main dashboard.
- The dashboard shows guidance and patient summary cards.

### Step 5: Diabetes Screening

- The user opens the diabetes section.
- The app asks for the deployed model inputs:
  - Pregnancies
  - Glucose
  - BloodPressure
  - SkinThickness
  - BMI
  - DiabetesPedigreeFunction
- Age is reused automatically from the saved profile.
- The user clicks **Capture Fingerprint** and the app waits 10 seconds to read latest BMP.
- The app extracts ridge count, pattern type, and ridge density.
- The app runs the XGBoost model and displays:
  - Prediction label
  - Fingerprint-adjusted final probability
  - Low, Medium, or High risk band

### Step 6: Hypertension Screening

- The user opens the hypertension section.
- The app asks for the deployed model inputs:
  - Medical_History
  - Smoking
  - BMI
  - Sporting
  - Systolic_BP
  - Diastolic_BP
- Age and gender are reused automatically from the saved profile.
- The user clicks **Capture Fingerprint** and the app waits 10 seconds to read latest BMP.
- The app extracts ridge count, pattern type, and ridge density.
- The app runs the Random Forest model and displays:
  - Prediction label
  - Fingerprint-adjusted final probability
  - Low, Medium, or High risk band

### Step 7: Health Report Generation

- The user clicks the generate report button.
- The app builds a combined patient report.
- The report includes:
  - Name
  - Mobile number
  - Address
  - Age
  - Gender
  - Username
  - Diabetes result
  - Hypertension result
- The report can be downloaded as:
  - TXT file
  - PDF file

## 3. Data Storage Workflow

- SQLite file name: `health_app.db`
- Table used: `users`
- Authentication and patient profile are stored in the same table for this version of the app.

## 4. Model Workflow

### Diabetes model

- File: `model_dibetest/dibetes_xgboost_best_model.pkl`
- Algorithm: XGBoost classifier

### Hypertension model

- File: `model_hypertension/best_hypertension_model.pkl`
- Algorithm: Random Forest classifier

## 5. Future Workflow Extensions

- Add patient history records
- Add PDF layout improvements with branding
- Add multi-patient management

## 6. Fingerprint Post-Processing Rules (Planned)

The fingerprint module will be integrated as a second-stage adjustment layer.

### Rule A: Existing models remain unchanged

- Do not retrain or replace the current `.pkl` files.
- Do not change diabetes or hypertension model input shape.
- Do not pass fingerprint features directly as model input columns.

### Rule B: Two-stage prediction flow

1. Run base prediction with current clinical inputs using `predict_proba`.
2. Extract fingerprint features from image processing.
3. Calculate disease-specific multiplier.
4. Final probability = base probability × multiplier.
5. Clamp final probability to range 0.0 to 1.0.

### Rule C: Fingerprint feature extraction pipeline

1. Load fingerprint image in grayscale.
2. Apply histogram equalization for enhancement.
3. Apply thresholding to create binary ridge map.
4. Select a fixed region of interest (ROI).
5. Compute ridge count from ROI white-pixel density.
6. Detect pattern type using simple logic:
   - Arch = 0
   - Loop = 1
   - Whorl = 2

### Rule D: Diabetes multiplier logic

- Pattern adjustment:
  - Arch: +0.05
  - Loop: +0.00
  - Whorl: +0.02
- Ridge adjustment:
  - Ridge count < 30: +0.05
  - Ridge count 30 to 50: +0.00
  - Ridge count > 50: -0.05
- Multiplier safety clamp: 0.95 to 1.12.

### Rule E: Hypertension multiplier logic

- Pattern adjustment:
  - Whorl: +0.07
  - Loop: +0.00
  - Arch: +0.02
- Ridge adjustment:
  - Ridge count > 50: +0.05
  - Ridge count 30 to 50: +0.00
  - Ridge count < 30: -0.03
- Multiplier safety clamp: 0.95 to 1.12.

### Rule F: Formula

- `final_probability = clamp(base_probability * multiplier, 0.0, 1.0)`
- This layer is an experimental biometric adjustment on top of existing clinical model output.
