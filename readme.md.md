# ✈️ Airplane Crash Trends & Operator Study

**Project Date:** September 2025\
**Role:** Data Analyst / ML Engineer\
**Technologies:** Python (Pandas), SQL Server, pyodbc, Jupyter Notebook,
Matplotlib, Seaborn\
**Dataset:** 456 Historical Aviation Incidents (1933--2009)

------------------------------------------------------------------------

## 📋 Project Overview

Comprehensive analysis of global aviation crash data to identify:

-   Crash trends over time
-   Operator risk patterns
-   Survival rate evolution
-   Ground casualty impact
-   Disaster cause distribution

Integrated SQL Server database with Python for scalable ETL and
analytics.

------------------------------------------------------------------------

## 🎯 Key Questions Answered

-   Which operators have the highest crash frequency?
-   How has aviation safety evolved by decade?
-   What factors correlate with survival rates?
-   What are the dominant disaster causes?

------------------------------------------------------------------------

## 🛠 Technical Implementation

### 1️⃣ Database Integration

SQL Server → Python (pyodbc + .env)

``` python
from dotenv import load_dotenv
import pyodbc
import pandas as pd
import os

load_dotenv()
server = os.getenv('DBSERVER')
database = os.getenv('DBDATABASE')

conn_str = f"""
DRIVER=ODBC Driver 17 for SQL Server;
SERVER={server};
DATABASE={database};
Trusted_Connection=yes
"""

conn = pyodbc.connect(conn_str)
df = pd.read_sql("SELECT * FROM crashes", conn)
```

------------------------------------------------------------------------

### 2️⃣ Data Preprocessing Pipeline

-   Missing values handled (Location, Operator, Route → "Not Available")
-   Date parsing → Created decade feature (1930s--2000s)
-   SurvivalRate calculated (Survivors / Aboard)
-   Fatality clustering → High / Low
-   100% ID and numerical consistency

------------------------------------------------------------------------

## 📊 Dataset Schema

  Column         Description             Example
  -------------- ----------------------- ----------------------
  ID             Unique crash ID         1
  Date           Incident date           1933-04-04
  Location       Crash site              OFF BARNEGAT, NJ
  Operator       Airline/Military        AEROFLOT
  Fatalities     Onboard deaths          73
  Ground         Ground deaths           0--2750
  SurvivalRate   Survivors/Aboard        0.0--1.0
  ClustID        Fatality cluster        High Fatality
  Summary        Investigation details   Weather, pilot error

------------------------------------------------------------------------

# 📈 Key Findings

## 1️⃣ Operator Risk Analysis

Top 5 Operators by Crash Count:

1.  AEROFLOT --- 49 crashes\
2.  AIR FRANCE --- 11 crashes\
3.  PAN AM --- 11 crashes\
4.  U.S. Air Force --- 10 crashes\
5.  TWA --- 9 crashes

Insight: Soviet-era operators dominated crash counts (1960s--1980s peak
volume).

------------------------------------------------------------------------

## 2️⃣ Temporal Crash Trends

Decade with Highest Fatalities:\
1970s → 10,783 deaths

### Survival Rate Evolution

-   1930s: 2.7%\
-   1970s: 26.7%\
-   2000s: 60%+

Modern aviation shows dramatic safety improvements.

------------------------------------------------------------------------

## 3️⃣ Survival & Fatality Patterns

Lowest survival rates (excluding 0%):

-   ID 99 (1971): 0.006 --- Midair collision\
-   ID 268 (1987): 0.006 --- Takeoff stall

Statistics:

-   Median aboard: 116 passengers\
-   Mean survival rate: 26.7%\
-   Range: 0% -- 100%

------------------------------------------------------------------------

## 4️⃣ Highest Ground Casualties

ID 403 (2001-09-11):\
2,750 ground deaths\
American Airlines Flight 11 (9/11)

------------------------------------------------------------------------

## 5️⃣ Disaster Cause Distribution

-   Procedural Errors --- 35%\
-   Weather / Microburst --- 22%\
-   Mechanical / Engine --- 18%\
-   Controlled Flight Into Terrain --- 15%\
-   Hijacking / Bomb --- 5%\
-   Military Shootdown --- 5%

------------------------------------------------------------------------

# 🚀 Safety Evolution Insights

1970s Safety Crisis → Modern Revolution

Improvements driven by:

-   GPWS (Ground Proximity Warning System)\
-   TCAS (Traffic Collision Avoidance System)\
-   Autopilot advancements\
-   CRM (Crew Resource Management)\
-   Stricter regulatory frameworks

Result: 80%+ survival rates in modern aviation.

------------------------------------------------------------------------

# 🛡 Risk Mitigation Recommendations

1.  Weather training & microburst recognition\
2.  CRM emphasis to prevent captain overconfidence\
3.  Enhanced maintenance protocols\
4.  ATC modernization for midair collision prevention

------------------------------------------------------------------------

# 💼 Resume Impact

## Technical Skills Demonstrated

-   SQL Server → Python ETL integration\
-   Pandas advanced analytics\
-   Feature engineering\
-   Data quality validation\
-   Visualization storytelling

## Business Impact

-   Identified peak safety risk era\
-   Benchmarked operator risk\
-   Generated actionable aviation safety insights

------------------------------------------------------------------------

## 🔑 Keywords

Aviation Safety Analytics\
SQL-Python ETL\
Time-Series Analysis\
Operator Risk Modeling\
Survival Rate Modeling\
Data Preprocessing\
Exploratory Data Analysis\
Actionable Insights

------------------------------------------------------------------------

*End of Project Documentation*
