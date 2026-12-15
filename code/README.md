# Code guide

The 14 notebooks are organised into four research stages, from exploring authentication data to evaluating the effect of removing individual feature groups.

## 1. Data exploration

Folder: [01_data_exploration](01_data_exploration/)

| Notebook | Purpose |
| --- | --- |
| [summary_statistics.ipynb](01_data_exploration/summary_statistics.ipynb) | Summarise authentication events and source users |
| [feature_exploration.ipynb](01_data_exploration/feature_exploration.ipynb) | Explore event counts, distinct source and destination computers, failure rates and time of day |

## 2. Cluster selection

Folder: [02_cluster_selection](02_cluster_selection/)

| Notebook | Purpose |
| --- | --- |
| [choosing_k.ipynb](02_cluster_selection/choosing_k.ipynb) | Evaluate candidate cluster counts using the Calinski-Harabasz index across weeks and temporal aggregation levels |

## 3. Stability analysis

Folder: [03_stability_analysis](03_stability_analysis/)

| Notebook | Purpose |
| --- | --- |
| [user_overlap.ipynb](03_stability_analysis/user_overlap.ipynb) | Measure overlap in active user-bin points between consecutive weeks using the Jaccard index |
| [adjusted_rand_index.ipynb](03_stability_analysis/adjusted_rand_index.ipynb) | Compare weekly cluster assignments using the Adjusted Rand Index (ARI) |
| [variation_of_information.ipynb](03_stability_analysis/variation_of_information.ipynb) | Compare weekly cluster assignments using normalised Variation of Information (NVI) |
| [pair_sets_index.ipynb](03_stability_analysis/pair_sets_index.ipynb) | Compare weekly cluster assignments using the Pair Sets Index (PSI) |
| [composite_stability.ipynb](03_stability_analysis/composite_stability.ipynb) | Combine ARI, 1 - NVI and PSI into the baseline composite stability index |

## 4. Feature ablation

Folder: [04_feature_ablation](04_feature_ablation/)

Each experiment removes one feature group and evaluates clustering stability across temporal aggregation levels.

| Notebook | Purpose |
| --- | --- |
| [drop_authentication_count.ipynb](04_feature_ablation/drop_authentication_count.ipynb) | Remove the authentication event count feature |
| [drop_source_computers.ipynb](04_feature_ablation/drop_source_computers.ipynb) | Remove the distinct source computer count feature |
| [drop_destination_computers.ipynb](04_feature_ablation/drop_destination_computers.ipynb) | Remove the distinct destination computer count feature |
| [drop_failure_rate.ipynb](04_feature_ablation/drop_failure_rate.ipynb) | Remove the authentication failure rate feature |
| [drop_time_of_day.ipynb](04_feature_ablation/drop_time_of_day.ipynb) | Remove the circular time-of-day features |
| [compare_ablations.ipynb](04_feature_ablation/compare_ablations.ipynb) | Compare the feature-removal experiments against baseline composite stability |

See the [full thesis](../thesis/TARUN_RAJAN_MSc_project.pdf) for the methodology and interpretation of the results.
