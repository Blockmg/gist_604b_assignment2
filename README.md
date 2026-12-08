# gist_604b_assignment2

GIST 604B Assignment 2: QGIS Desktop GIS Projects

## Overview
This repository contains my work for GIST 604B Assignment 2. It includes ten completed QGIS tutorials, each with a saved QGIS project file (`.qgz`, in `projects/`) and a screenshot of the finished map with the Layers panel and map canvas visible (`.png`, in `outputs/`). The tutorials cover core desktop GIS skills: managing coordinate reference systems, working with attribute tables, importing tabular data, styling vector and raster layers, joining data by attribute and by location, and querying features spatially. Together they show an end-to-end workflow from bringing data into QGIS to producing an analyzed, styled map.

## Software Environment
- **QGIS version:** QGIS 3.44.15 LTR (Solothurn) and QGIS 4.2.3 (Belém do Pará). Tutorials were saved from both versions.
- **Operating system:** macOS
- **Plugins:** None. All tutorials used QGIS's built-in tools and Processing toolbox.

## Completed Tutorials
1. [Making a Map](https://www.qgistutorials.com/en/docs/3/making_a_map.html)
2. [Working with Projections](https://www.qgistutorials.com/en/docs/3/working_with_projections.html)
3. [Working with Attributes](https://www.qgistutorials.com/en/docs/3/working_with_attributes.html)
4. [Importing Spreadsheets or CSV files](https://www.qgistutorials.com/en/docs/3/importing_spreadsheets_csv.html)
5. [Basic Vector Styling](https://www.qgistutorials.com/en/docs/3/basic_vector_styling.html)
6. [Basic Raster Styling and Analysis](https://www.qgistutorials.com/en/docs/3/raster_styling_and_analysis.html)
7. [Performing Table Joins](https://www.qgistutorials.com/en/docs/3/performing_table_joins.html)
8. [Performing Spatial Joins](https://www.qgistutorials.com/en/docs/3/performing_spatial_joins.html)
9. [Performing Spatial Queries](https://www.qgistutorials.com/en/docs/3/performing_spatial_queries.html)
10. [Calculating Raster Area](https://www.qgistutorials.com/en/docs/3/calculating_raster_area.html) (my chosen additional tutorial)

## Skills Demonstrated
- Working with coordinate reference systems (CRS) and reprojecting data
- Attribute table exploration, editing and field calculations
- Importing spreadsheet and CSV data as map layers
- Styling vector layers with symbology
- Styling and analyzing raster layers
- Joining tables by attribute and joining layers by location
- Selecting features with spatial queries
- Clipping rasters and calculating area per land cover class
- Building a finished map layout and saving reproducible QGIS projects

## Reflection
Working through the tutorials made coordinate reference systems much clearer, because seeing layers shift or fail to line up showed me why projection choices matter for measuring area and distance. I also learned the difference between a table join, which matches rows by a shared field, and a spatial join, which matches features by location. Working with the large raster files was probably the most challenging part for me, though doable with the help of online troubleshooting with AI support. I expect to use these skills in my public health research on greenspace and health, for joining census and health data to places, measuring exposure around locations, and mapping results clearly for community partners. Saving each tutorial as a project file also showed me the value of a reproducible workflow that someone else can reopen and check.

## AI Assistance
I used Claude (Anthropic) to help organize this README. The software details come from my own project files, and the reflection reflects my own experience.
