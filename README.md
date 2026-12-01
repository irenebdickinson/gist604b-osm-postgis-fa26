# OpenStreetMap Spatial Analysis with PostGIS: Arizona & Nevada

**Student:** Irene Dickinson
**Course:** GIST 604B – Open Source GIS
**Module:** 5-OSM & PostGIS Spatial Analysis
**University of Arizona**

## Project Description
This project loads OpenStreetMap (OSM) data into a PostgreSQL/PostGIS database and analyzes it with spatial SQL. Using lecture examples for Arizona as a guide, I then designed and ran my own analysis of Nevada: identifying settlements, summarizing military land by county, and measuring distances from towns to hospitals. The data is downloaded and prepared automatically inside a Codespace, and the database runs in a separate PostGIS container.

## Tools and Technologies
- **OpenStreetMap**: source data
- **PostgreSQL / PostGIS**: spatial database and analysis
- **SQL**: spatial queries
- **Python**: data download and database setup script
- **Jupyter Notebooks**: exploration and running queries
- **Docker / Docker Compose**: runs the PostGIS database container
- **uv**: Python dependency management
- **Dev Containers / GitHub Codespaces**: a reproducible development environment

## What I Did
- Built a Python setup pipeline (`setup_osm_postgis.py`) that downloads OSM data and loads it into PostGIS
- Worked through Arizona analyses of restaurant distribution, park area by county, restaurants near streets, railway density by county, and a county-level amenity synthesis
- **Designed my own Nevada analysis** in a DIY notebook and SQL scripts:
  - Identified and mapped **settlements** across Nevada
  - Calculated **military land area by county**
  - Measured the **distance from towns to the nearest hospital** to assess healthcare access
- Used spatial SQL techniques including spatial joins, area and length calculations, density summaries, distance queries, and aggregation by county

## How to View / Run

**Option 1: GitHub Codespaces (recommended)**
1. Click the green **Code** button → **Codespaces** → **Create codespace on main**.
2. The dev container builds the environment and starts the PostGIS database with Docker Compose.
3. Run `notebooks/setup_osm_postgis.ipynb` (or `uv run python src/setup_osm_postgis.py`) to download and load the OSM data.
4. Open the notebooks or the SQL files in `sql/` to run the queries.

**Option 2: Browse the code**
To see the analysis without running anything, open `notebooks/osm_postgis_diy_nevada.ipynb` and the files in `sql/nevada/` on GitHub. Data is not stored in this repository.

## Repository Structure
```
.
├── .devcontainer/
│   ├── Dockerfile                              # Development container image
│   └── devcontainer.json                       # Codespace configuration
├── notebooks/
│   ├── osm_postgis_diy_nevada.ipynb            # My independent Nevada analysis
│   ├── osm_postgis_queries.ipynb               # Running and exploring queries
│   └── setup_osm_postgis.ipynb                 # Data download and database setup
├── sql/
│   ├── arizona/                                # Scripts discussed in lectures
│   │   ├── 01_osm_restaurant_distribution.sql
│   │   ├── 02_osm_park_area_by_county.sql
│   │   ├── 03_osm_restaurants_near_streets.sql
│   │   ├── 04_osm_railway_density_by_county.sql
│   │   └── 05_osm_county_amenity_synthesis.sql
│   └── nevada/                                 # My Nevada analysis
│       ├── 1_nv_settlements.sql
│       ├── 2_nv_military_land_by_county.sql
│       └── 3_nv_town_hospital_distance.sql
├── src/
│   └── setup_osm_postgis.py                    # Downloads OSM data and loads PostGIS
├── .gitignore
├── docker-compose.yml                          # PostGIS database container
├── pyproject.toml                              # Python dependencies
├── uv.lock                                     # Locked dependency versions
└── README.md
```
