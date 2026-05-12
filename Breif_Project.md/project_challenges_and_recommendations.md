# PRCP-1016 Heart Disease Prediction: Submission Summary

## Best Model
The best model is selected by lowest holdout log loss in the notebook model comparison table.

## Business Use
The model supports early screening by assigning each patient a probability of heart disease risk.

## Hospital Recommendations
- Use high-risk predictions for early follow-up and clinical review.
- Prefer a recall-focused threshold when the hospital wants to reduce missed cases.
- Use the model as decision support, not as a standalone diagnosis.

## Key Challenges and Techniques
- Split feature/label files were joined using patient_id.
- Outliers were handled with IQR on continuous features only.
- Mixed data types were processed with a scikit-learn ColumnTransformer.
- Small dataset risk was reduced using stratified split and cross-validation.
