# Phishing URL Detection Project

**Instruction Manual (Competition-Based Evaluation)**

| | |
|---|---|
| **Faculty** | Dr. Jilan Samiuddin |
| **Teaching Assistant** | Susree Sumaiya |
| **Course** | CSE 445 (Machine Learning), Section 3 |
| **Semester** | Fall 2026 |
| **Date** | Date of release |

## Abstract

In this competition-based project, students will develop an end-to-end machine learning pipeline using a tabular dataset to classify website URLs as legitimate (label = 1) or phishing (label = 0). Submissions will be ranked based on their F1-score with higher scores indicating better performance. Final grades will be evaluated on the submission notebook (60 marks) and a written report (40 marks).

## 1 Project Overview

You are provided with a tabular dataset containing website URLs along with their domain and webpage features. The goal is to construct, evaluate, and compare at least three distinct machine learning models to predict the binary target label:

- **Target:** `label` (1 = Legitimate, 0 = Phishing)

Phishing is one of the most common ways attackers steal login credentials, personal data, and money by using fake websites that imitate banks, payment services, and other trusted brands. It can lead to financial fraud and identity theft. So, detecting malicious URLs early protects both individuals and institutions. Machine learning is a good fit because attackers constantly create new websites. A trained model can learn patterns from URL and page features and flag phishing sites automatically.

### 1.1 Dataset Description

The dataset used in this project is the **PhiUSIIL Phishing URL Dataset** [1]. It contains 235,795 URLs described by 56 columns, including the target `label`. The columns fall into the following groups:

| Group | Example columns |
|---|---|
| Identifier / text columns | `FILENAME`, `URL`, `Domain`, `TLD`, `Title` |
| URL structure | `URLLength`, `DomainLength`, `IsDomainIP`, `TLDLength`, `NoOfSubDomain`, `IsHTTPS` |
| Character-level URL statistics | `NoOfLettersInURL`, `LetterRatioInURL`, `NoOfDegitsInURL`, `DegitRatioInURL`, `SpacialCharRatioInURL`, `HasObfuscation` |
| Similarity / probability scores | `URLSimilarityIndex`, `CharContinuationRate`, `TLDLegitimateProb`, `URLCharProb` |
| Page content | `LineOfCode`, `HasTitle`, `HasFavicon`, `HasDescription`, `NoOfImage`, `NoOfCSS`, `NoOfJS`, `HasCopyrightInfo` |
| Forms and behaviour | `HasPasswordField`, `HasSubmitButton`, `HasHiddenFields`, `HasExternalFormSubmit`, `NoOfPopup`, `NoOfiFrame`, `NoOfURLRedirect` |
| Keywords | `Bank`, `Pay`, `Crypto` |
| Reference counts | `NoOfSelfRef`, `NoOfEmptyRef`, `NoOfExternalRef` |

*Table 1: Overview of the main feature groups in the dataset.*

### 1.2 Dataset Access

The dataset is available from the UCI Machine Learning Repository:
<https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset>

Click the **Download** button on that page to get the CSV file.

## 2 Project Objectives

By completing this project, you will be able to:

- Clean a real-world dataset by checking for missing values, duplicates, and unusable columns.
- Perform EDA to understand class balance, distributions, and outliers.
- Preprocess data using column selection, label-encoding and feature-scaling.
- Train and evaluate at least three classification models using Accuracy, Precision, Recall, and F1-score.
- Compare models and justify the best one using normalized confusion matrices.
- Apply feature engineering and test whether it improves performance.
- Write a clean and reproducible technical report.

## 3 Expected Deliverables

- **Source Python Notebook (.ipynb)** containing all required outputs and diagrams (plots, tables, metrics, confusion matrices).
- **Report in PDF format (.pdf)**, 5–12 pages (including references/appendix).
- **Submission format:** Upload both files together in a single `.zip` file (`.rar` is not allowed).

## 4 Notebook Marking Rubric (Total: 60 Marks)

The notebook will be graded using the following criteria.

### 4.1 Data Cleaning (10 marks)

- Show missing value counts (per column and total).
- Check for duplicate rows and duplicate URLs, and decide how to handle them with justification.
- Identify columns that should not be used as model inputs (e.g., identifiers or raw text) and explain why.
- Show evidence of the final cleaned dataset (e.g., shape and summary after cleaning).

### 4.2 Exploratory Data Analysis (EDA) (10 marks)

- Show the class distribution of `label` and comment on balance.
- Check numerical features for outliers (only report meaningful findings).
- Plot and explain a histogram showing `URLSimilarityIndex` versus `label`.

### 4.3 Preprocessing Pipeline (14 marks)

- Apply correct encoding for categorical features if any are kept (e.g., One-Hot, Ordinal, Frequency or Target encoding) and justify the choice. If all categorical columns are dropped, justify that decision.
- Apply feature scaling where appropriate; justify why scaling is needed or not needed for your selected models.
- Ensure no data leakage: split first, then fit encoders/scalers on the training data only.
- Clean implementation is expected.

### 4.4 Correlation & Multicollinearity (8 marks)

- Plot a correlation heatmap for numerical features.
- Identify highly correlated feature pairs (multicollinearity).
- If multicollinearity exists, apply a corrective step (drop/merge) and justify briefly.

### 4.5 Model Training, Evaluation & Best-Model Justification (18 marks)

- Perform an 80/20 stratified train/test split using **exactly** the code provided in Section 8.
- Train and evaluate at least three different classification models, each chosen from the models covered in the course. You may modify these models, for example by adding or removing layers, tuning hyperparameters, adjusting components, or combining models through ensembling or similar techniques. Each model's core architecture must still be one of the models taught in class.
- For each model, report: Accuracy, Precision, Recall, and F1-score.
- For each model, show a confusion matrix heatmap using seaborn.
- Select the best model based primarily on F1-score and justify the selection using results.

## 5 Report Marking Rubric (Total: 40 Marks)

The written report will be graded using the following criteria.

### 5.1 Problem Statement & Goal (8 marks)

Clear description of the task, the target variable, and the objective of the project.

### 5.2 Dataset Overview & Key Observations (8 marks)

Description of features/target and key insights from the dataset (e.g., class balance, important trends).

### 5.3 Methodology (8 marks)

Explanation of decisions and workflow: data cleaning strategy, preprocessing choices (column selection, encoding, scaling), and how the models were trained. Justification is required (brief but clear).

### 5.4 Results Presentation (8 marks)

Clear presentation of results for all three models including a comparison of metrics and confusion matrices (tables/figures are expected).

### 5.5 Discussion & Best Model (F1-score) (8 marks)

Reasoned conclusion on which model performed best based on F1-score, supported by evidence and explanation of errors/behavior.

## 6 Grading Scheme (Total: 100 Marks)

| Component | Marks |
|---|---:|
| Notebook submission (.ipynb) | 60 |
| Report submission (.pdf) | 40 |
| **Total** | **100** |

## 7 Competition Metric

Models are ranked by F1-score, higher is better.

## 8 General Rules

- **Reproducibility:** Keep your notebook runnable end-to-end. The notebook will be executed in Colab to check that it produces the outputs reported.
- **No Data Leakage:** Perform the train/test split before fitting encoders/scalers.
- **Fixed Split:** Use `random_state = 42` and stratified splitting for the train/test split so that results are comparable across students. All students **must** use the exact code below for the split. Do not shuffle, sort, or reorder the rows before this step, and do not change any of the arguments.

  ```python
  from sklearn.model_selection import train_test_split

  # df = cleaned DataFrame (after removing unusable columns / duplicates)
  X = df.drop(columns=["label"])
  y = df["label"]

  X_train, X_test, y_train, y_test = train_test_split(
      X, y,
      test_size=0.2,
      random_state=42,
      stratify=y
  )

  print("Train shape:", X_train.shape, "| Test shape:", X_test.shape)
  ```

  Fit all encoders and scalers on `X_train` only, then apply them to `X_test`.

- **Clarity:** Use clear headings and write short, precise explanations for each decision in the Markdown of the notebook.
- **Academic Integrity:** Any external code or resources used must be cited in the report.

## References

[1] A. Prasad and S. Chandra, "PhiUSIIL Phishing URL (Website)," *UCI Machine Learning Repository*, 2024. [Online]. Available: <https://doi.org/10.1016/j.cose.2023.103545>
