## This is a guide adding a new instrument to autoreduction.

1. Contact Christopher Moreton-Smith to give you permission to write to the `\\isis\inst$\NDX<instrument>\user\scripts\autoreduction` folder. This is where the autoreduction scripts, `reduce.py` and `reduce_vars.py`, should be stored.

2. Add the instrument to the database table (this may not be required once https://github.com/ISISScientificComputing/autoreduce/issues/840 is done)

3. Add the instrument name to the `VALID_INSTRUMENTS` variable in `utils.settings.py` on both the WebApp and compute node production machines
  - If the instrument is visible on the WebApp, but runs are getting skipped, check the value of `VALID_INSTRUMENTS` on the compute node
  - If the instrument is being processed, but not visible on the WebApp, check the value of `VALID_INSTRUMENTS` on the WebApp node.

4. Add the instrument to the `lastruns.csv` on the monitor node

4. There’s a samba share hosted by the `autoreduce.isis.cclrc.ac.uk` machine `(/home/autoreduce/InstrumentFiles/)` that is used to hold calibration files that are used in the autoreduction process by mantid. The folder mantid looks at is defined in the mantid properties file `/home/isisautoreduce/.mantid/Mantid.user.properties`. 

5. If the reduction script uses the Mantid built in scripts, (for example the diffraction instruments use the isis_powder module), then add the location of the module to the `PYTHONPATH` environment variable with 
`export PYTHONPATH="${PYTHONPATH}:/opt/Mantid/scripts/Diffraction/"`
