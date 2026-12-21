# ML-SKILLS
Week 1 – Sales Prediction Using Simple Linear Regression

Project Details
Subject: Machine Learning
Week: 1
Platform: Jupyter Notebook
Dataset: Superstore Dataset – Final
Repository name: Week-1-Sales-Prediction
Objective
To implement a basic Linear Regression model using a real-world retail dataset and predict sales based on numerical input features.

Dataset
The project uses Sample - Superstore.csv, which contains retail transaction information such as order details, customer segments, product categories, quantity, discount, sales, and profit.

Dataset source: Superstore Dataset – Final (Kaggle)

The supplied CSV contains 9,994 rows and 21 columns.

Input and Target
Input features (X): Quantity, Discount
Target variable (y): Sales
Technologies and Libraries
Python
Jupyter Notebook
Pandas
Matplotlib
Scikit-learn
Implementation Steps
Import the required Python libraries.
Load the CSV dataset using Pandas.
Explore the dataset using head(), shape, column names, and data types.
Select Quantity and Discount as input features.
Select Sales as the target variable.
Split the dataset into training and testing sets using train_test_split() (80% training and 20% testing).
Create and train a LinearRegression() model using fit().
Predict sales values using predict().
Evaluate the model using Mean Absolute Error (MAE) and R² Score.
Plot actual sales against predicted sales.
How to Run
Install Python and Jupyter Notebook.

Install the required libraries:

pip install pandas matplotlib scikit-learn notebook
Keep Week1_Sales_Prediction.ipynb and Sample - Superstore.csv in the same folder.

Open a terminal in that folder and run:

jupyter notebook
Open Week1_Sales_Prediction.ipynb and choose Run All.

Expected Output
The notebook displays:

First five rows of the dataset
Dataset shape, column names, and data types
Selected input features (X) and target variable (y)
Training and testing dataset shapes
Predicted sales values
Mean Absolute Error (MAE)
R² Score
Actual vs. predicted sales scatter plot
The exact metric values are generated when the notebook is run with the dataset and the specified train/test split.

Repository Files
Week-1-Sales-Prediction/
├── Week1_Sales_Prediction.ipynb
├── README.md
└── Sample - Superstore.csv   # Optional if you provide the Kaggle dataset link
Learning Outcomes
Load and explore a real-world dataset using Pandas.
Identify input features and a target variable.
Understand training and testing datasets.
Implement a Linear Regression model using Scikit-learn.
Predict sales using a trained model.
Evaluate model performance using MAE and R² Score.
Organize and submit a project using GitHub.
GitHub Submission
Create a public GitHub repository named Week-1-Sales-Prediction.
Upload the notebook and this README file.
Upload Sample - Superstore.csv if permitted; otherwise include the Kaggle dataset link.
Confirm that the notebook code and outputs are visible on GitHub.
Submit the repository URL for evaluation
