# Predicting Heart Disease: End-to-End Data Science Project

## 1. Project Context

This project is based on DrivenData's "Machine Learning with a Heart" competition. The goal is to predict the binary target `heart_disease_present`:

- `0`: no heart disease present
- `1`: heart disease present

The local project uses:

- `values.csv`: patient clinical features
- `labels.csv`: target labels
- `description.docx`: competition and feature description

The competition evaluates probability predictions using log loss, so the model should output probabilities rather than only hard 0/1 classes.

## 2. Data Collection

No synthetic data was required because the project folder already contains the training feature and label files. The script joins both files with `patient_id`.

Local dataset summary:

- Feature rows: 180
- Label rows: 180
- Merged rows: 180
- Missing values: 0
- Target distribution: 100 no disease, 80 disease

## 3. Data Cleaning and Error Handling

The script validates the input files before modeling:

- Checks that `values.csv` and `labels.csv` exist.
- Handles empty CSV and CSV parser errors.
- Confirms required columns are present.
- Checks duplicate `patient_id` values.
- Converts numeric fields with `pd.to_numeric(errors="coerce")`.
- Validates domain-coded feature values such as `sex`, `chest_pain_type`, `thal`, and the target.

Common error example:

```python
# Incorrect: patient_id may remain as a feature and leak meaningless ID noise.
X = df.drop(columns=["heart_disease_present"])

# Correct: the model pipeline keeps patient_id out of useful preprocessing.
X = df.drop(columns=["heart_disease_present"])
# The ColumnTransformer only selects clinical feature columns, not patient_id.
```

## 4. Outlier Detection and Removal

Outliers are detected with the 1.5*IQR rule on continuous clinical measurements only:

- `age`
- `resting_blood_pressure`
- `serum_cholesterol_mg_per_dl`
- `max_heart_rate_achieved`
- `oldpeak_eq_st_depression`

Domain-coded categorical/binary features are not treated as statistical outliers because values such as chest pain type or sex are encoded categories, not continuous measurements.

Local result:

- Rows before outlier handling: 180
- IQR outlier rows removed: 11
- Rows after outlier handling: 169

Generated output:

- `outputs/outlier_iqr_rules.csv`
- `outputs/removed_outliers.csv`
- `outputs/outlier_before_after_boxplots.png`

## 5. Exploratory Data Analysis

The script generates descriptive statistics and visual EDA:

- Class distribution plot
- Before/after outlier boxplots
- Correlation heatmap
- Pairplot for selected clinical variables
- Thallium stress test result vs target

Generated output:

- `outputs/raw_descriptive_statistics.csv`
- `outputs/clean_descriptive_statistics.csv`
- `outputs/target_distribution.png`
- `outputs/correlation_heatmap.png`
- `outputs/pairplot_selected_features.png`
- `outputs/thal_vs_target.png`

## 6. Modeling

The script compares three probability-based classifiers:

- Logistic Regression
- Random Forest
- Gradient Boosting

Preprocessing is handled inside a scikit-learn pipeline:

- Median imputation and scaling for numeric features
- Most-frequent imputation and one-hot encoding for `thal`
- Stratified train/test split to preserve class balance

## 7. Results

Holdout results from the generated run:

| Model | Log Loss | ROC AUC | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Random Forest | 0.540 | 0.820 | 0.721 | 0.652 | 0.789 | 0.714 |
| Gradient Boosting | 0.583 | 0.795 | 0.698 | 0.650 | 0.684 | 0.667 |
| Logistic Regression | 0.625 | 0.827 | 0.698 | 0.636 | 0.737 | 0.683 |

Best model by log loss:

- Random Forest

Five-fold cross-validation summary for the best model:

| Metric | Mean | Std |
|---|---:|---:|
| Log Loss | 0.445 | 0.048 |
| ROC AUC | 0.894 | 0.046 |
| Accuracy | 0.798 | 0.054 |
| F1 | 0.770 | 0.049 |

## 8. Interpretation

The Random Forest model performed best on log loss, which is the competition's preferred metric. This means it produced the most reliable probability estimates among the tested models on the holdout split. Recall was stronger than precision, which is useful in a health screening context because missing a potential heart disease case is typically more costly than flagging a patient for further review.

This model should not be used as a medical diagnostic tool by itself. It is a decision-support demonstration that shows how patient clinical measurements can be converted into risk probabilities for further review.

## 9. How to Run

From the project folder:

```bash
python heart_disease_prediction_project.py
```

The script saves all reports, plots, metrics, and patient-level probability predictions under:

```text
outputs/
```

