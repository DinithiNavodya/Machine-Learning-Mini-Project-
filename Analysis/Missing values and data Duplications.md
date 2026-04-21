**Missing Values and Data Duplicate Values**

In the original data set the missing values for each attribute and their percentages are given below


| Attribute      |   Total Missing Count |   Total Missing Value Percentage (%) |
|:---------------|----------------------:|-------------------------------------:|
| age            |                     0 |                                 0    |
| job            |                   330 |                                 0.8  |
| marital        |                    80 |                                 0.19 |
| education      |                  1731 |                                 4.2  |
| default        |                  8597 |                                20.87 |
| housing        |                   990 |                                 2.4  |
| loan           |                   990 |                                 2.4  |
| contact        |                     0 |                                 0    |
| month          |                     0 |                                 0    |
| day_of_week    |                     0 |                                 0    |
| duration       |                     0 |                                 0    |
| campaign       |                     0 |                                 0    |
| pdays          |                     0 |                                 0    |
| previous       |                     0 |                                 0    |
| poutcome       |                     0 |                                 0    |
| emp.var.rate   |                     0 |                                 0    |
| cons.price.idx |                     0 |                                 0    |
| cons.conf.idx  |                     0 |                                 0    |
| euribor3m      |                     0 |                                 0    |
| nr.employed    |                     0 |                                 0    |
| y              |                     0 |                                 0    |



-- In the original dataset there are 12 duplicated rows 
no of duplicates: 12
|   age | job         | marital   | education           | default   | housing   | loan   | contact   | month   | day_of_week   |   duration |   campaign |   pdays |   previous | poutcome    |   emp.var.rate |   cons.price.idx |   cons.conf.idx |   euribor3m |   nr.employed | y   |
|------:|:------------|:----------|:--------------------|:----------|:----------|:-------|:----------|:--------|:--------------|-----------:|-----------:|--------:|-----------:|:------------|---------------:|-----------------:|----------------:|------------:|--------------:|:----|
|    39 | blue-collar | married   | basic.6y            | no        | no        | no     | telephone | may     | thu           |        124 |          1 |     999 |          0 | nonexistent |            1.1 |           93.994 |           -36.4 |       4.855 |        5191   | no  |
|    36 | retired     | married   | unknown             | no        | no        | no     | telephone | jul     | thu           |         88 |          1 |     999 |          0 | nonexistent |            1.4 |           93.918 |           -42.7 |       4.966 |        5228.1 | no  |
|    27 | technician  | single    | professional.course | no        | no        | no     | cellular  | jul     | mon           |        331 |          2 |     999 |          0 | nonexistent |            1.4 |           93.918 |           -42.7 |       4.962 |        5228.1 | no  |
|    47 | technician  | divorced  | high.school         | no        | yes       | no     | cellular  | jul     | thu           |         43 |          3 |     999 |          0 | nonexistent |            1.4 |           93.918 |           -42.7 |       4.962 |        5228.1 | no  |
|    32 | technician  | single    | professional.course | no        | yes       | no     | cellular  | jul     | thu           |        128 |          1 |     999 |          0 | nonexistent |            1.4 |           93.918 |           -42.7 |       4.968 |        5228.1 | no  |
|    55 | services    | married   | high.school         | unknown   | no        | no     | cellular  | aug     | mon           |         33 |          1 |     999 |          0 | nonexistent |            1.4 |           93.444 |           -36.1 |       4.965 |        5228.1 | no  |
|    41 | technician  | married   | professional.course | no        | yes       | no     | cellular  | aug     | tue           |        127 |          1 |     999 |          0 | nonexistent |            1.4 |           93.444 |           -36.1 |       4.966 |        5228.1 | no  |
|    39 | admin.      | married   | university.degree   | no        | no        | no     | cellular  | nov     | tue           |        123 |          2 |     999 |          0 | nonexistent |           -0.1 |           93.2   |           -42   |       4.153 |        5195.8 | no  |
|    24 | services    | single    | high.school         | no        | yes       | no     | cellular  | apr     | tue           |        114 |          1 |     999 |          0 | nonexistent |           -1.8 |           93.075 |           -47.1 |       1.423 |        5099.1 | no  |
|    35 | admin.      | married   | university.degree   | no        | yes       | no     | cellular  | may     | fri           |        348 |          4 |     999 |          0 | nonexistent |           -1.8 |           92.893 |           -46.2 |       1.313 |        5099.1 | no  |
|    45 | admin.      | married   | university.degree   | no        | no        | no     | cellular  | jul     | thu           |        252 |          1 |     999 |          0 | nonexistent |           -2.9 |           92.469 |           -33.6 |       1.072 |        5076.2 | yes |
|    71 | retired     | single    | university.degree   | no        | no        | no     | telephone | oct     | tue           |        120 |          1 |     999 |          0 | nonexistent |           -3.4 |           92.431 |           -26.9 |       0.742 |        5017.5 | no  |


**When looking at the unique values in each categorical column to spot inconsistencies such as typos, mixed casing, or unexpected categories.** 
**I identified that there is no such values in the data set .**
---------------------------------------------------------------------------------------------------------------------------------------------------
Note on Outlier Detection

In this study, outliers in numerical attributes were detected using the Interquartile Range (IQR) method, a robust and widely accepted statistical technique for identifying extreme values that deviate significantly from the central distribution of data.
For each numerical attribute, the first quartile (Q1) and third quartile (Q3) were computed, and the IQR was derived as the difference between them (IQR = Q3 − Q1). Any observation falling below the lower bound (Q1 − 1.5 × IQR) or above the upper bound (Q3 + 1.5 × IQR) was flagged as an outlier. The upper bound represents the maximum acceptable value within the normal range, and all data points beyond this threshold were counted and reported as outliers.

To complement the statistical detection, boxplots were constructed for each numerical attribute, providing a visual representation of the data distribution, the interquartile range, and the positions of outlier observations — marked distinctly in red. Each boxplot was annotated with the computed upper bound and the total count and percentage of detected outliers, enabling a transparent and interpretable assessment of data noise across all numerical features prior to any encoding or model training.

![alt text](image-1.png)

===== OUTLIER SUMMARY =====

| Attribute      |   Total Count |   Upper Bound (Max) |   Outlier Count |   Outlier (%) |
|:---------------|--------------:|--------------------:|----------------:|--------------:|
| age            |         41188 |               69.5  |             469 |          1.14 |
| duration       |         41188 |              644.5  |            2963 |          7.19 |
| campaign       |         41188 |                6    |            2406 |          5.84 |
| pdays          |         41188 |              999    |            1515 |          3.68 |
| previous       |         41188 |                0    |            5625 |         13.66 |
| emp.var.rate   |         41188 |                6.2  |               0 |          0    |
| cons.price.idx |         41188 |               95.37 |               0 |          0    |
| cons.conf.idx  |         41188 |              -26.95 |             447 |          1.09 |
| euribor3m      |         41188 |               10.39 |               0 |          0    |
| nr.employed    |         41188 |             5421.6  |               0 |          0    |
