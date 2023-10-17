Usage and description of scripts.

## Usage

Profile-based glider NetCDF files for each deployment are generated and written to:

    /home/coolgroup/slocum/deployments/YYYY/DEPLOYMENT_NAME/data/out/nc/sci-profile/MODE/qc_queue

where

    DEPLOYMENT_NAME is glider-YYYYmmddTHHMM (e.g. ru34-20230920T1506)

and

    MODE is rt (realtime) or delayed

QC is then applied to the files in that location, then the files are moved up one directory to:

    /home/coolgroup/slocum/deployments/YYYY/DEPLOYMENT_NAME/data/out/nc/sci-profile/MODE

where they are shared via [ERDDAP](http://slocum-data.marine.rutgers.edu/erddap/index.html).