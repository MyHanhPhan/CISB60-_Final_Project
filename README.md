# USA Housing Price Prediction
### Machine Learning and Deep Learning in Business — CISB 60 Final Project

**Author:** Thi My Hanh Phan  
**Course:** CISB 60  
**Professor:** Angel Martinon Hernandez 
**Term:** Fall 2026


>
> This repository contains my original academic project work. Please use it respectfully. Dataset rights and course materials remain with their respective owners.

## Project Overview

This project explores how supervised learning and deep learning can support businesses. The business scenario is a business analyst for a real estate agent. As you know, manual home price prediction is time consuming and inconsistent becaue it is difficult to measure the impacts of some factor on house prices. This can lead to mispricing of homes and cause significant financial losses for my company.Therefore goal of this project is to build machine learning models and a deep learning model that use housing attributes, demographics, and financial factors to predict a house’s price and provide agents with a data-based pricing reference.

The project uses the **USA_Housing** dataset provided for CISB 60 and treats house price prediction as a **supervised regression** problem.

## Dataset

The dataset contains **5,000 rows and 7 columns**.

| Column | Description |
|---|---|
| `Avg. Area Income` | Average income of residents in the area |
| `Avg. Area House Age` | Average age of houses in the area, in years |
| `Avg. Area Number of Rooms` | Average number of rooms |
| `Avg. Area Number of Bedrooms` | Average number of bedrooms |
| `Area Population` | Population of the area |
| `Price` | House price; prediction target |
| `Address` | Property address |

`Address` contains unique text values and is excluded from model features. The five numerical varibales are used as input features, and `Price` is the target.

**Dataset source:** Course-provided USA_Housing dataset for CISB 60. The dataset is included for project reproducibility.

## Methods and Workflow

1. **Data loading and inspection** — use pandas to load the CSV file and inspect its structure, data types, and summary statistics.
2. **Exploratory Data Analysis (EDA)** — examine distributions, relationships, and correlations between variables.
3. **Data preprocessing** — exclude the unique text address field, separate features and target, split training and test data, and scale features where appropriate to avoiding data leakage.
4. **Machine learning** — train and compare regression models:
   - Linear Regression
   - Decision Tree Regressor
   - Random Forest Regressor
   - K-Nearest Neighbors (KNN) Regressor
   - Gradient Boosting Regressor
5. **Deep learning** — build an Artificial Neural Network (ANN) with TensorFlow/Keras for regression.
6. **Model evaluation** — compare predictions using regression metrics, including MAE, RMSE, and R².
7. **Hyperparameter tuning** — use `RandomizedSearchCV` with 3-fold cross-validation to search 10 Random Forest configurations.
8. **Interpretation** — discuss model performance, feature influence, and business trade-offs.

## Selected Results

The notebook reports the following **test-set** comparison for the baseline and tuned Random Forest models.

However, the **Linear Regression** model is the best choice for this dataset, considering its predictive performance and interpretability becaue the model can indicate that average area income has the strongest impact on house price.


## Business Value

A reliable pricing baseline can help real estate agents:
- make more consistent price estimates;
- understand which feature has a strong impact on house prices;
- compare model accuracy against the cost of each approach.

## Repository Contents

```text
.
├── CISB_60_Final_Project_Hanna.ipynb
├── CISB_60_Final_Project_Hanna.pdf
├── CISB60_Final_Project_Report_Introduction.doc
├── USA_Housing.csv
├── README.md
└── requirements.txt
```

Keep the notebook and `USA_Housing.csv` in the same folder so the notebook can load the dataset using the relative path `USA_Housing.csv`.

## How to Run

1. Read or download this repository.

2. Install the required packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Start Jupyter:

4. Open `CISB_60_Final_Project_Hanna.ipynb` and run the cells in order.

The notebook expects `USA_Housing.csv` in the same working directory.

## Requirements

See [`requirements.txt`](requirements.txt) for the Python packages used by the project.

## Author

**Thi My Hanh Phan**  
CISB 60 Final Project — Fall 2026
**Professor:** Angel Martinon Hernandez 

