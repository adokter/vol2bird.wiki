## Radar data requirements and availability

### data requirements
1. Vol2bird requires volume data, i.e. data consisting of a set of scans at different elevations
2. The radar volume data needs to be stored in an [HDF5](https://www.hdfgroup.org/HDF5/) file, which is structured in [OPERA ODIM_h5 format](https://github.com/adokter/vol2bird/blob/master/documentation/OPERA2014-O4-ODIM-H5-v2.2.pdf).
3. The volume data needs to contain both reflectivity and radial velocity quantities.
4. The quality of the radial velocity should be sufficient. This means that radial velocities are too heavily folded (which occurs when data is collected at pulse repetition frequencies that produces [velocity ambiguity](https://en.wikipedia.org/wiki/Frequency_ambiguity_resolution) / a low Nyquist velocity. 

### radar data availability for ENRAM
The vol2bird program is currently installed in the development environment of the [BALTRAD](http://baltrad.eu/) datahub. **Only for radar data available at BALTRAD we can easily extract bird migration information.**

For data to be available in BALTRAD, several conditions need to be met:

1. A country should send both reflectivity and radial velocity data to the [OPERA](http://www.eumetnet.eu/opera) data centre, which is called [ODYSSEY](http://www.eumetnet.eu/odyssey-opera-data-centre). While many countries are sending reflectivity data, radial velocities are still unavailable for many countries.
2. ODYSSEY should forward these data to the BALTRAD datahub. It is standard policy to do so, but in practice data is not yet forwarded correctly for some radars/countries. 
3. Currently BALTRAD and ODYSSEY store data at a 15 minute interval, higher resolution data is not yet available.
4. Countries should have accepted the memorandum of understanding (MoU) between OPERA and ENRAM. The MoU is still under consideration by EUMETNET, and no final decision is expected before November 2015.

In the figures and table below you can assess what is the current status of the data delivery to OPERA and BALTRAD

####The availability of reflectivity data at ODYSSEY:
![reflectivity availability October 2015](dbz_availability201510.png)

####The availability of radial velocity data at ODYSSEY:
![reflectivity availability October 2015](vrad_availability201510.png)

####Country status Oct 2015
As of October 2015, the following countries deliver data at BALTRAD for which we can extract bird information:

|country | sends DBZ | sends VRAD | VRAD quality ok | data at BALTRAD | vol2bird tested      | all OK         | 
|:-------|:---------:|:----------:|:---------------:|:---------------:|:--------------------:|:--------------:|
|Austria	|- |- |X |- | |- |
|Belgium	|X |X |X |- |X |- |
|Bulgaria	|- |- |? |- | |- |
|Croatia	|X |X |- |X | |- |
|Cyprus		|X |X |? |- | |- |
|Czech rep.	|X |X |- |- | |- |
|Denmark	|X |X |X |X | |X |
|Estonia	|X |X |X |X | |X |
|Finland	|X |X |X |X | |X |
|France		|X |X |X |X |X |X |
|Germany	|X |X |X |- | |- |
|Greece		|- |- |- |- | |- |
|Hungary	|X |- |? |- | |- |
|Iceland	|- |- |? |- | |- |
|Ireland	|X |X |X |- | |- |
|Latvia 	|X |- |? |- | |- |
|Luxembourg	|X |X |? |- | |- |
|Malta  	|X |X |? |- | |- |
|Netherlands	|X |X |X |- |X |- |
|Norway		|X |X |X |- | |- |
|Poland		|X |X |? |- | |- |
|Portugal	|X |- |? |- | |- |
|Romania 	|X |X |X |- | |- |
|Serbia		|X |- |? |- | |- |
|Slovakia	|X |- |- |X | |- |
|Slovenia	|X |X |X |- | |- |
|Spain		|X |- |X |- | |- |
|Sweden		|X |X |X |X |X |X |
|Switzerland	|X |- |X |- | |- |
|UK		|X |X |X |X |X |X |