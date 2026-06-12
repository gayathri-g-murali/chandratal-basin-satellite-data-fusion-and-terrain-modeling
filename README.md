# 🏔️ Chandratal Basin: Satellite Data Fusion and Terrain Modeling

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![Google Earth Engine](https://img.shields.io/badge/GEE-API-green.svg)](https://earthengine.google.com/)

---

### 📝 Project Overview
This repository contains a high-level spatiotemporal analysis of the **Chandratal Alpine Basin** (Spiti Valley, Himalayas). By integrating multi-sensor Earth Observation (EO) data, this research quantifies the lake's morphological stability, cryospheric-hydrological coupling, and terrain sensitivity. As a protected Ramsar site, the Chandratal basin serves as a critical high-altitude indicator for climate-induced environmental change.

### 🛰️ Data Fusion Architecture
The analysis utilizes an enterprise-grade geospatial pipeline to synthesize disparate data sources:
* **Sentinel-2 (Level-2A):** High-resolution Land Use Land Cover (LULC) mapping, NDWI water body extraction, and turbidity analysis.
* **MODIS (MOD10A1):** Daily temporal monitoring of snow cover dynamics to bridge cloud-cover gaps.
* **SRTM (30m):** Digital Elevation Models (DEM) for slope, aspect, and terrain stability modeling.
* **ERA5-Land:** Climatic reanalysis of thermal forcing on snowmelt patterns (2020–2026).

### 📊 Technical Specifications
| Parameter | Value / Methodology |
| :--- | :--- |
| **Model Accuracy** | 84.37% (Ensemble Random Forest) |
| **Observation Period** | 2020 – 2026 |
| **Mean Basin Temp** | 5.31°C |
| **Mean Slope** | 20.6° |
| **Turbidity Index** | 0.83 |

---

### 🛠️ Libraries & Tech Stack
To reproduce this analysis, ensure the following environment dependencies are installed:

* `earthengine-api` 🌍: Interface for Google Earth Engine.
* `geemap` 🗺️: Geospatial mapping and visualization.
* `pandas` 📈: Temporal data manipulation and analysis.
* `matplotlib` 📊: Statistical visualization and correlation plotting.
* `numpy` 🔢: Numerical processing.

---

### 🚀 Key Research Findings
1. **Morphological Contraction:** The study identifies a distinct contraction trend in lake surface area (current: 0.537 sq. km) over the observed 6-year period.
2. **Cryospheric Coupling:** Statistical analysis confirms a strong negative correlation between seasonal snowmelt indices and lake surface area, indicating high sensitivity to upstream glacial/snow inputs.
3. **Geohazard Risk:** Slope modeling identified critical instability zones (>25°), corroborated by high turbidity indices, suggesting active sediment flux processes in the basin.

### 💡 Strategic Impact
This study provides a **scalable decision-support framework** for:
* **Environmental Impact Assessments (EIA):** Establishing technical baselines for sustainable development.
* **Hydro-climatic Risk Management:** Early detection of geomorphological hazards.
* **Ecological Stewardship:** Monitoring the health of protected high-altitude wetlands.

---

### 📧 Contact & Support
Feel free to reach out if you have questions about the geospatial pipeline or data interpretation:

* **GitHub:** gayathri-g-murali
* **LinkedIn:** gayathri-g-murali

---
*Built with ❤️ for the preservation of Himalayan ecosystems.*
