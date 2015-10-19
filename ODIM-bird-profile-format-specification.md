## Specification of bird profile output in ODIM HDF5 format.

The vol2bird output format follows the [ODIM_H5 version 2.2](https://github.com/adokter/vol2bird/blob/master/documentation/OPERA2014-O4-ODIM-H5-v2.2.pdf) format specification. 

```
/Conventions					"ODIM_H5/V2_2"	[String]	#Conventions
/what														#Group
/what/object					"VP"			[String]	#Vertical profile
/what/version					"H5rad 2.2"		[String]	#Version
/what/date 						"YYYYMMDD"		[String]	#Date (copy from volume file)
/what/time						"HHmmss"		[String]	#Time (copy from volume file)
/what/source					"WMO:xxxxx"		[String]	#Radar (copy from volume file)
/where														#Group
/where/lon						5.176			[Double]	#Longitude
/where/lat						52.101			[Double]	#Latitude
/where/height					44.0			[Double]	#Height of the radar antenna [m] a.s.l.
/where/levels					12				[Long]		#Number of levels in the profile
/where/interval					200.0			[Double]	#Height interval
/where/minheight				100.0			[Double]	#Minimum height in the profile [m] a.s.l.
/where/maxheight				3000.0			[Double]	#Maximum height in the profile [m] a.s.l.
/how														#Group => copy all attributes from volume file
/dataset1													#Group
/dataset1/what												#Group
/dataset1/what/product			"VP"			[String]	#Vertical profile
/dataset1/what/startdate		"YYYYMMDD"		[String]	#Start date (copy from volume file)
/dataset1/what/starttime		"HHmmss"		[String]	#Start time (copy from volume file)
/dataset1/what/enddate			"YYYYMMDD"		[String]	#End date (copy from volume file)
/dataset1/what/endtime			"HHmmss"		[String]	#End time (copy from volume file)
/dataset1/how												#Group
/dataset1/how/minrange			5.0				[Double]	#Minimum range [km] used for profile
/dataset1/how/maxrange			25.0			[Double]	#Maximum range [km] used for profile
/dataset1/how/minazim*			0.0				[Double]	#Minimum azimuth used for profile
/dataset1/how/maxazim*			360.0			[Double]	#Maximum azimuth used for profile
/dataset1/how/rcs_bird*			10.0			[Double]	#Assumed bird radar cross-section [cm2]
/dataset1/how/clutterMap		"clutter.h5"	[String]	#File name of clutter map
/dataset1/how/task				"vol2bird"		[String]	#Name of the program that generated this file
/dataset1/how/task_args			"{see below}"	[String]	#Arguments of the program that generated this file
/dataset1/how/comment			"Birds only"	[String]	#Indicator of how these profiles were generated
/dataset1/data1												#Group
/dataset1/data1/what										#Group
/dataset1/data1/what/quantity	"HGHT"			[String]	#Height [km???] a.s.l???
/dataset1/data1/what/gain		1.0				[Double]	#Gain
/dataset1/data1/what/offset		0.0				[Double]	#Offset
/dataset1/data1/what/nodata		-9999.0			[Double]	#Nodata indicator
/dataset1/data1/what/undetect	9999.0			[Double]	#Undetect indicator
/dataset1/data1/data			1x12 array		[Dataset]	#Dataset containing profile heights

... --> only changing those variables that are different w.r.t. /dataset1/data1

/dataset1/data2/what/quantity	"dbz_bird"*		[String]	#Bird reflectivity factor [dBZ]
/dataset1/data2/data			1x12 array		[Dataset]	#Dataset containing bird reflectivities
...
/dataset1/data3/what/quantity	"eta_bird"*		[String]	#Bird reflectivity [cm2/km3]
/dataset1/data3/data			1x12 array		[Dataset]	#Dataset containing bird reflectivities
...
/dataset1/data4/what/quantity	"dens_bird"*	[String]	#Bird density
/dataset1/data4/data			1x12 array		[Dataset]	#Dataset containing bird densities
...
/dataset1/data5/what/quantity	"ff_bird"*		[String]	#Bird flight ground speed
/dataset1/data5/data			1x12 array		[Dataset]	#Dataset containing bird flight ground speeds
...
/dataset1/data6/what/quantity	"dd_bird"*		[String]	#Bird flight direction
/dataset1/data6/data			1x12 array		[Dataset]	#Dataset containing bird directions
...
/dataset1/data7/what/quantity	"ff_dev"		[String]	#Standard deviation of VVP fit
/dataset1/data7/data			1x12 array		[Dataset]	#Dataset containing VVP standard deviations
...
/dataset1/data8/what/quantity	"n_dbz"*		[String]	#Number of samples used for dBZ profile
/dataset1/data8/data			1x12 array		[Dataset]	#Dataset containing number of samples for dBZ
...
/dataset1/data9/what/quantity	"n_vrad"*		[String]	#Number of samples used for velocity profile
/dataset1/data9/data			1x12 array		[Dataset]	#Dataset containing number of samples for v
...
/dataset1/data10/what/quantity	"DBZH"			[String]	#Reflectivity profile
/dataset1/data10/data			1x12 array		[Dataset]	#Dataset containing reflecticity profile



task_args string: "variable1=value,variable2=value,...,variableN=value" for example: "AREACELL=4,CHISQMIN=1E-5,CLUTPERCELL=0.5"

```
