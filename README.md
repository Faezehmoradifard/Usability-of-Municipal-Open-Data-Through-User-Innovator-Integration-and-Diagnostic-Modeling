# ottawa-open-data-usability-diagnostics

> Action research project using a multi-sprint collision-risk workflow to identify and document data quality, metadata, and spatial interoperability limitations in City of Ottawa open datasets.

---

## Overview

This project investigates the practical usability of municipal open datasets published on the [Open Ottawa portal](https://open.ottawa.ca) through the lens of a user-innovator. Rather than evaluating datasets through static review, it builds a traffic collision-risk model across three iterative development sprints — each integrating additional open datasets — and uses the modeling workflow as a diagnostic instrument to surface hidden data quality, metadata, and interoperability issues.

The project was conducted as an MABA Applied Research Project at Carleton University (Technology Innovation Management program) in collaboration with the City of Ottawa Open Data & Digital Services team through [CityStudio Ottawa Project #62](https://open.ottawa.ca).

---

## Research Objective

Discover and explain practical data quality, dataset discovery, and interoperability challenges encountered by user-innovators of the Open Ottawa portal, through the development and evaluation of a collision-risk model integrating multiple open datasets.

---

## Methodology

This project applies the **Coghlan & Shani (2018) Action Research** framework, structured as a 7-step action-reflection cycle:

| Step | Activity |
|------|----------|
| 1 | Context and purpose — client engagement and problem framing |
| 2 | Constructing — collision dataset review and issue logging |
| 3 | Planning Action — three-sprint development plan |
| 4 | Taking Action 1 — baseline collision model (Sprint 1) |
| 5 | Taking Action 2 — parks and playgrounds integration (Sprint 2) |
| 6 | Taking Action 3 — transit, road, and weather integration (Sprint 3) |
| 7 | Evaluating Action — cross-sprint reflection, recommendations, meta-cycle review |

---

## Sprint Structure

### Sprint 1 — Baseline Model
- **Datasets:** Traffic Collision (19 files, 2013–2022)
- **Method:** Average historical collisions per location (geo_id) to predict 2022 counts
- **Model:** MAE ≈ 1.15 / RMSE ≈ 1.94
- **Key findings:** Missing accident year field, >90% missing injury data, no formal data dictionary, no CRS documentation

### Sprint 2 — Spatial Context
- **Datasets added:** Play Area Structures, Parks and Greenspace
- **Method:** 300m spatial buffer and proximity analysis (GeoPandas)
- **Model:** MAE = 1.81 / RMSE (increased due to integration issues)
- **Key findings:** CRS mismatch caused zero spatial matches on first join; 76 invalid (0,0) coordinates; 55 unrealistic coordinate pairs; datasets used EPSG:3857 and EPSG:4326 without documentation

### Sprint 3 — Multi-Dataset Integration
- **Datasets added:** OC Transpo Stops, Road Centrelines, Environment Canada weather data (~10 files)
- **Method:** Spatial join (transit), semantic text matching (road type), temporal join by date (weather)
- **Model:** MAE = 1.039 / RMSE = 1.900
- **Key findings:** Heterogeneous integration requirements across datasets; Road Centrelines CSV lacked geometry; weather data limited to single station; 82.93% of collisions within 300m of a transit stop

---

## Key Findings

- Open data availability does not guarantee usability
- Data quality issues are invisible through static portal review — they only emerge during hands-on integration
- Adding more datasets did not consistently improve model performance; it increased integration complexity and exposed more interoperability barriers
- CRS ambiguity, missing metadata, and undocumented field semantics are the primary barriers to integration-ready open data

---

## Recommendations

15 evidence-based recommendations are provided across five categories:

1. **Metadata Improvements** — explicit CRS documentation, formal data dictionaries, clear unit of analysis
2. **Data Quality and Standardization** — standardize schemas across yearly files, flag near-empty columns, validate coordinates
3. **Spatial Data Usability** — provide GeoJSON/Shapefile formats alongside CSV, ensure consistent CRS
4. **Dataset Integration Readiness** — publish sample integration workflows, establish dataset readiness standards, document join keys
5. **Cross-Portal Interoperability** — standardized encoding conventions, preprocessing guides for external datasets, granularity limitation disclosures

---

## Repository Structure

```
├── data/
│   └── README.md               # Data sources and access instructions (data not included)
├── notebooks/
│   ├── sprint1_baseline.ipynb  # Sprint 1 — baseline collision model
│   ├── sprint2_spatial.ipynb   # Sprint 2 — parks and playgrounds integration
│   └── sprint3_extended.ipynb  # Sprint 3 — transit, road, and weather integration
├── outputs/
│   └── figures/                # Charts and visualizations from each sprint
├── docs/
│   └── issue_log.md            # Documented data quality and interoperability issues
└── README.md
```

---

## Data Sources

All datasets were downloaded manually. No API access was used.

| Dataset | Source | Format | CRS |
|---------|--------|--------|-----|
| Traffic Collision (2013–2022) | [open.ottawa.ca](https://open.ottawa.ca) | CSV | EPSG:3857 + EPSG:4326 |
| Play Area Structures | [open.ottawa.ca](https://open.ottawa.ca) | CSV | EPSG:3857 |
| Parks and Greenspace | [open.ottawa.ca](https://open.ottawa.ca) | CSV | EPSG:4326 |
| OC Transpo Stops | [open.ottawa.ca](https://open.ottawa.ca) | CSV | EPSG:3857 |
| Road Centrelines | [open.ottawa.ca](https://open.ottawa.ca) | CSV / GeoJSON | — |
| Historical Weather (2013–2022) | [climate.weather.gc.ca](https://climate.weather.gc.ca) | CSV | Single station |

> **Note:** Raw datasets are not included in this repository due to file size. All datasets are publicly available at the sources above.

---

## Tech Stack

- **Language:** Python 3
- **Environment:** Google Colab
- **Libraries:** Pandas, GeoPandas, NumPy, Matplotlib, Scikit-learn

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ottawa-open-data-usability-diagnostics.git
   ```

2. Install dependencies:
   ```bash
   pip install pandas geopandas numpy matplotlib scikit-learn
   ```

3. Download the required datasets from the sources listed above and place them in the `data/` directory following the structure described in `data/README.md`.

4. Open and run the notebooks in order:
   - `notebooks/sprint1_baseline.ipynb`
   - `notebooks/sprint2_spatial.ipynb`
   - `notebooks/sprint3_extended.ipynb`

---

## Citation

If you use this project in your research, please cite:

```
Moradifard, F. (2026). Improving the Usability of Municipal Open Data Through
User-Innovator Integration and Diagnostic Modeling. MABA Applied Research Project,
Technology Innovation Management, Carleton University.
```

---

## License

This project is released for academic and research purposes. Please credit the author and Carleton University if you adapt or build on this work.

---

## Contact

**Faezeh Moradifard**  
MABA — Technology Innovation Management  
Carleton University  
faezehmoradifard@cmail.carleton.ca
