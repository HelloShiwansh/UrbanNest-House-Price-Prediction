# UrbanNest - House Price Prediction

A machine learning project to predict residential house prices using physical features, location characteristics, and property condition data.

## Project Overview

**UrbanNest Properties** is a real estate company that aims to automate its house pricing process by leveraging Machine Learning. This project develops a regression model that accurately predicts market prices of residential houses based on historical property data.

## Problem Statement

The company handles thousands of residential property sales every year across multiple cities. By automating the pricing prediction, UrbanNest can:
- Provide accurate price estimates for new properties
- Speed up the valuation process
- Make data-driven pricing decisions

## Objectives

- ✓ Analyze and understand the residential property dataset
- ✓ Perform data preprocessing and cleaning
- ✓ Train a Linear Regression model
- ✓ Evaluate model performance using appropriate metrics

## Dataset

The dataset contains information about residential houses with the following key features:

### Feature Categories

**Property Identification:**
- `Id` - Unique identification number for each house

**Building Classification:**
- `MSSubClass` - Type of dwelling (e.g., 1-Story, 2-Story)
- `MSZoning` - Zoning classification (Residential Low/Medium Density)
- `BldgType` - Type of dwelling (1Fam, 2Fam, Duplex, Townhouse)

**Property Dimensions:**
- `LotArea` - Lot size in square feet
- `LotConfig` - Lot configuration (Inside, Corner, Cul-de-sac)

**Construction Details:**
- `YearBuilt` - Original construction year
- `YearRemodAdd` - Year remodeled or additions made
- `Exterior1st` - Exterior covering material

**Condition & Basement:**
- `OverallCond` - Overall condition rating (1-10 scale)
- `TotalBsmtSF` - Total basement square feet
- `BsmtFinSF2` - Finished basement Type 2 square feet

### Target Variable

- `SalePrice` - Final selling price of the house (prediction target)

## Project Structure

```
UrbanNest - House Price Prediction/
├── README.md                          # Project overview and documentation
├── HousePricePrediction.ipynb         # Jupyter notebook with ML pipeline
├── HousePricePrediction.csv           # Dataset with house features and prices
└── Docs/
    ├── DatasetDiscription.md          # Detailed feature descriptions
    └── Requirements.md                # Problem statement and objectives
```

## Technologies Used

- **Python 3.x** - Programming language
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Scikit-learn** - Machine learning library
- **Matplotlib/Seaborn** - Data visualization
- **Jupyter Notebook** - Interactive development environment

## Getting Started

### Prerequisites

Ensure you have Python and the required libraries installed:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Running the Project

1. Navigate to the project directory:
   ```bash
   cd "UrbanNest - House Price Prediction"
   ```

2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

3. Open `HousePricePrediction.ipynb` and run all cells sequentially

## Workflow

The analysis follows these main steps:

1. **Data Loading** - Import the CSV dataset
2. **Exploratory Data Analysis (EDA)** - Understand data distribution and relationships
3. **Data Preprocessing** - Handle missing values, outliers, and feature scaling
4. **Model Training** - Train a Linear Regression model
5. **Model Evaluation** - Assess performance using MSE, RMSE, R² metrics
6. **Predictions** - Make price predictions on new data

## Model Details

**Algorithm:** Linear Regression
- Simple, interpretable model for price prediction
- Assumes linear relationship between features and house price
- Suitable for regression tasks on continuous variables

**Performance Metrics:**
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score (coefficient of determination)

## Key Findings

[To be populated after running the analysis]

## Usage Example

Once trained, the model can predict house prices:

```python
# Example: Predict price for a new property
new_house_features = [
    [2, 3, 1500, 1998, ...]  # Features as per dataset
]
predicted_price = model.predict(new_house_features)
print(f"Predicted House Price: ${predicted_price[0]:,.2f}")
```

## Documentation

- [Dataset Description](Docs/DatasetDiscription.md) - Detailed feature information
- [Requirements & Problem Statement](Docs/Requirements.md) - Project objectives and context

## By

**Shiwansh Singh**

---