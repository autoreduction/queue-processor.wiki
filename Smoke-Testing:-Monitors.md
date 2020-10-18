## Monitors
### End of run monitor
* Point the end of run monitor to a fake data archive (via the settings files)
  * You can create a fake archive using the [`DataArchiveCreator`](https://github.com/ISISScientificComputing/autoreduce/blob/master/utils/data_archive/README.md#dataarchivecreator)
* Re-install the service following steps in this [README](https://github.com/ISISScientificComputing/autoreduce/blob/master/monitors/README.md)
* Start the service
* Update the `lastrun.txt` file for a given instrument and ensure that the data message is sent (this can be validated in ActiveMQ hawtio)
* Repeat this for all valid autoreduction instruments