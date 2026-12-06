# GIST 604B – OSM & PostGIS

# Colorado Post GIS Spatial Analysis Query Workflow

**Student:** Anita Thompson

**Course:** GIST 604B – Open Source GIS

**Module:** M5 OSM & PostGIS Spatial Analysis

**University of Arizona**

## Project Description
This project looked at 

## Tools and Technologies
- Open Street Map (OSM)
- ESRI ArcPro
- PostGIS
- GeoPandas

## What I Did
In this project I ran four queries using data from OSM that was reviewed in ArcPro.  The four queries were:

01 - Peaks in Colorado by Density

02 - Hamlets (small towns) in Colorado by Density

03 - Number of Hamlets within 1 mile of a named stream in Colorado

04 - Stream Density in the Nature Preserves. 

## How to View / Run
The completed notebooks with code and queries are located under the notebook file osm_postgis_queries_colorado_Thompson.ipynb or at the link https://github.com/Thompson-Anita/gist604b-osm-postgis-fa26/blob/main/notebooks/osm_postgis_queries_colorado_Thompson.ipynb

## Repository Structure

    ├── .devcontainer/
    │   ├── Dockerfile
    │   └── devcontainer.json
    ├── notebooks/
    │   ├── setup_osm_postgis.ipynb
    │   └── osm_postgis_queries.ipynb
    ├── sql/
    │   └── arizona/
    │       ├── 01_osm_restaurant_distribution.sql
    │       ├── 02_osm_park_area_by_county.sql
    │       ├── 03_osm_restaurants_near_streets.sql
    │       ├── 04_osm_railway_density_by_county.sql
    │       └── 05_osm_county_amenity_synthesis.sql
    ├── src/
    │   └── setup_osm_postgis.py
    ├── docker-compose.yml
    ├── pyproject.toml
    ├── uv.lock
    └── README.md

## Notes

- Notebooks are for exploration and learning.
- sql/arizona folder contains sql scripts discussed in the lectures.
- Data is downloaded and prepared inside the Codespace environment and is not stored in this repository.
- The database runs in a separate PostGIS container using Docker.
