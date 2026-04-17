# Phishing Website Detection using URL Lexical Features

## Project Overview

This project implements a machine learning-based phishing website detection system that analyzes URL lexical features to classify websites as legitimate or malicious (phishing). The model uses various classification algorithms to identify phishing links with high accuracy and precision.

## Objective

The primary goal is to develop an effective classification model that can accurately identify phishing websites by analyzing URL characteristics and patterns, helping protect users from malicious sites.

## Dataset

- **Source**: `dataset/malicious_phish.csv`
- **Description**: Contains features extracted from URLs with labels indicating whether they are legitimate or phishing websites
- **Features**: URL lexical features used for classification
- **Target**: Binary classification (Legitimate/Phishing)

## Models Used

The project implements and compares the following machine learning algorithms:

1. **Logistic Regression** - Linear classification baseline
2. **Decision Tree Classifier** - Tree-based classification
3. **Support Vector Machine (SVM)** - Kernel-based classifier
4. **Random Forest Classifier** - Ensemble method
5. **XGBoost Classifier** - Gradient boosting classifier

## Project Workflow

### 1. Data Loading & Exploration

- Load the CSV dataset
- Analyze dataset dimensions and structure
- Check for missing values
- Clean column names

### 2. Data Preprocessing

- Handle missing values
- Encode categorical features
- Standardize/scale numerical features
- Split data into training and testing sets

### 3. Model Training

- Train multiple classification models
- Perform hyperparameter tuning if needed

### 4. Model Evaluation

Metrics used:

- **Accuracy**: Overall correctness of predictions
- **Precision**: Correctness of positive predictions
- **Recall**: Ability to identify all positive cases
- **F1-Score**: Harmonic mean of precision and recall
- **ROC-AUC Score**: Area under ROC curve
- **Confusion Matrix**: Detailed classification breakdown

## Files Structure

```
FinalProjectML/
├── README.md                          # Project documentation
├── phising_link_detector.ipynb        # Main Jupyter notebook with analysis
└── dataset/
    └── malicious_phish.csv            # Dataset with URL features and labels
```

## Requirements

### Dependencies

- pandas
- numpy
- scikit-learn
- xgboost
- matplotlib
- seaborn

### Installation

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn
```

## How to Run

1. **Install dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

2. **Run the notebook**:
   - Open `phising_link_detector.ipynb` in Jupyter Notebook or Jupyter Lab
   - Execute cells sequentially from top to bottom

3. **Expected Output**:
   - Data statistics and visualization
   - Model performance metrics
   - Classification reports
   - Confusion matrices

## Key Features Analyzed

The model analyzes various URL lexical features such as:

- URL length characteristics
- Domain name features
- Special characters presence
- Symbolic features
- And other URL-based indicators of phishing attempts

## Results & Performance

The project compares multiple models and provides:

- Performance metrics for each model
- Comparative analysis of classifier effectiveness
- Recommendations for the best performing model

## Course Information

- **Course**: Machine Learning (Semester 4)
- **Type**: Final Project

## Author Notes

This is a comprehensive study of phishing detection using machine learning techniques with emphasis on URL lexical feature extraction and classification.

---

**Last Updated**: April 2026
