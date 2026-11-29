# Tvshow_group_project
Project · Group the TV Shows for a Streaming Catalogue

# 📺 TV Shows Catalogue Clustering

## Project Overview
This project applies unsupervised machine learning to group TV shows from a Netflix-style streaming catalogue into meaningful segments. The goal is to identify natural groupings based on numerical characteristics of TV shows without using genre labels to create the clusters.

The project uses **K-Means Clustering** and **Hierarchical Clustering** to explore patterns, compare clustering methods, and evaluate how stable the resulting groups are.

## 🎯 Objectives
- Identify natural groups among TV shows using numerical features.
- Determine an appropriate number of clusters using the Elbow Method.
- Profile and interpret the resulting clusters.
- Compare K-Means and Hierarchical Clustering.
- Evaluate the impact of including the number of countries in clustering.
- Recommend potential catalogue applications while recognizing the limitations of clustering.

## 📊 Dataset
The project uses `netflix_titles.csv`, a public snapshot of a streaming catalogue.

- Total records: 7,787
- TV Shows: 2,410
- TV Shows retained after removing missing age ratings: 2,408

Movies are excluded, and the analysis focuses exclusively on TV shows.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy
- Google Colab / Jupyter Notebook

## 🔍 Feature Engineering

Five numerical features are used for clustering:

| Feature | Description |
|---|---|
| `seasons` | Number of seasons |
| `release_year` | Release year of the TV show |
| `maturity` | Numerical age-rating score |
| `n_genres` | Number of genre tags |
| `n_countries` | Number of countries associated with the show |

Age ratings are converted into numerical maturity levels:

- 0 – Kids
- 1 – Parental Guidance
- 2 – Teens
- 3 – Adults

Missing age ratings are removed. Missing country information is counted as one country according to the project instructions.

Genre labels are not used to build clusters. The Kids' TV tag is used only after clustering to help interpret the groups.

## 📌 Project Tasks

### Task 1: Data Preparation
- Load and filter TV shows.
- Extract the number of seasons.
- Convert maturity ratings into numerical values.
- Calculate the number of genres and countries.
- Perform K-Means clustering on unscaled data.
- Apply StandardScaler to normalize the features.

### Task 2: K-Means Clustering
- Calculate inertia for k = 1 to 8.
- Apply the Elbow Method.
- Select the number of clusters.
- Fit K-Means on standardized numerical features.
- Create cluster profiles and interpret each group.

**Selected number of clusters: k = 4**

### Task 3: Hierarchical Clustering
- Select a reproducible sample of 40 TV shows.
- Apply Ward linkage.
- Visualize the hierarchy using a dendrogram.
- Cut the sample tree into four groups.
- Apply Agglomerative Clustering to the full dataset.
- Compare K-Means and Hierarchical Clustering using a cross-tabulation.

### Task 4: Cluster Stability and Recommendation
- Re-run K-Means without `n_countries`.
- Compare cluster sizes with the original five-feature model.
- Evaluate cluster stability and disagreement.
- Recommend possible catalogue applications.
- Identify limitations of the analysis.

## 📈 Key Results

Four clusters were selected for the analysis.

| Cluster | Number of Shows | Interpretation |
|---|---:|---|
| Group 0 | 1,586 | Recent mature, multi-genre shows |
| Group 1 | 596 | Family and children-oriented shows |
| Group 2 | 160 | Long-running shows |
| Group 3 | 66 | Multi-country productions |

The groups are numbered by size, with the largest group assigned Group 0.

The cluster labels are descriptive interpretations of numerical profiles, not official catalogue categories.

## 🤖 Machine Learning Algorithms

### 1. K-Means Clustering
K-Means partitions the dataset into a predefined number of groups by assigning each data point to its nearest cluster centre and repeatedly updating the centres.

Configuration:
- `n_clusters = 4`
- `n_init = 10`
- `random_state = 42`

### 2. Hierarchical Clustering
Agglomerative Hierarchical Clustering starts with individual data points and progressively merges clusters using Ward's linkage method.

Configuration:
- `linkage = "ward"`
- Sample size for dendrogram: 40
- Number of clusters: 4

## 💡 Business Recommendation

The clusters could be used as an exploratory starting point for organizing catalogue collections, reviewing family-oriented content, identifying long-running series, or exploring multi-country productions.

For example, Group 1 could be reviewed as a potential family-oriented segment based on its maturity profile and Kids' TV tag share.

However, these clusters cannot explain viewer preferences, popularity, ratings, watch time, or actual audience behaviour because the dataset contains catalogue attributes rather than user viewing data.

## ⚠️ Limitations
- Clusters are based only on numerical catalogue attributes.
- Genre tags are not used to create the clusters.
- The selected number of clusters is a practical choice, not a definitive answer.
- Different clustering algorithms may produce different group assignments.
- The results should be treated as exploratory segments, not true or official categories.
- The dataset represents a catalogue snapshot and may not reflect the current streaming catalogue.

## ▶️ How to Run the Project

1. Download or clone this repository.
2. Open `TV_Shows_Clustering_Completed.ipynb` in Google Colab or Jupyter Notebook.
3. Upload `netflix_titles.csv` when prompted, if required.
4. Run all notebook cells from top to bottom.
5. Review the cluster profiles, dendrogram, cross-tabulation, and final recommendation.

## 📁 Project Files

- `TV_Shows_Clustering_Completed.ipynb` – Complete analysis, code, outputs and explanations.
- `netflix_titles.csv` – Dataset used for the analysis.
- `README.md` – Project documentation.

## 👩‍💻 Author
**Sonam Arya**

Data Analytics | Machine Learning | AI/ML Engineering

---

*This project was completed as an unsupervised machine learning exercise using clustering techniques to explore and interpret catalogue data.*
