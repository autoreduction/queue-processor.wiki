This covers all the areas that need to be thoroughly checked during the code freeze before release as well as how to test them.

Before doing any of these, ensure you are using an up-to-date version of the code on master

## Monitors
### End of run monitor
* Point the end of run monitor to a fake data archive (via the settings files)
* Re-install the service using `python isis_monitor_win_service.py install`
* Start the service
* Update the `lastrun.txt` file for a given instrument and ensure that the data message is sent (this can be validated in hawtio)
* Repeat this for all valid autoreduction instruments

## Queues

## WebApp


## Database
* Has the database been reset (flushed) before the cycle start