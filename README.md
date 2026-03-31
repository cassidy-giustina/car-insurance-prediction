# Car Insurance Claim Prediction

A machine learning project to predict whether customers will make claims on their car insurance using logistic regression. This project identifies the single feature that produces the best-performing predictive model.

## 🎯 Project Overview

This project addresses a real business problem for On the Road car insurance: predicting which customers are likely to make insurance claims. By using logistic regression with the single most predictive feature, the company can make informed underwriting decisions while maintaining model interpretability and deployment simplicity.

## 📊 Dataset

The project includes two datasets:
- **car_insurance.csv** - Complete customer dataset (648 KB)
- **car_insurance_missing.csv** - Dataset variant with missing values (752 KB)

### Features

The dataset contains 15 customer and vehicle attributes:

| Feature | Type | Description |
|---------|------|-------------|
| `age` | Categorical | Client's age bracket (16-25, 26-39, 40-64, 65+) |
| `driving_experience` | Categorical | Years driving (0-9, 10-19, 20-29, 30+) |
| `education` | Categorical | Education level (None, High school, University) |
| `income` | Categorical | Income bracket (Poverty, Working class, Middle class, Upper class) |
| `credit_score` | Numeric | Credit score (0-1) |
| `vehicle_ownership` | Binary | Owns vehicle or financing it |
| `vehicle_year` | Binary | Before 2015 or 2015+ |
| `married` | Binary | Marital status |
| `children` | Numeric | Number of children |
| `postal_code` | Numeric | Client's postal code |
| `annual_mileage` | Numeric | Annual miles driven |
| `vehicle_type` | Binary | Sedan or Sports car |
| `speeding_violations` | Numeric | Count of speeding violations |
| `duis` | Numeric | Driving under influence incidents |
| `past_accidents` | Numeric | Previous accident count |
| `outcome` | Binary | **Target variable**: Claim made (1) or not (0) |

## 🔧 Methodology

The analysis uses a **univariate logistic regression** approach:

1. **Data Loading**: Import customer data using R's `readr` package
2. **Exploration**: Examine data structure and summary statistics
3. **Model Fitting**: Fit separate logistic regression models for each feature
4. **Evaluation**: Calculate model accuracy for each feature on predictions
5. **Selection**: Identify the feature with highest accuracy

### Why This Approach?

- **Simplicity**: Easy to understand and explain to stakeholders
- **Interpretability**: Single feature provides clear business insight
- **Deployability**: Minimal infrastructure required for predictions
- **Effectiveness**: Often performs surprisingly well for baseline models

## 📁 Project Structure

```
Car_Insurance/
├── notebook.ipynb              # Main R analysis notebook
├── car_insurance.csv           # Complete dataset
├── car_insurance_missing.csv  # Dataset with missing values
├── car.jpg                     # Project imagery
└── README.md                   # This file
```

## 🚀 Quick Start

### Requirements

- R 4.0+
- R Libraries:
  - `readr` - CSV file reading
  - `dplyr` - Data manipulation
  - `glue` - String interpolation

### Installation

```r
# Install required packages
install.packages(c("readr", "dplyr", "glue"))
```

### Running the Analysis

1. Open `notebook.ipynb` in RStudio or Jupyter with R kernel
2. Set working directory to the project folder
3. Execute cells sequentially from top to bottom

## 📈 Key Sections

### Data Exploration
```r
data <- read_csv('car_insurance.csv')
head(data)
str(data)
summary(data)
```

### Model Training
The notebook fits logistic regression models:
```r
for (col in df$features) {
  model <- glm(glue('outcome ~ {col}'), data = data, family = 'binomial')
  models[[col]] <- model
  pred <- round(fitted(model))
  predictions[[col]] <- pred
}
```

### Results
Accuracy scores are calculated for each feature, and the best-performing feature is identified.

## 📊 Expected Output

- Individual logistic regression models for each feature
- Accuracy scores comparing model performance
- Identification of the single best-performing feature
- Predictions on the dataset

## 💡 Use Cases

- **Underwriting**: Use best feature for risk assessment
- **Pricing**: Adjust premiums based on feature values
- **Customer Segmentation**: Identify high-risk customer groups
- **Baseline Model**: Starting point for more complex modeling

## 🔄 Next Steps

To extend this project:

1. **Feature Engineering**: Create interaction terms or polynomial features
2. **Multivariate Models**: Use multiple features in a single model
3. **Advanced Methods**: Explore decision trees, random forests, or neural networks
4. **Missing Data**: Handle missing values in the alternative dataset
5. **Cross-Validation**: Implement k-fold validation for robust evaluation
6. **Class Imbalance**: Address potential imbalance in claim rates

## 📝 Notes

- The target variable (`outcome`) represents whether a claim was made (1) or not (0)
- Categorical variables are pre-encoded as integers
- The model uses `family='binomial'` for binary classification
- Predictions are rounded to 0 or 1 for accuracy calculation

## 📧 Contact & Support

For questions or issues with the analysis, review the notebook comments or examine the data exploration cells for further insights.

---


