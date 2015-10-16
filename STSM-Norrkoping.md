### Monday 12-10-2015

We first identified a to-do list for this week

1. Define output format of the bird algorithm and nomenclature of quantities
1. Make inventory of Z and V data availability and Nyquist intervals for each radar
1. Implement output format in ODIM-h5
1. Compile base and refactored versions on the ODE (Opera Development Environment) of BALTRAD
1. Select time period for testing (9-11 October 2015 as first option). Look at OPERA composites to identify regions with precipitation
1. Compare output of both versions
1. Apply algorithm to all data for 9-11 October
1. Visualize output
1. Analyze output
1. Process data from Angelhom radar for the validation campaign
        - conversion EEC data format of SMHI to ODIM-h5
        - calculate VPBs (vertical profiles of birds)
1. Determine strategy for handling data requests and support by ENRAM members
1. Prepare presentation for WG1&2 meeting in the Netherlands
1. Operationally implement the algorithm on BALTRAD server

### Tuesday 13-10-2015
Discussion Anders Henja:
1. need to change vol2bird code such that it no longer uses global objects to contain the data

To install RAVE as a stand-alone library:

```
git clone git://git.baltrad.eu/rave.git
git clone git://git.baltrad.eu/hlhdf.git

./setup --prefix=/opt/baltrad --subsystems=STANDALONE_RAVE
port install numpy-27
```

### Wednesday 14-10-2015

### Thursday 15-10-2015
* made the code generally applicable to both conventional radars and dual-pol radars
* added automated selection of scans based on minimum Nyquist velocity

### Friday 16-10-2015
* removed memory leaks
* installed the code on the Odyssee Development Environment (ODE) in Karlstad.


##Introduction:
- The Initial goals we had for this STSM were based on the assumption that the algorithm had already been tested and implemented at the BALTRAD server. Unfortunately this had not been done yet. A large part of this STSM has been used for adapting the code so that it can be implemented on the BALTRAD server, so that we can start to operationally produce bird profiles from all European radars. 

##Goals reached:
- determined period for testing algorithm: 9-11 October
- produced OPERA radar composite images for this period
- secured data from the 9 countries that have made both DBZ and VRAD available
- made inventory of the data available, and checked the Nyquist intervals
- secured data from Angelholm radar for the intercomparison campaign period
- in the code, added automated selection of scans based on minimum Nyquist velocity
- in the code, added automated selection of scans based on availability of both DBZ and VRAD
- compiled the BALTRAD toolbox on different operating systems (Mac OSX and Ubuntu Linux)
- adapted the algorithm so that it works with the BALTRAD toolbox, and removed platform-specific functions
- compiled the algorithm on different operating systems (Mac OSX and Ubuntu Linux)
- made the code thread safe by removing all global variables, and putting these in structs; the code needs to be thread safe in order for it to be implemented in BALTRAD
- made the code generally applicable to both conventional radars and dual-pol radars
- defined a list of desired future changes to the code for implementation on the BALTRAD server
- defined the data structure of the HDF5 representation of the bird profiles
- discussed with Anders Henja how to integrate the algorithm into the toolbox, so that it can be implemented on the BALTRAD server
- compiled and tested the code on the OPERA Development Environment (ODE); testing the code here can lead to quick implementation at the BALTRAD server
- discussed how the output of the algorithm could be made available for users

##Outlook
- It is now much easier to produce bird density profiles from OPERA data. The algorithm is now moe generic so that it can 
