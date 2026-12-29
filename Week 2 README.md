# Week 2: Prepare the Data – Titanic Dataset

## Project Overview
This project focuses on preparing and cleaning the Titanic dataset for Machine Learning. The main objective is to handle missing values, convert categorical data into numerical format, scale numerical features, and split the dataset into training and testing sets.

## Dataset Information
- **Dataset:** Titanic Dataset
- **Source:** [Titanic Dataset on GitHub](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)
- **Rows:** 891
- **Columns:** 12
- **Target Variable:** Survived

## Tools and Libraries Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn

## Tasks Completed

### 1. Handling Missing Values
- Used median imputation for numerical columns.
- Used most frequent value imputation for categorical columns.

### 2. Encoding Categorical Data
- Used One-Hot Encoding to convert the Sex column into numerical values.

### 3. Feature Scaling
- Used StandardScaler to scale numerical features.

### 4. Train-Test Split
- Divided the dataset into:
  - 80% Training Data
  - 20% Testing Data
- Used stratified splitting to maintain the target class distribution.

### 5. Important Features Selected
The following five features were selected to understand passenger survival:

1. **Pclass:** Passenger class may affect survival chances.
2. **Sex:** Gender may influence survival chances.
3. **Age:** Age can affect survival chances.
4. **Fare:** Ticket fare may indicate passenger class or travel conditions.
5. **SibSp:** Number of siblings or spouses aboard may provide useful information.

## Learning Outcomes
- Learned how to handle missing values.
- Understood categorical encoding.
- Learned numerical feature scaling.
- Practiced train-test splitting.
- Understood why testing on unseen data is important.

## Conclusion
This project helped me understand the data preparation process using Python and Scikit-learn. The Titanic dataset was cleaned and transformed into a suitable format for future Machine Learning model training.

## Project Links
- **Google Colab Notebook: https://colab.research.google.com/drive/1k-T0t03n6XKEW-rn9KhsPAN9rkS6p6YG
- **GitHub Repository: https://github.com/princesslado42-maker/Internship-/new/main
**Project Type:** Data Analytics / Machine Learning – Week 2 Internship Task
