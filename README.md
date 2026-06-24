# M505 AI Impact on Students Project

This repository contains my individual project for the **M505 Introduction to AI and Machine Learning** module.

The project uses a student dataset related to Generative AI usage, study habits, GPA, anxiety, and burnout risk. The main aim was to build a complete machine learning workflow using Python and scikit-learn.

## Project Overview

The dataset looks at how students use AI tools and how this may relate to their academic performance and wellbeing.

In this project, I worked on two supervised machine learning tasks:

* **Regression:** predicting `Post_Semester_GPA`
* **Classification:** predicting `Burnout_Risk_Level`

The regression task was treated as the main task because the models performed much better for GPA prediction compared to burnout classification.

## Files in this Repository

* `FinalProject_AIonStudents.ipynb`
  Main Jupyter Notebook containing the full project workflow.

* `ai_student_impact_dataset (1).csv`
  Dataset used for the project.

## Main Steps Covered

The notebook includes:

* Data loading and basic understanding
* Exploratory data analysis
* Data cleaning and feature engineering
* Data engineering comparison
* Model training
* Hyperparameter tuning
* Final evaluation
* Visualisations and discussion
* Conclusion and future improvements

## Models Used

For the regression task, I compared:

* Linear Regression
* Random Forest Regressor
* Extra Trees Regressor

For the classification task, I compared:

* Logistic Regression
* Random Forest Classifier

The final tuned model for regression was an **Extra Trees Regressor**, which gave the best performance for predicting GPA.

The final classification model was **Logistic Regression**, which performed better than the other classification model, but the overall classification score was still moderate.

## Key Findings

The regression models performed much better than the classification models. This suggests that `Post_Semester_GPA` was easier to predict using the available features.

One reason for this is that academic features such as `Pre_Semester_GPA` had a strong relationship with the final GPA. Burnout risk was harder to predict because the classes seemed to overlap more, and the available features may not fully capture real student wellbeing.

## Tools and Libraries Used

* Python
* pandas
* NumPy
* matplotlib
* scikit-learn
* Jupyter Notebook

## Dataset Source

The dataset was taken from Kaggle:

AI Impact on Students
https://www.kaggle.com/datasets/laveshjadon/ai-impact-on-students

## Note

This project was created as part of my coursework for the M505 module. The main focus was not just getting the highest score, but showing a full machine learning pipeline from data understanding to model evaluation.
