## Ongoing notes on CTW's process for soil moisture cleaning, including script directory for cleaning
last updated: 2021-12-29

### Workflow scripts:
*located on repo: Data-cleaning/*
1. soilmoisture0_compile_rawdata.R
2. soilmoisture1_correct_timestamps.R
3. soilmoisture2_flagvwc.R (to be made)
4. soilmoisture3_infillvwc.R (to be made)

### Workflow description:
#### 1. soilmoisture0_compile_rawdata.R

Iterates through all raw data files, compiles them in the order of download date. Writes out compiled, untreated data to USDA-Compost Dropbox:


Data/SoilMoisture/SoilMoisture_DataQA/SoilMoisture_compiled_raw.csv

#### 2. soilmoisture1_correct_timestamps.R

*Overview*:
 
This script corrects timestamp jumps, by automating when possible, but there is a lot of visual matching between target (bad timestamp) logger-port data and reference (good timestamp) data to make corrections.

*Details*:

Script reads in compiled raw data made in step 0, splits data into two correction periods: 1) through June 11, 2020 (when original compilation and correction script made), and 2) June 11, 2020 through project end (last download: Sep 16 2021). The data are split in order to maintain how original code runs for period 1 and to recycle it for period 2. When CTW started it seemed easier at the time to split the data instead of tweak the full script.

Next, for each period, per logger-port ID, the script tracks time differences between each row (rows are compiled in order of recording within download file, and in order of download file date). The expected difference between rows is 2 hrs. If a jump of +8hrs occurs, the row where the expected time difference is violated is flagged as "Needs corrected timestamp". If the break is +2 to 8 hrs, the observation where the break occurs is flagged as "Needs NA infill" (assuming a handful of timesteps were skipped, and some missing data rows just need to be inserted). Flagged results are output to a data frame called: rundf_p[1 or 2]. These results are joined to a working untreated data frame called datecheck_p[1 or 2]. The specific records where breaks occur are subsetted to a data frame called adjustdates_p[1 or 2] for quick reference. There is some redundancy with these different datasets, but CTW does not care about being efficient at this point. Was not expecting as many timestep breaks as has occurred over the 3 years of the projects and just wants to be able to have code written summer 20020 run as expected without breaking, and to recycle that code for data collected June 2020-project end.

Next, a data frame with the full expected date sequence is created (earliest date-time any logger started recording, to latest date-time any logger recorded, with all 2-hr timesteps in between). The untreated data are joined to this dataset by date-time, so any records that have bad timestamps won't join and NAs will be auto-inserted for missing data (e.g., a handful of timesteps that got skipped by a logger-port when recording).

After that, per correction period, each logger is treated. Code checks if all ports get off track at the same times. If so, corrections can be applied to all active ports in that logger uniformly. If not, sets of ports that behaved similarly are correctly. If all ports behaved differently, each one is treated separately (usually this results in the most manual corrections). For each period, loggers that are easiest to treat (e.g., all ports got off track in similar ways) are dealt with at the top, and the loggers that are most time-intensive to treat (e.g., all ports acted differently, need their own corrections) are dealt with towards the end of the correction code for that period. Because there is a lot of code in this script, after each logger is treated, the environment is cleaned up as much as possible before proceeding to the next logger. **CTW recommends using the table of contents navigation feature in RStudio to hop around the code. Code is written so you can navigate this way. The script is long and it's easy to get lost if you don't know where you are in the workflow process.**

Per period, when all loggers that need timestamp corrections are treated, treated data are row-binded to the good logger data (data that never needed timestamp corrections). Notes on timestamp adjustments made are added, and the original raw data order and raw data timestamp are joined for documentation.

Finally, both periods are stacked, checked for basic QA (i.e., no weird date-times, sequence-wise everything looks as expected). Two final prelim QA are made and written out to to the USDA-Compost Dropbox:

*Data/SoilMoisture/SoilMoisture_DataQA/PrelimQA_Figures/*

The compiled, timestamp-corrected data are written out to the USDA-Compost Dropbox for the next step of data processing:


*Data/SoilMoisture/SoilMoisture_DataQA/SoilMoisture_compiled_time-corrected.csv*


