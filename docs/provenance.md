# Data provenance

[Overview](../README.md) · [Technical report](technical-report.md)

![Figure 1: Selected images and independently drawn boxes by source](../assets/fig01_sources.png)

| Kaggle listing | Publisher | Dataset ID / version ID | Images | New boxes | Listed licence |
|---|---|---|---:|---:|---|
| [Safety Vests Detection Dataset](https://www.kaggle.com/datasets/adilshamim8/safety-vests-detection-dataset) | adilshamim8 | 7811431 / 12387981 | 1,267 | 3,248 | Attribution 4.0 International (CC BY 4.0) |
| [PPE Kit Detection (Construction Site Workers)](https://www.kaggle.com/datasets/ketakichalke/ppe-kit-detection-construction-site-workers) | ketakichalke | 6462880 / 10441686 | 83 | 145 | Unknown |
| [SafetyHelmetWearing](https://www.kaggle.com/datasets/junwide/safetyhelmetwearing) | junwide | 1106551 / 1859663 | 450 | 1,039 | Unknown |

## Verification scope

1. Match base image files to archive members by SHA-256. Count a file once even when duplicate archives contain it.
2. Recover dataset and version IDs from local download metadata. Compare them with `Datasets.Id` and `DatasetVersions.Id` in [Meta Kaggle](https://www.kaggle.com/datasets/kaggle/meta-kaggle).
3. All three records matched version 1 and the recorded compressed sizes. File size corroborates identification but is not a remote checksum.

The 285 ordinary-hat images came from web searches and third-party sites. They are outside the 1,800-file Kaggle mapping. The vest listing credits Roboflow contributors.

## Publication scope and data availability

The repository's default branch contains project documentation, aggregate statistics and visualisations.

The separately published GitHub Release is described in the README under Data Availability.

The original photographs originate from multiple third-party sources. Their respective ownership and licensing terms are documented below.

The independently created annotations and the underlying photographs are treated as separate publication components.

Local archive mappings and download credentials are not distributed.
