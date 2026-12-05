Necessary Downloads
Datasets:
-	 https://www.americanimmigrationcouncil.org/foia-request/refugee-resettlement-data/ 
-	County_pop.csv 
-	Worksource_locs.csv
-	Geojson, still figuring out how to get that as a link in here
Python Libraries to import:
-	Import pandas
-	Import folium
-	Import json
-	Import urllib.request
-	From pathlib import Path
-	Import branca.colormap 

File Descriptions
wa_counties.geojson – needed for making the maps

7_number_summary_immigrants.py – gets the 7 number summary for the relevant numerical data in the worksource_locs.csv dataset

merge_worksource_immigrants.py – merges the worksource_locs.csv and county_pop.csv files into one file on the county column with a left join.

wa_immigrant_map.py – uses the folium library to make a map of Washington split into its counties colored by how many immigrants there are per worksource location in each county.

wa_population_map.py – uses the folium library to make a map of Washington split into its counties colored by how many total people there are per worksource location in each county

make_applicants_map.py - uses the folium library to make a map of Washington split into its counties colored by how many dshs applicants there are in each county

make_strain_map.py - uses the folium library to make a map of Washington split into its counties colored by how many dshs applicants there are per worksource location in each county

merge_worksource_dshs.py - merges the wa_applicants_oct2023_sep2024.csv and worksource_locs.csv on the county column

eda_analysis.py - makes the Washington vs. US demographics data visualizations

eda_test.py - tests the rest of the code to insure that it works properly


How to run the Code:
1. 

2.

3.   
