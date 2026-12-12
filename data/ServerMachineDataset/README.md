
# Server Machine Dataset (SMD)

## Dataset Description

The Server Machine Dataset (SMD) is a publicly available multivariate time-series dataset introduced in the OmniAnomaly study. It contains monitoring data collected from server machines and is commonly used for time-series anomaly detection research.

## Data Availability

The original dataset is available from the OmniAnomaly GitHub repository:

https://github.com/NetManAIOps/OmniAnomaly/tree/master/ServerMachineDataset

Please download the dataset from the original repository.

## Directory Structure

After downloading the dataset, organize the files as follows:

```Markdown
data/
└── ServerMachineDataset/
    ├── README.md
    ├── train/
    ├── test/
    ├── test_label/
    └── interpretation_label/
```

The original filenames should be preserved.

## Usage

The experiments are implemented in `notebooks/smd.ipynb`.

The notebook uses the `machine-2-2` subset and loads the corresponding files from the dataset directories.

The experimental procedures include sensor clustering, temporal pattern analysis, feature selection, and anomaly classification.

## Notes

The `test_label` directory contains the original binary anomaly labels used for classification evaluation.

The dataset is provided by its original authors. Please refer to the source repository for citation information and applicable usage conditions.
