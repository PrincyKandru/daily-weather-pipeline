# Daily Weather Data Pipeline

An automated daily ETL pipeline built in Databricks. It collects weather data for five Scottish cities, cleans it, and builds a summary table, with no manual steps.

## What it does
Every day a scheduled Databricks Job runs three notebooks in order:

| Step | Notebook | What happens |
|---|---|---|
| Bronze | `01_Bronze_Ingest` | Fetches daily temperatures and rainfall for Edinburgh, Glasgow, Aberdeen, Dundee and Inverness from the Open-Meteo API and appends the raw data to a table |
| Silver | `02_Silver_Clean` | Keeps the latest copy of each city and date (removing duplicates), fixes data types and applies quality checks |
| Gold | `03_Gold_Summary` | Builds a summary per city: average, highest and lowest temperature and total rainfall |

## Data quality checks
- Duplicate city and date records are removed, keeping the most recent one
- Missing values are rejected

- Maximum temperature must not be lower than minimum temperature
- Temperatures must be between -30 and 45 degrees Celsius
- Rainfall cannot be
