# Solariq Project

## Overview

Solariq is a platform for collecting, processing, and visualizing solar irradiance data to support renewable energy planning and research. It offers a RESTful API and an interactive web dashboard that allow users to query historical and forecasted solar radiation, perform site suitability analysis, and generate custom reports.



## Working

Solariq ingests solar irradiance measurements from satellite APIs and ground stations, stores them in a time‑series database, and preprocesses the data (cleaning, interpolation). The backend exposes a RESTful API for querying historical and forecasted solar radiation. The interactive web dashboard visualizes the data on maps, provides filters for date, location, and aggregation, and runs site‑suitability analyses to suggest optimal installation sites. Users can also generate custom reports via the API or dashboard.