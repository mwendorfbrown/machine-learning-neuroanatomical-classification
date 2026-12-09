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

## References
* Gold, C.E. (2018) Exploring the resting state neural activity of monolinguals and late and early bilinguals. Master’s thesis. Brigham Young University. Available at: https://scholarsarchive.byu.edu/cgi/viewcontent.cgi?article=7671&context=etd (Accessed: 9 December 2026).
* OpenNeuroDerivatives (no date) ‘ds001747-fmriprep’. GitHub. Available at: https://github.com/OpenNeuroDerivatives/ds001747-fmriprep (Accessed: 9 December 2026).
