# Clustering Economies with K-Means

**ECON 3916: Applied Machine Learning for Economists, Lab 22**

## Objective

I grouped the world's economies with K-Means on 10 World Bank development indicators, chose the number of clusters, and compared the clusters with the World Bank's income groups.

## Data

- World Bank World Development Indicators: 10 indicators covering income, health, education, inequality, environment, connectivity, trade, labor markets and urbanization
- Saved copy downloaded with `wbgapi` on 4 October 2026, so the results can be reproduced exactly
- 264 rows in the file. I removed 47 World Bank aggregates (regions and income groups) and kept the 209 economies with at least 6 of the 10 indicators

## Methodology

- **Cleaning and imputation:** I filled each missing value with its column's median and recorded every filled cell in an `_imputed` column. These flags were for documentation only and were not used in the clustering. The Gini index had the most gaps: 18.2% of its values are the median, not a measurement.
- **Standardization:** I rescaled every indicator to mean 0 and standard deviation 1 with `StandardScaler`. Without this step GDP per capita would decide the clusters on its own, because its standard deviation (32,112.8) is about 2,000 times that of infant mortality (16.4).
- **K-Means (K=4):** `init='k-means++'`, `n_init='auto'`, `random_state=42`. I checked that each centroid equals its cluster's mean on all ten indicators (largest gap: 0.000000).
- **PCA:** I projected the standardized data onto two principal components to draw the clusters. This was only for the picture; K-Means used all ten indicators.
- **Choosing K:** I fitted K-Means for K = 2 to 10 and compared the within-cluster sum of squares (elbow method) with the mean silhouette score.
- **Comparison:** I cross-tabulated the clusters against the World Bank's four income groups.
- **AI-assisted function:** I wrote my own prompt asking an AI for a function, `choose_k(data, columns, k_values)`, that standardizes the data, fits K-Means for each K, and returns the K with the highest silhouette plus a table of scores. I then checked its output against my own numbers.

## Key Findings

- **Cluster sizes at K=4:** 53, 11, 51 and 94 countries. Average GDP per capita (PPP) was 5,685.9, 10,964.2, 76,565.5 and 25,959.5 dollars. The small 11-country cluster stood out for high unemployment (22.4%) and a high Gini index (47.7). Because it is so small, one or two extreme countries could be driving that profile.
- **Choosing K:** The silhouette was highest at K=2 (0.2729), against 0.2065 at K=4. WCSS fell from 1,488.3 to 732.1 with no clear elbow. A top silhouette of 0.27, far below 1, means the groups overlap a lot. The countries look more like a continuum from poorer to richer than like separate groups. K=4's small lead over K=3 (0.2065 vs 0.1895) depends on this one random seed.
- **PCA:** The first two components keep 54.8% of the variance (PC1 41.9%, PC2 12.9%), so countries that look close on the chart can still be far apart in ten dimensions.
- **Clusters vs. income groups:** The clusters partly match the World Bank groups.
  - Cluster 2 is almost all High income (50 of 51).
  - Cluster 0 is mostly Low (24) and Lower-Middle (23).
  - The 94-country cluster 3 mixes 50 Upper-Middle, 27 High and 16 Lower-Middle economies.
  - Many of the 27 High-income economies in cluster 3 are small islands or resource exporters. 15 of them had at least one value filled with the median, and 9 had three or more. Four had their GDP per capita set to the median of 21,040 (British Virgin Islands, French Polynesia, Guam, New Caledonia), which pulls them toward the middle cluster.
  - For a decision like concessional lending, I would use the World Bank's GNI-based groups. They are transparent and stable, while the clusters shift with the seed and with K and rest partly on imputed values.
- **AI-assisted function:** It took 1 round. The function's chosen K matched mine in both checks: K=2 for K from 2 to 10, and K=4 for K from 3 to 10. All nine silhouette scores matched my Step 4 values at +0% apart. It reproduces my numbers because it uses the same scaler, the same K-Means settings and the same seed. It would fail on K=1 (the silhouette needs at least two clusters), and it does not handle blanks or text columns.

## Files

- `lab-ch22-guided.ipynb`: the notebook with all code, output and charts
