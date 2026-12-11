# Casual Data Crunching 01 — Steel Plates Faults

A small manufacturing quality analysis using the UCI Steel Plates Faults dataset. The aim is to decide which two fault types deserve further investigation when engineering resources are limited.

- [Case brief](case.md)
- [Analysis notebook](notebooks/analysis.ipynb)
- [Findings and recommendation](findings.md)

## Run
Open the notebook in Google Colab and run all cells. It downloads the dataset automatically. If the download fails, upload the original UCI ZIP file to the Colab session.

For local use, install the dependencies in `requirements.txt` and open the notebook in Jupyter.

## Data
[UCI Steel Plates Faults](https://archive.ics.uci.edu/dataset/198/steel+plates+faults) — 1,941 observations, 27 features and 7 fault labels. The dataset contains recorded faults, not total production, so it cannot be used to calculate a production defect rate.

Dataset DOI: [10.24432/C5J88N](https://doi.org/10.24432/C5J88N).
