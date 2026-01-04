# European Flight Route Analytics

### Data Preparation and Pattern Discovery

## Project Overview

This project analyzes European flight route data to uncover **structural patterns between airports, countries, and airlines**.  
The goal is to transform raw aviation route data into **business-relevant insights** that explain connectivity, competition, and market behavior.

The analysis focuses on:

- Airport hub identification
- Country-to-country connectivity patterns
- Airline competition and market structure

This project follows a **real-world analytics workflow**, moving from data preparation to exploratory pattern discovery.

---

## Dataset Description

- **Source**: kaggale dataet https://www.kaggle.com/datasets/lunthu/european-airlines-routes/data
- **Scope**:
  - ~18,000 flight routes
  - ~260 major European airports
- **Granularity**: Route-level (departure → arrival)

### Key Data Elements

- Airport information (IATA, ICAO, city, country, coordinates)
- Flight frequency (daily & weekly)
- Operating days (Monday–Sunday)
- Flight duration and price
- Airlines operating each route (nested structure)

---

## Project Objectives

1. Identify **major hub airports** and regional connectors
2. Discover **domestic and international travel patterns** between countries
3. Analyze **airline competition**, including monopoly vs competitive routes
4. Establish relationships between **competition, price, and frequency**

---

## Analysis Structure

### **Data Preparation**

- Data loading and validation
- Data type correction and standardization
- Missing value analysis (with safe handling of geospatial fields)
- Feature engineering:
  - `operating_days`
  - `airline_count`
  - `price_per_min`
  - `flights_per_operating_day`

**Outcome:**  
A clean, analysis-ready dataset with business-relevant metrics.

---

### **Pattern Discovery**

#### Airport & Hub Analysis

- Identified airports with:
  - High route density
  - High flight frequency
- Classified airports into:
  - Major hubs
  - Regional hubs
  - Smaller airports

#### 2️ Country-to-Country Connectivity

- Analyzed travel flows between countries
- Differentiated:
  - Domestic markets (same-country routes)
  - International travel corridors
- Identified high-traffic regional connections

#### Airline Competition & Market Structure

- Used `airline_count` as a competition proxy
- Compared:
  - Monopoly vs competitive routes
  - Domestic vs international competition
- Analyzed relationships between:
  - Competition and pricing
  - Competition and flight frequency

**Outcome:**  
Clear structural patterns across airports, countries, and airlines.

---

## Key Insights

- Domestic routes dominate flight frequency in many countries
- Major hub airports act as central connectors in the network
- Routes with fewer airlines tend to have:
  - Higher prices
  - Lower frequency
- International routes generally show higher competition than domestic routes

---

## Assumptions & Limitations

- Airline-level passenger counts are not available
- Airline competition is estimated using **number of operating airlines per route**
- Passenger demand is not directly measured (addressed in later phases)
- Geospatial data with missing coordinates was excluded only for map-based analysis

---

## Tools & Technologies

- **Python**
- **Pandas** – data manipulation
- **NumPy** – numerical operations
- **Matplotlib** – visualization

---

## Repository Structure

├── europe_air_routes.csv
├── route_Analysis.ipynb
├── README.md

## What Was Achieved

- Prepared and structured a real-world aviation dataset
- Identified major hub airports and regional connectors
- Discovered domestic and international travel corridors
- Analyzed airline competition and its impact on pricing and frequency

## Future Work

- Flight network graph construction
- Optimal route sequence analysis
- Geospatial route visualization
- Passenger demand estimation using proxy metrics
