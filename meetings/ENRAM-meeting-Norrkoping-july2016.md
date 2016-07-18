#Meeting minutes
*ENRAM workshop meeting at SMHI, Norrköping, 12-15 July 2016*


Participants:
* AD = Adriaan Dokter
* AH = Anders Henja
* GU = Günther Haase
* CN = Cecilia Nilsson
* LV = Liesbeth Verlinden
* SWERAD = Swedish radar

These minutes provide on overview of discussion points, findings and actions taken during the meeting.

##1. Actions completed

### Discussing / setting up a production pipeline of bird profiles
1. Newly written Python wrapper was installed on the production server at SMHI (AH, AD)
1. Bird algorithm (vol2bird) was installed both in the Baltrad system (nordic countries), as well to act on the OPERA data stream (these are two separate data streams at SMHI)
1. An FTP service was set up to make bird data available to the outside world (AH). We decided to have the data available there for two days, after that they are overwritten.
1. We decided on a prototype service to grab the data from the SMHI FTP server. AD has set up a repository at [beehub](https://beehub.nl), and installed a script at a server at the university of Amsterdam to grab these data, and store them on beehub. The pipeline was tested for 3 days for a total of 100 radars as a proof of concept. The data stream has then be stopped, pending official OPERA permission to use the data. The pipeline will be continued to be tested for data from the Netherlands and Belgium, for which the permission is already obtained.
1. A Baltrad node has been set up at the Swedish national supercomputing centre (NSC). At the NSC also the historical data of OPERA are archived. The bird algorithm has been installed on the node, such that archived data can be processed much more easily.
1. A technical issue in the Baltrad system was identified, which causes OPERA data to be overwritten after entering SMHI. A ticket has been made for a permanent fix.
1. **ACTION** As an intermediate solution, GH will attempt before 1 Aug to apply a fix that stores the incoming data, to secure data for the upcoming migration season.
1. We discussed definition of nominal time in OPERA. Currently the nominal time is the time at which the polar volume was created at Baltrad, i.e. the time of receiving the data, not the time of collecting the data. As a solution, AD added an option to vol2bird that reads start and end time attributes of all scans contained in the polar volume, and stores their extrema in the bird profile output.
1. **ACTION** store nominal time instead of time of receiving the data (GH)

### Discussing / evaluating bird profile quality
1. Two 2x 1 week of data was selected (1 week spring and 1 week autumn) as a test (CN/GH/LV). Only for three countries (SE, NL, FR) bird profiles could be extracted. 
1. 2 weeks test case data was processed (LV)
1. 2 weeks test case data was visualized (LV/CN)
1. AD implemented dialiasing of radial winds by the method of Haase et al., as available in the baltrad toolbox. As many countries provide only aliased data, proper dealiasing is a critical feature needed for large-scale analyses.
1. **ACTION** Evaluate the quality of dealiased VRAD in the case of bird migration (AD/LV)


### Kullaberg validation campaign / other papers
1. Cecilia provided an update of analyses so far. Correspondence between weather radar and tracking radar looks good, but weather radar suffers from a few short but intense rain contaminations.
1. Decided on rules to filter out residual rain in Kullaberg data. We applied an additional post-processing filtering step for the weather radar data, in which altitude profiles are removed when at least 80% of the altitude layers in the 0-2 km band contains rain. This improved the nightly accumulations of bird density as compared to the Birdscan and tracking radars.
1. **ACTION** LV will look at weather radar speed biases with altitude and density. Results will be shared with CN so that they can become part of the paper.
1. **ACTION** CN will share tracks and balloon winds with LV
1. **ACTION** Günther will check whether Hirlam wind profiles for the Kullaberg site are readily available, and if so make them available for the project.
1. AD/CN brainstormed on swift paper, and set a deadline of 1 jan 2017 for a finished draft.



### License OPERA - ENRAM
* **ACTION** Push for license (AD). AD has sent email to Elena Saltikoff with results of this meeting.
Add option to give permissions for only profiles, volumes, composites

#### **SECOND priorities**
1. ** ACTION ** Add dealiased VRAD to polar volumes generated in Baltrad (SVERAD)
1. ** ACTION ** AD, GH will report to OPERA on findings of the 2 weeks of test data, and data quality issues. This document can also be sent to the OPERA user group. Deadline is 1 Aug, for it to be ready before next OPERA meeting
	 In this note we should list:
	- Push OPERA to store Nyquist velocity
	- Push OPERA to store wavelengths
	- Move to 2 weeks test case data to full autumn 2016, due to lack of data
	- Data quality/filtering
1. Make radar configuration options
AH/GH           Dealiasing quality control to production chain


### North Sea / western Europe dataset
We defined the critical actions needed to to compile a large-scale migration case.
#### **HIGH PRIORITY**
* **ACTION** Fix problem overwriting of DBZ/VRAD files (SWERAD)


The current biggest issues are the overwriting of the DBZ/VRAD files, a technical issue within BALTRAD, and the approved access to data via a license between ENRAM and OPERA/BALTRAD.

BALTRAD does not have the overwrite issue, so it would be possible to get workable data from Norway and Finland, countries that are also in OPERA but at the moment don't produce data due to the overwrite issue, via BALTRAD. We will have to ask these two countries if we can access their data via BALTRAD and not via OPERA.

We decided we will update vol2bird on BALTRAD and start to run it already there. Once we got the permissions, we can access the data then. At BALTRAD data is only stored for limited (unknown) time, though this time period will be increased to make sure we will have data for the autumn migration of 2016.

The overwrite issue could be solved in autumn, at the earliest some time in September, though later is likely. This depends on when people (Anders and someone else within SMHI) will be back from holiday and workload of other projects for them.

End of August, beginning of September we will evaluate the progress of achieving the license. In case it seems this could take quite some time, we will approach the countries around the North sea (Norway, UK, DK; already permission: NL, BE and archived data for SE) and ask them individually permission to use data of a limited time interval, eg 2 months. By this we should get data to do the North sea project.


Holidays:
* AH      - 2nd week August
* GH      1/8 - 4/9
* LV      4/8 - 18/8
* CN      not
* AD      starting in US 29/7