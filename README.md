# Titanic Survival Analysis

## Overview
This project analyzes the Titanic dataset to predict passenger survival using machine learning techniques. The analysis includes exploratory data analysis (EDA), data preprocessing, feature engineering, and model building with Random Forest classification.

## Dataset
The dataset used in this analysis is from the [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic/data).

### Files:
- `train.csv`: Training dataset with passenger information and survival labels


### Key Features:
- **PassengerId**: Unique identifier
- **Survived**: Survival status (0 = No, 1 = Yes) - Target variable
- **Pclass**: Ticket class (1 = 1st, 2 = 2nd, 3 = 3rd)
- **Name**: Passenger name
- **Sex**: Gender
- **Age**: Age in years
- **SibSp**: Number of siblings/spouses aboard
- **Parch**: Number of parents/children aboard
- **Ticket**: Ticket number
- **Fare**: Passenger fare
- **Cabin**: Cabin number
- **Embarked**: Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)

## Requirements
To run this notebook, you'll need the following Python packages:
- pandas
- numpy
- matplotlib
- seaborn
- plotly
- scikit-learn

## How to Run the Notebook

Run the cells sequentially to execute the analysis

## Analysis Overview
The notebook covers:
- Data loading and exploration
- Handling missing values
- Feature engineering (e.g., FamilySize, AgeGroup)
- Data visualization with matplotlib, seaborn, and plotly
- Correlation analysis
- Model training with Random Forest
- Feature importance analysis
- Model evaluation with classification metrics

## Key Findings
- Gender was the strongest predictor of survival
- First-class passengers had significantly higher survival rates
- Children had the highest survival rates among age groups
- Feature selection improved model performance

## Model Performance
- **First Model (All Features)**: 76% accuracy
- **Second Model (Feature Selection)**: 79% accuracy

