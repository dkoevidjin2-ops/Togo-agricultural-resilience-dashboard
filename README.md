# Togo-agricultural-resilience-dashboard
Interactive GIS dashboard for assessing agricultural resilience across Togo using Python, GeoPandas, Folium, Plotly and spatial analysis.

# 🌾 Togo Agricultural Resilience Dashboard

## Overview

This project presents an interactive Geographic Information System (GIS) dashboard designed to assess agricultural resilience across the cantons of Togo. Using open government datasets, spatial analysis, and geospatial visualization techniques, the project identifies priority territories for agricultural investment and supports evidence-based decision-making.

The dashboard integrates agricultural infrastructure data, spatial analysis, and interactive visualizations to provide a comprehensive overview of agricultural resilience across the country.

---

## Objectives

- Develop an Agricultural Resilience Index (ARI) for all cantons in Togo.
- Assess the spatial distribution of agricultural infrastructure.
- Identify priority areas for agricultural investment.
- Support public policies through data-driven insights.
- Build interactive GIS dashboards for decision-makers.

---

## Study Area

- **Country:** Togo
- **Spatial Unit:** Cantons

---

## Data Sources

The project combines several open government datasets, including:

- Agricultural infrastructure
- Livestock facilities
- Fish farming sites
- Water resources
- Slaughterhouses
- Administrative boundaries
- Population statistics

---

## Technologies

- Python
- GeoPandas
- Pandas
- NumPy
- Plotly
- Folium
- Matplotlib
- QGIS
- Jupyter Notebook

---

## Repository Structure

```text
togo-agricultural-resilience-dashboard
│
├── data
│   ├── raw
│   └── processed
│
├── notebooks
│   ├── 01_Data_Preparation.ipynb
│   ├── 02_Resilience_Index.ipynb
│   ├── 03_Spatial_Analysis.ipynb
│   ├── 04_Interactive_Maps.ipynb
│   └── 05_Dashboard.ipynb
│
├── src
│   ├── preprocessing.py
│   ├── resilience_index.py
│   ├── spatial_analysis.py
│   ├── visualization.py
│   └── mapping.py
│
├── maps
├── dashboard
├── figures
├── outputs
│
├── README.md
└── requirements.txt
```

---

## Methodology

The workflow consists of the following steps:

1. Data collection
2. Data cleaning
3. Spatial data integration
4. Construction of the Agricultural Resilience Index
5. Spatial analysis
6. Interactive map development
7. Dashboard creation
8. Decision support analysis

---

## Agricultural Resilience Index

The Agricultural Resilience Index (ARI) combines several indicators related to agricultural infrastructure availability.

The indicators include:

- Water infrastructure
- Livestock infrastructure
- Fish farming facilities
- Agricultural services
- Territorial accessibility

The index enables comparison of resilience levels among cantons.

---

## Spatial Analysis

Spatial analysis was performed to:

- Evaluate the distribution of agricultural infrastructure.
- Identify underserved territories.
- Detect spatial disparities.
- Support territorial planning and investment prioritization.

---

## Interactive Maps

Interactive maps were developed using **Folium** and **Plotly** to visualize:

- Agricultural infrastructure
- Agricultural Resilience Index
- Infrastructure density
- Priority intervention areas

---

## Dashboard Features

The dashboard enables users to:

- Explore resilience by canton.
- Filter by infrastructure type.
- Compare administrative regions.
- Visualize key performance indicators.
- Support agricultural planning and investment decisions.

---

## Key Results

The analysis revealed:

- Significant spatial disparities in agricultural infrastructure.
- Cantons with limited access to strategic agricultural facilities.
- High-priority investment zones.
- An interactive decision-support tool for policymakers.

---

## Outputs

- Agricultural Resilience Index dataset
- Interactive GIS maps
- Spatial analysis results
- Dashboard visualizations
- Summary statistics
- Decision-support indicators

---

## Future Improvements

- Integration of climate indicators.
- Remote sensing and satellite imagery.
- Machine learning models for resilience prediction.
- Streamlit web application deployment.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/togo-agricultural-resilience-dashboard.git
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## Author

**Solagnon Edoh KOEVIDJIN**

**Data Scientist | GIS & Spatial Analytics | Climate and Agricultural Data Analyst**

---

## License

This project is licensed under the MIT License.
