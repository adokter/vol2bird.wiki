## Radar data requirements and availability

### data requirements
1. Vol2bird requires volume data, i.e. data consisting of a set of scans at different elevations
2. The radar volume data needs to be stored in OPERA HDF5 format (ODIM_H5).
3. The volume data needs to contain both reflectivity and radial velocity quantities.
4. The quality of the radial velocity should be sufficient. This primarily means that the radial velocities are not too heavily folded, because data was collected at pulse repitition frequencies that gve a too low Nyquist velocity. 

### data availability
The vol2bird program is currently installed in the development environment of the BALTRAD datahub.

For the radar data of a specific country to be available within BALTRAD, several conditions need to be met:
1. A country should send both reflectivity and radial velocity data to the OPERA datahub, which is called ODYSSEE. While many countries are sending reflectivity data, radial velocities are still unavailable for many countries.
3. ODYSSEE should forward these data to the BALTRAD datahub. It is standard policy to do so, but in practice data is not yet forwarded correctly for some radars/countries. 
2. Currently BALTRAD and ODYSSEE store data at a 15 minute interval, higher resolution data is not yet available.

The availability of reflectivity data at ODYSSEE:
![reflectivity availability October 2015](dbz_availability201510.png)

The availability of radial velocity data at ODYSSEE:
![reflectivity availability October 2015](vrad_availability201510.png)

As of October 2015, the following countries deliver data at BALTRAD for which we can extract bird information:

|country | sends DBZ | sends VRAD | VRAD quality ok | data at BALTRAD | vol2bird complient|
|:-------|:---------:|:----------:|:---------------:|:---------------:|:-----------------:|
|Austria	| | | | | |
|Belgium	| | | | | |
|Croatia	| | | | | |
|Cyprus		| | | | | |
|Czech rep.	| | | | | |
|Denmark	| | | | | |
|Estonia	| | | | | |
|Finland	| | | | | |
|France		| | | | | |
|Germany	| | | | | |
|Greece		| | | | | |
|Hungary	| | | | | |
|Iceland	| | | | | |
|Ireland	| | | | | |
|Latvia 	| | | | | |
|Luxembourg	| | | | | |
|Malta  	| | | | | |
|Netherlands	| | | | | |
|Norway		| | | | | |
|Poland		| | | | | |
|Portugal	| | | | | |
|Serbia		| | | | | |
|Slovakia	| | | | | |
|Slovenia	| | | | | |
|Spain		| | | | | |
|Sweden		| | | | | |
|Switzerland	| | | | | |
|UK		| | | | | |
