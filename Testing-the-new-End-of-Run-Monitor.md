This document describes how to test the new end of run monitor locally.

## Files

First create a directory structure that looks like the following:

```
eorm_test
    lastruns
    summary
    data
```

Now choose an instrument that you would like to test, let's take ENGINX as an example. Copy the lastrun.txt file from ```NDXENGINX\Instrument\logs``` and place it in the 'lastruns' directory. Then copy the summary file from ```NDXENGINX\Instrument\logs\journal``` and place it in 'summary'. Now choose any runs you would like to test and copy the relevant Nexus file(s) into the 'data' directory.

## Configuring

Now that all the files are in place, it is time to tell EoRM where to find them. Open up a file called lastruns.csv under eorm_test and copy the following template, inserting your own values where necessary:

```
ENGINX,<first run number to test - 1>,<lastrun.txt>,<summary.txt>,<data directory>,.nxs
```

Then open up your lastruns\lastrun.txt and modify it to show the last run number you would like to test. The Nexus files for all runs under test should exist in 'data'.

Now change the end of run monitor settings file in autoreduction\monitors\settings.py. The two relevant settings are CYCLE_FOLDER and LAST_RUNS_CSV. Your settings file should look something like this:

```
CYCLE_FOLDER = ""
LAST_RUNS_CSV = "eorm_test\lastruns.csv"
```

autoreduction\utils\settings.py needs to be configured with an ActiveMQ server.

## Running

Now the new end of run monitor can be executed on the command line:

```
python new_end_of_run_monitor.py
```

The command line logging should indicate that the runs have been submitted successfully.