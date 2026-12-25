# Report sections: Clustering

Written by Kidus Amare. Section 7 goes after Heaven's regression section.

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
