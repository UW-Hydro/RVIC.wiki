Welcome to the RVIC wiki!

The RVIC Streamflow Routing model is a simple source to sink routing model. The model represents each grid cell by a node in the channel network. Unit hydrographs are developed that described the time distribution of flow from each source grid cell to a corresponding sink grid cell. The development of the unit hydrographs is done as a pre process step (i.e. `parameters` or `convert`). The final step is the `convolution` of the unit hydrographs with fluxes from a land surface model, typically VIC.

## Dependencies
- [Python 2.7](http://www.python.org/)
- [Numpy](http://www.numpy.org)
- [Scipy](http://www.scipy.org/)
- [netcdf4-python](https://code.google.com/p/netcdf4-python/)

If using REMAP=True:

- [cdo](https://code.zmaw.de/projects/cdo)
- [cdo.py](https://github.com/Try2Code/cdo-bindings)

## Installation
The easiest way to install RVIC and its dependencies is to use the [Anaconda Python distribution](https://store.continuum.io/cshop/anaconda/).  

To install Anaconda, follow these two simple steps (check to make sure the installer version is the most current)

1.  download the installer...

```curl -O http://09c8d0b2229f813c1b93-c95ac804525aac4b6dba79b00b39d1d3.r79.cf1.rackcdn.com/Anaconda-1.9.1-Linux-x86_64.sh```

2.  run the installer...

```bash Anaconda-1.9.1-Linux-x86_64.sh```

3.  setup a virtual environment for RVIC

```
conda create -n rvic anaconda
source activate rvic
```

Now, download the RVIC source code:

```git clone git@github.com:jhamman/RVIC.git RVIC```

From the RVIC source code repository, RVIC can be installed using Python's `distutils`:

```python setup.py install```

This installs a top level script, `rvic`, into your bin/ directory and the `rvic` package into your Python path. 

If you don't want to use the Anaconda installation I've shown above, you can build the package in place using `python setup.py develop`.

## Using RVIC
From the command line, the `rvic` executable can be used giving one of the {`parameters`, `convert`, `convolution`} subcommands and a configuration file:

```rvic {parameters, convert, convolution} configuration_file.cfg```

Other command line options can be found using `rvic -h`

The `rvic` package is also available from within the Python interpreter.  For example:

```from rvic.convolution import convolution_init```

## Running the RVIC model
####The first step in using the RVIC model is developing unit hydrographs for each source to sink routing path.

**If you are starting from scratch:**

  1.  [Begin by developing the necessary inputs](https://github.com/jhamman/RVIC/wiki/Developing-RVIC-input-files)
  2.  [Setup the `parameters` configuration file](https://github.com/jhamman/RVIC/wiki/parameters-configuration-file)
  3.  run `rvic parameters your_config_file -np=$NPROCESSORS`
    
    where $NPROCESSORS is the number of processors to use
 
**If you are migrating from an existing routing model setup based on the C version of the original [VIC routing model](https://github.com/UW-Hydro/VIC_Routing):**

  1.  [Setup the `convert` config file.](https://github.com/jhamman/RVIC/wiki/convert-configuration-file)
  2.  run `rvic convert your_config_file`

*Note, only the C version of the routing model is currently able to be converted to RVIC parameters.  If you need to convert a routing setup from the Fortran version of the routing model, a converter will need to be written in [`rvic/core/convert.py`](https://github.com/jhamman/RVIC/blob/feature/output_file_chunks/rvic/core/convert.py).  A stub for this is already present in the code.*

####Doing the Streamflow Routing
  1.  [Setup the `convolution` configuration file](https://github.com/jhamman/RVIC/wiki/convolution-configuration-file)
  2.  run `rvic convolution your_config_file`

Examples of all configuration files can be found in `[RVIC/config/](https://github.com/jhamman/RVIC/tree/master/config)` directory

