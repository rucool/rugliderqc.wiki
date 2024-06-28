Usage and description of scripts.

- [Background and Usage](#background-and-usage)
- [Script descriptions](#script-descriptions)

## Background and Usage

This code is designed to run on a fileserver with the following directory structure. 

	$HOME/deployments/YYYY/DEPLOYMENT_NAME/

where DEPLOYMENT_NAME is GLIDER-YYYYmmddTHHMM (e.g. ru34-20230920T1506)

```bash
├── config
│   ├── qc
│   └── sci-profile
├── data
│   └── out
│       └── nc
│           └── sci-profile
│               ├── delayed
│               │   └── qc_queue
│               └── rt
│                   └── qc_queue
└── proc-logs
```

Native glider data files are processed to profile-based NetCDF files using the [gncutils package](https://github.com/kerfoot/gncutils) and are written to the appropriate ../qc_queue directory. The QC code is then run on the files in that directory using the wrapper script:

`python run_glider_qc.py glider-YYYYmmddTHHMM`

This script runs the specified [QC scripts](https://github.com/rucool/rugliderqc/tree/master/scripts) and are described below. The files are then moved up one directory to ../delayed or ../rt where they are shared via [ERDDAP](http://slocum-data.marine.rutgers.edu/erddap/index.html).

The default is to run the QC on realtime datasets (--mode rt). To run the QC on delayed-mode datasets, use the option --mode delayed:

`python run_glider_qc.py glider-YYYYmmddTHHMM --mode delayed`

[Deployment-specific configuration files](https://github.com/rucool/rugliderqc/tree/master/example_configs/deployment_specific) should be placed in the $HOME/deployments/YYYY/DEPLOYMENT_NAME/config/qc directory and all other [configuration files](https://github.com/rucool/rugliderqc/tree/master/example_configs) should be place in:

	$HOME/qc/config/

All of the configuration files can be modified by the user as necessary to work for different glider datasets and regions, and detailed descriptions of each config file can be found on the [Config Files page](https://github.com/rucool/rugliderqc/wiki/Config-Files).

## Script Descriptions

The wrapper script [run_glider_qc.py](https://github.com/rucool/rugliderqc/blob/master/run_glider_qc.py) will run the QC tests listed below and output a log file in:

    $HOME/deployments/YYYY/DEPLOYMENT_NAME/proc-logs

1. [check_science_variables.py](https://github.com/rucool/rugliderqc/blob/master/scripts/check_science_variables.py): Checks NetCDF files for science variables listed in the [science\_variables.txt](https://github.com/rucool/rugliderqc/blob/master/example_configs/science_variables.txt) configuration file, and appends ".nosci" to the filename if the NetCDF file doesn't contain any of the possible science variables. Also converts CTD science variables to fill values if conductivity and temperature are both 0.000, and dissolved oxygen science variables to fill values if oxygen\_concentration and optode\_water\_temperature are both 0.000. This script requires the following config files to be placed in $HOME/qc/config/:

	- [science\_variables.txt](https://github.com/rucool/rugliderqc/blob/master/example_configs/science_variables.txt)
	- [ctd\_variables.yml](https://github.com/rucool/rugliderqc/blob/master/example_configs/ctd_variables.yml)
	- [oxygen\_variables.yml](https://github.com/rucool/rugliderqc/blob/master/example_configs/oxygen_variables.yml)

2. [check_duplicate_timestamps.py](https://github.com/rucool/rugliderqc/blob/master/scripts/check_duplicate_timestamps.py): Checks two consecutive NetCDF files for duplicated timestamps and appends ".duplicate" to the filename of the NetCDF file that is a duplicate of all or part of another file. This test will not catch two consecutive files with partially-overlapping timestamps; timestamps in one file must be fully contained in part or all of the comparison file.

3. [glider_qartod_qc.py](https://github.com/rucool/rugliderqc/blob/master/scripts/glider_qartod_qc.py): Runs [ioos_qc](https://ioos.github.io/ioos_qc/) QARTOD tests on processed glider NetCDF files and appends the results to the original file. 

	- Gross Range Test
	- Flat Line Test
	- Climatology Test
	- Spike Test
	- Rate of Change Test
	- Pressure Test

	Thresholds for these tests are found in the [global_regional config files](https://github.com/rucool/rugliderqc/tree/master/example_configs/global_regional) and the [gross_flatline config files](https://github.com/rucool/rugliderqc/tree/master/example_configs/gross_flatline). The gross range and flatline thresholds are specific to the sensor make and model. Both of these sets of config files should be placed in $HOME/qc/config/

4. [interpolate_depth.py](https://github.com/rucool/rugliderqc/blob/master/scripts/interpolate_depth.py): Applies pressure QC results to the depth variable (converts 4/FAIL to nan), then interpolates depth using pandas.DataFrame.interpolate and adds the result to the file as a new variable called depth_interpolated. This is important for plotting sensors whose timestamps may not align with the CTD timestamps.

5. [ctd_hysteresis_test.py](https://github.com/rucool/rugliderqc/blob/master/scripts/ctd_hysteresis_test.py): Flags CTD profile pairs (using conductivity and temperature) that are severely lagged, which can be an indication of CTD pump issues. Checks for lagged profile pairs by comparing the area between two curves on a down-up profile pair with defined thresholds. This script requires the [ctd_hysteresis config file](https://github.com/rucool/rugliderqc/blob/master/example_configs/ctd_hysteresis.yml) which should be placed in $HOME/qc/config/

5. [summarize_qartod_flags.py](https://github.com/rucool/rugliderqc/blob/master/scripts/summarize_qartod_flags.py): Adds a summary QARTOD QC variable for each sensor which is the highest QARTOD flag value, excluding 2/not evaluated. This summary excludes the climatology test.

6. [time_shift.py](https://github.com/rucool/rugliderqc/blob/master/scripts/time_shift.py): Calculates and applies optimal time shifts by glider segment for variables defined in the [time_shift.yml](https://github.com/rucool/rugliderqc/blob/master/example_configs/deployment_specific/time_shift.yml) config file for each deployment. This is important for sensors that can have significant sampling time lags (e.g. Dissolved Oxygen and pH).

7. [add_derived_variables.py](https://github.com/rucool/rugliderqc/blob/master/scripts/add_derived_variables.py): Calculates derived science variables, such as pH and dissolved oxygen in mg/L, and add them to the NetCDF files. This script requires the [sciencevar_processing config file](https://github.com/rucool/rugliderqc/blob/master/example_configs/sciencevar_processing.yml) which should be placed in $HOME/qc/config/

8. [move_nc_files.py](https://github.com/rucool/rugliderqc/blob/master/scripts/move_nc_files.py): Once all QC has been applied, moves the NetCDF files up a directory to be shared via [ERDDAP](http://slocum-data.marine.rutgers.edu/erddap/index.html).


If running the full QC routine using the [run_glider_qc.py](https://github.com/rucool/rugliderqc/blob/master/run_glider_qc.py) wrapper script, individual tests for a specific deployment can be turned off by changing __*True*__ to __*False*__ in the [qctests.yml](https://github.com/rucool/rugliderqc/blob/master/example_configs/deployment_specific/qctests.yml) config file that should be placed here:

    $HOME/deployments/YYYY/DEPLOYMENT_NAME/config/qc

Alternatively, each [QC script](https://github.com/rucool/rugliderqc/tree/master/scripts) can be run individually instead of running everything in the [run_glider_qc.py](https://github.com/rucool/rugliderqc/blob/master/run_glider_qc.py) wrapper script.