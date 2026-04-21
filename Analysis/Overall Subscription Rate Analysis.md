### 4.X Overall Subscription Rate Analysis

#### 4.X.1 Overall Subscription Rate

An analysis of the overall subscription rate across the entire dataset reveals that only 
**4,639 customers (11.27%)** out of a total of **41,176 contacted** ultimately subscribed 
to the bank's term deposit product, while the remaining **36,537 customers (88.73%)** 
declined. This exceptionally low overall conversion rate of 11.27% reflects the 
challenging marketing environment faced by the Portuguese banking institution during the 
**2008–2010 Global Financial Crisis** period, during which widespread economic uncertainty, 
declining consumer confidence, and financial instability significantly dampened customer 
willingness to commit to long-term financial products such as term deposits.

From a campaign effectiveness standpoint, this figure indicates that for every **100 
customers contacted**, approximately **11 subscribed** — underscoring the critical 
importance of identifying and targeting the right customer segments rather than conducting 
broad, undifferentiated outreach. This finding directly motivates the machine learning 
approach adopted in this study, where the goal is to build predictive models capable of 
identifying the specific customer characteristics most strongly associated with a positive 
subscription outcome.

---

#### 4.X.2 Monthly Subscription Rate Analysis

A disaggregated analysis of subscription rates by month reveals substantial variation 
across the campaign period, with rates ranging from a low of **6.44% in May** to a high 
of **50.55% in March**. As illustrated in **Figure X**, five months recorded subscription 
rates above the overall average of 11.27% — namely **March (50.55%), April (20.49%), 
September (44.91%), October (43.93%), and December (48.90%)** — while the remaining 
months of May, June, July, August, and November all fell below the average threshold.

This bimodal pattern of monthly performance — with strong subscription rates concentrated 
in early spring and the final quarter of the year, contrasted against consistently weak 
performance during the summer months — carries meaningful implications in the context of 
the economic crisis period. The particularly strong performance observed in **March, 
September, October, and December** may reflect periods of relative economic stabilization 
or targeted campaign intensification during those months, while the persistently low rates 
during the **May through August** period coincide with heightened economic turbulence and 
deteriorating consumer sentiment during the peak years of the financial crisis.

---

#### 4.X.3 Total Subscription Volume by Month

While the monthly subscription rate analysis provides insight into campaign conversion 
efficiency, an examination of the total volume of subscriptions by month reveals a 
complementary pattern. As shown in **Figure X (lower left)**, **May recorded the highest 
absolute number of subscriptions (886)** despite having the lowest subscription rate 
(6.44%), indicating that May was the most heavily contacted month in terms of campaign 
volume. This inverse relationship between contact volume and conversion rate in May 
suggests that high-frequency, undifferentiated outreach during economically unfavorable 
periods yields diminishing returns — a finding with direct practical implications for 
campaign resource allocation.

In contrast, months such as **March and December**, which recorded the highest 
subscription rates (50.55% and 48.90% respectively), had comparatively lower absolute 
subscription counts of **539 and 89** respectively, suggesting that these months may have 
involved more targeted or selective outreach to higher-potential customer segments.

---

#### 4.X.4 Subscription Rate Trend Analysis

The subscription rate trend line presented in **Figure X (lower right)** further 
illustrates the cyclical nature of campaign performance across the year. The trend 
exhibits a sharp decline from the peak rate of **50.55% in March** to the trough of 
**6.44% in May**, followed by a gradual recovery through the summer months and a strong 
resurgence in the September–October window, before a brief dip in November and a 
dramatic recovery to **48.90% in December**.

This cyclical pattern is particularly significant when viewed through the lens of the 
**2008–2010 economic crisis context**. The recovery of subscription rates in the final 
quarter of the year — September through December — may reflect a period of cautious 
economic stabilization following the acute phase of the financial crisis, during which 
customers became incrementally more receptive to financial savings products such as term 
deposits as a means of protecting their assets in an uncertain economic environment.

---

#### 4.X.5 Summary of Key Findings

| Metric                  | Value           | Interpretation                          |
|-------------------------|-----------------|-----------------------------------------|
| Overall Subscription Rate | 11.27%        | Low — reflects economic crisis conditions |
| Best Performing Month   | March — 50.55%  | Highest conversion efficiency           |
| Worst Performing Month  | May — 6.44%     | High volume, low conversion             |
| Months Above Average    | Mar, Apr, Sep, Oct, Dec | Early spring & year-end peaks   |
| Months Below Average    | May, Jun, Jul, Aug, Nov | Summer slump pattern            |
| Imbalance Ratio         | 7.88:1          | Severe — justifies SMOTE treatment      |

These findings collectively suggest that the **timing of campaign contact** is a 
significant behavioral determinant of subscription outcomes, and that the macroeconomic 
conditions of the crisis period introduced a strong seasonal dimension to customer 
receptiveness. These insights will be further explored in the bivariate and feature 
importance analyses presented in subsequent sections of this study.