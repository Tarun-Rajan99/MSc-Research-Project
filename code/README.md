# Code guide

The notebooks are grouped by research stage. The numbering indicates the analysis sequence; it is not an automated execution pipeline.

## 1. Data exploration

- [Summary statistics](01_data_exploration/summary_statistics.ipynb): summarise authentication events and source users.
- [Feature exploration](01_data_exploration/feature_exploration.ipynb): explore authentication counts, distinct computers, failure rates and time of day.

**Input:** the LANL authentication data.

## 2. Cluster selection

- [Choosing k](02_cluster_selection/choosing_k.ipynb): evaluate candidate cluster counts using the Calinski-Harabasz index across weeks and aggregation levels.

**Input:** the authentication data. Subsequent clustering experiments use a fixed cluster count.

## 3. Stability analysis

- [User overlap](03_stability_analysis/user_overlap.ipynb): measure overlap between consecutive weeks using the Jaccard index.
- [Adjusted Rand index](03_stability_analysis/adjusted_rand_index.ipynb): compare weekly partitions using ARI.
- [Variation of information](03_stability_analysis/variation_of_information.ipynb): compare weekly partitions using normalised VI.
- [Pair Sets Index](03_stability_analysis/pair_sets_index.ipynb): compare weekly partitions using PSI.
- [Composite stability](03_stability_analysis/composite_stability.ipynb): combine ARI, inverted normalised VI and PSI into a composite index.

**Inputs:** the authentication data for the overlap and individual stability notebooks; intermediate ARI, VI and PSI CSV results for the composite notebook.

## 4. Feature ablation

Each experiment removes one feature group while retaining the other groups:

- [Authentication count](04_feature_ablation/drop_authentication_count.ipynb)
- [Source computers](04_feature_ablation/drop_source_computers.ipynb)
- [Destination computers](04_feature_ablation/drop_destination_computers.ipynb)
- [Failure rate](04_feature_ablation/drop_failure_rate.ipynb)
- [Time of day](04_feature_ablation/drop_time_of_day.ipynb)

[Compare ablations](04_feature_ablation/compare_ablations.ipynb) brings the baseline and feature-removal results together.

**Inputs:** the authentication data for individual experiments, intermediate metric results where loaded by those notebooks, and baseline plus feature-removal composite CSV results for the comparison notebook.

## Environment and execution

The notebooks record Python 3.12.3. Dependencies are listed in the root [requirements.txt](../requirements.txt). Obtain the authentication data from the [LANL dataset provider](https://csr.lanl.gov/data/cyber1/).

The notebooks preserve the original research code and saved outputs. Data paths and intermediate CSV paths still refer to the research environment, including earlier directory names. Some result-export cells are commented out, and the intermediate CSV files are not included. The folder numbering therefore describes the research flow rather than guaranteeing execution from a fresh checkout.

For the methodology, findings and limitations, see the [final report](../04_thesis/TARUN_RAJAN_MSc_project.pdf).
