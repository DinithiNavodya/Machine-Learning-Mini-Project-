### 4.X Target Variable Distribution and Class Imbalance Analysis

Prior to conducting exploratory analysis of individual features, an examination of the 
target variable distribution was performed to assess the balance of classes within the 
dataset. The target variable `y` represents whether a client subscribed to a term deposit 
following the bank's direct marketing campaign, taking a binary value of either **"yes"** 
(subscribed) or **"no"** (did not subscribe).

As illustrated in **Figure X**, the dataset exhibits a pronounced class imbalance. Of the 
41,176 total records, **36,537 records (88.73%)** belong to the negative class — clients 
who did not subscribe to a term deposit — while only **4,639 records (11.27%)** belong to 
the positive class — clients who did subscribe. This yields a majority-to-minority class 
ratio of approximately **7.88:1**, which is classified as a **severe class imbalance** 
under standard machine learning assessment criteria.

---

### 4.X.1 Implications of Class Imbalance

The severity of this imbalance carries significant implications for both the analytical 
and modeling phases of this study. From a behavioral perspective, the low subscription 
rate is consistent with the economic conditions prevailing during the dataset's collection 
period of **2008–2010**, which coincides with the **Global Financial Crisis**. During this 
period, widespread financial uncertainty, declining consumer confidence, and rising 
unemployment levels in Portugal are likely to have made customers significantly more 
reluctant to commit financial resources to term deposit products. The class distribution 
therefore not only reflects a modeling challenge but also serves as a direct indicator of 
the economic climate's impact on customer financial decision-making behavior.

From a machine learning perspective, a naive classifier that simply predicts "no" for 
every instance would achieve an accuracy of **88.73%** — a misleadingly high figure that 
entirely fails to identify any subscribing customers. This underscores the inadequacy of 
accuracy alone as a performance metric for this dataset and justifies the adoption of more 
informative evaluation metrics such as **Precision, Recall, F1-Score, and AUC-ROC** in 
the model evaluation phase of this study.

---

### 4.X.2 Justification for SMOTE Application

The identified imbalance ratio of **7.88:1** directly justifies the application of a 
resampling strategy prior to model training. This study employs the **Synthetic Minority 
Oversampling Technique (SMOTE)** to address this imbalance. Unlike random oversampling, 
which simply duplicates existing minority class records, SMOTE generates **synthetic 
samples** by interpolating between existing minority class observations in feature space. 
This approach enriches the minority class representation without introducing exact 
duplicates, reducing the risk of overfitting while enabling classifiers to learn more 
balanced and generalizable decision boundaries.

It is important to note that SMOTE was applied **exclusively to the training set** 
following the train-test split, ensuring that no synthetic samples influenced the test 
set evaluation — thereby preserving the integrity and realism of the model performance 
assessment.

---

> **Figure X:** Target Variable (y) Class Imbalance Analysis — Bank Marketing Dataset 
> (2008–2010). Left: Absolute count distribution. Centre: Proportional distribution 
> showing 88.73% non-subscription and 11.27% subscription rate. Right: Percentage 
> comparison highlighting the severe 7.88:1 class imbalance ratio.

![alt text](image.png)