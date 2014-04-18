##Development
RVIC has been developed at the University of Washington, primarily by Joe Hamman, but with the help of others in the Land Surface Hydrology Group.  There are plenty of features that could be added to RVIC in the future so feel free to fork the repository and contribute.  

#### Upcoming Development
1.  History file restarts to further support short model runs.
2.  Possible distributed application to support full grid routing (rather than source to sink only).
3.  Plans to couple directly to VIC.

##Testing
A three tiered test platform has been developed for the RVIC model.

These tests are executed and controlled by `RVIC/tests/run_tests.py`.  This script controls which tests are executed and where they read/write to.  

1.  **Unit Testing** - Using the [`pytest`](http://pytest.org/latest/) module, small pieces of code are tested using a standard [unit testing approach](http://en.wikipedia.org/wiki/Unit_testing).  The existing unit testing coverage is lower than the ideal level so further development in this area would be useful.  

2.  **System Tests** - System tests are basically short examples that test the function of a large piece of the RVIC model.  A set of tests has been developed, based on 3 real life applications of the RVIC model.  The data and configuration files for these tests are located [here](ftp://ftp.hydro.washington.edu/pub/jhamman/RVIC/rvic_tests.tar.gz).  To use these tests, follow these simple steps:
    - `cd RVIC/tests`
    - `curl -O ftp://ftp.hydro.washington.edu/pub/jhamman/RVIC/rvic_tests.tar.gz`
    - `tar zxvf rvic_tests.tar.gz`
    - `./run_tests.py {all, examples}`

  To run a different set of system tests, simply make a copy of the test configuration file `RVIC/tests/examples/examples.cfg` and follow the instructions in the header of file on how to setup a new test.  Then run the test using `run_tests.py {all, examples} --examples=path_to_new_test_config_file`

3.  **Continuous Integration** - Continuous integration is done using the [`travis-ci.org`](https://travis-ci.org/jhamman/RVIC) platform.  After each commit or merge to the RVIC repository, the model is rebuilt using a fresh install of the Anaconda Python package and the *unit tests* are run.  The status of these tests are shown on the RVIC [README.md](https://github.com/jhamman/RVIC/blob/master/README.md) page.  The current status of the master branch build is: [![Build Status](https://travis-ci.org/jhamman/RVIC.svg?branch=master)](https://travis-ci.org/jhamman/RVIC)