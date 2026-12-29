# Customer Churn Prediction Using Artificial Neural Networks (ANN)

## Project Overview

Customer Churn Prediction is a Machine Learning application that predicts whether a bank customer is likely to leave the bank based on customer attributes such as credit score, age, gender, geography, account balance, tenure, number of products, credit card ownership, active membership, and estimated salary.

The project uses an **Artificial Neural Network (ANN)** built with TensorFlow and Keras to identify patterns in historical customer data and estimate the probability of customer churn.

A Streamlit web application provides an interactive interface where users can enter customer details and receive real-time churn predictions.

## Technologies Used

- **Python:** Core programming language.
- **TensorFlow / Keras:** Building and deploying the Artificial Neural Network.
- **Scikit-learn:** Data preprocessing, Label Encoding, One-Hot Encoding, and Standard Scaling.
- **Pandas:** Data manipulation and feature preparation.
- **NumPy:** Numerical operations.
- **Streamlit:** Interactive web application.
- **Pickle:** Saving and loading trained preprocessing objects.

## Key Features

1. Customer information input through an interactive Streamlit interface.
2. Categorical feature encoding using LabelEncoder and OneHotEncoder.
3. Numerical feature standardization using StandardScaler.
4. Churn prediction using a pre-trained ANN model.
5. Churn probability estimation.
6. Classification of customers into likely-to-churn and unlikely-to-churn categories based on a prediction threshold of 0.5.

## Machine Learning Workflow

1. Load the trained ANN model.
2. Load the saved encoders and scaler.
3. Collect customer information through Streamlit.
4. Transform categorical variables into numerical features.
5. Scale input features using the training scaler.
6. Pass processed features to the trained neural network.
7. Generate churn probability and display the prediction.

## Project Objective

The primary objective is to demonstrate how Deep Learning models can be deployed as interactive applications to support customer retention strategies. By identifying customers who may be at risk of leaving, banking institutions can investigate potential issues and develop targeted retention initiatives.

## Application Outcome

The application provides a predicted churn probability and a classification indicating whether a customer is likely to churn.

## Demo

Link: https://ann-classification-churn-dzvwwlvyujeapppphguaqt6a.streamlit.app/

**
