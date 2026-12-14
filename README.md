# EAPS507_Final_Project

## Investigating the Frequency of Severe Weather Days in Illinois from 2021-2025 Compared to 1990-2010

## Project Objective
This project is to investigate whether Illinois has been seeing an increase in severe weather days in the past five years compared to a climatological average from 1990-2010. The average stops at 2010 due to the anomaly that was 2011 and the large number of tornadoes that happened that year. 

## Data
Using ipykernel and the data being from the National Centers for Environmental Information (NCEI) Storm Events Database, this program calculates the average change in severe weather days in Illinois compared to the average from 1990-2010. The aim is to see if there has been an increase in the number of severe weather days. It also includes the seasonal average as well. The seasonal averages are then plotted onto a grouped bar chart to compare the two. This data includes days that had at least one report of 1 inch of hail, 50 kts of wind, or a tornado.

All data used is based on date. 

## EAPS_507_Final_Project_Code.ipynb

This project uses three imports: xarray, pandas, and Matplotlib.pyplot. 

The first part of this code is reading the CSV files used in the calculations. Since they are CSV files, they are read in via Pandas first, and then turned into xarray datasets after. Since NCEI uses the month/day/year format, and this data is being used for years and then months later, I coded them to flip to make the "BEGIN_DATE" variable year/month/day. To get the groups, I coded to give me a true/false output if the data batch had years before 2011, since 2010 is inclusive in my data. If they were true, I concatenated them into one big dataset that is the "climatological" dataset, then concatenated the rest into the "recent" dataset, which is the years 2020-2025 inclusive.

Afterward, to make sure I had no repeats of days, I used .first to make sure I'm only taking the first report of the day. This project isn't about the number of reports; it's about the number of days with reports.

There are three functions created to help with calculations: select_season_ds, calculate_average_year, and calculate_average_season.

### select_season_ds

This function is to create a seasonal dataset. It takes a dataset and three integers that represent the months needed. It takes the three numbers of the months you are looking for (1 = January, 2 = February, 3 = March, and so on) and goes through the dataset given to only parse out the dates that include those months.

### calculate_average_year

This function is to calculate the average number of severe weather days based on the dataset. This takes in a dataset and an integer that's the number of years in the dataset for clean print results. It finds the size of the dataset, creates an integer from that number, then takes that number and divides by the number of years given in the function to create the average.

### calculate_average_season

This function is to calculate the average number of severe weather days based on a seasonal dataset. This function needs a dataset, the number of years in the dataset as an integer, and a string of what season is being calculated. After, it does the same process as calculate_average_year.

The seasonal data is plotted into a grouped bar chart to show the difference in severe weather days overall in the year, and is the breakdown for the original group calculation between 1990-2010 and 2020-2025.

## requirements.txt

This .txt file is to show what requirements were needed for this project.

## Batch_{number}.csv

These are the files from the NCEI Storm Event Database. They have to be downloaded.
