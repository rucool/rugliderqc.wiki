# RU‐COOL Glider Data QC Documentation

This repository is a collection of python tools to quality control profile-based glider NetCDF files. It uses a modified version of the [ioos_qc](https://ioos.github.io/ioos_qc/) package to add quality flag variables to the datasets that are outlined in the Required and Strongly Recommended tests in the [IOOS QC Manual of Glider Data](https://cdn.ioos.noaa.gov/media/2017/12/Manual-for-QC-of-Glider-Data_05_09_16.pdf). We have also developed additional tests to further quality control glider data, such as a [test](https://github.com/rucool/rugliderqc/blob/master/scripts/ctd_hysteresis_test.py) that flags CTD profile pairs that are severely lagged, which can be an indication of CTD pump issues.

This code is specifically designed to run on RU-COOL's fileserver under the glideradm user account and is located here:

    /home/glideradm/code/qc/rugliderqc

## Contents

- [Glider QC Scripts](https://github.com/rucool/rugliderqc/wiki/Glider-QC-Scripts)
- [Config Files](https://github.com/rucool/rugliderqc/wiki/Config-Files)