# Neuroanatomical Variation & Language Background Machine Learning Classification

## Summary
* Performed comparative machine-learning classification to assess neuroanatomical variation between participant groups categorised by language background.
* Extracted structural radiomic features from targeted brain regions for analysis.
* Reduced the high dimensionality of the resulting data using a pipeline that included statistical and algorithmic feature-selection strategies.
* Trained multiple classification models, compared their predictive performance across language groups, and used model explainability methods (`SHAP`) to interpret each algorithm's predictions.
* Contextualised the findings within the existing literature, contributing a novel radiomics-driven machine learning approach to the field of neurolinguistics.

## Tools and Methods
* **Programming Language:** Python
* **Neuroimaging & Radiomics:** `PyRadiomics`, `FreeSurfer`, `fMRIPrep`, `nilearn`, `nibabel`
* **Machine Learning and Data Analysis:** `scikit-learn`, `pandas`, `SciPy`, `matplotlib`, `seaborn` 
* **Feature Selection & Explainability:** `LASSO`, `Boruta`, `SHAP`

## Repository Contents 
* All notebooks have their outputs saved.
* `Demographic_Analysis.ipynb`: Statistical analysis of the cohort using the OpenNeuro `participants.tsv` file.
* `Logistic_Regression_Binary.ipynb`: Binary logistic regression analysis and explainability.
* `Logistic_Regression_Multiclass.ipynb`: Multiclass logistic regression analysis and explainability.
* `Random_Forest_Binary.ipynb`: Binary random forest analysis and explainability.
* `Random_Forest_Multiclass.ipynb`: Multiclass random forest analysis and explainability.

## Data Availability
Structural neuroimaging data sourced from OpenNeuro at https://openneuro.org/datasets/ds001747/versions/1.1.0.