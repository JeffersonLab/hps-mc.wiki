## Overview

Programs used in HPSMC jobs need to be specified using a config file in the INI format which is read by the Python [configparser](https://docs.python.org/3/library/configparser.html) library. 

This config file is automatically read from the following locations, in order:

* `.hpsmc` in the user home directory
* `.hpsmc` in the current directory (where the job is executing)

Additionally, a config can be specified by using the `-c` switch in a job script.

Multiple config files can be read and later settings will override earlier ones with the order being:

1. config from home directory
2. config from current dir
3. config from command switch

If all required configuration is not present, then the job script will typically crash with an error message indicating the setting that is missing.

## Configuration File Format

The easiest way to understand the configuration that should be provided is by looking at an example.

This is the config file for my local HPSMC installation:

```
[SLIC]
slic_dir=/work/slac/sim/slic/install/
hps_fieldmaps_dir=/work/slac/hps-fieldmaps
detector_dir=/work/slac/hps-java/hps-java/detector-data/detectors

[JobManager]
hps_java_bin_jar=/home/jermc/.m2/repository/org/hps/hps-distribution/4.5-SNAPSHOT/hps-distribution-4.5-SNAPSHOT-bin.jar
java_args=-Xmx1g -XX:+UseSerialGC -DdisableSvtAlignmentConstants
conditions_url=jdbc:mysql://mysql-node03.slac.stanford.edu:3306/rd_hps_cond
conditions_user=rd_hps_cond_ro
conditions_password=2jumpinphotons.

[LCIOCount]
lcio_bin_jar=/work/slac/sim/lcio/LCIO-02-07-05/target/lcio-2.7.4-SNAPSHOT-bin.jar

[EGS5]
egs5_dir=/work/slac/hps-mc/generators/egs5

[MG4]
mg4_dir=/work/slac/hps-mc/generators/madgraph4/src

[MG5]
mg5_dir=/work/slac/hps-mc/generators/madgraph5/src
```

Configuration is provided to each component with a header that matches the class name from the Python script.

For example, if you are using the `SLIC` component in your job script, then your configuration should include a `[SLIC]` section with the required configuration settings.

## Specific Package Configuration

### SLIC

Key | Description | Required | Notes
--- | --- | --- | ---
slic_dir | SLIC installation directory | yes | Should contain the file `bin/slic`
hps_fieldmaps_dir | HPS fieldmap files | yes | These need to be manually decompressed before running a job
detector_dir | Detector directory | yes | This should be the directory `detector-data/detectors` in your copy of hps-java

### JobManager

This is the hps-java `JobManager` class that is used to run lcsim XML steering files on LCIUO files.

Key | Description | Required | Notes
--- | --- | --- | ---
hps_java_bin_jar | Full path to executable jar | yes | Name of jar should have `-bin` in it
java_args | Extra arguments to Java | no | Typically used to set memory limits, specify GC parameters, etc.
conditions_url | URL of conditions database | no |
conditions_user | Name of conditions database user | no |
conditions_password | Password of conditions database user | no |