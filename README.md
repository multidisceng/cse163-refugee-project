Necessary Downloads | Datasets:
  -	refugees_wa_vs_us_long.csv
  -	County_pop.csv 
  -	Worksource_locs.csv
  -	wa_counties.geojson
  -	wa_applicants_dshs_oct2023_sep2024.csv
  
  Necessary Downloads | Python Libraries (they will all already be imported for you in the python files you run):
  -	Import pandas
  -	Import folium
  -	Import json
  -	Import urllib.request
  -	From pathlib import Path
  -	Import branca.colormap 

File Descriptions:

- wa_counties.geojson – needed for making the maps

- 7_number_summary_immigrants.py – gets the 7 number summary for the relevant numerical data in the worksource_locs.csv dataset

- merge_worksource_immigrants.py – merges the worksource_locs.csv and county_pop.csv files into one file on the county column with a left join.

- wa_immigrant_map.py – uses the folium library to make a map of Washington split into its counties colored by how many immigrants there are per worksource location in each county.

- wa_population_map.py – uses the folium library to make a map of Washington split into its counties colored by how many total people there are per worksource location in each county

- make_applicants_map.py - uses the folium library to make a map of Washington split into its counties colored by how many dshs applicants there are in each county

- make_strain_map.py - uses the folium library to make a map of Washington split into its counties colored by how many dshs applicants there are per worksource location in each county

- merge_worksource_dshs.py - merges the wa_applicants_oct2023_sep2024.csv and worksource_locs.csv on the county column

- eda_analysis.py - makes the Washington vs. US demographics data visualizations

- eda_test.py - tests the rest of the code to insure that it works properly



How to run the Code (all visualizations created from these python files will automatically save to your console):

0. Make sure all necessary csv's and the geojson file are uploaded into your console

1. Run all the dataset merging files (merge_worksource_dshs.py, merge_worksource_immigrants.py) to have all necessary merged datasets ready to go

2. Run eda_analysis.py to create the Washington vs. US demographics charts

3. Run 7_number_summary_immigrants.py to get the numerical summary for all the relevant numerical data

4. Run wa_immigrant_map.py and wa_population_map.py to get the two maps comparing immigrants vs. total population per worksource location by county

5. Run make_applicants_map.py and make_strain_map.py to get the two maps about dshs applicants per county and their relation to worksource locations and strain

6. Run eda_test.py to make sure it all works right.

7. View all the new visualizations saved to your console to see results!
