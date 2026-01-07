# Python-Heart_Disease_EDA_Project
Introduction

This project involves Exploratory Data Analysis (EDA) on a comprehensive Heart Disease Clinical Dataset containing 334 patient records and 49 medical attributes. The dataset includes demographic information, symptoms, clinical measurements, diagnostic test results, medical history, and final treatment details.

The primary objective of this EDA is to understand patterns, detect anomalies, explore relationships between clinical features, and identify key indicators associated with heart disease diagnosis. By analyzing variables such as chest pain, blood pressure, cholesterol levels, ECG findings, imaging results, previous illnesses, and treatments, this EDA aims to uncover meaningful medical insights that support decision-making, risk prediction, and patient profiling.


Objective of the Project

To analyze clinical, demographic, and diagnostic data of patients to identify key patterns, risk factors, and relationships associated with heart disease, enabling data-driven insights for early detection and improved medical decision-making.

 Problem Statement

Heart disease remains one of the leading causes of morbidity and mortality worldwide. Healthcare providers often struggle to detect heart disease early due to complex interactions between symptoms, medical history, and diagnostic test results.
This dataset contains 49 features related to patient demographics, symptoms, vitals, test outcomes, and diagnoses.
The goal is to perform detailed Exploratory Data Analysis (EDA) to:

Understand the distribution of medical features

Identify important factors associated with heart disease

Detect outliers, missing values, and inconsistencies

Explore relationships between symptoms, test results, and final diagnosis

Support future predictive modeling or clinical decision support

 Conclusion (Based on EDA Findings)

The dataset provides rich clinical information that helps identify patterns related to heart disease.

Several symptoms—such as chest pain, shortness of breath, fatigue, and abnormal vitals—show clear association with heart disease cases.

Diagnostic tests like ECG, echocardiogram, cardiac CT, and blood culture provide strong signals for disease classification.

Some attributes contain outliers (e.g., blood pressure, heart rate), indicating potential severe conditions or measurement variations.

There is noticeable variation between age groups and gender in the manifestation of symptoms.

The EDA highlights the most influential features that can be used for building predictive models or supporting medical decisions.

 Full EDA Summary (Clear & Professional)

Below is a structured summary you can directly use in your project or report:

1. Data Understanding

Dataset contains 334 patient records and 49 medical features.

Features include demographics, symptoms, vitals, imaging results, lab tests, medical history, and treatment details.

2. Data Cleaning

Handled missing values and standardized inconsistent entries.

Cleaned categorical fields such as symptoms, tests, and diagnoses.

Renamed long or unclear column names for easier analysis.

3. Descriptive Statistics

Age ranged mostly between 40–75, indicating a middle-aged to elderly population.

Common symptoms included chest pain, shortness of breath, and fatigue.

Blood pressure exhibited notable variation, revealing hypertensive patients.

4. Univariate Analysis

Frequency plots showed that heart disease–related symptoms were common across the dataset.

Many test outcomes (ECG, echocardiogram) had binary distributions indicating presence/absence of abnormal findings.

5. Bivariate Analysis

Chest pain, fatigue, abnormal ECG, and high systolic pressure showed strong correlation with the diagnosis.

Patients with a history of smoking or high cholesterol displayed higher disease rates.

Gender-based comparison revealed slight differences in symptom patterns.

6. Multivariate Analysis

Heatmap revealed important relationships between major vitals, symptoms, and diagnosis.

Combined factors such as age + chest pain + ECG abnormalities significantly indicated higher risk.

Some medical measurements appeared interdependent (BP, heart rate).

7. Outlier Detection

Outliers were detected in:

Systolic/diastolic blood pressure

Heart rate

Cholesterol levels

These represent critical cases requiring clinical attention rather than errors.

8. Imbalance Analysis

The diagnosis classes may be uneven, showing a mild to moderate class imbalance.

This is important for future ML modeling.

9. Key Insights

Symptoms + diagnostic test outputs were the strongest predictors of heart disease.

Previous illnesses (cardiomyopathy, pulmonary diseases) strongly affected patient outcomes.

Multi-test confirmation (ECG + Echo + CT) increased accuracy for identifying heart disease.
