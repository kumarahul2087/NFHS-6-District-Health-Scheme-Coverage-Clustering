# NFHS-6 District Health Scheme Coverage Clustering

K-Means clustering of Indian districts based on health scheme coverage indicators from NFHS-6 (2023–24).

## Files

- **`K-means clustering.ipynb`** — Jupyter/Colab notebook that loads the NFHS-6 district dataset, evaluates cluster counts (`k = 1` to `9`) using the Elbow Method (distortion and inertia), and visualizes clusters and centroids for `k = 1` to `4`[cite: 1].
- **`clustered_districts__NFHS6.xlsx`** — Output Excel workbook containing the raw dataset (714 districts) and the resulting 4 clusters:
  - `district_scheme_coverage_nfhs6`: Original data (714 rows)
  - `cluster0`: 214 districts
  - `cluster1`: 179 districts
  - `cluster2`: 67 districts
  - `cluster3`: 231 districts
  - `cluster 1 analysis` / `cluster 2 analysis`: Empty sheets reserved for follow-up analysis

## Features Used

- `institutional_births_pct` — Percentage of institutional births
- `children_12_23m_fully_vaccinated_pct` — Percentage of children (12–23 months) fully vaccinated
- `hh_health_insurance_pct` — Percentage of households with health insurance[cite: 1]

*(Rows with missing values in these columns are dropped before clustering.)*[cite: 1]

## Requirements

- Python 3
- `pandas`
- `scikit-learn`
- `matplotlib`[cite: 1]

## Usage

1. Place `district_scheme_coverage_nfhs6.csv` in your working directory (the notebook currently reads from `/content/district_scheme_coverage_nfhs6.csv` for Google Colab)[cite: 1].
2. Open and run `K-means clustering.ipynb`[cite: 1].
