# TerraShield AI
### Satellite-Based Environmental Risk Intelligence & Wildfire Monitoring

TerraShield AI is an environmental intelligence system that combines machine learning, anomaly detection, geospatial analytics, and real satellite fire observations to investigate wildfire risk and environmental threats.

The project integrates synthetic environmental modelling with real-world NASA FIRMS active-fire observations to demonstrate how predictive analytics and satellite intelligence can support environmental monitoring and risk assessment.

---

## 1. Project Overview

Wildfires and environmental stress events can develop rapidly, making early identification and geographical analysis important for environmental monitoring.

TerraShield AI explores this challenge through an integrated analytical pipeline that:

- Predicts potential wildfire risk using environmental variables.
- Identifies unusual environmental patterns using anomaly detection.
- Analyses geographical concentrations of elevated risk.
- Evaluates model performance and prediction robustness.
- Retrieves real satellite fire observations through NASA FIRMS.
- Investigates fire intensity, confidence levels, and temporal activity.
- Demonstrates risk-weighted route optimisation using Dijkstra's algorithm.

## 2. System Architecture

The project is organised into five analytical layers:

| Layer | Function |
|---|---|
| Environmental Data Engine | Generates and processes environmental observations |
| Predictive Intelligence | Trains and evaluates wildfire-risk classification models |
| Anomaly Detection | Identifies unusual environmental conditions |
| Geospatial Intelligence | Performs spatial clustering and geographical risk analysis |
| Satellite Intelligence | Integrates NASA FIRMS active-fire observations |

## 3. Machine Learning Models

The predictive pipeline evaluates multiple classification algorithms.

**Models implemented:**
- Random Forest Classifier
- HistGradientBoosting Classifier
- Isolation Forest for anomaly detection

**Environmental features include:**
- Temperature
- Humidity
- Rainfall
- Wind speed
- Vegetation index
- Soil moisture
- Elevation
- Environmental dryness
- Vegetation fuel indicators
- Heat stress
- Wind exposure

Model evaluation includes:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Cross-validation
- Confusion matrix
- Precision-recall analysis
- Feature importance
- Probability calibration
- Brier score
- Bootstrap confidence intervals
- Prediction threshold optimisation

## 4. NASA FIRMS Satellite Intelligence

TerraShield AI integrates real satellite active-fire observations from **NASA Fire Information for Resource Management System (FIRMS)**.

Satellite observations are retrieved through the NASA FIRMS API using a personal MAP_KEY.

**Satellite sources:**
- VIIRS NOAA-20
- VIIRS NOAA-21
- VIIRS Suomi-NPP

**Satellite intelligence analysis includes:**
- Active-fire observation mapping
- Fire detection confidence analysis
- Fire Radiative Power (FRP) analysis
- Spatial hotspot clustering
- Daily satellite activity analysis
- Geographical distribution of detected thermal anomalies

NASA FIRMS: https://firms.modaps.eosdis.nasa.gov/

## 5. Advanced Geospatial Analytics

The project incorporates geographical analysis to identify areas requiring further investigation.

Implemented techniques:
- DBSCAN spatial clustering
- Haversine geographical distance calculations
- Environmental risk scoring
- Regional risk aggregation
- Spatial hotspot identification
- Satellite observation mapping

These techniques help transform individual observations into geographically meaningful analytical insights.

## 6. DSA Implementation

### Dijkstra's Shortest Path Algorithm

**Real-world problem:** Identifying a lower-cost route between environmental monitoring stations while accounting for geographical distance and environmental risk.

TerraShield AI implements Dijkstra's algorithm on a weighted graph.

The edge weights represent a combination of distance and an illustrative environmental risk penalty.

**Complexity Analysis**

| Metric | Complexity |
|---|---|
| Time Complexity | O((V + E) log V) |
| Space Complexity | O(V + E) |

Where:
- V = Number of graph vertices
- E = Number of graph edges

**Why it matters:** This demonstrates how a fundamental graph algorithm can support risk-aware route planning in environmental monitoring scenarios.

Note: The implementation is a demonstrative weighted-graph route, not a live road-navigation system.

## 7. Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Geospatial Analysis | DBSCAN, Haversine distance |
| Satellite Intelligence | NASA FIRMS API |
| Visualisation | Matplotlib, Seaborn |
| Model Persistence | Joblib / Pickle |
| Development Environment | Google Colab |

## 8. Repository Structure

```text
TerraShield_AI/
│
├── data/
│   ├── nasa_firms_raw_observations.csv
│   ├── nasa_firms_clean_observations.csv
│   └── nasa_firms_enriched.csv
│
├── models/
│   ├── terrasheild_model.pkl
│   └── anomaly_detection_model.pkl
│
├── reports/
│   ├── figures/
│   ├── phase3_satellite_research.md
│   ├── phase3_satellite_summary.json
│   ├── satellite_confidence_analysis.csv
│   ├── satellite_intensity_analysis.csv
│   ├── real_satellite_hotspots.csv
│   └── daily_satellite_activity.csv
│
├── exports/
│
├── README.md
└── .gitignore
```

The repository may contain additional reports and figures generated during model evaluation and robustness experiments.

## 9. How to Run

The project is designed to run in Google Colab.

**Step 1:** Open Google Colab.

https://colab.research.google.com/

**Step 2:** Upload or open the TerraShield AI notebook.

**Step 3:** Execute the initial machine-learning pipeline.

**Step 4:** Execute the model validation and robustness analysis.

**Step 5:** Obtain a free NASA FIRMS MAP_KEY.

https://firms.modaps.eosdis.nasa.gov/api/map_key/

**Step 6:** Enter the MAP_KEY when prompted by the satellite integration cell.

**Step 7:** Execute the satellite intelligence pipeline to retrieve and analyse available observations.

**Important:** Keep your MAP_KEY private. Never commit API keys or credentials to GitHub.

## 10. Research Outputs

The project generates analytical outputs covering:

- Model performance comparisons
- Environmental feature importance
- Wildfire-risk distributions
- Anomaly detection results
- Spatial risk maps
- Geographical hotspot clusters
- Dijkstra route analysis
- Satellite fire observation maps
- Satellite confidence distributions
- Fire Radiative Power analysis
- Daily satellite activity
- Exploratory geographical overlap analysis

## 11. Data Sources and Research Limitations

TerraShield AI uses two distinct categories of data.

**Synthetic environmental observations**

The initial machine-learning pipeline uses 12,000 synthetic, physics-inspired environmental observations. These are generated for model development and experimentation; they are not actual satellite measurements.

**Real NASA FIRMS observations**

The satellite intelligence component retrieves real active-fire observations through NASA FIRMS.

Important limitations:

- Satellite thermal detections are not necessarily confirmed wildfires.
- Observations can include agricultural burning and other heat sources.
- Satellite coverage and observation availability depend on the selected source and time period.
- Synthetic model predictions are not validated operational wildfire forecasts.
- Climate stress scenarios are experimental perturbations, not official climate projections.
- Exploratory geographical overlap does not establish predictive accuracy against real-world fire events.

TerraShield AI is a research and portfolio project, not an operational emergency-warning or dispatch system.

## 12. Future Scope

Potential research extensions include:

- Sentinel-2 vegetation health and NDVI analysis.
- Multi-temporal vegetation change detection.
- Satellite-based land degradation monitoring.
- Integration of additional environmental datasets.
- Historical wildfire trend analysis.
- Real-world model validation using labelled observations.
- Advanced spatial risk modelling.
- Risk-aware monitoring network optimisation.

## 13. Project Objective

The central objective of TerraShield AI is to demonstrate how machine learning, geospatial algorithms, anomaly detection, and real satellite intelligence can be combined into a unified environmental risk research framework.

It connects predictive modelling with geographical analysis and real-world Earth observation data.

---

**Project:** TerraShield AI  
**Category:** Data Science | Machine Learning | Geospatial Intelligence | Environmental Analytics  
**Development Environment:** Google Colab  
**Satellite Data Provider:** NASA FIRMS  
**DSA Implementation:** Dijkstra's Shortest Path Algorithm  

*Turning environmental observations into actionable intelligence.*
