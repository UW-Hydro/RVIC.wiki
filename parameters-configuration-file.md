*Note:  configuration file is parsed by the python ConfigParser module.  %(Interploation) is supported inside [sections] only.* 

### OPTIONS
1.  **LOG_LEVEL**
  - Description: Level to log output at
  - Type: char
  - valid values: DEBUG, INFO, WARNING, ERROR, CRITICAL
2.  **VERBOSE**
  - Description: Print output to console in addition to the log file 
  - Type: bool
  - valid values: True, False
3.  **CLEAN**
  - Description: Delete temporary files, only used if REMAP=True
  - Type: bool
  - valid values: True, False
4.  **CASEID**
  - Description: Case ID
  - Type: char
5.  **GRIDID**
  - Description: routing domain grid shortname
  - Type: char
6.  **CASE_DIR**
  - Description: case run directory
  - Type: char 
7.  **TEMP_DIR**
  - Description: Directory to use for temporary read/write operations, only used if REMAP=True.
  - Type: char 
8.  **REMAP**
  - Description: Remap Unit Hydrographs from [ROUTING] grid to [DOMAIN] grid
  - Type: bool
  - Valid values: True, False
9.  **AGGREGATE**

  Note: _This should only be used when routing to coastal grid cells for CESM_
  - Description: Aggregate all [POUR_POINTS] inside each [DOMAIN] grid cell
  - Type: bool
  - Valid values: True, False
10.  **AGG_PAD**
  - Description: Size of pad to add to aggregated files prior to remapping
  - Type: int
11.  **NETCDF_FORMAT**

  _Note: For use with CESM, NETCDF3_CLASSIC is recommended._
  - Description: Output parameter file format
  - Type: char
  - Valid values: NETCDF3_CLASSIC, NETCDF3_64BIT, NETCDF4_CLASSIC, and NETCDF4
12.  **Output parameter file compression options**

  Descriptions of these options can be found in the [netCDF4-Python package](http://unidata.github.io/netcdf4-python/netCDF4.Dataset-class.html#createVariable)

- NETCDF_ZLIB: False (bool)
- NETCDF_COMPLEVEL: 4 (int)
- NETCDF_SIGFIGS: None (bool or int)

13.  **SUBSET_DAYS**
  - Description: Length of unit hydrograph subset in days
  - Type: int
14.  **CONSTRAIN_FRACTIONS**

  _Note: True when routing to coastal grid cells, else False_
  - Description: Constrain the final unit hydrographs sum to be less than or equal to the domain fractions
  - Type: bool
  - Valid values: True, False

###POUR_POINTS
1.  **FILE_NAME**
  - Description: Path to Pour Points File, A comma separated file of outlets to route to [lons, lats] - one coordinate pair per line (order not important).  May optionally include a column [names] - which will (if not aggregating) be included in param file.  
  - Type: char

###UH_BOX
1.  **FILE_NAME**
  - Description: Path to UH Box File.  This defines the unit hydrograph to rout flow to the edge of each grid cell.  A comma separated file of [time in seconds, unit hydrograph ordinate] - one timestep per line.  The timestep should be 1hr (3600 sec) or less.
  - Type: char
2.  **HEADER_LINES**
 - Description: Number of Header lines to ignore in [UH_BOX]FILE_NAME
 - Type: int

###ROUTING
1.  **FILE_NAME**
  - Description: Path to routing inputs netCDF.
  - Type: char
2.  **LONGITUDE_VAR**
  - Description: Longitude variable name 
  - Type: char
3.  **LATITUDE_VAR**
  - Description: Latitude variable name 
  - Type: char
4.  **FLOW_DISTANCE_VAR**
  - Description: Flow Distance variable name 
  - Type: char
5.  **FLOW_DIRECTION_VAR**
  - Description: Flow Direction variable name 
  - Type: char
6.  **BASIN_ID_VAR**
  - Description: Basin ID variable name 
  - Type: char
7.  **VELOCITY**
  - Description: Velocity variable name or value
  - Type: char, float
8.  **DIFFUSION**
  - Description: Diffusion variable name or value 
  - Type: char, float
9.  **OUTPUT_INTERVAL** 
  - Description: Timestep of output unit hydrographs.  Must be a multiple of the timestep in the UH_BOX
  - Type: int
10.  **BASIN_FLOWDAYS**
  - Description: Maximum time for runoff to reach outlet in days
  - Type: int
11. **CELL_FLOWDAYS**
  - Description: Maximum time for runoff to pass through a grid cell in days
  - Type: int

###DOMAIN
1.  **FILE_NAME**
  - Description: Path to CESM complaint domain file
  - Type: char
2.  **LONGITUDE_VAR**
  - Description: Longitude variable name 
  - Type: char
3.  **LATITUDE_VAR**
  - Description: Latitude variable name 
  - Type: char
4.  **LAND_MASK_VAR**
  - Description: Land Mask variable name 
  - Type: char
5.  **FRACTION_VAR**
  - Description: Latitude variable name 
  - Type: char
6.  **AREA_VAR**
  - Description: Longitude variable name 
  - Type: char