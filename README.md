# Titanic Survival Prediction - Feature Engineering

This project explores data cleaning and feature engineering using the Titanic passenger dataset. The goal is to prepare passenger data for a machine learning model and compare different ways of encoding categorical features.

The work is documented in a Jupyter Notebook.

## What I Worked On

- **Exploratory data analysis:** Inspected the dataset, its columns, data types, and missing values.
- **Missing value handling:** Filled missing passenger ages and embarkation ports using reference data, then handled remaining missing values with median and mode imputation.
- **Feature preparation:** Separated the `Survived` column as the prediction target and removed the `Cabin` column.
- **Categorical encoding:** Compared label encoding with one-hot encoding.
- **Model training:** Used Logistic Regression to evaluate the processed datasets.

## Model Results

The notebook records the following accuracy scores using an 80/20 train-test split:

| Encoding method | Accuracy |
|---|---:|
| Label encoding | 84.35% |
| One-hot encoding | 85.11% |

These are the results from the notebook's current experiment.

## Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Repository Structure

```text
FeatureEngineering/
├── Feature Engineering.ipynb
├── README.md
└── .gitignore
```

## Running the Notebook

### Requirements

- Python 3
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- scikit-learn

Install the packages:

```bash
pip install jupyter pandas numpy matplotlib scikit-learn
```

Start Jupyter:

```bash
jupyter notebook
```

Open `Feature Engineering.ipynb` and run the cells.

**Note:** The notebook currently references three CSV files (`titanic.csv`, `Titanic_Ages_missing.csv`, and `Titanic_Ages - Embarked.csv`) that are not included in this repository. Add those files or update the notebook to use an accessible dataset before expecting it to run from a fresh clone.
