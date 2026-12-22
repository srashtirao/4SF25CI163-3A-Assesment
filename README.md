# Chicago Crime Analysis using PySpark

This is my PySpark mini project. I used Chicago crime data from 2001 to 2017 to practise reading a large dataset, cleaning it, transforming it and saving it in Parquet format. I did it in Databricks.

## Dataset

[Crimes in Chicago (Kaggle)](https://www.kaggle.com/datasets/currie32/crimes-in-chicago)

It comes as four CSV files with the same columns:

- `Chicago_Crimes_2001_to_2004.csv`
- `Chicago_Crimes_2005_to_2007.csv`
- `Chicago_Crimes_2008_to_2011.csv`
- `Chicago_Crimes_2012_to_2017.csv`

The files are too big to keep in this repository, so please download them from the link above.

## What I did

1. Read all four files together and checked the columns, data types and record count.
2. Kept only the 8 columns I needed: ID, date, crime type, location, arrest, domestic, district and community area.
3. Wrote a manual schema and read the data in `PERMISSIVE` mode, so that bad rows can be found instead of being silently dropped.
4. Checked for null values, duplicates and invalid values.
5. Cleaned and transformed the data:
   - removed invalid rows
   - added crime category (Violent, Property, Other), year, hour and time of day
   - joined a small lookup table to get the "side" of the city for each community area
   - filled missing location and side with "Unknown"
   - removed duplicate records using the crime ID
6. Grouped the data to look at crimes by year, type, district, side, time of day and place, along with arrest ratios.
7. Saved the cleaned data as Parquet and read it back to check it.

## How to run

1. Download the four CSV files from Kaggle.
2. Upload them to the volume `/Volumes/workspace/default/dataset/` in Databricks. If your path is different, change `base_path` in the notebook.
3. Import `Chicago_Crimes_Analysis.ipynb` into Databricks.
4. Run the cells from top to bottom.

The cleaned data is saved in `output/clean_crimes_parquet` inside the same volume.

## Things to keep in mind

- The grouping of crimes into Violent, Property and Other is my own simple grouping for this project, not an official one.
- Many records have the time as exactly 12:00 AM, often because the real time is not known. This can make the "Night" count look higher than it really is.
- The last year in the data may not be complete, so it should be compared carefully with other years.

## Reference

Community areas and city sides: [Chicago government data guide, Dominican University](https://research.dom.edu/governmentdata/chicago)
