Usage and description of scripts.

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