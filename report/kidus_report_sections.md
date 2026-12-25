# Report sections: Clustering, Methods

Written by Kidus Amare. Section 7 goes after Heaven's regression section. The methods section goes before the results, after section 4.

## 7. Clustering

### 7.1 Method

We grouped the cars with K-Means on displacement, horsepower, weight and acceleration, after scaling them. mpg and origin were not used, so we could compare the groups on them afterwards. We kept the outliers because the big V8 cars are a real group.

### 7.2 Number of groups

| k | Inertia | Silhouette |
|---|---|---|
| 2 | 621 | 0.57 |
| 3 | 448 | 0.39 |
| 4 | 332 | 0.40 |
| 5 | 278 | 0.38 |

The silhouette score prefers two groups, but that only separates the V8 cars from the rest. We chose three because the groups are more useful for a manufacturer. This was our decision, and the price is that the small and middle groups overlap a little.

### 7.3 The segments

| Segment | Cars | Weight (lb) | Horsepower | mpg | USA / Japan / Europe |
|---|---|---|---|---|---|
| Small and light | 190 | 2,245 | 77 | 29.7 | 63 / 73 / 54 |
| Middle | 111 | 3,187 | 100 | 20.8 | 89 / 6 / 16 |
| Big and powerful | 97 | 4,144 | 162 | 14.5 | 97 / 0 / 0 |

![The three groups](figures/06_segments.png)

Big cars went from 46% of the cars in 1970-73 to 8% in 1978-82, and small cars from 36% to 59%. mpg also went up inside each segment between the first and the last period. So the average improved because there were fewer big cars and because the cars themselves got better.

![Share of each group by period](figures/06_segments_over_time.png)

### 7.4 Limits

- The number of groups was our choice.
- The data covers 1970 to 1982 only.

## Methods: how we kept the results honest

We followed five rules in every model notebook.

| Rule | How we followed it |
|---|---|
| No data leakage | Filling missing horsepower and scaling happen inside a scikit-learn pipeline, so they are learned from the 298 training cars only. Tuning uses only the training cars, and the 100 test cars are used once, for the final scores. |
| Cross-validation | The decision tree was tuned with 5-fold cross-validation, and linear regression was chosen over the tree from cross-validation scores, not from the test set. This suits a small dataset of 398 cars. |
| Appropriate metrics | Regression is measured with RMSE, MAE and R². Clustering is measured with inertia and silhouette. |
| Overfitting | Every model shows its training, cross-validation and test scores side by side. The tree with no limit scored R² 1.00 on training but 0.79 on test, and tuning closed most of that gap. |
| Reproducibility | `random_state=42` is used everywhere, the split is fixed at 75/25, package versions are pinned in `uv.lock`, and notebooks 04 and 05 end with a table of their settings and scores. |
