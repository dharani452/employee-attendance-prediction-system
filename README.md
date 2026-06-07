# Employee Attendance Prediction System

## Overview
This project is a Machine Learning-based Employee Attendance Prediction System developed as part of my Bachelor of Computer Applications (BCA) project.

The system predicts whether an employee is likely to be Present or Absent on a given day based on historical attendance information. A Streamlit web application is used to provide an easy-to-use interface for prediction.

## Features
- Employee attendance prediction using Machine Learning
- Interactive Streamlit web application
- Attendance probability prediction
- User-friendly interface
- Data preprocessing and feature engineering
- Model evaluation using various performance metrics

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Matplotlib
- Joblib

## Machine Learning Model
The project uses a Random Forest Classifier for attendance prediction.

### Input Features
- Previous Day Attendance
- Total Workdays
- Total Attended Days

### Output
- Predicted Attendance Status (Present/Absent)
- Prediction Probability

## Project Structure
├── app.py
├── notebook.ipynb
├── attendance_mode.pkl
├── attendance_model.pkl
├── README.md
└── dashboard.pbix
Dataset

The dataset used for training the model is not included in this repository due to privacy and file size considerations.

You may use your own employee attendance dataset with similar columns:

Employee Code
Employee Name
Department
Attendance Status
Date
Workdays Information
Model Training Process
Data Collection
Data Cleaning and Preprocessing
Feature Engineering
Model Training using Random Forest
Model Evaluation
Deployment using Streamlit
Dashboard

A Power BI dashboard is included for attendance data visualization and analysis.
