# Saishjkks-Pancreas_cancer_detection
# Pancreatic Cancer Detection

This project focuses on building a machine learning model to detect pancreatic cancer using medical datasets.  
The dataset was sourced from [Kaggle](https://www.kaggle.com/) and preprocessed by removing unwanted or irrelevant columns to improve model performance.

## Data Cleaning

After obtaining the dataset, several cleaning steps were applied to make it ready for analysis and modeling:

- Removed duplicate entries to avoid data leakage.
- Handled missing values (either filled with mean/median values or dropped depending on the column).
- Converted categorical features into numerical format using encoding techniques.
- Normalized/standardized numerical columns to maintain uniformity.
- Removed unwanted columns that were not useful for prediction.

## Data Preprocessing

To prepare the dataset for modeling, the following preprocessing steps were applied:

- **SMOTE (Synthetic Minority Oversampling Technique):**  
  Used to handle class imbalance by generating synthetic samples for the minority class.  
  This ensured the dataset had a balanced distribution of classes.

- **Standard Scaling (Feature Scaling):**  
  Applied to numerical features so that they are on the same scale (mean = 0, standard deviation = 1).  
  This helps algorithms like logistic regression, SVM, and neural networks perform better.

  ## Model Building

Multiple machine learning algorithms were applied and compared for pancreatic cancer detection.  
The models used include:

- **Artificial Neural Network (ANN)**
- **Logistic Regression**
- **Support Vector Machine (SVM)**
- **K-Nearest Neighbors (KNN)**
- **Decision Tree**
- **Random Forest**

Each model was trained on the preprocessed dataset and evaluated using performance metrics such as accuracy, precision, recall, F1-score, and ROC-AUC.

