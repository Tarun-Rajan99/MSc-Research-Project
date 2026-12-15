# MSc Research Project - Unsupervised Machine Learning in cybersecurity

MSc Statistics research project at Imperial College London, investigating how the time window used to aggregate authentication events affects the stability of user behaviour clustering.

The analysis uses the [Los Alamos National Laboratory authentication dataset](https://csr.lanl.gov/data/cyber1/) and compares clustering across temporal aggregation levels from one minute to one day. It examines both changes in the users present across weeks and changes in their cluster assignments.

**Author:** Tarun Rajan · **Supervisor:** Professor Niall Adams · **Institution:** Imperial College London, Department of Mathematics

**[Read the full thesis](thesis/TARUN_RAJAN_MSc_project.pdf)**

## Key findings

The study analyses eight weeks of data comprising **326,819,512 authentication events and 30,053 source users**, across eleven aggregation levels.

- Clustering stability is low and highly variable from one minute to one hour, rises sharply between one and two hours, and remains relatively high with lower variability through 24 hours.
- Feature ablation suggests that authentication event counts and distinct source and destination computers contribute strongly to stability at coarser aggregation levels.
- Failure rate helps determine the transition between the two stability regimes; mean time of day has relatively little influence on the stability profile.

These findings describe the dataset and clustering configuration studied. Choosing an aggregation level also depends on the cybersecurity objective and computational constraints; maximising stability alone does not determine the best operational choice.

## Code guide

The notebooks follow four stages of the research:

| Stage | Folder | Contents |
| --- | --- | --- |
| 1. Data exploration | [01_data_exploration](code/01_data_exploration/) | Dataset summary statistics and exploration of behavioural features |
| 2. Cluster selection | [02_cluster_selection](code/02_cluster_selection/) | Selection of the number of clusters using the Calinski-Harabasz index |
| 3. Stability analysis | [03_stability_analysis](code/03_stability_analysis/) | User overlap, ARI, normalised VI, PSI and the composite stability index |
| 4. Feature ablation | [04_feature_ablation](code/04_feature_ablation/) | Five feature-removal experiments and comparison against the baseline |

See the [notebook guide](code/README.md) for a description of each notebook.

## Environment

The analysis uses Polars, NumPy, pandas, scikit-learn, SciPy, genieclust, joblib, Matplotlib and seaborn.

## Repository structure

- [`code/`](code/): analysis notebooks and feature ablation experiments.
- [`thesis/`](thesis/): final MSc research report.
