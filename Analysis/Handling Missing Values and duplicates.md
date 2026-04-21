**Handling Missing Values**

    1.Missing values in the ‘job’ column (0.8%) were imputed using the mode (most frequent category) to maintain dataset integrity and avoid data loss.

    2.The ‘marital’ attribute contained 0.19% missing values represented as ‘unknown’. Due to the very low proportion of missing data, these values were replaced using mode imputation to preserve the dataset and maintain the distribution of the feature.

    3.The ‘education’ attribute contained 4.2% missing values labeled as ‘unknown’. Since this represents a non-negligible portion of the dataset, the values were retained as a separate category to preserve the original data distribution and avoid introducing bias through imputation.

    4.The ‘default’ attribute contained 20.87% missing values labeled as ‘unknown’. Due to the high proportion of missing data, imputation techniques such as mode replacement were avoided to prevent bias. 
    
    Instead, ‘unknown’ was retained as a separate category, and an additional binary indicator variable was introduced to capture missingness.

    5.The ‘housing’ and ‘loan’ attributes each contained 2.4% missing values represented as ‘unknown’. Given the relatively low proportion of missing data, these values were imputed using the mode (most frequent category) to maintain dataset consistency while minimizing bias.

    6.The ‘housing’ and ‘loan’ attributes each contained 2.4% missing values represented as ‘unknown’. Given the relatively low proportion of missing data, these values were imputed using the mode (most frequent category) to maintain dataset consistency while minimizing bias.

    
**Handling Duplicate Records**

During the data preprocessing phase, the dataset was examined for duplicate entries to ensure data quality and consistency. A total of 12 duplicate records were identified in the original dataset. These duplicates contained identical values across all attributes, including demographic, financial, and campaign-related features.

Duplicate records can negatively impact machine learning models by introducing redundancy and bias, as certain observations may be over-represented. This can lead to misleading patterns and reduce the generalizability of the model.

Therefore, all duplicate rows were removed using appropriate data cleaning techniques. After this step, the dataset retained only unique observations, ensuring that each data point contributes equally to the analysis and model training process.

This cleaning step improved the reliability and integrity of the dataset, leading to more accurate and unbiased predictive modeling.

## 3.X Data Cleaning — Outlier Treatment

### 3.X.1 Overview

Following the identification of outliers through statistical detection methods, this study applied 
a structured and justified outlier treatment strategy across all numerical attributes of the Bank 
Marketing dataset. The treatment decisions were guided by three core principles: preserving the 
maximum amount of customer behavioral data, maintaining the statistical integrity of each attribute, 
and ensuring that no information leakage occurred during the preprocessing pipeline. Each numerical 
attribute was assessed individually, and treatment methods were selected based on the nature of the 
values present and their behavioral relevance to the research objectives.

---

### 3.X.2 Outlier Detection Using the IQR Method

Outliers in all numerical attributes were identified using the **Interquartile Range (IQR) method**, 
a robust and widely accepted statistical technique for detecting extreme values that deviate 
significantly from the central distribution of data. For each numerical attribute, the first quartile 
(Q1) and third quartile (Q3) were computed, and the IQR was derived as the difference between them 
(IQR = Q3 − Q1). Any observation falling below the **lower bound** (Q1 − 1.5 × IQR) or above the 
**upper bound** (Q3 + 1.5 × IQR) was flagged as an outlier.

To complement the statistical detection, **boxplots** were constructed for each numerical attribute, 
providing a visual representation of the data distribution, the interquartile range, and the positions 
of outlier observations — marked distinctly in red. Each boxplot was annotated with the computed upper 
bound and the total count and percentage of detected outliers, enabling a transparent and interpretable 
assessment of data noise across all numerical features prior to any encoding or model training.

The table below summarizes the outlier detection results across all numerical attributes:

| Attribute | Total Count | Upper Bound | Outlier Count | Outlier (%) |
|-----------|-------------|-------------|---------------|-------------|
| age       | 41188       | 73.0        | 964           | 2.34        |
| duration  | 41188       | 644.5       | 2963          | 7.19        |
| campaign  | 41188       | 6.0         | 2204          | 5.35        |
| pdays     | 41188       | 999.0       | 0             | 0.00        |
| previous  | 41188       | 1.0         | 1918          | 4.66        |

---

### 3.X.3 Winsorization (Capping) of Numerical Attributes

For all applicable numerical attributes, **Winsorization (IQR capping)** was selected as the primary 
outlier treatment method. Under this approach, values falling below the lower bound were capped to the 
lower boundary value, and values exceeding the upper bound were capped to the upper boundary value. 
This technique was preferred over outright removal of outlier records for two key reasons.

First, removing outlier rows would result in a direct loss of customer behavioral records — data that 
carries genuine value for understanding customer decision-making patterns, particularly within the 
economic crisis period of 2008–2010 that this dataset represents. Second, Winsorization preserves the 
complete dataset size while effectively neutralizing the distorting influence of extreme values on model 
training, making it the most appropriate choice for a research context where both data volume and 
distributional integrity are important considerations.

---

### 3.X.4 Special Treatment of the `pdays` Attribute

The attribute `pdays`, representing the number of days elapsed since a client was last contacted 
during a previous marketing campaign, required separate and careful handling and was deliberately 
excluded from the standard Winsorization process. As documented in the original dataset description, 
a value of **999** in this field does not represent an actual elapsed day count but serves as a coded 
indicator that the client had no prior contact history with the bank's marketing campaigns. Applying 
standard capping to this value would introduce a misleading numeric distortion into the data, as 999 
carries categorical rather than continuous meaning.

To fully preserve the behavioral information embedded in this attribute while eliminating the risk of 
numeric misinterpretation, a **dual transformation strategy** was applied. First, a new binary feature 
named **`previously_contacted`** was derived, where a value of **0** indicates no prior contact history 
and a value of **1** indicates prior campaign contact was made. This binary flag cleanly captures the 
presence or absence of prior campaign engagement as a distinct behavioral signal. Second, the value 999 
within the original `pdays` column was replaced with **0**, while all genuine day count values were 
retained unchanged, preserving the recency of prior contact as a continuous behavioral dimension.

Together, these two features provide complementary information — `previously_contacted` captures 
**whether** a prior campaign interaction occurred, while the transformed `pdays` captures **how recently** 
that interaction took place. This distinction carries particular significance in the context of this study, 
as the recency of prior customer engagement during the 2008–2010 economic crisis period may reflect 
meaningful behavioral patterns relevant to term deposit subscription decisions.

| Client Status          | pdays (after transformation) | previously_contacted |
|------------------------|------------------------------|----------------------|
| Never contacted        | 0                            | 0                    |
| Contacted 3 days ago   | 3                            | 1                    |
| Contacted 14 days ago  | 14                           | 1                    |
| Contacted 30 days ago  | 30                           | 1                    |

---

### 3.X.5 Removal of the `duration` Attribute

The attribute `duration` — recording the length of the last telephone call in seconds — was removed 
from the dataset entirely prior to any further preprocessing or model training. Although the outlier 
analysis revealed that this attribute contained **2,963 outliers (7.19%)** with an upper boundary of 
644.5 seconds, the primary justification for its removal was not its outlier behaviour but rather a 
fundamental issue of **data leakage**.

Call duration is not known before a telephone call is initiated — it can only be recorded after the 
call has concluded, at which point the customer's subscription decision has already been made. This 
creates a direct temporal dependency between `duration` and the target variable `y`: customers who 
agreed to subscribe tend to remain on the call longer, while customers who declined tend to end the 
call quickly. As a result, a model trained with `duration` as a feature would not be learning genuine 
pre-call customer behavioral patterns but would instead be learning a reflection of the outcome itself, 
leading to artificially inflated performance metrics that are entirely unreproducible in a real-world 
deployment scenario.

Furthermore, retaining `duration` would directly undermine the core research objective of this study — 
which is to understand **customer behavioral characteristics and segmentation** that drive subscription 
decisions. Including a post-outcome variable would invalidate the behavioral insights derived from the 
model. In alignment with the original dataset documentation and established best practices for building 
realistic and generalizable predictive models, `duration` was therefore excluded from all subsequent 
preprocessing, feature selection, and model training steps in this research.

---

### 3.X.6 Summary of Outlier Treatment Decisions

The table below provides a consolidated summary of all outlier treatment decisions applied during 
this phase of preprocessing:

| Attribute | Outliers Detected | Treatment Applied              | Justification                              |
|-----------|-------------------|--------------------------------|--------------------------------------------|
| age       | 964 (2.34%)       | Winsorization (IQR Capping)    | Preserves data volume, limits extreme influence |
| campaign  | 2204 (5.35%)      | Winsorization (IQR Capping)    | Preserves data volume, limits extreme influence |
| previous  | 1918 (4.66%)      | Winsorization (IQR Capping)    | Preserves data volume, limits extreme influence |
| pdays     | 0 (0.00%)         | 999 → 0 + Binary flag created  | 999 is a code not a numeric value          |
| duration  | 2963 (7.19%)      | Dropped entirely               | Data leakage — post-outcome variable       |

---

pdays and previous clipping was removed as they clipped to zero