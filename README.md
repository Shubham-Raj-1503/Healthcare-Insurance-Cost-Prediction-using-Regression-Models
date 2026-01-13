# Healthcare Insurance Price Prediction

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange.svg)
![XGBoost](https://img.shields.io/badge/XGBoost-Regression-green.svg)

A comprehensive machine learning project that performs exploratory data analysis and predicts healthcare insurance prices based on personal characteristics and health factors.

## 📋 Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Project Workflow](#project-workflow)
- [Models Implemented](#models-implemented)
- [Results](#results)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Contributing](#contributing)

## 🎯 Overview

This project uses machine learning regression algorithms to predict medical insurance charges based on personal and health-related attributes. The model helps insurance companies and individuals understand how factors like age, BMI, smoking habits, and family size influence insurance premiums.

## 📝 Problem Statement

Businesses, particularly insurance companies, heavily rely on customer data. By understanding demographic information such as age, gender, and location, they can make informed business decisions that enhance their operations and customer satisfaction.

## 📊 Dataset

The dataset contains information about insured individuals with the following features:

| Feature | Description |
|---------|-------------|
| **Age** | Age of the insured individual |
| **Sex** | Gender of the insured (male/female) |
| **BMI** | Body Mass Index - measure of body fat based on height and weight |
| **Children** | Number of dependents covered under the insurance plan |
| **Smoker** | Whether the individual smokes (yes/no) |
| **Region** | Geographical location of insurance coverage |
| **Charges** | Total medical insurance expenses (Target Variable) |

## ✨ Features

### Exploratory Data Analysis
- Categorical and numerical variable analysis
- Correlation analysis with heatmaps
- Distribution analysis of target variable
- Outlier detection and analysis

### Feature Engineering
- **Age Groups**: Categorization by age and gender (Young Adults, Middle-Aged, Old Adults)
- **BMI Categories**: Underweight, Healthy, Overweight, Obese
- **Risk Scoring**: Combined risk assessment based on smoking and BMI
- **Derived Features**: BMI-age ratio, age squared, BMI cubed, children-smoker interaction

### Data Preprocessing
- Label Encoding for binary variables
- One-Hot Encoding for categorical variables
- RobustScaler for feature standardization
- Missing value handling

### Model Development
- Multiple regression algorithms comparison
- Hyperparameter optimization using GridSearchCV
- Cross-validation for robust evaluation
- Feature importance analysis

## 🛠️ Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/Healthcare-Insurance-Price-Prediction.git
cd Healthcare-Insurance-Price-Prediction
```

2. Install required dependencies:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost
```

## 🚀 Usage

### Running the Notebook

Open and run the Jupyter notebook:
```bash
jupyter notebook Healthcare_Insurance_Price_Prediction.ipynb
```

### Making Predictions

```python
import pickle
import pandas as pd

# Load the trained model
model = pickle.load(open('insurance_model.pkl', 'rb'))

# Prepare input data
input_data = {
    'age': 30,
    'sex': 'male',
    'bmi': 25.5,
    'children': 2,
    'smoker': 'no',
    'region': 'northeast'
}

# Preprocess and predict
# (Apply same preprocessing as training)
prediction = model.predict(processed_input)
print(f"Predicted Insurance Charge: ${prediction[0]:,.2f}")
```

## 📋 Project Workflow

1. **Import Required Libraries** - NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, XGBoost
2. **Load Dataset** - Read insurance.csv
3. **Data Understanding** - Shape, types, null values, statistics
4. **Variable Detection** - Identify numeric and categorical variables
5. **Categorical Variable Analysis** - Distribution and counts
6. **Numerical Variable Analysis** - Histograms and statistics
7. **Target Analysis** - Relationship with categorical and numeric variables
8. **Correlation Analysis** - Heatmap visualization
9. **Distribution Analysis** - Target variable distribution and log transformation
10. **Outlier Analysis** - Detection using IQR method
11. **Feature Extraction** - Create new meaningful features
12. **Encoding** - Label and One-Hot encoding
13. **Standardization** - RobustScaler normalization
14. **Model Creation** - Train multiple regression models
15. **Hyperparameter Tuning** - GridSearchCV optimization
16. **Model Evaluation** - Predictions and comparison
17. **Feature Importance** - Identify key predictors

## 🤖 Models Implemented

| Model | Description |
|-------|-------------|
| **Linear Regression** | Basic linear approach |
| **Ridge Regression** | L2 regularization |
| **Lasso Regression** | L1 regularization |
| **ElasticNet** | Combined L1 and L2 regularization |
| **K-Nearest Neighbors** | Distance-based prediction |
| **Decision Tree** | Tree-based regression |
| **Random Forest** | Ensemble of decision trees |
| **XGBoost** | Gradient boosting framework |

## 📈 Results

### Evaluation Metrics
- **RMSE** (Root Mean Squared Error)
- **MAE** (Mean Absolute Error)
- **MSE** (Mean Squared Error)
- **R² Score** (Coefficient of Determination)

### Visualizations
- Actual vs Predicted scatter plot
- Residuals analysis
- Error distribution histogram
- Feature importance bar chart

### Key Insights
- **Smoking status** is the most significant predictor of insurance charges
- **Age** and **BMI** are strongly correlated with higher premiums
- Combined risk factors (smoking + obesity) lead to significantly higher charges

## 📁 Project Structure

```
Healthcare-Insurance-Price-Prediction/
│
├── Healthcare_Insurance_Price_Prediction.ipynb  # Main Jupyter notebook
├── insurance.csv                                 # Dataset
├── README.md                                     # Project documentation
└── requirements.txt                              # Dependencies (optional)
```

## 🔧 Technologies Used

- **Python 3.x** - Programming language
- **NumPy** - Numerical computing
- **Pandas** - Data manipulation and analysis
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **Scikit-learn** - Machine learning algorithms
- **XGBoost** - Gradient boosting library

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Shubham Raj**
- GitHub: [@Shubham-Raj-1503](https://github.com/Shubham-Raj-1503)

---

⭐ If you found this project helpful, please give it a star!
