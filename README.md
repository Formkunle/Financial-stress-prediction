# Financial Stress Prediction

## Project Overview
This project uses machine learning to identify customers who may experience financial stress within the next 30 days, based on customer information and transaction-history features.

The project follows a typical machine-learning workflow:
1. Business understanding and problem definition
2. Data loading and inspection
3. Exploratory Data Analysis (EDA)
4. Data preprocessing
5. Train-validation split
6. Model development
7. Model evaluation and comparison

## Business Objective
The objective is to predict the target variable `liquidity_stress_next_30d`, which indicates whether a customer is labelled as likely to experience financial stress within the next 30 days.

## Dataset
The supplied training dataset contains 40,000 records and 184 columns, including the target. The test dataset contains 30,000 records and 183 columns.

The target column is:
- `liquidity_stress_next_30d`

The `ID` column is retained for record identification and is excluded from model training.

**Data note:** The raw CSV files are not included in this repository by default. Add them to the `data/` folder only if you have permission to share the dataset and its contents. The `.gitignore` file excludes CSV files in `data/` by default.

Expected local structure:

```text
Financial-Stress-Prediction/
├── data/
│   ├── Train (1).csv
│   ├── Test.csv
│   └── data_dictionary.csv
├── notebooks/
│   └── Financial_Stress_Prediction.ipynb
├── .gitattributes
├── .gitignore
├── README.md
└── requirements.txt
```

## Models Developed
Three classification algorithms were trained and evaluated:
- Logistic Regression
- Random Forest
- Gradient Boosting

The models used the same training and validation split to support a fair comparison.

## Validation Results

| Metric | Logistic Regression | Random Forest | Gradient Boosting |
|---|---:|---:|---:|
| Accuracy | 0.6898 | 0.8606 | 0.8591 |
| ROC-AUC | 0.7532 | 0.7956 | 0.8174 |
| Log Loss | 0.5948 | 0.3500 | 0.3424 |
| Class 1 Recall | 0.7008 | 0.0750 | 0.0900 |

## Model Comparison and Findings
Gradient Boosting achieved the highest ROC-AUC (0.8174) and the lowest Log Loss (0.3424), making it the leading candidate based on the project's probability-based evaluation metrics.

However, its recall for class 1 was only 9%, meaning it identified 108 of the 1,200 positive-class records in the validation set. Logistic Regression achieved a higher class 1 recall of approximately 70.08%, but had weaker ROC-AUC and Log Loss.

These results show that model selection involves a trade-off between probability-ranking performance and identifying positive-class customers at the default classification threshold. Further threshold evaluation and validation are recommended before deployment.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run the Project

1. Clone or download this repository.
2. Create and activate a Python virtual environment (recommended).
3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Place the permitted dataset files in the `data/` folder.
5. Open the notebook in Jupyter:

   ```bash
   jupyter notebook
   ```

6. Open `notebooks/Financial_Stress_Prediction.ipynb` and run the cells in order.

## Limitations
- The target is a dataset label used for supervised learning; predictions should not be treated as proof that a customer will experience financial stress.
- The dataset is imbalanced, with class 1 representing a minority of the training records.
- The low class 1 recall of the two tree-based models at the default threshold requires further investigation.
- Validation results are estimates from the selected validation split and should not be interpreted as guaranteed real-world performance.

## Author
Add your name and relevant professional links here.
