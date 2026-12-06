# 💳 Customer Segmentation with K-Means

Segmentation of about **8,950 credit card customers** of a financial services
company, based on their spending habits and card usage, using the
**K-Means** clustering algorithm. For each customer segment, personalised
marketing strategies are proposed.

📓 **[Open the notebook](Segmentazione_della_clientela_Cristina_Zivoli.ipynb)**
*(the notebook is written in Italian)*

---

## 📂 Dataset

- **Source:** dataset provided by the Master in Data Analytics (Profession AI), based on the [Credit Card Dataset for Clustering](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata) available on Kaggle
- **Size:** 8,950 customers, 18 variables
- **Main variables:** balance, purchases (one-off and in instalments),
  cash advances, payments, minimum payments, credit limit, purchase and
  cash advance frequencies, percentage of full payments, tenure

## 🔍 Exploratory Data Analysis

- Variables have **very different scales**: frequencies range from 0 to 1,
  while amounts reach tens of thousands.
- Most monetary variables are **strongly right-skewed**, with many extreme
  values.
- Some variables are **highly correlated** (e.g. `PURCHASES` and
  `ONEOFF_PURCHASES`, 0.92). They were kept because they describe slightly
  different aspects of customer behaviour.
- Outliers were **not removed**: in a segmentation task they may represent
  real groups of customers rather than errors.

![Correlation matrix](images/matrice_correlazione.png)

## 🧹 Preprocessing

- Removed the only record with a missing `CREDIT_LIMIT`
- Filled the missing values of `MINIMUM_PAYMENTS` (about 3.5%) with the
  **median**, which is less sensitive to extreme values than the mean
- Applied a **log transformation** (`log1p`) to the most skewed variables
  to reduce skewness and the influence of extreme values
- **Standardised** all variables with `StandardScaler`, so that variables
  with larger values do not dominate the distance calculations of K-Means

## 🤖 Clustering

The number of clusters was chosen with the **Elbow method**: the decrease
in the sum of squared distances is sharp up to **K = 3** and then flattens.

![Elbow method](images/elbow_method.png)

## 👥 Customer segments

| Cluster | Customers | Profile |
|---|---|---|
| **0 – Cash advance users** | 2,881 | High balance, very few purchases, frequent cash advances, very low rate of full payments |
| **1 – Active shoppers** | 3,182 | High and frequent purchases, both one-off and in instalments; limited use of cash advances |
| **2 – Low-usage customers** | 2,886 | Low balance, moderate purchases (mostly in instalments), almost no cash advances, highest rate of full payments |

![Cluster comparison](images/confronto_cluster.png)

## 📣 Marketing strategies

- **Cluster 0** – information on cash advance costs and alternatives;
  cashback on first card purchases to encourage everyday card use; tools to
  monitor liquidity.
- **Cluster 1** – personalised offers on the most used purchase
  categories; loyalty programme with points and exclusive rewards; cashback
  when spending thresholds are reached.
- **Cluster 2** – cashback to reactivate the card after periods of
  inactivity; promotion of the card for everyday expenses; information on
  the advantages of card payments and expense tracking.

## ⚠️ Limitations

- The number of clusters was chosen with the Elbow method only; other
  metrics (e.g. the silhouette score) could confirm or refine the choice.
- About 26% of customers have a minimum payment higher than their total
  payments: a possible data inconsistency that was kept, since removing
  these records would have meant losing a large part of the dataset.
- Highly correlated variables were kept, so some behaviours (e.g. purchases)
  weigh more in the clustering.

## 🛠️ Tools

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Google Colab

---

*Project developed by Cristina Zivoli as part of the Master in Data Analytics
(Profession AI).*
