# EDA-AQI
# Air Quality Index (AQI) Exploratory Data Analysis

An exploratory data analysis (EDA) notebook in Python examining air quality measurements and pollutant distributions across South Asian locations (including India and Nepal) using `pandas` and `matplotlib`.

## Dataset Overview

- **Source file:** `blob:https://web.whatsapp.com/ac8ee3a9-b72e-4789-a888-0b8c90e00e4c`
- **Dimensions:** 714 rows × 14 columns
- **Columns:** `Location`, `Filename`, `Year`, `Month`, `Day`, `Hour`, `AQI`, `PM2.5`, `PM10`, `O3`, `CO`, `SO2`, `NO2`, `AQI_Class`
- **AQI range:** 15 to 450 (mean: ~166.17, median: 150.0)
- **Locations covered:** Bengaluru, Biratnagar (Nepal), Dimapur (Nagaland), ITO (Delhi), Knowledge Park (Greater Noida), Mumbai, New Ind Town (Faridabad), and Tamil Nadu.

## Workflow & Key Steps

1. **Data Loading & Inspection:** Loaded the Excel dataset into a pandas DataFrame and reviewed shape, columns, head/tail records, summary statistics (`describe()`), and location-level slices (e.g., Mumbai with 131 rows, Tamil Nadu with 94 rows).
2. **Data Quality Checks:**
   - **Duplicates:** 0 duplicate rows found.
   - **Missing values:** `O3` (21), `CO` (42), `SO2` (100), and `NO2` (32).
3. **Cleaning & Preprocessing:**
   - Imputed missing values in `O3`, `CO`, `SO2`, and `NO2` using each column's mean.
   - Mapped numeric `Month` values to short month names (`Jan`–`Dec`).
4. **Aggregation & Visualization:**
   - Grouped records by `Location` to compute total `O3`, `CO`, and `NO2`.
   - Generated `matplotlib` line plots for `O3` (navy line) and `CO` (navy line with coral markers).

## Tools & Libraries

- Python
- `pandas`
- `openpyxl` (for reading `.xlsx` files)
- `matplotlib`
- Jupyter Notebook

## How to Run

1. Air Quality Index.xlsx.
2. Install dependencies:
   ```bash
   pip install pandas openpyxl matplotlib jupyter
