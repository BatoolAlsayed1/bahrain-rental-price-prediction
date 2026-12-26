
# Bahrain Rental Price Prediction

## Project Overview
This project is part of the General Assembly Data Science Bootcamp (Project 3). It involves participating in a Kaggle machine learning competition to predict residential rental prices in Bahrain.

## Objective
The objective is to develop and optimize regression models that accurately predict monthly rental prices by minimizing the Mean Absolute Error (MAE).

## Dataset

| Dataset | Number of Records | Columns |
|---|---:|---:|
| Training | 27,763 | 37 |
| Testing | 6,941 | 36 |

The dataset includes:
- Property type and size
- Number of bedrooms and bathrooms
- City and governorate
- Furnishing status and amenities
- Listing and agency information

**Target variable:** `rent`

## Exploratory Data Analysis

Key findings:
- Property size showed the highest numerical correlation with rent (0.63), followed by bathrooms (0.61) and bedrooms (0.54).
- Apartments accounted for approximately 78% of training records.
- The median rental price was 450 BHD.
- Rental prices varied across property types and geographical locations.
- Four features contained 100% missing values in both datasets.

## Data Cleaning and Preprocessing

- Removed completely missing columns.
- Applied missing value imputation.
- Used StandardScaler for numerical features.
- Applied OneHotEncoder to categorical features.
- Used ColumnTransformer and Pipeline to organize preprocessing and model training.

## Feature Engineering

Created interaction features by combining:
- City, property type, and number of bedrooms.
- Area, property type, and number of bedrooms.

These features aim to capture more specific relationships between property characteristics, location, and rental prices.

## Model Development and Evaluation

An 80/20 training-validation split was used with a random state of 42. Multiple regression models and regularization parameters were evaluated using MAE.

| Model | Validation MAE (BHD) |
|---|---:|
| Median Baseline | 263.00 |
| Linear Regression | 121.27 |
| Ridge (alpha = 1) | 120.93 |
| Lasso (alpha = 0.1) | 119.56 |
| ElasticNet (alpha = 0.01) | 125.07 |
| XGBoost | 111.75 |
| LightGBM | **109.27** |

## Results

LightGBM achieved the lowest validation MAE of 109.27 BHD, representing approximately a 58.45% reduction in prediction error compared with the median baseline.

The selected model was retrained using the entire training dataset to generate predictions for the Kaggle test dataset.

## Repository Structure

- `data/` - Competition datasets
- `notebooks/00_baseline.ipynb` - Baseline model development
- `notebooks/01_EDA.ipynb` - Data analysis, preprocessing, feature engineering, and model experimentation
- `submissions/` - Prediction files generated for Kaggle
- `README.md` - Project documentation

## Technologies Used

- Python
- Pandas
- NumPy
- Plotly
- Scikit-learn
- XGBoost
- LightGBM
- Jupyter Notebook
- Git and GitHub

## Conclusion

The experiments demonstrated that ensemble boosting models achieved lower validation errors than the evaluated linear regression models. Further feature engineering, hyperparameter optimization, and error analysis could improve prediction accuracy.

## Author

Batool Alsayed

General Assembly - Data Science Bootcamp
