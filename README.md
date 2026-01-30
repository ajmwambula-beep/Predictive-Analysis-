# Employee Absenteeism – Predictive Analytics

## Overview
This project applies predictive analytics to model and predict high employee absenteeism using historical attendance data. The objective is to identify employees at risk of excessive absenteeism to support proactive workforce management.

## Dataset
The dataset contains employee absence records with demographic, work-related, lifestyle, logistical, and temporal variables. Absenteeism hours are transformed into a binary target representing high absenteeism risk.

## Predictive Task
- Problem type: Binary classification  
- Target variable: High absenteeism (1 = High risk, 0 = Normal)

## Methodology
The analysis follows a CRISP-DM–aligned workflow including data exploration, preprocessing, feature engineering, model training, and evaluation. Feature selection is guided by an issue tree that links business drivers to measurable variables.

## Model
- Algorithm: Logistic Regression  
- Class imbalance handled using class weighting  
- Model performance evaluated using accuracy, precision, recall, F1-score, and confusion matrix

## Repository Contents
- `Predictive.ipynb` – Python notebook with full analysis and model implementation  
- `Absenteeism_Predictive_Documentation_Clean_Aligned.pdf` – Detailed documentation and issue tree analysis  

## Tools
Python, pandas, scikit-learn, Jupyter Notebook

## Author
Jonas Mwambula
