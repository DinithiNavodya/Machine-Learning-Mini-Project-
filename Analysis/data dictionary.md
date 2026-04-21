**UCI Bank Marketing Dataset**

data source:  https://www.kaggle.com/code/fthoowl/bank-marketing-coding-practice

Dataset Description: UCI Bank Marketing Dataset

**Source & Origin**

The data is related to direct marketing campaigns of a Portuguese banking institution. The campaigns were conducted via phone calls, and often more than one contact to the same client was required to determine whether a bank term deposit would be subscribed (outcome: 'yes' or 'no'). UCI Machine Learning Repository The dataset was originally published and analyzed by Sérgio Moro, Paulo Rita, and Paulo Cortez, and is available through the UCI Machine Learning Repository (DOI: 10.24432/C5K306). 

**Objective**

The classification goal is to predict if a client will subscribe to a term deposit (variable y). UCI Machine Learning Repository
Dataset Variants
There are four dataset variants available: 

    (1) bank-additional-full.csv with all 41,188 examples and 20 input features, ordered by date from May 2008 to November 2010;
    (2) bank-additional.csv with 10% of examples (4,119), randomly selected; 
    (3) bank-full.csv with all examples but only 17 inputs (an older version);
    (4) bank.csv with 10% of examples and 17 inputs. UCI Machine Learning Repository


Features / Variables

The dataset contains 20 input variables grouped into four categories:

**Client Demographics** — age, job type, marital status, education level, credit default status, housing loan, and personal loan.

**Last Contact Information** — contact communication type, last contact month, day of the week, and call duration.

**Campaign Information** — number of contacts during this campaign, days since last contact from a previous campaign, number of previous contacts, and outcome of the previous campaign.

**Socioeconomic** — employment variation rate, consumer price index, consumer confidence index, Euribor 3-month rate, and number of employees. GitHub

**Target Variable**
The binary target variable y indicates whether the client subscribed to a term deposit ('yes' / 'no').

Key Characteristics

The full table contains 41,188 rows and 21 columns, with 20 columns providing information about each client. 
There are no missing values in the dataset.
However, the target variable is highly imbalanced Medium — the majority of clients did not subscribe.
The dataset covers the period May 2008 to November 2010, capturing the economic downturn period in Europe



| Column Name    | Data Type   | Data type   | Data Sub type   |   Missing Values | Description                                                                                                                                           |
|:---------------|:------------|:------------|:----------------|-----------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------|
| age            | int64       | metric      | Discrete        |                0 | 0 age of customer                                                                                                                                     |
| job            | str         | categorical | Nominal         |                0 | 1 type of job                                                                                                                                         |
| marital        | str         | categorical | Nominal         |                0 | 2 marital status                                                                                                                                      |
| education      | str         | categorical | Ordinal         |                0 | 3 highest degree of customer                                                                                                                          |
| default        | str         | categorical | Nominal         |                0 | 4 has credit in default?                                                                                                                              |
| housing        | str         | categorical | Nominal         |                0 | 5 has housing loan?                                                                                                                                   |
| loan           | str         | categorical | Nominal         |                0 | 6 has personal loan?                                                                                                                                  |
| contact        | str         | categorical | Nominal         |                0 | 7 contact communication type                                                                                                                          |
| month          | str         | categorical | Ordinal         |                0 | 8 last contact month of year                                                                                                                          |
| day_of_week    | str         | categorical | Ordinal         |                0 | 9 last contact day of the week                                                                                                                        |
| duration       | int64       | metric      | Continuous      |                0 | 10 time period of the day of the last contact                                                                                                         |
| campaign       | int64       | metric      | Discrete        |                0 | 11 number of contacts performed during this campaign and for this client                                                                              |
| pdays          | int64       | metric      | Discrete        |                0 | 12 number of days that passed by after the client was last contacted from a previous campaign and "999" means the client was not previously contacted |
| previous       | int64       | metric      | Discrete        |                0 | 13 number of contacts performed before this campaign and for this client                                                                              |
| poutcome       | str         | categorical | Nominal         |                0 | 14 outcome of the previous marketing campaign                                                                                                         |
| emp.var.rate   | float64     | metric      | Continuous      |                0 | 15 employment variation rate - quarterly indicator                                                                                                    |
| cons.price.idx | float64     | metric      | Continuous      |                0 | 16 consumer price index - monthly indicator                                                                                                           |
| cons.conf.idx  | float64     | metric      | Continuous      |                0 | 17 consumer confidence index - monthly indicator                                                                                                      |
| euribor3m      | float64     | metric      | Continuous      |                0 | 18 euribor 3 month rate - daily indicator                                                                                                             |
| nr.employed    | float64     | metric      | Continuous      |                0 | 19 number of employees - quarterly indicator                                                                                                          |
| y              | str         | categorical | Nominal         |                0 | 20 has the client subscribed a term deposit?                                                                                                          |                                                                                        |                                                |



no of records = (41188, 21) rows and columns

Prepared by - Yukesh Marudhasalam