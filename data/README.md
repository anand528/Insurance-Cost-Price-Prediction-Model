# Dataset

Place the insurance dataset CSV file in this directory before running the notebook.

The dataset is not included in this repository package. Obtain it from the original authorized source and check its license and redistribution terms before committing or sharing it.

After placing the CSV here, update the notebook's `pd.read_csv(...)` path to match the exact filename, for example:

```python
data = pd.read_csv("data/your_insurance_dataset.csv")
```

The `.gitignore` file excludes local CSV and Excel dataset files by default.
