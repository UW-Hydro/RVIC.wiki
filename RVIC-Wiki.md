Welcome to the RVIC wiki!

The RVIC Streamflow Routing model is a simple source to sink routing model. The model represents each grid cell by a node in the channel network. Unit hydrographs are developed that described the time distribution of flow from each source grid cell to a corresponding sink grid cell. The development of the unit hydrographs is done as a pre process step (i.e. `make_parameters.py` or `uhs2paramfile.py`). The final step is the convolution of the unit hydrographs with fluxes from a land surface model, typically VIC (i.e. `rvic_model.py`).

## Dependencies
- [Python 2.7](http://www.python.org/)
- [Numpy](http://www.numpy.org)
- [Scipy](http://www.scipy.org/)
- [netcdf4-python](https://code.google.com/p/netcdf4-python/)

If using make_parameters.py and REMAP=True:

- [cdo](https://code.zmaw.de/projects/cdo)
- [cdo.py](https://github.com/Try2Code/cdo-bindings)

## Using RVIC

####The first step in using the RVIC model is developing unit hydrographs for each source to sink routing path.

**If you are starting from scratch:**

  1.  [Begin by developing the necessary inputs](https://github.com/jhamman/RVIC/wiki/Developing-RVIC-input-files)
  2.  [Setup the `make_parameters.py` configuration file](https://github.com/jhamman/RVIC/wiki/make_parameters.py-configuration-file)
  3.  run `python make_parameters.py your_config_file -np=$NPROCESSORS`
    
    where $NPROCESSORS is the number of processors to use
 
**If you are migrating from an existing routing model setup based on either the C or Fortran versions of the original [VIC routing model](https://github.com/UW-Hydro/VIC_Routing):**

  1.  [Setup the `uhs2paramfile.py` config file.](https://github.com/jhamman/RVIC/wiki/uhs2paramfile.py-configuration-file)
  2.  run `python uhs2paramfile.py your_config_file`

####Doing the Streamflow Routing
  1.  [Setup the `rvic_model.py` configuration file](https://github.com/jhamman/RVIC/wiki/rvic_model.py-configuration-file)
  2.  run `python rvic_model.py your_config_file`

Examples of all configuration files can be found in RVIC/config/ directory

