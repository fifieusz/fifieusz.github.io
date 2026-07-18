# USA Traffic Accidents & Weather Analysis (2016–2022)
### Apache Spark & Cassandra Big Data Engineering Project

---

## 📌 Project Overview
This project performs an extensive analysis of traffic accidents in the USA to investigate the relationships between weather conditions, vehicle miles traveled (VMT), and accident severity over a seven-year period (March 2016 – December 2022).

The analysis addresses three main hypotheses:
1. **Hypothesis 1:** Adverse weather conditions significantly increase the relative risk of an accident when adjusted for exposure share.
2. **Hypothesis 2:** The average severity of road accidents has decreased over time, reflecting advances in automotive safety technology and infrastructure.
3. **Hypothesis 3:** Accident rates per million miles traveled (VMT) are unevenly distributed across different US states.

---

## 🛠️ Technology Stack & Architecture
To handle the multi-gigabyte datasets (US Accidents, Weather Events, and VMT statistics), the project implements a classic **Big Data lambda-style storage architecture** running on a Dockerized environment:

* **Processing Engine:** Apache Spark 3.4 (Scala API) for parallelized ETL, data cleaning, grouping (bucketing), and joining.
* **Storage Database:** Apache Cassandra 4.1 for storing clean, aggregated datasets for fast transactional queries.
* **Notebook Layer:** Apache Zeppelin 0.12.0 for interactive SQL queries and visualization of results.
* **Infrastructure:** Docker & Docker Compose for orchestration.

```mermaid
graph TD
    A[US Accidents Dataset CSV] -->|Load & Clean| D(Apache Spark ETL)
    B[Weather Events CSV] -->|Load & Clean| D
    C[VMT Data CSV] -->|Load & Clean| D
    D -->|Write Aggregated Tables| E[(Apache Cassandra DB)]
    E -->|Fetch & Display| F[Apache Zeppelin Notebook]
```

---

## 📈 Key Insights & Results

### 1. Weather Impact & Climate-Adjusted Risk
While the absolute number of accidents is highest in clear weather (since it is clear most of the time), **adjusting for weather exposure** reveals that adverse weather is exponentially more dangerous. 

* **Fog** has the highest relative ulykkesrisiko (accident risk) per exposure hour, followed by **Snow** and **Rain**.
* Clear weather has by far the lowest relative risk.

| Weather Bucket | Total Accidents | Exposure Share | Climate-Adjusted Risk |
| :--- | :--- | :--- | :--- |
| **Rain** | ~820,000 | 4.0% | **20.50 M** |
| **Snow** | ~180,000 | 1.5% | **12.00 M** |
| **Fog** | ~150,050 | 1.5% | **10.00 M** |
| **Cloudy/Light Rain** | ~1,600,000 | 40.0% | **4.00 M** |
| **Clear** | ~2,100,000 | 53.0% | **3.96 M** |

### 2. Accident Severity Trend (2016–2022)
Average accident severity (rated on a scale of 1 to 4 in the US Accidents dataset) showed a **declining trend** over the 7-year timeframe, confirming Hypothesis 2. This suggests that passive/active safety systems (ADAS, automatic emergency braking) and infrastructural improvements have succeeded in mitigating the gravity of accidents.

### 3. Delstatsvis Ulykkesrate (Accidents per Million VMT)
Accident distribution is highly unequal across the United States. South Carolina (SC), North Carolina (NC), and Florida (FL) exhibit the highest accident frequency relative to their total Vehicle Miles Traveled, while states with strict winter driving habits or different infrastructure layouts show lower rates.

---

## 📂 Project Structure & Files

The project files are structured as follows:
* **`docker-compose.yml`**: Docker configuration file defining Cassandra and Spark master/worker nodes.
* **`BigData_Analysis.ipynb`**: Clean Jupyter Notebook (Scala kernel) documenting the complete Spark processing code and Cassandra schemas.
* **`visualize_bigdata.html`**: A standalone interactive HTML dashboard utility which loads the Zeppelin `.zpln` exports, parses the output tables, and generates chart visualizations.

---

## 💾 Database Schema (CQL Cassandra)
Aggregated data is stored in the `traffic` keyspace in Cassandra under the following tables:

```sql
-- Monthly accident counts normalized by VMT
CREATE TABLE traffic.accident_weather_monthly (
    "Month" text,
    "Weather_Bucket" text,
    accident_count int,
    vmt bigint,
    acc_per_100m_vmt double,
    PRIMARY KEY (("Month"), "Weather_Bucket")
);

-- Climate-adjusted risk per weather condition
CREATE TABLE traffic.risk_by_weather (
    weather_bucket text PRIMARY KEY,
    total_accidents bigint,
    exposure_share double,
    climate_adjusted_risk double
);

-- Monthly average accident severity trend
CREATE TABLE traffic.accident_severity_monthly (
    month text PRIMARY KEY,
    average_severity double,
    accidents_count int
);

-- Accident rate per million VMT by state
CREATE TABLE traffic.accident_vmt_state (
    "State" text PRIMARY KEY,
    "TotalAccidents" int,
    "VMT_Millions" double,
    "Accidents_per_Million_VMT" double
);
```

---

## 🚀 How to Run the Environment
1. Clone this repository.
2. Spin up the containers using Docker Compose:
   ```bash
   docker-compose up -d
   ```
3. Copy your raw datasets (`US_Accidents_March23.csv`, `WeatherDB.csv`, `vmt_data.csv`) into the mapped volume directory.
4. Run the Spark jobs defined in `BigData_Analysis.ipynb` to process the data and append the results to Cassandra.
5. Open Apache Zeppelin at `http://localhost:8080` to view the dashboards.
