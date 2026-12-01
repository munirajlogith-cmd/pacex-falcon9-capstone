# SpaceX Falcon 9 First-Stage Landing Prediction (IBM Data Science Capstone)

End-to-end data science capstone predicting whether the **SpaceX Falcon 9** first stage will land successfully—combining REST API & web-scraped launch records, SQL exploratory analysis, geospatial launch-site mapping, an interactive Plotly Dash dashboard, and cross-validated ML classification.

---

## 🎯 Problem & Motivation

SpaceX advertises Falcon 9 rocket launches at a substantially lower cost than competing providers largely because it reuses the first stage. Predicting first-stage landing success from mission parameters (payload mass, orbit, launch site, flight count, booster block, grid fins, legs, and reuse history) helps estimate launch cost and operational risk.

---

## 🔄 Pipeline Overview

You can run the modular scripts in order or explore the unified Jupyter notebook [`spacex_falcon9_capstone.ipynb`](spacex_falcon9_capstone.ipynb):

| Step | Script | Description |
| :--- | :--- | :--- |
| 1 | `1_data_collection_api.py` | Fetches launch, rocket, payload, and launchpad metadata from the SpaceX v4 REST API |
| 2 | `2_data_collection_webscraping.py` | Scrapes historical Falcon 9 launch tables from Wikipedia using BeautifulSoup |
| 3 | `3_data_wrangling.py` | Handles missing values, inspects orbit/site distributions, and creates binary landing target `Class` (`1` = landed, `0` = failed) |
| 4 | `4_eda_sql.py` | Loads launch records into SQLite (`SPACEXTBL`) and executes 10 analytical SQL queries |
| 5 | `5_eda_visualization.py` | Generates EDA plots (`fig_flight_vs_site.png`, `fig_payload_vs_site.png`, `fig_success_by_orbit.png`, `fig_flight_vs_orbit.png`, `fig_yearly_trend.png`) and one-hot encoded features |
| 6 | `6_folium_map.py` | Builds an interactive `folium` launch-site map (`spacex_map.html`) with outcome markers and coastline proximity (`CCAFS SLC-40`) |
| 7 | `7_spacex_dash_app.py` | Interactive Plotly Dash dashboard with launch-site pie charts and payload-range scatter plots |
| 8 | `8_predictive_analysis.py` | Standardizes features and tunes 4 classifiers via 10-fold `GridSearchCV`, saving `model_results.csv` and `fig_confusion_matrix.png` |

---

## 🤖 Modeling & Key Methodology

- **Feature Engineering (`5_eda_visualization.py`):** Combines numeric flight attributes (`FlightNumber`, `PayloadMass`, `Flights`, `GridFins`, `Reused`, `Legs`, `Block`, `ReusedCount`) with one-hot encoded `Orbit`, `LaunchSite`, `LandingPad`, and `Serial`, scaled with `StandardScaler`.
- **Classifiers Tuned (10-fold `GridSearchCV`, 80/20 train-test split):**
  - **Logistic Regression** (`C`: `[0.01, 0.1, 1]`)
  - **Support Vector Machine (SVC)** (`kernel`: `linear`, `rbf`, `poly`, `sigmoid`; `C`, `gamma`)
  - **Decision Tree Classifier** (`criterion`, `splitter`, `max_depth`, `min_samples_leaf`, `min_samples_split`)
  - **K-Nearest Neighbors (KNN)** (`n_neighbors`: `1–10`, `algorithm`, `p`: `1, 2`)
- **Key Insights Explored:**
  - Landing success improves markedly with higher `FlightNumber` and newer booster blocks as Falcon 9 recovery matured year over year.
  - Launch site and orbit type (e.g., LEO/ISS/SSO vs. GTO) strongly influence recovery feasibility and payload constraints.
  - Running `spacex_falcon9_capstone.ipynb` (or `8_predictive_analysis.py`) exports `model_results.csv`, `fig_eda_summary.png`, `spacex_map.html`, and `fig_confusion_matrix.png` for slide/portfolio reporting.

---

## 🚀 Setup & Running Locally

```bash
git clone https://github.com/munirajlogith-cmd/pacex-falcon9-capstone.git
cd pacex-falcon9-capstone
pip install -r requirements.txt
```

### Option A: Run the unified Jupyter Notebook (Recommended)
```bash
jupyter notebook spacex_falcon9_capstone.ipynb
```

### Option B: Run the modular pipeline scripts
```bash
python 1_data_collection_api.py
python 3_data_wrangling.py
python 4_eda_sql.py
python 5_eda_visualization.py
python 6_folium_map.py
python 8_predictive_analysis.py
python 7_spacex_dash_app.py   # Launches interactive Dash app
```
