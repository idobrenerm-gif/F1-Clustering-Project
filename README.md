# F1 Driving Style Clustering

**Can Formula 1 drivers be grouped by driving style using nothing but telemetry?**

An unsupervised learning project that takes each driver's fastest 2023 qualifying lap at four circuits, breaks it into individual corners, and clusters first the corners and then the drivers.

![Driver style clusters, projected to 2D](images/driver_style_clusters_2d_pca.png)

*Each point is a driver, labelled by car number. Red: aggressive, blue: balanced, green: conservative.*

## Results

| Style | Drivers | Mean gap to fastest lap |
|---|---|---|
| **Aggressive** | Verstappen, Leclerc, Sainz, Hamilton | 0.5% |
| **Balanced** | Norris, Pérez, Russell, Piastri, Alonso, Lawson, Tsunoda, Magnussen, Gasly | 1.8% |
| **Conservative** | Stroll, Bottas, Ocon, Albon, Hülkenberg, Zhou, Sargeant, Ricciardo | 5.6% |

- **Teammates often differ.** In 6 of 10 teams, drivers of the same car landed in different style groups.
- **Aggressive cornering goes with pace.** The larger a driver's share of aggressive corners, the smaller the gap to the fastest lap (Spearman −0.94).
- **Age and experience don't explain style.** Correlation with the share of aggressive corners is close to zero for both (0.05 and 0.18).

The full write-up is in the [final report](reports/final_report.pdf).

## How it works

1. **Collect:** laps, car telemetry and position data from the [OpenF1 API](https://openf1.org/) for 2023 qualifying at Monza, Spa, Singapore and Suzuka.
2. **Isolate:** keep each driver's fastest lap and merge telemetry with track position (28,131 samples).
3. **Detect corners:** flag corners from the rate of change of the car's heading, splitting chicanes where the direction flips.
4. **Engineer features:** 12 per corner, covering speed, braking, throttle, coasting and gear. This gives 1,109 driver-corner samples over 58 corners.
5. **Standardize per corner:** z-score within each corner, so drivers are compared with each other and not across track layouts.
6. **Cluster corners:** PCA (9 components, 95% of variance), then K-Means with k = 3.
7. **Cluster drivers:** describe each driver by their mix of corner styles, then run K-Means again with k = 3.

| Corner detection, Singapore | What separates the corner styles |
|---|---|
| ![Detected corners on the Singapore circuit](images/corner_validation_map.png) | ![Mean standardized feature values per corner cluster](images/kmeans_feature_means_bar_chart.png) |

DBSCAN was also tested and rejected: it labelled 96% of corners as noise.

## Getting started

```bash
git clone https://github.com/idobrenerm-gif/F1-Clustering-Project.git
cd F1-Clustering-Project
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/f1_driver_style_clustering.ipynb
```

All data is included (about 200 MB), so no download from the API is needed. The main notebook runs end to end in under a minute on a recent laptop.

## Repository structure

```
├── notebooks/
│   ├── f1_driver_style_clustering.ipynb   Full pipeline, start here
│   ├── 01_driver_demographics_eda.ipynb
│   ├── 02_track_characteristics_eda.ipynb
│   ├── 03_track_telemetry_mapping.ipynb
│   ├── 04_outlier_analysis.ipynb
│   ├── 05_clustering_with_pca.ipynb
│   ├── 06_clustering_without_pca.ipynb
│   └── 07_pca_and_tsne.ipynb
├── data/
│   ├── raw/                               OpenF1 laps, location and telemetry
│   └── processed/                         Fastest laps, features, driver info
├── images/                                Figures
└── reports/final_report.pdf
```

## Limitations

- **The clusters overlap.** Silhouette at the corner level is 0.15 for k = 3 (0.20 for k = 2). Styles are a continuum, and k = 3 was chosen for interpretability.
- **Assignments depend on initialization.** Results are reproducible with the fixed seed, but other K-Means seeds move some drivers between groups.
- **Car and driver are entangled.** Faster cars corner faster, so part of what reads as "aggressive" may be the car.
- **The sample is small.** One lap per driver at each of four tracks, sampled at about 3.7 Hz. Ricciardo is represented by only 16 corners.

## Authors

Ido Brener, Roee Amsalem and Oren Yehezkel

Data from [OpenF1](https://openf1.org/). This project is unofficial and not associated with Formula 1.
