# Flow Direction Inputs
###1.  Obtain Flow Direction Raster
This file is typically a ArcGIS raster that describes the flow direction from a grid cell to its downstream neighbor. 
source: [Wu et al. 2012](http://www.ntsg.umt.edu/project/drt) or elsewhere
reference: [ArcGIS Help](http://help.arcgis.com/en/arcgisdesktop/10.0/help/index.html#//009z00000063000000.htm)

*Note: If you application is global and you want to use the Wu et al. (2012) dataset, use the Hydro1K product instead of Hydro1K-HydroSHED combined product since there were issues with the 1/16th degree level Hydro1K_HydroSHED data.*

###2.  Calculate grid box Flow Distance
The flow distance is the distance in the direction of the flow direction either zonal, meridional, or diagonal.  This is a per grid cell value and is *NOT* the total flow distance between a point and its basin outlet.  
  
Use create_xmask.c in [rout_prep](ftp://ftp.hydro.washington.edu/pub/HYDRO/models/VIC/Utility_Programs/rout_prep.tgz).

*Note 1: the ArcGIS flow directions are different from the VIC flow directions used in this C program, so you'd need to make some minor modifications to the C program for it the work correctly*

*Note 2:  Future version of the RVIC model `make_parameters.py` will include a function to calculate this field on the fly.*

###3.  Calculate basin_id and land mask
Using the Flow Direction raster and ArcGIS, develop two new raster datasets: 

- basin_id (Spatial Analyst - Hydrology - Basin)
- land_mask (Raster Calculator: NoData = 0, everything else = 1) 

###4. Calculate Source_Area  
You can use the "upstream_drainagearea" Ascii files that are part of Wu's data (units = m^2), or obtain them using ArcGIS (Spatial Analyst - Hydrology - Flow Accumulation) (units = # of grid cells).

*Note:  This field is not currently used in the RVIC model.*

###5.  Combine all into netcdf format file
Use gdal translate to convert all Ascii files to netcdf, then use ncks to combine all variables into 1 file (append). Use ncatted to modify the long_names and units for future reference.

`gdal_translate -of netCDF <ascii input file> <netCDF file>`

*Note: gdal and ArcGIS can both produce netCDF formatted files.  Do not use them both!  They use opposite conventions for the y-axis array order.  

###Optional input fields:
You may provide the variables velocity and/or diffusion in the netCDF file. 

# Domain file
RVIC has the capacity to remap from the flow direction grid to the land grid.  The domain file is a file that describes the land model domain that you are using.

The easiest way to develop a domain file is from an existing routing setup fraction file.  Use [fraction2domain.bash](https://github.com/jhamman/RVIC/blob/hotfix.0.0.3/tools/fraction2domain.bash). 

For irregular grids, you need to come up with a netCDF file that contains these variables:

- land_mask (0 or 1)
- land_fractions (between zero and 1)
- area (in m2 or rad2 or similar)
- coordinate vars (lon and lat or similar)

# Pour Points File
A pour points CSV is needed to develop the parameter file.  This is simply a csv file containing a list of the pour point locations with 2 or 3 columns (required: lons, lats; optional: names/contributing area/etc).  One header row is required. 

| lons	        |  lats	        |names                          |
| ------------- |:-------------:| -----:                        |
| -113.94       |  49.48	|PINCHER CREEK AT PINCHER CREEK |
| -114.12       |  49.65	|TODD CREEK AT ELTON'S RANCH    |
| -114.4        |  49.59	|CROWSNEST RIVER AT FRANK       |

# UHBOX File
A csv file that describes the routing of flow to the edge of the origin grid cell. This is essentially a unit hydrograph for a basin with area = average size of the grid cells, and characteristic length = average flow distance of the grid cells. One way to calculate this is to use the SCS dimensionless unit hydrograph approach (also need to assume an overland flow velocity to make the calculations). 

<table border=0 cellpadding=0 cellspacing=0 width=130 style='border-collapse:
 collapse;table-layout:fixed;width:130pt'>
 <col width=65 span=2 style='width:65pt'>
 <tr height=15 style='height:15.0pt'>
  <td height=15 width=65 style='height:15.0pt;width:65pt'>t(secs)</td>
  <td width=65 style='width:65pt'>UH</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>0</td>
  <td align=right>0.00000006</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>3600</td>
  <td align=right>0.00048497</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>7200</td>
  <td align=right>0.00714538</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>10800</td>
  <td align=right>0.02295375</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>14400</td>
  <td align=right>0.04115682</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>18000</td>
  <td align=right>0.05584461</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>21600</td>
  <td align=right>0.0650887</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>25200</td>
  <td align=right>0.06929996</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>28800</td>
  <td align=right>0.06967336</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>32400</td>
  <td align=right>0.06743511</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>36000</td>
  <td align=right>0.06358529</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>39600</td>
  <td align=right>0.0588588</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>43200</td>
  <td align=right>0.05376272</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>46800</td>
  <td align=right>0.04863008</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>50400</td>
  <td align=right>0.0436688</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>54000</td>
  <td align=right>0.03900015</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>57600</td>
  <td align=right>0.03468715</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>61200</td>
  <td align=right>0.03075461</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>64800</td>
  <td align=right>0.0272031</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>68400</td>
  <td align=right>0.02401836</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>72000</td>
  <td align=right>0.0211777</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>75600</td>
  <td align=right>0.01865416</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>79200</td>
  <td align=right>0.01641922</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>82800</td>
  <td align=right>0.01444452</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>86400</td>
  <td align=right>0.01270287</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>90000</td>
  <td align=right>0.01116884</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>93600</td>
  <td align=right>0.00981904</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>97200</td>
  <td align=right>0.00863223</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>100800</td>
  <td align=right>0.00758927</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>104400</td>
  <td align=right>0.00667306</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>108000</td>
  <td align=right>0.00586837</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>111600</td>
  <td align=right>0.0051617</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>115200</td>
  <td align=right>0.00454112</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>118800</td>
  <td align=right>0.00399612</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>122400</td>
  <td align=right>0.00351744</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>126000</td>
  <td align=right>0.00309694</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>129600</td>
  <td align=right>0.00272749</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>133200</td>
  <td align=right>0.0024028</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>136800</td>
  <td align=right>0.00211739</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>140400</td>
  <td align=right>0.00186644</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>144000</td>
  <td align=right>0.00164573</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>147600</td>
  <td align=right>0.00145155</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>151200</td>
  <td align=right>0.00128067</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>154800</td>
  <td align=right>0.00113024</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>158400</td>
  <td align=right>0.00099777</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>162000</td>
  <td align=right>0.00088109</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>165600</td>
  <td align=right>0.00077828</td>
 </tr>
 <tr height=15 style='height:15.0pt'>
  <td height=15 align=right style='height:15.0pt'>169200</td>
  <td align=right>0.00068766</td>
 </tr>
</table>