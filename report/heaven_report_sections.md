# Report section: OLAP and EDA

Written by Heaven Addis. This goes into the final report as section 5.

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
