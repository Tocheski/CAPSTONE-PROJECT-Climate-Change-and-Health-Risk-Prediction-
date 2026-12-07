# CAPSTONE-PROJECT-Climate-Change-and-Health-Risk-Prediction- Group 220
#Team Members and Contributions

This project was completed collaboratively by two members of Group 220 as part of a Data Science and Machine Learning capstone project.

The team members shared responsibilities across the project, with each contributing to different stages of the analysis.

### Kingsley Nkemdi Ekechukwu (Ekeeblinks): Data Cleaning and Preparation
- Conducted data cleaning and preprocessing.
- Examined the dataset for missing values, duplicate records and inconsistencies.
- Prepared the dataset for exploratory data analysis and machine learning.

### Tochukwu Ifeanyichukwu Onuigbo (Tocheski): Exploratory Data Analysis, Statistical Analysis and Machine Learning
- Conducted exploratory data analysis (EDA) and data visualisation.
- Investigated the relationship between age groups and climate-sensitivity classification.
- Performed statistical analysis, including the Chi-square test of independence and Cramér's V.
- Conducted feature evaluation and selection.
- Developed, trained and evaluated machine learning models.
- Generated predictions for the independent test dataset.
- Interpreted the results and contributed to project documentation.

# Climate Risk and Health Prediction

## Project Overview

This project explores the application of data science and machine learning techniques to climate-sensitivity classification. It uses demographic, geographical and environmental variables to investigate patterns associated with the classification of individuals as climate-sensitive or not climate-sensitive.

The project involves exploratory data analysis, statistical hypothesis testing, feature evaluation, machine learning model development and prediction on an independent test dataset.

## Project Objectives

- Explore demographic, geographical and environmental characteristics in the dataset.
- Investigate the relationship between age groups and climate-sensitivity classification.
- Identify features that contribute to predicting the existing classification.
- Develop and compare supervised machine learning models.
- Generate predictions for an unlabelled test dataset.

## Dataset Description

The labelled training dataset contains 3,146 records, while the independent test dataset contains 1,030 records.

Key variables include:

- Age
- Gender
- Zone
- Average, maximum and minimum temperature
- Precipitation
- Latitude and longitude
- Climate-sensitivity classification (target variable, training data only)

## Methodology

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Age-group feature engineering
5. Statistical analysis using the Chi-square test and Cramér's V
6. Feature evaluation and selection
7. Random Forest model development
8. Model evaluation using accuracy, precision, recall, F1-score and ROC-AUC
9. Prediction on the independent test dataset

## Key Findings

- Age group showed a statistically significant association with climate-sensitivity classification (χ² = 717.709, p < 0.001).
- Cramér's V was 0.4776, indicating a strong association.
- The Age + Gender model achieved a validation ROC-AUC of 0.8049.
- The final selected Age + Gender + Zone model achieved a validation ROC-AUC of 0.7922.
- The final model classified 588 (57.09%) of the 1,030 test records as climate-sensitive and 442 (42.91%) as not climate-sensitive.

## Limitations

- The original methodology used to generate the climate-sensitivity labels is not yet established.
- All records in the labelled dataset contain recorded death dates.
- Model predictions represent the existing dataset classification and should not be interpreted as validated clinical vulnerability or mortality-risk estimates.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Project Outputs

The project generates predicted climate-sensitivity classifications for the independent test dataset.

Prediction file: `Climate_Sensitivity_Predictions.csv`

## Disclaimer

This project is an exploratory machine learning exercise. The predictions are not clinical diagnoses, validated climate-health vulnerability assessments or mortality-risk estimates.
