Healthcare Risk Analysis System
Project Overview

Healthcare organizations collect large volumes of patient health records containing vital information such as age, blood pressure, sugar levels, cholesterol levels, and heart rate. Analyzing this data helps identify patients who may be at risk of developing serious health conditions.

This project focuses on performing Exploratory Data Analysis (EDA) on healthcare data and classifying patients into different risk categories based on key health indicators. The system helps healthcare professionals identify high-risk patients and make informed decisions for preventive care.

Objectives
Generate and analyze healthcare patient data.
Perform data preprocessing and validation.
Classify patients into risk levels.
Explore relationships between health indicators.
Visualize patient health trends.
Identify high-risk patients for early intervention.
Dataset Information

The dataset contains 10,000 patient records with the following attributes:

Column Name	Description
Patient_ID	Unique patient identifier
Age	Age of the patient
Gender	Male or Female
Blood_Pressure	Patient blood pressure level
Sugar_Level	Blood sugar level
Cholesterol	Cholesterol level
Heart_Rate	Heart rate per minute
Risk_Level	Classified health risk level
Technologies Used
Python
Google Colab
Pandas
NumPy
Matplotlib
Seaborn
Project Workflow
1. Data Generation

A synthetic healthcare dataset containing 10,000 patient records was generated using NumPy.

2. Data Inspection

The dataset was examined using:

df.info()
df.isnull().sum()
df.describe()

This helped verify:

Data types
Missing values
Statistical summaries
3. Risk Classification

Patients were categorized based on:

Blood Pressure
High Risk Condition: > 140
Sugar Level
High Risk Condition: > 160
Cholesterol
High Risk Condition: > 240

Risk categories:

Score	Risk Level
0 Conditions	Low
1 Condition	Medium
2 or More Conditions	High
Exploratory Data Analysis (EDA)

The following analyses were performed:

Age Distribution Analysis
Distribution of patient ages.
Risk Level Distribution
Number of Low, Medium, and High-risk patients.
Gender vs Risk Analysis
Comparison of risk levels between males and females.
Blood Pressure Analysis
Relationship between age and blood pressure.
Correlation Analysis
Relationships among numerical health indicators.
Visualizations Included
Histogram
Age Distribution
Count Plots
Risk Level Distribution
Gender vs Risk Level
Scatter Plot
Blood Pressure vs Age
Heatmap
Correlation Matrix of Health Variables
Key Findings
Patient Statistics
Total Patients: 10,000
High-Risk Patients: 3,054
High-Risk Percentage: 30.54%
Health Risk Factors

Patients were classified as high-risk primarily due to:

High blood pressure
Elevated sugar levels
High cholesterol levels
Combination of multiple health conditions
Observations
A significant portion of patients fall into the high-risk category.
Blood pressure tends to increase with age.
Cholesterol and sugar levels contribute heavily to risk classification.
Early identification of high-risk patients can support preventive healthcare measures.
Business / Healthcare Insights
Patient Monitoring
Continuously monitor patients with high-risk indicators.
Preventive Healthcare
Encourage lifestyle modifications.
Schedule routine screenings.
Resource Allocation
Prioritize healthcare resources for high-risk groups.
Early Intervention
Provide personalized treatment plans.
Reduce future complications and hospitalization rates.
Project Structure
Healthcare-Risk-Analysis/
│
├── healthcare_analysis.ipynb
├── healthcare_data.csv
├── README.md
├── images/
│   ├── age_distribution.png
│   ├── risk_distribution.png
│   ├── gender_vs_risk.png
│   ├── bp_vs_age.png
│   └── heatmap.png
│
└── requirements.txt
Future Enhancements
Machine Learning Integration
Logistic Regression
Random Forest
Decision Tree
XGBoost
Advanced Risk Prediction
Heart Disease Prediction
Diabetes Risk Prediction
Hypertension Prediction
Dashboard Development
Streamlit Dashboard
Power BI Dashboard
Interactive Healthcare Monitoring System
Real-Time Data Integration
Electronic Health Records (EHR)
Hospital Databases
Wearable Health Devices
Conclusion

The Healthcare Risk Analysis System successfully performs exploratory data analysis on patient health data and classifies individuals into Low, Medium, and High-risk categories. The project demonstrates how healthcare analytics can assist in identifying vulnerable patients, improving preventive care, and supporting data-driven medical decision-making.

<img width="581" height="463" alt="image" src="https://github.com/user-attachments/assets/71bb59bb-cfed-4786-a2c3-527da31a042a" />
<img width="591" height="463" alt="image" src="https://github.com/user-attachments/assets/03e3442d-231b-4514-9b34-66615ca16e17" />
<img width="591" height="463" alt="image" src="https://github.com/user-attachments/assets/2ed30217-8d87-44e9-b020-558b520998f6" />
<img width="582" height="463" alt="image" src="https://github.com/user-attachments/assets/bd641e93-bab6-4ec4-8731-ba78dd211f0b" />
<img width="627" height="541" alt="image" src="https://github.com/user-attachments/assets/f6c57865-452d-4c4e-91c3-f8ce661e93d5" />




