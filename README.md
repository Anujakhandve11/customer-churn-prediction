# Customer Churn Prediction Using Machine Learning

This project predicts customer churn using machine learning techniques. The Telco Customer Churn dataset is used to analyze customer characteristics and predict whether a customer is likely to churn.

## Project Description

Customer churn prediction helps telecommunication companies identify customers who are likely to stop using their services.

In this project, two machine learning classification models are implemented:

- Logistic Regression
- Random Forest

The models are trained and evaluated to predict whether a customer will churn or remain with the company.

## Dataset

The project uses the Telco Customer Churn dataset.

Dataset characteristics:

- Number of records: 7043
- Number of columns: 21
- Target variable: Churn
- Data contains numerical and categorical features

Important features include:

- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Phone Service
- Internet Service
- Online Security
- Device Protection
- Contract
- Payment Method
- Monthly Charges
- Total Charges

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

The project follows these main steps:

1. Load the dataset
2. Explore the dataset
3. Check missing values
4. Clean the data
5. Handle blank values in TotalCharges
6. Remove unnecessary customerID column
7. Encode categorical variables
8. Encode the target variable
9. Scale numerical features
10. Perform feature analysis
11. Visualize customer churn patterns
12. Split data into training and testing sets
13. Train Logistic Regression model
14. Train Random Forest model
15. Evaluate both models
16. Compare model performance
17. Analyze feature importance

## Data Preprocessing

The following preprocessing techniques were used:

### Missing Values

The dataset was checked for missing values. Eleven blank values were identified in the TotalCharges column and were handled during preprocessing.

### Removing Unnecessary Features

The customerID column was removed because it is an identification field and does not provide useful predictive information.

### Categorical Encoding

Categorical variables were converted into numerical values using one-hot encoding.

### Target Encoding

The Churn column was converted into binary values:

- 0 = No Churn
- 1 = Churn

### Feature Scaling

Numerical features were standardized using StandardScaler.

## Machine Learning Models

### Logistic Regression

Logistic Regression is a supervised classification algorithm used to predict whether a customer belongs to the churn or non-churn class.

### Random Forest

Random Forest is an ensemble learning algorithm that combines multiple decision trees to make predictions. It can capture nonlinear relationships between customer characteristics and churn.

## Model Evaluation

Both models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Model Comparison

Both Logistic Regression and Random Forest were evaluated using the same test dataset.

Based on the evaluation results, Logistic Regression achieved better overall performance and was selected as the preferred model for this customer churn prediction task.

## Key Insights

The analysis identified the following important factors associated with customer churn:

1. Month-to-month contract customers have a higher churn tendency.
2. Customers with higher monthly charges show greater churn tendency.
3. Newer customers are generally at higher risk of leaving.
4. Electronic check payment method shows a stronger association with churn.
5. Fiber optic internet service shows a comparatively higher association with churn.

## Recommendations

Based on the analysis, the following recommendations can be made:

1. Encourage customers to choose longer-term contracts by providing discounts and loyalty benefits.
2. Provide better onboarding and support for new customers.
3. Offer suitable plans to customers with high monthly charges.
4. Provide proactive customer support to customers showing signs of dissatisfaction.
5. Use the machine learning model to identify high-risk customers and take preventive retention actions.

## Setup and Installation

### Step 1: Clone the Repository

Open Command Prompt, Terminal, or Anaconda Prompt and run:

```bash
git clone https://github.com/Anujakhandve11/customer-churn-prediction.git

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

jupyter notebook
