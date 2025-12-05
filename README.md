# Supervised Learning Final Project: Predicting Wine Quality (Regression)

In this project, I picked a regression problem from the UCI Machine Learning Repository: the red wine quality dataset.  
Each row represents a Portuguese red wine sample, and the goal is to predict the wine's quality score (an integer rating, usually from 3 to 8) based on its physicochemical properties.

I will treat this as a supervised regression task:

- Input features (X): physicochemical measurements like alcohol, acidity, sugar, etc.
- Target (y): the wine quality score.

The notebook (final.ipynb) is organized as follows:

1. Problem description and data loading
2. EDA and data cleaning
3. Feature preprocessing and transformations
4. Supervised learning models and hyperparameter tuning
5. Results, comparison, and discussion / conclusion

Data (winequality-red.csv) is provided as well.

The idea is to go from raw data, through EDA and cleaning, to several regression models, and end with a reflection on what worked well and what did not.