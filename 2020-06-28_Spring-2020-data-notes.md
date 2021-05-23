*ongoing notes for spring 2020 data processing, prep, clean up*

June 2020 - July 2020

* Due to COVID-19 restrictions, Spring 2020 field sampling typically done by AS, CTW, and LMH modified and collected by Nikolai Schweitzer and Dustin Flavell (SFREC); samples, physical data sheets, and thumbdrive with field photos mailed to AS
* Field data and samples (phenology, composition, competition, ANPP) collected by NS and DF April-May 2020.
* Main experiment and Competition ANPP ANPP processed in Eugene by AS, LMH, ...
* Data entry QA'd remotely (scanned datasheets checked against entered data), and data compiled into ongoing cleaned datasets by CTW
* Note: CTW started changing column name "fulltrt" [block][ppt_trt][nut_trt] to "plotid" and added new fulltrt column [nut_trt][ppt_trt].. think updated in all datasets that have a cleaning script as of 2020 Aug 28. 


***

### Phenology
* QA'd: 2020-06-28
* Compiled: 2020-06-29

*Noteworthy:* Found and corrected error in May 7 2019 data (added in QA check for sum to 100). Wrote compilation loop for spring 2020 phenology separate from spring 2019 data since data structure each year different. Anticipate spring 2021 will likely need to have its own loop (but can borrow code for that). Added in plot #s to main pheno dataset and winter 2020 pheno dataset.


### Composition
* QA'd: 2020-06-30
* Compiled: 2020-07-01

*Noteworthy:* Species list and cover dataset basic updates done. 
* 2020/07/27: Added updates in entered data and spp list for Nikolai's unknowns based on info from his emails, unknowns pictures he sent AS during sampling, and comparing to 2019 data. For updates.. large geranium = San. bipinnatifida.. entered "Geranium" as G. molle... "dainty pink" as A. arvensis, "skinny" as S. arvensis, "tall banchy" as P. nothofulvus.. best guesses based on plot location and comparison with 2019 data. That said, Geraniaceae cover in 2020 for lower blocks is high compared to 2019.. and different filaree species cover not as abundant.. think NS would recognize filaree, but possible might have wrote "geranium" for E. circutarium? (e.g. GEMO wasn't in that plot in 2019).. More comparisons for data quality should probably be done.. and entered data adjusted as needed. 

### Soil moisture

* QA'd: 2020-07-01
* Timestamps corrected: 2020-07-22
* Compiled: 2020-07-26

*Noteworthy:* Some of the logger timestamps got off in Fall of 2019 (doesn't overlap with AS et al. visit for competition seeding.. not sure what might have influenced timestamps). Time of day (hour) unreliable, but 2hr intervals between data recording are reliable when time difference == 2 hrs. As of Spring 2020 data, master cleaned soil moisture dataset will include all 2hr timesteps (from very first recording of project to final recording), a "clean" sequence order, logger, port, and treatment info, water year info, vwc, the raw (uncorrected) timestamp value, the raw data sequence order, and qa_note column that explains any adjustments made. The Dropbox soil moisture data now includes a subfolder for QA figures (to show how raw data incomplete/off). Also wrote code that preps Browns Valley CIMIS ppt and temp data to pair with USDA Compost soil moisture dataset, in case we also want to check it against hourly or daily ppt at some point.

Future data prep/treatment might include an infilling procedure for missing data (perhaps in a script different from compile and clean?). CIMIS data could also be helpful here.


*Specifics on loggers that are off*: 

Three loggers have bad dates in the 24Apr20 download files...
* **B2L2**: switched to 2000 dates after 2019-10-28 0:00:00 (runs 2000-01-02 2:00:00 to 2000-01-24 0:00:00), then 2001 after "2000-01-24" 0:00:00 timestamp--jumps to 2001-06-21 (runs 2001-06-21 2:00:00 to 2001-09-30 0:00:00 [end]). 
 > Note: next download file for B2L2 (11Jun20) starts at 2020-04-24 10:00:00 (runs to 2020-06-11 6:00:00).
* **B2L4**: switched to 2047 dates after 2019-10-27 22:00:00 (runs 2047-12-09 2:00:00 to 2047-12-31 22:00:00), then 2048 following the 2047 Dec 31 22:00:00 timestamp (runs 2048-01-01 0:00:00 to 2048-01-01 4:00:00), then 2000 after 2048-01-01 4:00:00 timestamp (runs 2000-01-02 2:00:00 to 2000-06-05 0:00:00 [end]). 
> Note: next download file for B2L4 (11Jun20) starts at 2020-04-24 10:00:00 (goes to 2020-06-11 6:00:00).
* **B3L4**: switched to 2002 dates after 2019-10-07 14:00:00 (runs 2002-02-10 2:00:00 to 2002-08-09 6:00:00 [end]). 
> Note: next download file for B3L4 (11Jun20) starts at 2020-04-24 10:00:00 (goes to 2020-06-11 4:00:00).

### ANPP
*Data entry and cleaning on hold due to COVID. Access restrictions delay processing ANPP.*

### Competition
*Data entry and cleaning on hold due to COVID. Access restrictions delay processing samples.*







