There are some manual operations that must be performed before the start of each cycle:
* Update powder cycle mapping file to include the newest cycle files
  * `//isis/inst$/NDX<inst>/user/scripts/autoreduction/Calibration/<inst>_cycle_mapping.yml`
* Update MantidPropertiesFiles on the queueprocessor nodes to be for the most recent cycle
  * `~/.mantid/MantidUserProperties`