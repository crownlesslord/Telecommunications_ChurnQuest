# Telecommunications ChurnQuest — Customer Churn & Revenue Retention

In telecom, losing an existing subscriber costs far more than keeping one—especially when the customers leaving are your highest spenders. In this project, I analyzed **4,250 Airtel subscriber records** across **20 usage, billing, plan, and customer-service variables** to quantify the revenue at risk, pinpoint exact churn tipping points, and build a predictive retention model.

---

## Business Context & Problem

Airtel observed a steady loss of subscribers (`14.07%` churn, or `598` of `4,250` customers). Deeper inspection revealed that churned subscribers actually spend **10.2% more per month** than the average customer (`$65.53` ARPU vs `$59.45` overall), meaning Airtel is bleeding **`$39,188.24/month` (`$470,258.88/year`)** in recurring revenue. Leadership needed to understand *why* high-value users leave and establish clear operational thresholds for retention teams.

---

## Methodology & How the Project Works

1. **Data Audit & Excel Table Setup (`Telecommunications ChurnQuest.csv` → `ChurnQuest_Data` / `tbl_ChurnQuest`):**
   Verified `4,250` rows and `20` columns with `0` missing values and `0` duplicates. Loaded the original dataset into Excel Table `tbl_ChurnQuest` and computed all financial and segment metrics directly via `SUMPRODUCT`, `COUNTIFS`, and `AVERAGEIF` without adding helper columns.

2. **Executive Retention Dashboard ([Telecommunications_ChurnQuest_Dashboard.xlsx](./Telecommunications_ChurnQuest_Dashboard.xlsx)):**
   A compact, single-screen dashboard built for VP Retention / CFO review. It surfaces total revenue lost (`$39,188/mo`, `$470,259/yr`), churned ARPU (`$65.53`), and 4 critical visuals: the customer service call cliff, daytime minutes inflection point, plan feature comparison, and monthly charge gap between churned and retained users.

3. **Predictive & Cluster Modeling :**
   Trained a standardized **Logistic Regression** model (`85.32%` test accuracy, `0.8031` ROC-AUC) to score churn probability and applied **K-Means clustering (`k = 4`)** on day, evening, night, and international minutes to segment subscribers by usage behavior.

---

## Key Insights Uncovered

- **The 3-Call Customer Service Cliff (`50.75%` Churn):** Subscribers with `0–3` support calls churn at a stable `10.93%`. The moment a customer makes a 4th call, churn jumps nearly 5x to **`50.75%`** (`44.02%` at 4 calls, `60.49%` at 5 calls, `67.86%` at 6 calls).
- **International Plan Misalignment (`42.17%` Churn):** International Plan holders churn at `42.17%` vs `11.18%` without it. Even more striking: **`100%` (`74/74`)** of International Plan buyers who made `0–2` international calls cancelled, indicating poor perceived ROI on flat international add-ons.
- **Daytime Usage Tipping Point (`>220` Minutes):** Churn stays low through `181–220` day minutes (`6.13%`), then surges to `18.83%` (`221–260` min) and **`55.70%`** (`261+` min) due to daytime bill shock (`$35.53` avg day charge for churners vs `$29.84` for retained).
- **Voice Mail Anchors Retention (`7.37%` Churn):** Subscribers with a Voice Mail plan churn at less than half the rate of non-subscribers (`7.37%` vs `16.44%`), whereas account tenure (`account_length`) shows almost no protective effect (`r = 0.0194`).
- **High-Risk Usage Cluster:** K-Means **Cluster 2** (heavy daytime `228.3m` + evening `221.8m` callers) churns at **`22.22%`**—double the `~11%` rate of the other three segments.

---

## Strategic Recommendations

- **Auto-Escalate on the 3rd Support Call:** Route any subscriber's 3rd customer service call directly to a senior retention desk empowered with bill-credit save offers.
- **Proactively Migrate `>220` Day-Minute Users** (especially Cluster 2) to capped or unlimited daytime bundles before bill shock triggers cancellation.
- **Replace the Flat International Add-On** with tiered or pay-as-you-go international packs to eliminate the `100%` churn among low-usage buyers.
- **Bundle Free Voice Mail** into mid-tier plans to pull non-vmail churn (`16.44%`) down toward the `7.37%` benchmark.
- **Deploy Weekly Logistic Regression Scoring:** Retaining just `25%` of predicted high-risk churners recovers **`~$117,565/year`** in recurring revenue.

---

## Exploring the Project

- Open **[Telecommunications_ChurnQuest_Dashboard.xlsx](./Telecommunications_ChurnQuest_Dashboard.xlsx)** for the live Excel dashboard powered by `tbl_ChurnQuest`.
- Read **[Telecommunications_ChurnQuest_Analysis_Report.docx](./Telecommunications_ChurnQuest_Analysis_Report.docx)** for the executive report, embedded charts, and retention roadmap.
- Check **[Telecommunications_ChurnQuest_QA_Solutions.docx](./Telecommunications_ChurnQuest_QA_Solutions.docx)** for all 25 Basic, Medium, and Advanced solutions, `tbl_ChurnQuest[...]` formulas, and supporting tables from [DACS07 - Telecommunications ChurnQuest.pdf](./DACS07%20-%20Telecommunications%20ChurnQuest.pdf).

**Tech Stack:** Microsoft Excel (Structured Tables, `SUMPRODUCT`, `COUNTIFS`, `AVERAGEIF`, Dashboard Charts) 

