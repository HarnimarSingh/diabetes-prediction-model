# Diabetes Prediction Model

## Overview
This project implements a machine learning model to predict diabetes using the Support Vector Machine (SVM) algorithm. The model is trained on the Pima Indians Diabetes Dataset and can classify whether a person is diabetic or not based on various health metrics.

## Dataset
The dataset used is `diabetes.csv`, which contains the following features:
- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age
- Outcome (0: Non-diabetic, 1: Diabetic)

## Requirements
- Python 3.x
- Libraries:
  - numpy
  - pandas
  - scikit-learn

Install the required libraries using pip:
```
pip install numpy pandas scikit-learn
```

## Usage
1. Ensure the `diabetes.csv` file is in the same directory as the script.
2. Run the Python script:
   ```
   python "diabetes prediction"
   ```
   Note: The script has a hardcoded path to the CSV file. You may need to update the path in the code.

## Model Details
- **Algorithm**: Support Vector Machine (SVM) with linear kernel
- **Preprocessing**: Data standardization using StandardScaler
- **Train-Test Split**: 80% training, 20% testing with stratification

## Results
The model achieves the following accuracies:
- Training Data Accuracy: ~78.66%
- Test Data Accuracy: ~77.27%

## Prediction Example
The script includes an example prediction for input data: (4,110,92,0,0,37.6,0.191,30)
- Output: Prediction result (Diabetic or Non-diabetic)

## Notes
- This is a basic implementation for educational purposes.
- For production use, consider hyperparameter tuning, cross-validation, and more robust error handling.
- The dataset path is hardcoded; modify as needed for your environment.

## License
This project is for educational purposes only.