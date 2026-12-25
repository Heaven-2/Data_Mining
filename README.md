# Predicting Car Fuel Efficiency from Vehicle Specifications

We use data about 398 cars from 1970 to 1982 to find out which specifications affect fuel efficiency (mpg), and how well mpg can be predicted from them.

**Group members**

| Name | ID | Main part |
|---|---|---|
| Dagim Adgolign | BITS/UGR/0115/24 | Data exploration and data warehouse |
| Heaven Addis | BITS/UGR/0129/24 | OLAP, EDA and regression |
| Kidus Amare | BITS/UGR/0135/24 | Clustering, report and presentation |

## Questions

1. Which vehicle specifications have the greatest effect on fuel efficiency, and how accurately can mpg be predicted from them?
2. What natural segments of cars exist, and how do they differ in efficiency?
3. How did efficiency differ between US, Japanese and European cars, and how did it change over time?

| Question | Answered by | Notebook |
|---|---|---|
| 1 | Correlations, then a baseline, linear regression and a tuned decision tree, with feature importance | 03, 04 |
| 2 | K-Means with 3 clusters | 05 |
| 3 | OLAP queries and charts | 03 |

## Notebooks

Run them in this order. 02 needs the raw table from 01, and the others need the warehouse from 02.

| Notebook | What it does |
|---|---|
| `01_explore_source_data` | Loads the CSV into DuckDB and finds the data problems |
| `02_build_star_schema` | Cleans the data, builds the star schema and checks it |
| `03_olap_eda` | OLAP queries and charts |
| `04_regression` | Predicts mpg with linear regression and a decision tree |
| `05_clustering` | Groups similar cars with K-Means |

## How we keep the results honest

- **No data leakage:** filling missing values and scaling happen inside a pipeline, so they are learned from the training cars only. The 100 test cars are used once, at the end.
- **Cross-validation:** settings are tuned and models are compared with 5-fold cross-validation on the training cars.
- **Metrics:** RMSE, MAE and R2 for regression; inertia and silhouette for K-Means.
- **Overfitting:** every model shows its train, cross-validation and test scores side by side.
- **Reproducibility:** `random_state=42` everywhere, and `uv.lock` fixes the package versions. Each model notebook ends with a table of its settings and scores.

## How to run

You need Python 3.14 and [uv](https://docs.astral.sh/uv/).

```bash
git clone <repo link>
cd Data_Mining
uv sync
uv run jupyter lab
```

Open the `notebooks` folder and use **Restart Kernel and Run All Cells** on 01, then 02, then the rest. The database `data/warehouse/cars.duckdb` is not in the repo. Notebook 01 creates it.

If a notebook says the database is locked, shut down the kernel of the notebook that still has it open.

## Results so far

- **Size matters the most.** Weight (-0.83) and displacement (-0.80) have the strongest correlation with mpg. They are closely related, so we can't fully separate their effects. Model year comes next.
- **mpg can be predicted with an average mistake of a bit more than 2 mpg.**

| Model | RMSE | MAE | R2 |
|---|---|---|---|
| Baseline (always the average) | 7.54 | 6.15 | 0.00 |
| Linear regression | 2.99 | 2.34 | 0.84 |
| Decision tree, tuned | 2.93 | 2.08 | 0.85 |

- **Cars improved over time.** The average went from 18.5 mpg in 1970-73 to 28.8 in 1978-82. They got lighter, but cars of similar weight also improved.
- **US cars are less efficient mostly because they are bigger.** With 4-cylinder cars only, the US (27.8) is close to Europe (28.4). Japan is still first (31.6).

## Data

[Automobile Dataset](https://www.kaggle.com/datasets/tawfikelmetwally/automobile-dataset) from Kaggle. The file is in `data/raw` and we never edit it.

The data is small and old, so the results should not be used for modern cars.
