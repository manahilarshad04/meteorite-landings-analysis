# Scientific Data Analysis of Meteorite Landings

An exploratory analysis in Python of 45,716 meteorite records, looking at their mass, classification, year and location, with a closer look at Pakistan.

## Data source
"Meteorite Landings", Wolfram Data Repository (2017), originally collected by The Meteoritical Society. Covers records up to 2013. Public domain.
https://doi.org/10.24097/wolfram.08737.data

## Tools
Python, pandas, NumPy, Matplotlib, GeoPandas, Jupyter Notebook

## What the project does
- Turns text fields (mass, year, coordinates) into numbers
- Compares meteorites seen falling ("Fell") with those found later ("Found")
- Maps locations and matches them to countries
- Analyses the records located in Pakistan

## Main findings
- 44,609 records are "Found" and only 1,107 are "Fell".
- The median mass is about 2.8 kg for "Fell" and about 31 g for "Found".
- Of the records with coordinates, 72.74% are in the Southern Hemisphere.
- Antarctica has the most located records.
- 15 records fall within Pakistan's borders on the map used.

## Limitations
- 13,529 records have no coordinates.
- Some meteorite names appear not to match their coordinates and need checking against the original NASA data.
- Country matching uses a low-resolution (1:110m) world map, so points near borders or coasts may be assigned incorrectly.
- The number of records reflects where people searched, not only where meteorites fell.

## How to run
1. Install the libraries: `pip install pandas numpy matplotlib geopandas pyproj jupyter`
2. Put `Meteorite-Landings.csv` in the same folder as the notebook.
3. Open `analysis_fixed.ipynb` and select **Run All**. An internet connection is needed to download the world map.
