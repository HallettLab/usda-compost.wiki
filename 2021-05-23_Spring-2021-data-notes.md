*ongoing notes for spring 2021 data processing, prep, clean up*

May 2021 - ongoing

* Field data and samples (phenology, composition, native recruitment, ANPP) collected by AS and CE April 2021, by AS only May 2021.
* Data entry QA'd remotely (scanned datasheets checked against entered data), and data compiled into ongoing cleaned datasets by CTW.
* As of 5-23-2021, AS awaiting soil moisture data from Dustin (new logger download cable need to arrive to SFREC first, then Dustin will download logger data and send to AS).
* For general dataset clean + comp status, see [Data cleaning + compilation project board.](https://github.com/HallettLab/usda-compost/projects/3)

> Note: CTW did not QA her data entry yet (as of 2021-05-23), but spot checked and did some logic checks during data compilation. Will go back at some point in the near future and QA her data entry.


***

### Phenology
* QA'd: 
* Compiled: 2021-05-15

*Noteworthy:* Nothing major. Added sample_event column for convenience (to track sequence of surveys per season). **All years/complete dataset is ready for analysis!**


### Composition
* QA'd: 
* Compiled: 2021-05-22

*Noteworthy:* Things to mention for 2021 specifically and the final all years cleaned dataset..
1) USDA migrated USDA PLANTS to a new website (which as of 5/23/21 is still hit or miss in functionality..) and C. Boettinger killed hosting old copy of USDA plants DB for pairing with the 'request' package (and *yet* USDA PLANTS still points data users to that workflow on their website). Consequence: CTW's clever script for scraping USDA PLANTS data for ongoing species list no longer works... sigh. 

> Workaround: CTW found an old copy of USDA PLANTS db on U. Illinois website (same version C. Boettinger used--there was discussion in the request repo that pointed to that), downloaded it as .rdata, posted to DropBox, and used it to  update new 2021 species. Added new 2021 species to ongoing species list dataset, so overall methods for adding USDA plants descriptive info to our species is the same. If for any reason anyone ever needs to run the build_spplist.R file again for the Compost project, CTW noted which part of the script to ignore (depended on request/USDA workflow), so be sure to avoid those lines.

2) CTW cleaned up spp ID *within* year but not across years. For example, updated any April unknowns with May species ID's noted *on a plot basis*. Also updated Apr unknown if Apr was the only time entry was listed for a given plot and May data had one-time species in the same family that matched Apr description. For example, if plot x had "Hairy aster germinants" in Apr and "*Hypochaeris radicata*" in May (and only that hairy aster sp.), then CTW updated Apr to be HYRA. However, if plot x had "Hairy aster geminants" in April and multiple hairy aster species listed in May, then left April entry alone. This type of update applied mostly to entries for Asteraceae and Liliaceae, just in years 2019 and 2021 (because 2020 only surveyed once). CTW appended a QA note to plot notes when she updated any April entry.

> CTW highly recommends data user screen congruency in species ID across years at the plot level before analysis. For example, CTW noticed aster species not called consistently (mostly likely things can be lumped into HYRA or HYGL but will let data user decide). Lilies also not called consistently on a plot basis (e.g. mixing *Triteleia* and *Dichelostemma* across years in same plot). The lilies are perennial so species most likely should be consistent across years. NS also recorded *Madia* for 2020 and CTW is skeptical any *Madia* are/were out there. Not sure what other aster it might be as *Madia* heads don't look like *Hypochaeris* or anything else we've encountered.. and *Madia* can be annual.. so maybe it was real? Giving the data user a heads up as something to consider, especially if comparing turnover over time.

> CTW also noticed grass cover in 2020 is super high compared to other years. This could be real if it was layered (check if fall was relatively wet?) and differences in cover are apparent in Family cover prelim plot. Same goes for differences in plot richness across years. See prelim QA figs on Compost Dropbox: Cover/Cover_Figures/Prelim_QAFigures.

3) The final cleaned dataset posted has April and May cleaned data (cleaned at monthly level then added to ongoing master). For analysis, data user will still need to decide how to blend April and May cover per year. 

4) **All years/complete dataset is ready for analysis!**


### Soil moisture
* QA'd:
* Compiled: 2021-10-24

*Noteworthy:* AS received data from NS in Sep 2021 (downloaded on 9-15 and 9-16). Some loggers got out of synch with correct timestamps again since last data compilation in July 2020; some of those loggers collected different number of data points per port (5 ports per logger; most data loggers downloaded in Sep 2021 collected 5543-5545 data points since last download in 2020):

B1L2: got off synch in timestamps on all 5 ports, but collected number of data points expected through Sep 16, 2021. End of file downloaded Sep 15 2021 and start of Sep 16 2021 download file overlap for two timesteps, but recorded the VWC at different hours of the day (e.g. 10am in the Sep 15 file, but 12pm in the Sep 16 file). CTW is fixing this in the script that corrects timestamps.

B2L4 (got off synch in yr 2 of study as well): bad water years = 2000, 2048; all ports collected different # data points (range: 5091-5504)

B2L5: bad water years = 2000; 3 ports collected same # data points, other two are each different (range: 4531-4541)

B3L3: bad water years = 2003, 2004, 2009, 2010; all ports collected different # data points (range: 4815-5222)

B3L4 (got off synch in yr 2 of study as well): bad water years = 2045, 2046; all ports collect consistent # points (5543)

*As of 10/21 no data in for loggers B2L2 or B1L1; AS says Hallett Lab can download in Nov 2021. B2L2 got off synch in 2020 as well, so may be off again.*

> Note: CTW is making a separate wiki page for her methods on correcting soil moisture data because it's a long headache. Would be easier to read on a different page :]

### ANPP
* QA'd: 2021-08-18
* Compiled: 2021-08-18


*Noteworthy:* Two datapoints missed in June 2020 clip, otherwise **dataset complete and ready for analysis!**

* CTW entered 2020 and Apr 2021 ANPP data May 13, then created script to compile all ANPP entered data. May 2021 raw datasheets posted in August 2021. CTW entered and re-ran script finalize ANPP dataset. If two missing June 2020 samples ever turn up, can add to entered data and re-run, but for now assuming those clips got skipped accidentally.


### Native recruitment
* QA'd:
* Compiled: 2021-05-23

*Noteworthy:* All data entered, cleaned and compiled. Data user will need to blend May updates with April data (but data for May only recorded if new species found or Apr data needed an update, otherwise April data holds). **Complete dataset is ready for analysis!**

### Competition
* CTW entered Spring 2020 phytometer and background harvest counts 2021 May 21+22. Holding on cleaning/compiling full datasets because 1) lab processing data not in yet, and 2) AS or whoever leads ms should decide how best to clean/compile based on the analysis.

> Note: Jan 2020 recruitment data still need more accurate estimates of seeds added. CTW used Julie Larson's seed weights, but better to use AS seed addition estimates and incorporate seed viability. When those are ready, CTW can add in Jan 2020 compilation scripts and re-run since she made those/maybe easier for CTW to make sense of her own scripts :].
