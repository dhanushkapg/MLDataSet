# Practice Datasets

Small CSV files used for machine learning practice.

| File | Contents |
|---|---|
| `StudentDataSet.CSV` | About 120 rows of four numeric values with a pass/fail label |
| `StdNewDataSet.csv` | About 30 rows in the same format without the label, for testing predictions |

Neither file has a header row, so load them with `pd.read_csv(path, header=None)`.
