# MSc Research Project - Effect of temporal aggregation on clustering in cybersecurity

MSc Statistics research project at Imperial College London, investigating how the time window used to aggregate authentication events affects the stability of user behaviour clustering.

The analysis uses the [Los Alamos National Laboratory authentication dataset](https://csr.lanl.gov/data/cyber1/) and compares clustering across temporal aggregation levels from one minute to one day. It examines both changes in the users present across weeks and changes in their cluster assignments.

**Author:** Tarun Rajan · **Supervisor:** Niall Adams · **Institution:** Imperial College London, Department of Mathematics

**[Read the final report](04_thesis/TARUN_RAJAN_MSc_project.pdf)**

## Key findings

The study analyses eight weeks of data comprising **326,819,512 authentication events and 30,053 source users**, across eleven aggregation levels.

- Clustering stability is low and highly variable from one minute to one hour, rises sharply between one and two hours, and remains relatively high with lower variability through 24 hours.
- Feature ablation suggests that authentication event counts and distinct source and destination computers contribute strongly to stability at coarser aggregation levels.
- Failure rate helps determine the transition between the two stability regimes; mean time of day has relatively little influence on the stability profile.

These findings describe the dataset and clustering configuration studied. Choosing an aggregation level also depends on the cybersecurity objective and computational constraints; maximising stability alone does not determine the best operational choice.

## Research approach

- Construct user-level features within each time window: authentication event counts, distinct source and destination computers, failure rates and circular time-of-day features.
- Evaluate candidate numbers of clusters using the Calinski-Harabasz index and use k-means for weekly clustering.
- Compare adjacent weeks using the Jaccard index for user overlap and ARI, normalised variation of information and the Pair Sets Index for clustering stability.
- Combine the clustering stability measures into a composite index and examine how the pattern changes when feature groups are removed.

## Code guide

| Stage | Notebook | Purpose |
| --- | --- | --- |
| Data overview | [Summary statistics](code/01_data_exploration/summary_statistics.ipynb) | Summarise the authentication data |
| Feature exploration | [Feature engineering](code/01_data_exploration/feature_exploration.ipynb) | Explore candidate behavioural features |
| Cluster selection | [Choosing k](code/02_cluster_selection/choosing_k.ipynb) | Compare candidate cluster counts across weeks and aggregation levels |
| User overlap | [Jaccard index](code/03_stability_analysis/user_overlap.ipynb) | Measure overlap in active users across adjacent weeks |
| Clustering stability | [ARI](code/03_stability_analysis/adjusted_rand_index.ipynb), [VI](code/03_stability_analysis/variation_of_information.ipynb), [PSI](code/03_stability_analysis/pair_sets_index.ipynb) | Compare weekly partitions across aggregation levels |
| Combined stability | [Composite stability](code/03_stability_analysis/composite_stability.ipynb) | Combine the clustering stability measures |
| Feature ablation | [Ablation analysis](code/04_feature_ablation/compare_ablations.ipynb) | Compare the baseline against feature-removal experiments |

Individual feature-removal experiments and their comparison notebook are grouped in [feature ablation](code/04_feature_ablation). See the [code guide](code/README.md) for the research sequence and required inputs.

## Environment and data

The notebooks record Python 3.12.3. Dependencies are listed in [requirements.txt](requirements.txt); the analysis uses Polars, NumPy, pandas, scikit-learn, SciPy, genieclust, joblib, Matplotlib and seaborn.

Raw data are obtained separately from the dataset provider. The notebooks retain paths from the original research environment, and some downstream analyses require intermediate CSV outputs that are not included in this repository. This repository is a research record; it currently requires environment-specific preparation to rerun.

## Scope

This study evaluates clustering stability as a component of cybersecurity research. Stability scores do not by themselves establish detection performance against malicious activity.

Comparisons are restricted to user-bin points present in both consecutive weeks, so low overlap can affect interpretation. The analysis uses k-means with a fixed number of clusters and removes feature groups individually; other clustering methods, cluster counts and feature interactions remain avenues for further study.

## Repository structure

- [`code/`](code/): analysis notebooks and feature ablation experiments.
- [`04_thesis/`](04_thesis/): final MSc research report.
