# Report sections: OLAP and EDA, Regression

Written by Heaven Addis. These go into the final report as sections 5 and 6.

## 5. OLAP and EDA

All numbers in this section come from the warehouse view `dw.v_car` (notebook 03).

### 5.1 Efficiency by period and origin

The average over all 398 cars is 23.5 mpg. Rolling up by period and origin gives this:

| Origin | 1970-73 | 1974-77 | 1978-82 |
|---|---|---|---|
| USA | 16.0 | 19.0 | 25.3 |
| Europe | 24.7 | 25.8 | 32.5 |
| Japan | 24.7 | 28.1 | 33.5 |
| All | 18.5 | 21.9 | 28.8 |

Every origin improved, and the US is the lowest in each period. Drilling down into 1978-82 shows that most of the jump happened in one step, from 25.1 mpg in 1979 to 33.7 in 1980.

![Average mpg by model year](figures/03_mpg_over_time.png)

### 5.2 Country or car size?

The US average is low, but all 103 cars with 8 cylinders in the data are American. When we compare only 4-cylinder cars, the US (27.8) and Europe (28.4) are nearly equal, and Japan is first with 31.6. So the US gap is mostly about building bigger cars.

### 5.3 Did cars only get lighter?

Average weight fell from 3,373 lb in 1970 to 2,454 lb in 1982. To see if that explains everything, we compared cars inside the same weight group. mpg still went up in each group. For cars under 2,500 lb it went from 24.9 to 35.1. So lighter cars are one part of the improvement and better cars at the same weight are the other.

![mpg by weight group](figures/03_mpg_by_weight_group.png)

### 5.4 Which specifications go with mpg?

The strongest correlations with mpg are weight (-0.83), displacement (-0.80), horsepower (-0.78) and cylinders (-0.78). These four are also strongly related to each other. Cylinders and displacement have a correlation of 0.95. This is multicollinearity, and it makes it hard to say how much each one does alone.

![Weight and mpg](figures/03_weight_vs_mpg.png)

We kept the 10 cars with unusually high horsepower because they are all real V8 cars. One of them, the Buick estate wagon, has a weight (3,086 lb) that looks too low and may be an error in the source.

## 6. Regression

### 6.1 Method

We predict mpg from cylinders, displacement, horsepower, weight, acceleration, model year and origin. 298 cars were used for training and 100 for testing. Filling the 6 missing horsepower values and scaling happen inside a pipeline, so they are learned from the training cars only. The decision tree was tuned with 5-fold cross-validation on the training cars, and the final model was chosen from cross-validation scores, not from the test set.

### 6.2 Results

| Model | RMSE | MAE | R2 test | R2 train |
|---|---|---|---|---|
| Baseline (average) | 7.54 | 6.15 | 0.00 | 0.00 |
| Linear regression | 2.99 | 2.34 | 0.84 | 0.82 |
| Decision tree, no limit | 3.43 | 2.36 | 0.79 | 1.00 |
| Decision tree, tuned | 2.93 | 2.08 | 0.85 | 0.92 |

The tree without limits memorised the training cars (R2 of 1.00) and did worse on new ones. Limiting it to a depth of 5 with at least 3 cars in each group fixed most of that.

The tuned tree and linear regression are practically tied. The difference is 0.06 mpg on 100 cars, and in cross-validation linear regression was better in three of the five folds. We recommend linear regression because it is simpler.

![Predicted and real mpg](figures/04_linear_predicted_vs_real.png)

### 6.3 Which specifications matter the most?

Linear regression gave displacement a positive coefficient (+1.65), which would mean bigger engines save fuel. That comes from multicollinearity, so we did not rank by coefficients. Permutation importance puts weight first for linear regression and displacement first for the tree. Both agree that model year matters.

Our answer to question 1 is that the size of the car and its engine matters the most, followed by model year.

![Importance](figures/04_importance.png)

### 6.4 Limits

- The data has only 398 cars, all from 1970 to 1982.
- The linear model predicts too low for the most efficient cars. For the 9 test cars above 35 mpg it was about 3 mpg too low on average.
- We split the cars randomly. Training on old years and testing on newer ones would be a harder test.
