
# N-CMAPSS Dataset

## Dataset Description

The New Commercial Modular Aero-Propulsion System Simulation (N-CMAPSS) dataset contains simulated aircraft engine degradation data under realistic flight conditions. It is provided by NASA for research on prognostics and health management.

## Data Availability

The original dataset is publicly available from the NASA Prognostics Center of Excellence (PCoE) Data Set Repository:

https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/

Please locate the **Turbofan Engine Degradation Simulation Data Set-2 (N-CMAPSS)** and download the required data files.

## Directory Structure

After downloading and extracting the dataset, place the required HDF5 files in this directory:

```Shell
data/
└── NCMAPSSData/
    ├── README.md
    └── [N-CMAPSS HDF5 files]
```

## Usage

Open `notebooks/ncmapss.ipynb` and execute the cells sequentially after preparing the dataset.

The notebook contains the preprocessing, modeling, and evaluation procedures used in the study.

## Notes

The original dataset is provided by NASA. Users should refer to the official repository for the applicable data usage conditions and citation information.
