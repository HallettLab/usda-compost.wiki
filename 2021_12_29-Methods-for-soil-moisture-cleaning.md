## Ongoing notes on CTW's process for soil moisture cleaning, including script directory for cleaning
last updated: 2021-12-29

### Workflow scripts:
*located on repo: Data-cleaning/*
1. soilmoisture0_compile_rawdata.R
2. soilmoisture1_correct_timestamps.R
3. soilmoisture2_flagvwc.R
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


#### 3. soilmoisture2_flagvwc.R

Overview: This script reads in the time-corrected dataset and runs soil moisture time series checks as described in Doriga et al. 2013 and Quiring et al. 2015, as well as comparative checks based on CTW's knowledge of standard practices for QAing multi-station climate datasets. Because there are 65 individual logger sensors collecting data over 3 years, CTW used rules for systematically removing flagged values (not all flagged values were removed). Lastly CTW visually reviewed flagging and removal results to manually remove dubious data points not removed based on rules, or to add flagged values back in that were okay to keep (e.g., sometimes wetup spikes were removed, but the sharp wetup was reasonable based on other sensor data and precipitation data).

Details:
1. The beginning of the script aggregates hourly CIMIS Browns Valley precipitation data to 2 hours intervals that match the soil moisture dataset. Rain events and dry events for the entire period are derived to compare soil moisture wetup or drydown against rainfall. The start of the growing season is determined based on first accumulation to 0.5" rainfall in a fall storm that is followed by other rain events within the month (e.g., a germinating event occurred in mid-Sep 2019, but no rain fell again until late November, so assumed most annual germinates could not survive 2 months without rain and didn't count the Sep event as the start of the growing season). The end of the growing season is determined based on the last spring rainfall event, with no substantial rain falling within the next month. When irrigation treatments stopped each year are also noted.

2. Three sensors' data (B1L2_5, B3L1_5, and B3L4_4) fell well below 0 at times due to visible drops (spiked sometimes). To make data usable, CTW manually shifted data to their pre-drop/spike levels based on the drop value. This doesn't make all of the data usable because it seems for some sensors instruments recorded dampened data (wetup events are smaller compared to similar treatments, lower variability in soil moisture across growing season, i.e., data look squished vertically), but does make more of it usable.

3. Using two sensors that had the fewest timestamp adjustments and missing data as test cases, CTW wrote functions in R to perform all of the soil moisture QA/QC checks described in Doriga et al. 2013 and Quiring et al. 2015.

4. Run entire soil moisture dataset through each flagging function, compile flagging results.

5. Review flagged values visually (i.e., make a number of ggplots) to determine most conservative level of removal that will permit as little manual removal as possible. The timestep breaks and deviation tests recommended by Doriga et al. 2013 and Quiring et al. 2015 do capture relatively extreme values and sharp jumps, but again sometimes these were reasonable in the timeseries, so removing any value flagged by these specific checks would be too aggressive. 

Flagged values NAd always:
* Below -0.05 or above 0.6 (rule of thumb soil porosity). Any value between 0 and -0.05 is flagged with a caution that the value is below 0 and needs to be adjusted before using in analysis (sensors often dropped a little below 0 in hot, dry summer months).
* Wetup in the data not preceeded by rainfall in the previous 24 hours.

Caution:
* When the data flatline for more than 24 hours. This not uncommon, and so if remove then lose data. Also not sure if the logger auto-infills missing values with the mean sometimes. With diurnal dynamics, soil moisture should not stay the exact same value (e.g., to the 5th decimal place) for 24 hours, so want to caution the data user but not necessarily exclude data (still okay enough to use for daily treatment summary statistics, for example).

Possible removal: 
* If at least 2 breaks/deviance flags are present for a given datapoint. This is actually 3 flags because the flag using Quiring et al. 2015 methods is only applied if **both** the break and deviance flags are present, whereas the Doriga et al. 2013 checks are evaluated separately. Since none of the checks are the same, if at least 2 of 3 flags were present that seemed noteworthy for removal.
  
In reviewing the flags, CTW discovered several time series assigned to certain treatments seemed out of place, and concluded got mixed up in the intial project installation notes. Corrected treatments and re-ran precip/wetup check flags.

In reviewing flags, CTW decided to write within-treatment checks (timestep vwc deviates from the majority of other sensors in treatment, or timestep shift (t1 vwc - t0 vwc) deviates from the majority of other sensors in the treatment). This helps catch some of the high value points not caught using same-sensor checks (e.g., if a single sensor bounces around value a lot, then relatively extreme points tend to be within 3 or 4sd).

6. Apply flagging, remove values, and do manual clean up/annotation.

7. Write out QA'd dataset as all_clean dataset (until next phase written), and also write out derived supporting datasets to the data QA folder (e.g. full flagging results, aggregated precip and derived rain and dry events dataset, corrected logger-treatment key). The written out soil moisture dataset has a qa_note column that notes timestamp corrections and when data start and stop for the sensor (if time series not complete), an adjustnote column to indicate which data points were adjusted for a drop and by how much, and a flag_note column that describes flagging cautions, reasons for removal, and other flagging notes.