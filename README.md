# Subseasonal Prediction of Tropical OLR Anomalies Using Ridge Regression

## 1. Project Overview

This is a self-directed learning project designed to help me gain hands-on experience with the machine learning workflow, including data preprocessing, feature engineering, model training, hyperparameter tuning, and forecast evaluation.

As a practical application, I developed ridge regression models to explore the subseasonal predictability of tropical outgoing longwave radiation (OLR) anomalies using historical tropical convection and atmospheric circulation anomalies as predictors.

---

## 2. Data and Predictors

- **Data:** Daily OLR and ERA5 zonal wind (U850 and U200) data from 1979 to 2025.
- **Regions:** Indian Ocean, Maritime Continent, and Western Pacific.
- **Preprocessing:** Daily anomalies are calculated relative to the climatology of the training period.
- **Predictors:** OLR, U850, and U200 anomalies from the preceding 30 days.
- **Prediction targets:** Regional OLR anomalies at lead times of 5, 10, 15, 20, 25, and 30 days.

---

## 3. Machine Learning Framework

Ridge regression is used to predict regional OLR anomalies. The predictors are standardized using the statistics of the training dataset.

### Dataset Splitting

The dataset is chronologically divided into three subsets:

| Dataset | Period | Purpose |
| --- | --- | --- |
| Training | 1979–2010 | Model training |
| Validation | 2011–2016 | Hyperparameter tuning |
| Testing | 2017–2025 | Model evaluation |

### Hyperparameter Tuning

For each target region and forecast lead time, five candidate values of the regularization parameter are tested:

`alpha = [0.1, 1, 10, 100, 1000]`

The optimal alpha is selected by maximizing the correlation between predicted and observed OLR anomalies over the validation period.

### Model Evaluation

The selected models are evaluated on the testing dataset using root mean square error (RMSE).

Two reference forecasts are used:

- **Climatology:** Future OLR anomalies are assumed to be zero.
- **Persistence:** Future OLR anomalies are assumed to remain equal to their values at the initialization time.

---

## 4. Preliminary Results

- Ridge regression generally achieves lower RMSE than both climatology and persistence forecasts.
- The predictive skill over the Indian Ocean decreases with increasing forecast lead time, approaching that of climatology.
- Over the Maritime Continent and Western Pacific, ridge regression retains predictive skill at a lead time of 30 days, reducing RMSE by approximately 10–11% relative to climatology.

These preliminary results illustrate the potential of a simple machine learning approach for subseasonal prediction of tropical OLR anomalies.

---

## 5. Future Directions

- Explore nonlinear machine learning models, such as multilayer perceptrons (MLPs).
- Incorporate spatially resolved atmospheric fields as predictors.
- Investigate the relative contributions of different atmospheric predictors to subseasonal predictability.

---

## 6. Repository Information and Limitations

The Jupyter Notebook contains the data preprocessing, model training, hyperparameter tuning, forecast evaluation, and visualization procedures.

The original input datasets are not included in this repository. The saved outputs are retained from previous experiments and have not been recomputed following the recent code cleanup.

This is an exploratory learning project rather than a fully validated operational forecasting system. Calendar handling and temporal boundaries between the training, validation, and testing periods require further refinement.
