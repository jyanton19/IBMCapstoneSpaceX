# IBMCapstoneSpaceX
Data science capstone predicting SpaceX Falcon 9 first stage landing success using SQL, Folium maps, a Plotly Dash dashboard, and scikit-learn classifiers.


# SpaceX Falcon 9 First Stage Landing Analysis

A data science capstone that analyzes SpaceX Falcon 9 launch records and predicts whether the first stage will land successfully. SpaceX advertises Falcon 9 launches at about $62 million, compared with $165 million or more from other providers, largely because the first stage can be reused. Predicting a successful landing therefore gives a direct estimate of launch cost.

This project was completed as part of the IBM Data Science Professional Certificate capstone.

## Project Overview

The analysis moves from raw data exploration to a predictive model in five stages:

1. **EDA with SQL:** Query the launch dataset in SQLite to answer questions about launch sites, payload mass, booster versions, and landing outcomes.
2. **EDA with Visualization:** Use Pandas, Matplotlib, and Seaborn to examine how flight number, payload mass, launch site, and orbit type relate to landing success, then engineer features with one-hot encoding.
3. **Launch Site Mapping:** Build an interactive Folium map that marks each launch site, clusters successful and failed launches, and measures distances to the coastline, railways, highways, and cities.
4. **Interactive Dashboard:** Build a Plotly Dash app with a launch site dropdown, a success pie chart, a payload range slider, and a payload versus outcome scatter plot.
5. **Launch Success Prediction:** Standardize the features, split the data, and tune four classifiers with 10-fold `GridSearchCV`: Logistic Regression, SVM, Decision Tree, and K-Nearest Neighbors.

## Key Findings

- **Best launch site:** KSC LC-39A has the most successful launches and the highest success rate (10 of 13, or 76.9%).
- **Payload mass:** Launches between roughly 2,000 and 5,500 kg have the highest success rate. Success declines for heavier payloads.
- **Booster version:** Block 5 (B5) boosters have a 100% success rate. Among booster versions with many launches, FT performs best.
- **Orbit type:** ES-L1, GEO, HEO, and SSO have the highest success rates.
- **Trend over time:** The yearly success rate rises steadily from 2013 through 2020.

## Model Results

| Model | CV Accuracy | Test Accuracy |
| --- | --- | --- |
| Decision Tree | 0.8625 | 0.8333 |
| K-Nearest Neighbors | 0.8482 | 0.8333 |
| SVM | 0.8482 | 0.8333 |
| Logistic Regression | 0.8464 | 0.8333 |

All four models tie on test accuracy. The test set contains only 18 samples, so cross-validation accuracy is the better basis for comparison. On that measure the Decision Tree performs best. Most errors across models are false positives, meaning a landing was predicted that did not occur.

## Tech Stack

- Python 3
- Pandas, NumPy
- SQLite
- Matplotlib, Seaborn
- Folium
- Plotly, Dash
- scikit-learn

## Repository Contents

| File | Description |
| --- | --- |
| `SpaceX_Capstone_Combined.ipynb` | All five notebooks combined in order |
| `EDA_with_SQL.ipynb` | SQL exploration |
| `EDA_with_Visualization.ipynb` | Visual exploration and feature engineering |
| `Launch_Site_Folium_Mapping.ipynb` | Interactive launch site map |
| `Launches_Interactive_Dashboard.ipynb` | Plotly Dash dashboard |
| `SpaceX_Launch_Prediction.ipynb` | Classification models |
| `Spacex.csv` | Launch records dataset |

## Getting Started

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install pandas numpy seaborn matplotlib folium plotly dash scikit-learn jupyter
jupyter notebook SpaceX_Capstone_Combined.ipynb
```

The dashboard notebook reads `spacex_launch_dash.csv` from a local path. Update the path in that cell to match your machine before running it.

## Acknowledgments

The notebook templates and datasets come from the IBM Skills Network course materials.
