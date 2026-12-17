
# 🛒 E-Commerce Customer Churn Prediction

## 📌 Project Overview

This project focuses on predicting customer churn in an e-commerce business using Machine Learning algorithms.

Customer churn occurs when customers stop purchasing products or using a company's services. This project analyzes customer behaviour and predicts whether a customer is likely to churn or stay.

The project implements five Machine Learning classification algorithms and provides an interactive Streamlit application for customer churn prediction.

## 🎯 Project Objectives

- Analyze e-commerce customer behaviour.
- Perform data cleaning and preprocessing.
- Explore customer churn patterns.
- Build and train Machine Learning classification models.
- Evaluate model performance.
- Predict whether a customer is likely to churn or stay.
- Develop an interactive Streamlit application.

## 📂 Project Structure

```text
E-Commerce-Customer-Churn-Prediction/
│
├── eCommerce-dataset.csv
│
├── Ecommerce(2).ipynb
├── ecommerce_bayes.ipynb
├── ecommerce_decision.ipynb
├── ecommerce_random.ipynb
├── ecommerce_svm.ipynb
│
├── ecommerce.py
│
└── README.md
```

## 📊 Dataset Information

- Dataset Name: eCommerce-dataset.csv
- Total Rows: 50,000
- Total Columns: 25
- Target Variable: Churned

### Target Variable

- 0 – Not Churned
- 1 – Churned

### Dataset Features

The dataset contains customer information and behaviour-related features such as:

- Age
- Gender
- Country
- City
- Membership Years
- Login Frequency
- Average Session Duration
- Pages Per Session
- Cart Abandonment Rate
- Wishlist Items
- Total Purchases
- Average Order Value
- Days Since Last Purchase
- Discount Usage
- Returns Rate
- Email Open Rate
- Customer Service Calls
- Product Reviews
- Social Media Engagement
- Mobile App Usage
- Payment Method Diversity
- Lifetime Value
- Credit Balance
- Signup Quarter
- Churned

## ⚙️ Data Preprocessing

The following preprocessing techniques are used:

1. Load the dataset using Pandas.
2. Check dataset shape and data types.
3. Identify missing values.
4. Handle missing values using mean imputation for numeric features.
5. Remove unnecessary columns:
   - Age
   - Gender
   - Country
   - City
   - Membership_Years
   - Signup_Quarter
6. Separate input features and target variable.
7. Split the dataset into training and testing data.
8. Apply StandardScaler for feature scaling in the KNN workflow.

## 🤖 Machine Learning Algorithms

Five Machine Learning classification algorithms are implemented.

### 1. K-Nearest Neighbors (KNN)

KNN predicts the class of a customer based on the nearest data points.

### 2. Naive Bayes

Naive Bayes is a probabilistic classification algorithm based on Bayes' theorem.

### 3. Decision Tree

Decision Tree classifies customers using decision rules based on feature values.

### 4. Random Forest

Random Forest combines multiple decision trees to improve prediction performance.

### 5. Support Vector Machine (SVM)

SVM finds an optimal decision boundary to classify customers into different categories.

## 📈 Model Accuracy Comparison

The following accuracy values are recorded in the supplied notebooks.

| Algorithm | Accuracy |
|---|---:|
| KNN (Initial) | 81.85% |
| KNN (Tuned) | 82.58% |
| Naive Bayes | 74.15% |
| Decision Tree | 80.79% |
| Random Forest | 88.61% |
| SVM | 74.36% |

**Best recorded accuracy:** Random Forest – 88.61%.

Note: These are the saved notebook results. The preprocessing workflows are not identical across all models, so this is not a fully controlled comparison.

## 📊 Model Evaluation

The following evaluation metrics are used:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

## 🌐 Streamlit Web Application

An interactive web application is developed using Streamlit.

### Application Features

- Upload the e-commerce dataset.
- View dataset information.
- Display dataset preview.
- Check missing values.
- Perform data preprocessing.
- Visualize customer churn distribution.
- Train the KNN model.
- Display model accuracy.
- View classification report.
- Display confusion matrix.
- Predict individual customer churn.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Streamlit
- Jupyter Notebook

## 📦 Installation

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn streamlit jupyter
```

## ▶️ How to Run the Project

### Step 1: Download the Project

Download or clone the project repository.

### Step 2: Open the Project Folder

Make sure all notebooks and the dataset are available in the project folder.

### Step 3: Run Jupyter Notebook

```bash
jupyter notebook
```

Open any notebook and execute the cells in order.

### Step 4: Run the Streamlit Application

Execute the following command in the terminal:

```bash
streamlit run ecommerce.py
```

### Step 5: Upload Dataset

Upload `eCommerce-dataset.csv` through the Streamlit sidebar.

Click the **Train KNN Model** button to train and evaluate the model.

After training, enter customer details to predict whether the customer is likely to churn or stay.

## 🚀 Future Improvements

- Improve model performance.
- Apply feature selection techniques.
- Handle class imbalance.
- Compare all models using consistent preprocessing.
- Improve the Streamlit user interface.
- Save trained models for future predictions.

## 👩‍💻 Project Conclusion

This project demonstrates how Machine Learning classification algorithms can be applied to e-commerce customer churn prediction.

By analyzing customer behaviour and evaluating different classification models, businesses can identify customers who may leave and make better customer retention decisions.

---
**Project:** E-Commerce Customer Churn Prediction  
**Domain:** Machine Learning  
**Type:** Classification
