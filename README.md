# House-Prices-Advanced-Regression
House Prices — Feature Engineering + LightGBM Baseline

End-to-end solution for the classic Kaggle competition “House Prices: Advanced Regression Techniques.”  
The pipeline performs EDA-lite, feature engineering, encoding, modeling (with LightGBM baseline)

## What’s inside
- **Feature engineering** inspired by a proven solution script (area/age/ratio composites, quality sums, etc.).
- **Robust preprocessing**: outlier capping, missing-value imputation (`No` for truly absent categories), rare-label handling.
- **Encoding**: Label Encoding for binary cats, One-Hot for multi-class.
- **Model**: LightGBM on log-transformed target; inverse-transformed for submission.
