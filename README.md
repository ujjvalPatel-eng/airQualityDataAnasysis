# Air Quality Analysis

This repository contains a Jupyter notebook for analyzing the Air Quality UCI dataset using Python.

## Files

- `airQuality.ipynb` - Main notebook with data loading, exploration, visualization, and analysis.
- `AirQualityUCI.xlsx` - Dataset file used by the notebook.
- `AirQualityUCI_1.csv` - Alternate dataset file present in the workspace.

## Notebook Overview

The notebook performs the following tasks:

1. Load air quality data into a pandas DataFrame.
2. Compute descriptive statistics for pollutant concentrations.
3. Visualize average pollutant levels.
4. Analyze temporal patterns by hour.
5. Compute correlations between pollutants, temperature, and humidity.
6. Display environmental condition summaries (temperature and humidity patterns).
7. Report data quality and missing values.

## Dependencies

The notebook uses the following Python libraries:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

## Getting Started

1. Install dependencies if needed, for example:

```bash
pip install pandas numpy matplotlib seaborn
```

2. Open `airQuality.ipynb` in Jupyter Notebook or JupyterLab.
3. Run the notebook cells sequentially.

## Notes

- The notebook reads the dataset from `AirQualityUCI.xlsx`.
- If you want to use the CSV file instead, update the file path in the notebook.
- Visualizations show pollutant trends, temporal variations, and correlation heatmaps.

## Author

**Ujjval Patel**  
Aspiring Data Analyst
