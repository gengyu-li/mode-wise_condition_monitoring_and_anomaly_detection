
# Mode-Wise Condition Monitoring and Anomaly Detection

## Overview

This repository provides the Python implementations and Jupyter Notebooks associated with our research on mode-wise condition monitoring using the N-CMAPSS and Server Machine Dataset (SMD).

The repository is intended to support the reproducibility of the experimental procedures and results presented in the accompanying manuscript submitted to *Scientific Reports*.

## Repository Structure

```text
├── README.md
├── requirements.txt
├── .gitignore
├── .gitattributes
├── notebooks/
│   ├── ncmapss.ipynb
│   └── smd.ipynb
└── data/
    ├── NCMAPSSData/
    │   └── README.md
    └── ServerMachineDataset/
        └── README.md
```

## Requirements

The experiments were developed using the following environment:

- Python 3.11.5
- PyTorch 2.5.1 (CUDA 12.4)
- JupyterLab 4.1.5

Other package dependencies and their versions are listed in `requirements.txt`.

Install the required packages using:

```bash
python -m pip install -r requirements.txt
```

## Datasets

### N-CMAPSS

The N-CMAPSS dataset contains simulated aircraft engine degradation data provided by NASA.

Please refer to [`data/NCMAPSSData/README.md`](data/NCMAPSSData/README.md) for dataset acquisition instructions.

### Server Machine Dataset (SMD)

The SMD dataset contains multivariate server monitoring time series used for anomaly detection research.

Please refer to [`data/ServerMachineDataset/README.md`](data/ServerMachineDataset/README.md) for dataset download and setup instructions.

## Usage

After downloading and preparing the datasets, launch JupyterLab from the `notebooks` directory:

```bash
cd notebooks
jupyter lab
```

Run the corresponding notebooks:

- `ncmapss.ipynb`: N-CMAPSS experiments.
- `smd.ipynb`: SMD experiments.

The notebooks include data preprocessing, experimental procedures, and performance evaluation.

## Code Availability

The source code is provided to support research reproducibility. The version corresponding to the published manuscript will be archived for permanent reference.

## License

The original source code in this repository is intended to be distributed under the MIT License. Third-party datasets are not included and remain subject to their respective terms of use.
