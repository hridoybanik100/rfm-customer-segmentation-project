# Customer Segmentation with RFM Analysis and K-means Clustering

I grouped the customers of a UK online gift shop by how they buy, so the shop can treat each group differently.

I first learned K-means clustering in the Ostad Data Science course in 2023. In this project, I went back to that class example and redid it on the raw data. I added data cleaning, a log transform, a second way to choose the number of clusters, and a business reading of the results. I used an AI assistant to plan which steps to add to the class method and to help with the code. I ran every step, checked the outputs, and wrote the findings myself.

## The data

- **Source:** [Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail), UCI Machine Learning Repository
- **What it is:** real sales from a UK online shop, 1 Dec 2010 to 9 Dec 2011
- **Size:** 541,909 rows, 8 columns

The data is included as `OnlineRetail.zip`. Unzip it so `OnlineRetail.csv` sits next to the notebook. The dataset is shared by UCI under a CC BY 4.0 licence.

## What I did

1. **Cleaned the data.** I removed rows with no customer ID, cancelled orders (invoice numbers starting with "C"), and rows with zero or negative quantity or price. This left 397,884 rows from 4,338 customers.
2. **Built three features for each customer.**
   - Recency: days since the last order
   - Frequency: number of orders
   - Monetary: total spend
3. **Prepared the data.** Spend and order counts were very skewed, so I took the log before scaling.
4. **Chose the number of clusters.** I used the elbow method and the silhouette score. I picked 3 clusters because the elbow bends there, and 3 and 4 had almost the same silhouette score.
5. **Ran K-means** and named each cluster by what its numbers show.

## Results

| Segment | Customers | Share of revenue | Avg. days since last order | Avg. orders | Avg. spend |
|---|---|---|---|---|---|
| Top | 18% | 68% | 17 | 13 | £7,909 |
| Regular | 39% | 24% | 44 | 3 | £1,267 |
| Lapsed | 43% | 8% | 167 | 1 | £363 |

**In short:** a small group of loyal buyers brings most of the money, and almost half of the customers bought once and never came back.

**What the shop could do**
- Top: VIP offers to keep them
- Regular: loyalty rewards so they buy more often
- Lapsed: a win-back email with a discount

## Limitations

- Only one year of data, so the Christmas rush affects recency.
- Many customers are wholesalers, so a few spend values are very large.
- K-means needs the number of clusters chosen in advance.


## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn
