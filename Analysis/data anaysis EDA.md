## 4.X Economic Indicators Analysis

### 4.X.1 Overview

A distinctive dimension of this study lies in its analysis of macroeconomic indicators 
captured during the **2008–2010 Global Financial Crisis** period. Unlike conventional 
customer demographic features, the economic indicators embedded in this dataset — namely 
the **Euribor 3-month rate (euribor3m)**, **employment variation rate (emp.var.rate)**, 
**consumer price index (cons.price.idx)**, **consumer confidence index (cons.conf.idx)**, 
and **number of employees (nr.employed)** — reflect the broader macroeconomic environment 
at the time each customer was contacted. Analysing these indicators provides a unique 
opportunity to understand how the prevailing financial climate shaped customer subscription 
behavior during one of the most severe economic downturns in modern European history.

---

### 4.X.2 Distribution of Economic Indicators

As illustrated in **Figure X**, the distributions of the five economic indicators reveal 
several important structural characteristics of the dataset's temporal context.

The **Euribor 3-month rate** exhibits a strongly **bimodal distribution**, with one cluster 
concentrated around **1.0–1.5%** and a dominant second cluster around **4.5–5.0%**, with 
a mean of **3.621** and a median of **4.857**. The pronounced gap between the mean and 
median indicates a left-skewed distribution, reflecting the sharp decline in the Euribor 
rate during the acute phase of the financial crisis.

The **employment variation rate** displays a multimodal distribution with a mean of 
**0.082** and a median of **1.1**, with notable concentrations at approximately **-3.0**, 
**-1.5**, and **1.4**. The **consumer price index** is concentrated between **92 and 95**, 
with a mean of **93.576**. The **consumer confidence index** is heavily concentrated in 
the **-40 to -35** range with a mean of **-40.503**, reflecting persistently negative 
consumer sentiment. The **number of employees** shows a bimodal pattern around **5,100** 
and **5,200**, with a mean of **5,167**.

---

### 4.X.3 Economic Indicators vs Subscription Outcome

The boxplot analysis reveals strikingly consistent differences in economic conditions 
between subscription groups across all five indicators.

**Euribor 3-Month Rate:** Customers who did not subscribe were contacted under a mean 
Euribor rate of **3.811%**, while subscribing customers experienced a mean of **2.123%** 
— a difference of **1.688 percentage points**. Lower Euribor rates are associated with 
periods of deeper economic stress, which may have incentivized customers to seek the 
stability of term deposit products.

**Employment Variation Rate:** Non-subscribing customers were contacted during periods 
averaging **0.249**, while subscribing customers corresponded to periods averaging 
**-1.233** — a difference of **1.482 points**. Negative employment variation rates 
indicate workforce contraction, suggesting customers in deteriorating labour markets 
sought financial security through term deposits.

**Consumer Price Index:** A modest difference of **0.249** was observed (93.604 vs 
93.355), consistent with subscribing customers being contacted during periods of slightly 
lower consumer prices.

**Consumer Confidence Index:** Non-subscribing customers had a mean of **-40.594**, while 
subscribing customers showed a marginally higher mean of **-39.793** — a difference of 
**0.801 points**. Both groups exhibit deeply negative values, but the subscribing group 
shows marginally less negative sentiment.

**Number of Employees:** The largest absolute difference was observed here — **5,176** 
(No) vs **5,095** (Yes) — a difference of **81 employees**, with lower employment numbers 
corresponding to higher subscription propensity.

---

### 4.X.4 Euribor 3-Month Rate — Detailed Analysis

The analysis across Euribor ranges reveals a clear inverse relationship with subscription 
behavior. Customers contacted during the **0–1% range** subscribed at **45.71%** — over 
four times the overall average. The **1–2% range** yielded **15.79%**, while rates dropped 
sharply to **7.14%** (3–4%), **4.82%** (4–5%), and an anomalous **55.56%** in the 5–6% 
range, which may reflect a targeted campaign phase at the onset of the crisis period.

---

### 4.X.5 Employment Variation Rate — Detailed Analysis

The highest subscription rate of **43.64%** was recorded in the **-4 to -3 range**, 
followed by **35.68%** (-3 to -2) and **20.44%** (-2 to -1). In contrast, relatively 
stable conditions yielded only **6.31%** (-1 to 0) and **4.61%** (1 to 2). The sharp 
monotonic decline in subscription rates as employment variation rises from negative to 
positive confirms that **the worse the employment environment, the more receptive 
customers were to term deposit products**.

---

### 4.X.6 Consumer Confidence Index — Detailed Analysis

The highest subscription rates were observed in the **-35 to -30** (43.47%) and 
**-30 to -25** (40.11%) ranges — the least negative confidence levels. Rates were 
considerably lower in the most pessimistic ranges: **14.02%** (-51 to -45), **8.69%** 
(-45 to -40), and **6.48%** (-40 to -35). This suggests a confidence threshold below 
which customers become too financially anxious to commit to savings products.

---

### 4.X.7 Correlation Analysis

The **number of employees** exhibits the strongest negative correlation at **-0.355**, 
followed by **euribor3m** (-0.308), **emp.var.rate** (-0.298), and **cons.price.idx** 
(-0.136). The **cons.conf.idx** is the only indicator with a positive correlation 
(+0.055). 

Critically, the inter-indicator correlation matrix reveals extreme multicollinearity: 
euribor3m and emp.var.rate share a correlation of **0.972**, euribor3m and nr.employed 
share **0.945**, and emp.var.rate and nr.employed share **0.907**. These near-perfect 
correlations indicate these features capture the same underlying crisis dimension and 
must be carefully considered during feature selection.

---

### 4.X.8 Summary of Economic Indicator Findings

| Indicator       | No (Mean) | Yes (Mean) | Difference | Correlation with y |
|-----------------|-----------|------------|------------|--------------------|
| euribor3m       | 3.811     | 2.123      | 1.688      | -0.308             |
| emp.var.rate    | 0.249     | -1.233     | 1.482      | -0.298             |
| cons.price.idx  | 93.604    | 93.355     | 0.249      | -0.136             |
| cons.conf.idx   | -40.594   | -39.793    | 0.801      | +0.055             |
| nr.employed     | 5176.17   | 5095.12    | 81.05      | -0.355             |

Collectively, these findings suggest that customers were significantly more likely to 
subscribe during periods of **low interest rates, declining employment, and suppressed 
consumer prices** — hallmarks of the 2008–2010 Global Financial Crisis. Economic 
adversity appears to have increased customers' motivation to seek secure, fixed-return 
savings instruments as a hedge against broader economic uncertainty — a finding with 
direct practical implications for bank marketing strategy during future economic downturns.