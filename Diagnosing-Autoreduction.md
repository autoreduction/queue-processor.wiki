If, as a developer, you encounter a problem with autoreduction there are some common things to check to identify where the problem may be. Below is the suggested steps in order to work out what may be causing a problem (please add to this list if you find any other common issues/resolutions you encounter):

### End of Run Monitor
* Any exceptions?
  * _Check the code runs locally_
* Does this appear to be collecting runs? 
  * _Use `Ctrl+F` to search the log file for the run you believe to be missing_
  * _If it's not there, you can attempt to restart the End of Run Monitor via the windows Service manager_

### Queue
* Are the runs being submitted to ActiveMQ
  * Inspect the queues
    * Run `ActiveMQ/hawtio` with `port=8161` and `path=api/jolokia`
    * Is there lots of run in `/DataReady` that are just stuck there? If so there might be an issue with the messages being ingested by the `QueueProcessor`
  * _Restart ActiveMQ_
* Are the runs being ingested by the `QueueProcessor`? (If not sure, check above ^)
  * _restart the QueueProcessors `QueueProcessors/restart.sh`

### Mantid 
* Is Mantid unable to find files? 
  * _Ensure that the file mantid is trying to find exists in the `~/.mantid/Mantid.User.Properties` file_
  * _Ensure that the cycle mapping file is up to date - POLARIS and GEM only_

### WebApp
* Not responding
  * _Check Apache is still running_
  * _Ensure there are no errors in the logs for Apache_

