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

Individual tests for a specific deployment can be turned off by changing __*True*__ to __*False*__ in the [qctests.yml](https://github.com/rucool/rugliderqc/blob/master/example_configs/deployment_specific/qctests.yml) config file located here:

    /home/coolgroup/slocum/deployments/YYYY/DEPLOYMENT_NAME/config/qc

