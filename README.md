# Titanic_d

Imputation: For production, fit imputers on training data only (we imputed on full DF for simplicity in many learning notebooks).

Scaling: Always fit scaler on training set and transform test set with that scaler (this notebook follows that).

Outlier removal: Remove outliers on training set only, re-fit scalers on cleaned training set before transforming test.

Feature engineering: Title extraction is a small engineered feature that often helps Titanic models.

Saving: Save cleaned train/test splits so experiments are reproducible.
