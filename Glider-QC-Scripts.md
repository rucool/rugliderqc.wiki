Usage and description of scripts.

- [Background and Usage](#background-and-usage)
- [Script descriptions](#script-descriptions)

## Background and Usage

Profile-based glider NetCDF files for each deployment are generated and written to:

    /home/coolgroup/slocum/deployments/YYYY/DEPLOYMENT_NAME/data/out/nc/sci-profile/MODE/qc_queue

where

    DEPLOYMENT_NAME is glider-YYYYmmddTHHMM (e.g. ru34-20230920T1506)

and

    MODE is rt (realtime) or delayed

QC is then run on the files in that location, then the files are moved up one directory to:

    /home/coolgroup/slocum/deployments/YYYY/DEPLOYMENT_NAME/data/out/nc/sci-profile/MODE

where they are shared via [ERDDAP](http://slocum-data.marine.rutgers.edu/erddap/index.html).

To run all of the [QC scripts](https://github.com/rucool/rugliderqc/tree/master/scripts), you can use the wrapper script:

`python run_glider_qc.py glider-YYYYmmddTHHMM`

The default is to run the QC on realtime datasets (--mode rt). To run the QC on delayed-mode datasets, use the option --mode delayed:

`python run_glider_qc.py glider-YYYYmmddTHHMM --mode delayed`

## Script Descriptions

The wrapper script [run_glider_qc.py](https://github.com/rucool/rugliderqc/blob/master/run_glider_qc.py) will run the QC tests listed below in consecutive order and output a log file in:

    /home/coolgroup/slocum/deployments/YYYY/DEPLOYMENT_NAME/proc-logs

1. [check_science_variables.py](https://github.com/rucool/rugliderqc/blob/master/scripts/check_science_variables.py): Checks NetCDF files for science variables listed in the (science_variables.txt)[https://github.com/rucool/rugliderqc/blob/master/example_configs/science_variables.txt] configuration file, and appends ".nosci" to the filename if the NetCDF file doesn't contain any of the possible science variables. Also converts CTD science variables to fill values if conductivity and temperature are both 0.000, and dissolved oxygen science variables to fill values if oxygen_concentration and optode_water_temperature are both 0.000.

2. [check_duplicate_timestamps.py](https://github.com/rucool/rugliderqc/blob/master/scripts/check_duplicate_timestamps.py): Checks two consecutive NetCDF files for duplicated timestamps and appends ".duplicate" to the filename of the NetCDF file that is a duplicate of all or part of another file. This test will not catch two consecutive files with partially-overlapping timestamps; timestamps in one file must be fully contained in part or all of the comparison file.

3. [glider_qartod_qc.py](https://github.com/rucool/rugliderqc/blob/master/scripts/glider_qartod_qc.py): Runs [ioos_qc](https://ioos.github.io/ioos_qc/) QARTOD tests on processed glider NetCDF files and appends the results to the original file. Thresholds for tests are found in [configuration files](https://github.com/rucool/rugliderqc/tree/master/example_configs) that are explained in detail in the config wiki (add link).

- Gross Range Test
- Flat Line Test
- Climatology Test
- Spike Test
- Rate of Change Test
- Pressure Test

4. [interpolate_depth.py](https://github.com/rucool/rugliderqc/blob/master/scripts/interpolate_depth.py): Applies pressure QC results to the depth variable (converts 4/FAIL to nan), then interpolates depth using pandas.DataFrame.interpolate and adds the result to the file as a new variable called depth_interpolated. This is important for plotting sensors whose timestamps may not align with the CTD timestamps.

5. [ctd_hysteresis_test.py](https://github.com/rucool/rugliderqc/blob/master/scripts/ctd_hysteresis_test.py): Flags CTD profile pairs (using conductivity and temperature) that are severely lagged, which can be an indication of CTD pump issues. Checks for lagged profile pairs by comparing the area between two curves on a down-up profile pair with defined thresholds.

5. [summarize_qartod_flags.py](https://github.com/rucool/rugliderqc/blob/master/scripts/summarize_qartod_flags.py): Adds a summary QARTOD QC variable for each sensor which is the highest QARTOD flag value, excluding 2/not evaluated. This summary excludes the QARTOD climatology test, as well as non-QARTOD tests such as the [CTD hysteresis test](https://github.com/rucool/rugliderqc/blob/master/scripts/ctd_hysteresis_test.py).

6. [time_shift.py](https://github.com/rucool/rugliderqc/blob/master/scripts/time_shift.py): Calculates and applies optimal time shifts by glider segment for variables defined in the [time_shift.yml](https://github.com/rucool/rugliderqc/blob/master/example_configs/deployment_specific/time_shift.yml) config file for each deployment. This is important for sensors that can have significant sampling time lags (e.g. Dissolved Oxygen and pH).

7. [move_nc_files.py](https://github.com/rucool/rugliderqc/blob/master/scripts/move_nc_files.py): Once all QC has been applied, moves the NetCDF files up a directory to be shared via [ERDDAP](http://slocum-data.marine.rutgers.edu/erddap/index.html).


Individual tests for a specific deployment can be turned off by changing __*True*__ to __*False*__ in the [qctests.yml](https://github.com/rucool/rugliderqc/blob/master/example_configs/deployment_specific/qctests.yml) config file located here:

    /home/coolgroup/slocum/deployments/YYYY/DEPLOYMENT_NAME/config/qc

