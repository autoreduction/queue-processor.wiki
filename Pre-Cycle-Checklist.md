There are some manual operations that must be performed before the start of each cycle:
#### General
* Update MantidPropertiesFiles on the queueprocessor nodes to be for the most recent cycle
  * `~/.mantid/MantidUserProperties`

#### Powder diffraction
* Update powder cycle mapping file to include the newest cycle files
  * `//isis/inst$/NDX<inst>/user/scripts/autoreduction/Calibration/<inst>_cycle_mapping.yml`
* Create a new directory in the `Calibration` directory that corresponds to the new cycle e.g. `Calibration/18_2`
* Add the `.CAL` file, from the previous cycle, to the new cycle folder created in the above step