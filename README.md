# Python and Machine Learning Assignment

## Problem Statement
In this assignment, I created a machine learning model to predict student exam marks. 
The goal is to understand how study hours, attendance, and previous performance affect final exam score.

## Dataset Description
I created my own dataset using Pandas DataFrame with more than 15 rows.  
The input features are:
- Hours Studied
- Attendance Percentage
- Previous Score  

The target variable is Exam Score.

## Model Used
I used Linear Regression from sklearn library.  
First, I split the dataset into training and testing data.  
Then I trained the model using training data.

## Results
After testing the model, I calculated MAE and R2 score.  
The MAE value was around (write your value here).  
The R2 score was around (write your value here), which shows the model predicts well.

## Feature Experiment
I removed one feature and trained the model again.  
The performance slightly reduced.  
Then I added a new meaningful feature and retrained the model.  
From this, I understood that Previous Score plays an important role.

## Overfitting Check
When I trained the model on the full dataset without splitting, the R2 score was higher.  
This shows that without proper train-test split, the model may overfit.

## Conclusion
From this assignment, I learned how to create a dataset, explore data, visualize it, and train a Linear Regression model.  
This project helped me understand how machine learning works practically.
