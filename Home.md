# Documentation for general_tamsat_alert
This page contains the documentation for the module `general_tamsat_alert`

## Installation
### From PyPI
`pip install general-tamsat-alert`
### From source
```bash
git clone https://github.com/brightlego/general_tamsat_alert.git
cd general_tamsat_alert
python3 -m build
python3 -m pip install dist/*.whl
```

## Documentation
### Requirements:

The code has been tested on Python version 3.11 and is not guaranteed to work with other python versions. 

The following  modules are required to install general_tamsat_alert:
* xarray
* numpy
* scipy
* fastroc

Additional requirement for setting input parameters for some functions: 
* datetime 

### Running the code:

The code runs via the function do_forecasts(), which takes in a netcdf file containing time series data and outputs an xarray object containing an ensemble forecast, and associated statistics


