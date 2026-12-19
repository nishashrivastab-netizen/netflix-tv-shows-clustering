
# Netflix TV Shows Clustering Using Unsupervised Learning

## Project Overview
This project explores Netflix TV Shows using Unsupervised Machine Learning to identify similarities and patterns within the streaming catalogue. K-Means and Hierarchical Clustering were applied to group shows based on selected content-related features.

## Dataset & Preparation
- Original Dataset: 7,787 records
- TV Shows Selected: 2,410
- TV Shows Retained After Preprocessing: 2,408
- Movies were excluded from the analysis.
- Created features for seasons, maturity rating, number of genres, and number of countries.
- Applied StandardScaler to normalize the selected features.

## Methodology
1. Data Cleaning & Preprocessing
2. Feature Engineering & Selection
3. Feature Scaling using StandardScaler
4. K-Means Clustering – Elbow Method and 6 clusters
5. Hierarchical Clustering – Ward Linkage and Dendrogram
6. Cluster Comparison & Feature Selection Experiment

## Key Results & Findings

**K-Means Clustering**
- Identified 6 groups containing 1,059, 592, 511, 137, 66, and 43 shows.
- Group 2 contained 511 shows, with 67.1% tagged as Kids' TV.
- Group 3 had the highest average number of seasons (6.7).
- Group 5 had the oldest average release year (1988.1).

**Hierarchical Clustering**
- Identified 6 groups containing 1,167, 585, 424, 140, 65, and 27 shows.
- Dendrogram's final joining height: 9.38.

**Algorithm Comparison**
- Both methods assigned 1,042 shows to Group 0.
- However, 72 shows assigned to Group 1 by K-Means were assigned to Group 0 by Hierarchical Clustering.

**Feature Selection Experiment**
Removing the `n_countries` feature changed the K-Means group sizes from:

With feature: 1,059 | 592 | 511 | 137 | 66 | 43

Without feature: 602 | 594 | 536 | 487 | 133 | 56

This demonstrates how feature selection influences clustering results.

## Business Recommendation & Conclusion

Group 2, containing 511 shows, could be explored for a children-focused catalogue section because 67.1% of its shows have a Kids' TV tag.

However, the clusters cannot determine show popularity because viewing figures were not included. The Elbow Method did not show a sharp turning point, and both algorithms showed some differences in group assignments.

Overall, the project demonstrates how clustering can help explore content similarities and support data-driven catalogue organization. The resulting groups are exploratory, not fixed categories used by Netflix.

## Technologies Used
Python | Pandas | NumPy | Scikit-learn | Matplotlib | SciPy | Google Colab

## Repository Structure
- `TV_Shows_Clustering_Project.ipynb` – Complete analysis, implementation, visualizations, and results.
- `netflix_titles.csv` – Dataset.
- `README.MD` – Project documentation.

## How to Explore the Project
1. Open `TV_Shows_Clustering_Project.ipynb`.
2. Review the notebook cells sequentially, starting with data preparation.
3. Explore the Elbow Method and K-Means clustering results.
4. Review the Hierarchical Clustering dendrogram and comparison.
5. Read the final feature selection experiment and business recommendation.
