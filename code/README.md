# Code guide

The notebooks are grouped by research stage. The numbering indicates the analysis sequence; it is not an automated execution pipeline.

## 1. Data exploration

- [Summary statistics](01_data_exploration/summary_statistics.ipynb): summarise authentication events and source users.
- [Feature exploration](01_data_exploration/feature_exploration.ipynb): explore authentication counts, distinct computers, failure rates and time of day.

## 2. Cluster selection

- [Choosing k](02_cluster_selection/choosing_k.ipynb): evaluate candidate cluster counts using the Calinski-Harabasz index across weeks and aggregation levels.

## 3. Stability analysis

- [User overlap](03_stability_analysis/user_overlap.ipynb): measure overlap between consecutive weeks using the Jaccard index.
- [Adjusted Rand index](03_stability_analysis/adjusted_rand_index.ipynb): compare weekly partitions using ARI.
- [Variation of information](03_stability_analysis/variation_of_information.ipynb): compare weekly partitions using normalised VI.
- [Pair Sets Index](03_stability_analysis/pair_sets_index.ipynb): compare weekly partitions using PSI.
- [Composite stability](03_stability_analysis/composite_stability.ipynb): combine ARI, inverted normalised VI and PSI into a composite index.

## 4. Feature ablation

Each experiment removes one feature group while retaining the other groups:

- [Authentication count](04_feature_ablation/drop_authentication_count.ipynb)
- [Source computers](04_feature_ablation/drop_source_computers.ipynb)
- [Destination computers](04_feature_ablation/drop_destination_computers.ipynb)
- [Failure rate](04_feature_ablation/drop_failure_rate.ipynb)
- [Time of day](04_feature_ablation/drop_time_of_day.ipynb)

[Compare ablations](04_feature_ablation/compare_ablations.ipynb) brings the baseline and feature-removal results together.

