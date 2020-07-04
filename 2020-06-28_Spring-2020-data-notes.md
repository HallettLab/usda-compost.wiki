*ongoing notes for spring 2020 data processing, prep, clean up*

June 2020 - ?

* Due to COVID-19 restrictions, Spring 2020 field sampling typically done by AS, CTW, and LMH modified and collected by Nikolai Schweitzer and Dustin Flavell (SFREC); samples, physical data sheets, and thumbdrive with field photos mailed to AS
* Field data and samples (phenology, composition, competition, ANPP) collected by NS and DF April-May 2020.
* Main experiment and Competition ANPP ANPP processed in Eugene by AS, LMH, ...
* Data entry QA'd remotely (scanned datasheets checked against entered data), and data compiled into ongoing cleaned datasets by CTW


***

### Phenology
* QA'd: 2020-06-28
* Compiled: 2020-06-29

*Noteworthy:* Found and corrected error in May 7 2019 data (added in QA check for sum to 100). Wrote compilation loop for spring 2020 phenology separate from spring 2019 data since data structure each year different. Anticipate spring 2021 will likely need to have its own loop (but can borrow code for that). Added in plot #s to main pheno dataset and winter 2020 pheno dataset.


### Composition
* QA'd: 2020-06-30
* Compiled: 2020-07-01

*Noteworthy:* Species list and cover dataset basic updates done. Still need to add in a few corrections for some of Nikolai's unknowns. Have not compared coarse composition or species comparison between years to assess data quality/reliability. 

### Soil moisture

* QA'd: 2020-07-01
* Compiled:

*Noteworthy:* It looks like some of the loggers dates reset in Fall of 2019 (maybe when batteries changed?). Time of day still looks okay, but going to add in a column for corrected_timestamp that continues day where it left off the day prior before timestamp got weird. Also added in column that notes the filename in case anyone wants to open the raw data file to review. 

*Specifics on loggers that are off*: 

Three loggers have bad dates in the 24Apr20 download files...
* **B2L2**: switched to 2000 dates after 2019-10-28 0:00:00 (runs 2000-01-02 2:00:00 to 2000-01-24 0:00:00), then 2001 after "2000-01-24" 0:00:00 timestamp--jumps to 2001-06-21 (runs 2001-06-21 2:00:00 to 2001-09-30 0:00:00 [end]). 
 > Note: next download file for B2L2 (11Jun20) starts at 2020-04-24 10:00:00 (runs to 2020-06-11 6:00:00).
* **B2L4**: switched to 2047 dates after 2019-10-27 22:00:00 (runs 2047-12-09 2:00:00 to 2047-12-31 22:00:00), then 2048 following the 2047 Dec 31 22:00:00 timestamp (runs 2048-01-01 0:00:00 to 2048-01-01 4:00:00), then 2000 after 2048-01-01 4:00:00 timestamp (runs 2000-01-02 2:00:00 to 2000-06-05 0:00:00 [end]). 
> Note: next download file for B2L4 (11Jun20) starts at 2020-04-24 10:00:00 (goes to 2020-06-11 6:00:00).
* **B3L4**: switched to 2002 dates after 2019-10-07 14:00:00 (runs 2002-02-10 2:00:00 to 2002-08-09 6:00:00 [end]). 
> Note: next download file for B3L4 (11Jun20) starts at 2020-04-24 10:00:00 (goes to 2020-06-11 4:00:00).

### ANPP


### Competition







