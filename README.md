# Salary Prediction (Linear Regression)

A beginner machine learning project that predicts a person's salary from their years of experience, using simple linear regression.

## Files
| File | What it is |
|---|---|
| `salary.csv` | 100 rows: `years_experience`, `salary` (generated sample data, not real salaries) |
| `analysis.ipynb` | The notebook: load, explore, train, test, predict |
| `requirements.txt` | Python packages needed |

## Steps in the notebook
1. Load the data with pandas
2. Plot experience against salary
3. Split the data 80% train / 20% test
4. Train a `LinearRegression` model
5. Check accuracy with R² and Mean Absolute Error
6. Draw the best-fit line
7. Predict the salary for a new value

## Results
- Learned formula: **salary ≈ 6,566 × years + 29,601**
- **R² = 0.93** on the test data (the line explains 93% of the variation)
- **MAE ≈ $4,888** (predictions are off by about this much on average)
- Example: 5 years of experience → about **$62,433**

## How to run
```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```
