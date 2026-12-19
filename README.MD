# Netflix TV Shows Clustering

**Unsupervised Machine Learning | K-Means | Hierarchical Clustering | Python**

## Project Overview

This project uses unsupervised machine learning to identify meaningful groups within Netflix TV Shows based on their numerical characteristics.

The objective is to explore patterns in the streaming catalogue, compare two clustering algorithms, and understand how feature selection influences the resulting groups.

## Dataset

- **Source:** Netflix Titles Dataset
- **Original Records:** 7,787
- **TV Shows:** 2,410
- **Final Records:** 2,408

After filtering TV Shows and handling missing age ratings, five numerical features were prepared for clustering.

## Methodology

The project was completed in four stages:

1. **Data Preparation:** Filtered TV Shows, handled missing values, extracted seasons, converted maturity ratings into numerical values, and created genre and country counts.
2. **K-Means Clustering:** Applied StandardScaler, used the Elbow Method to select six clusters, and analyzed cluster profiles.
3. **Hierarchical Clustering:** Used Ward linkage, visualized a dendrogram, and compared cluster assignments with K-Means.
4. **Feature Selection Experiment:** Removed `n_countries`, reapplied K-Means, and evaluated the impact on cluster distribution.

## Key Results

**K-Means Clustering (6 Groups)**

The 2,408 TV Shows were divided into six clusters:

| Group | TV Shows |
|---|---:|
| 0 | 1,059 |
| 1 | 592 |
| 2 | 511 |
| 3 | 137 |
| 4 | 66 |
| 5 | 43 |

**Important Cluster Insights:**
- Group 2: 67.1% of shows have a Kids' TV tag.
- Group 3: Highest average number of seasons (6.7).
- Group 4: Highest average country count (3.5).
- Group 5: Oldest average release year (1988.1).

**Hierarchical Clustering**

- Linkage Method: Ward
- Sample Size for Dendrogram: 40
- Last Joining Height: 9.38
- Final Clusters: 6

Both algorithms showed agreement in several groups, while some differences in assignments highlighted the impact of clustering methodology.

**Feature Selection Experiment**

Removing `n_countries` significantly changed cluster distribution. The largest group decreased from 1,059 to 602 shows, demonstrating the influence of feature selection on clustering results.

## Business Insights

- Identify children's content using the Kids' TV concentration in Group 2.
- Explore long-running series through Group 3.
- Examine internationally associated shows through Group 4.
- Use clustering patterns as an initial approach to catalogue segmentation and content discovery.

## Limitations

- Clustering is based on five numerical features only.
- Viewing activity, popularity, and audience engagement are not included.
- The Elbow Method does not indicate a sharply defined optimal cluster count.
- Clusters are exploratory groups, not official Netflix categories.

## Technologies Used

Python | Pandas | NumPy | Matplotlib | Scikit-learn | SciPy | Google Colab

## Repository Structure

```text
netflix-tv-shows-clustering/
│
├── README.md
├── TV_Shows_Clustering_Project.ipynb
└── netflix_titles.csv
```

## How to Run

1. Open `TV_Shows_Clustering_Project.ipynb` in Google Colab.
2. Upload `netflix_titles.csv` to `/content/`.
3. Run all cells sequentially.
4. Explore the clustering results and visualizations.

## Conclusion

This project demonstrates the application of K-Means and Hierarchical Clustering to explore patterns in Netflix TV Shows. The analysis highlights distinct catalogue segments, compares clustering approaches, and demonstrates how feature selection influences the results.

**[View Project on GitHub](https://github.com/nishashrivastab-netizen/netflix-tv-shows-clustering)**
