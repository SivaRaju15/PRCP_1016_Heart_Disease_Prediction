# Heart Disease Prediction Using Machine Learning

This project predicts whether a patient is likely to have heart disease using clinical and cardiovascular health features. The goal is to support early detection of heart disease and help healthcare professionals identify high-risk patients for further medical review.

## Project Overview

Heart disease is one of the leading causes of death worldwide. Early prediction can help hospitals and healthcare providers take preventive action, reduce life-threatening risks, and improve patient outcomes.

This project performs complete data analysis, preprocessing, outlier handling, feature selection, machine learning model building, model comparison, and final healthcare recommendations.

## Project Details

- Project ID: `PRCP-1016-HeartDieseasePred`
- Domain: Healthcare
- Problem Type: Binary Classification
- Target Variable: `heart_disease_present`

Target classes:

```text
0 = No heart disease present
1 = Heart disease present
```

## Files

- `HeartDieseasePred.ipynb` - complete Jupyter notebook
- `values.csv` - patient health feature data
- `labels.csv` - target labels
- `description.docx` - project/dataset description
- `README.md` - project documentation

## Dataset Summary

The dataset contains patient-level medical records. The `patient_id` column is a unique identifier and is removed before model training.

Main features include:

- `age`
- `sex`
- `chest_pain_type`
- `resting_blood_pressure`
- `serum_cholesterol_mg_per_dl`
- `fasting_blood_sugar_gt_120_mg_per_dl`
- `resting_ekg_results`
- `max_heart_rate_achieved`
- `exercise_induced_angina`
- `oldpeak_eq_st_depression`
- `slope_of_peak_exercise_st_segment`
- `num_major_vessels`
- `thal`

Dataset checks:

- Missing values: `0`
- Duplicate patient IDs: `0`
- Target classes are reasonably balanced
- Outliers were detected and handled using the IQR method

## Project Workflow

1. Import required libraries
2. Load `values.csv` and `labels.csv`
3. Merge datasets using `patient_id`
4. Validate dataset structure
5. Check missing values and duplicate records
6. Perform descriptive statistics
7. Analyze target variable distribution
8. Detect and remove outliers using IQR
9. Perform exploratory data analysis
10. Analyze categorical and numerical features
11. Perform correlation analysis
12. Apply one-hot encoding for categorical variables
13. Perform feature selection using `SelectKBest`
14. Split data into train and test sets using stratification
15. Train multiple machine learning models
16. Apply cross-validation
17. Tune model hyperparameters using `GridSearchCV`
18. Evaluate models using multiple metrics
19. Compare model performance
20. Select the best model for healthcare screening
21. Provide hospital recommendations and final conclusion

## Outlier Handling

Outlier detection was performed using the IQR method on continuous clinical features:

- `age`
- `resting_blood_pressure`
- `serum_cholesterol_mg_per_dl`
- `max_heart_rate_achieved`
- `oldpeak_eq_st_depression`

Outlier summary:

```text
Rows before outlier treatment: 180
Rows removed as outliers: 11
Rows after outlier treatment: 169
```

Categorical and binary encoded features were not treated as statistical outliers because their values represent categories, not continuous measurements.

## Models Used

The following classification models were trained and compared:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Support Vector Machine
- Gradient Boosting Classifier

## Evaluation Metrics

Models were evaluated using:

- Accuracy
- ROC AUC
- Precision
- Recall
- F1 Score
- Log Loss
- Confusion Matrix
- Cross-validation AUC

## Model Performance

| Model | Accuracy | AUC | F1 Score | Precision | Recall | Log Loss | CV AUC |
|---|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7647 | 0.8421 | 0.7500 | 0.7059 | 0.8000 | 0.5351 | 0.9017 |
| Decision Tree | 0.7353 | 0.8053 | 0.7273 | 0.6667 | 0.8000 | 1.5380 | 0.8222 |
| Random Forest | 0.7647 | 0.8491 | 0.7647 | 0.6842 | 0.8667 | 0.4632 | 0.8927 |
| SVM | 0.7353 | 0.8211 | 0.7097 | 0.6875 | 0.7333 | 0.5223 | 0.9029 |
| Gradient Boosting | 0.7353 | 0.8351 | 0.7097 | 0.6875 | 0.7333 | 0.5959 | 0.8426 |

## Best Model

The best model for healthcare screening is:

```text
Random Forest Classifier
```

Reason:

- Highest recall among tested models
- Lowest log loss
- Strong ROC AUC score
- Good balance between accuracy and F1 score
- Better suited for healthcare screening because reducing false negatives is important

In heart disease prediction, recall is very important because missing a patient with possible heart disease can be dangerous.

## Key Insights

- `thal` is an important categorical feature related to heart disease risk.
- `oldpeak_eq_st_depression` is strongly associated with heart disease.
- `exercise_induced_angina` is an important indicator of heart disease risk.
- `max_heart_rate_achieved` helps distinguish between lower-risk and higher-risk patients.
- `num_major_vessels` contributes significantly to prediction.
- Ensemble models performed better than simpler models for this dataset.

## Important Features

Important selected features include:

- `chest_pain_type`
- `num_major_vessels`
- `oldpeak_eq_st_depression`
- `sex`
- `max_heart_rate_achieved`
- `exercise_induced_angina`
- `thal_normal`
- `thal_reversible_defect`

## Hospital Recommendations

- Use the model as an early screening support tool.
- Prioritize high-risk patients for ECG review, stress testing, or cardiologist consultation.
- Give special attention to patients with exercise-induced angina, abnormal thallium test results, high ST depression, and reduced maximum heart rate.
- Use a recall-focused threshold to reduce missed heart disease cases.
- Retrain the model when more hospital patient data becomes available.
- Use the prediction system as decision support, not as a replacement for doctors.

## Challenges Faced

- Merging feature and label files using `patient_id`
- Handling a small dataset
- Detecting and removing clinical outliers
- Encoding categorical medical variables
- Preventing data leakage during feature selection
- Choosing the right evaluation metrics for healthcare prediction
- Balancing accuracy with recall to reduce missed cases
- Comparing multiple models fairly using cross-validation

## Techniques Used

- Data validation
- Missing-value checking
- IQR-based outlier detection
- One-hot encoding
- Feature selection using `SelectKBest`
- Stratified train-test split
- Standard scaling
- Machine learning classification models
- GridSearchCV hyperparameter tuning
- Cross-validation
- Confusion matrix analysis
- Model comparison using multiple metrics

## How to Run

1. Clone or download this repository.
2. Keep the dataset files in the correct folder.
3. Open `HeartDieseasePred.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
4. Run all notebook cells from top to bottom.

## Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Project Structure

```text
PRCP_1016_Heart_Disease_Prediction/
├── DATA/
│   ├── values.csv
│   └── labels.csv
├── Docx/
│   └── description.docx
├── Notebook/
│   └── HeartDieseasePred.ipynb
├── Images/
│   └── generated plots
├── Datasets_CSV/
│   └── generated reports and metrics
└── README.md
```

## Final Conclusion

This project successfully builds a machine learning pipeline for predicting heart disease using patient clinical data. The dataset was cleaned, validated, analyzed, and modeled using multiple classification algorithms.

Random Forest was selected as the best production model because it achieved strong recall and the lowest log loss. The project can help hospitals identify high-risk patients earlier and support preventive healthcare decisions.

This model should be used only as a clinical decision-support tool and not as a replacement for professional medical diagnosis.
