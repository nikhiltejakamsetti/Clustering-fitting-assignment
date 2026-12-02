## E-Commerce Customer Purchasing & Behavioral Analysis
The E-Commerce Customer Purchasing & Behavioral Analysis project focuses on analysing customer shopping behaviour, purchasing patterns, and preferences using data science and machine learning techniques.
## Project Overview

This project uses data analysis, data visualisation, and machine learning to understand how customers interact with an online shopping platform. It aims to identify valuable customers, discover purchasing patterns, and help businesses improve customer satisfaction and sales.
The main objectives are:
1. Analyse customer purchasing behaviour and shopping patterns.
2. Identify frequently purchased products and popular categories.
3. Understand customer spending habits.
4. Segment customers based on purchasing behaviour using clustering algorithms.
5. Identify factors influencing customer purchasing decisions.
6. Predict customer purchasing behaviour using machine learning.
7. Provide business recommendations to improve sales and customer retention.
   
## Data

The notebook generates a reproducible synthetic dataset of 180 customers. It
includes annual income, spending score, and preferred product category. The
data is simulated for this assignment; it is not downloaded from Kaggle.

## Analysis

- Summarizes and visualizes income, spending scores, and product categories.
- Fits a linear relationship between income and spending score with SciPy's
  `curve_fit`, including a confidence band and predictions for new customers.
- Standardizes income and spending score, then compares candidate K-Means
  cluster counts using inertia (the elbow method) and silhouette scores.
- Fits a three-cluster K-Means model, plots the customer groups and centroids,
  and predicts clusters for example customers.

## Run the notebook

Install the required packages in the Python environment selected for the
notebook:

```powershell
python -m pip install numpy pandas matplotlib seaborn scipy scikit-learn ipykernel
```

Open `clustering.ipynb` in VS Code or Jupyter, select the appropriate Python
kernel, and run the cells in order. Do not run the `.ipynb` file with a Python
script runner; it is a notebook document, not a `.py` file.
